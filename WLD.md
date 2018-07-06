WLD is the original EverQuest zone, object, light, etc format.  Most of this data is coming from Windcatcher's 2004 wlddoc.pdf 

# Overall Structure

WLD files are composed of a header, a string hash, and an array of fragments.

# Header

- u32 magic -- Always `0x54503D02`
- u32 version -- For old-format .WLD files, this always contains 0x00015500. For new-format .WLD files, this always contains 0x1000C800
- u32 fragmentCount -- Number of fragments in the file
- u32 bspRegionCount -- Number of 0x22 BSP Regions in the file
- u32 unknown -- Always `0x000680D4` ???
- u32 stringHashSize -- Size of the string hash in bytes
- u32 unknown -- Windcatcher's guess: it should contain the number of fragments in the file, minus the number of 0x03 fragments, minus 6

# String Hash

This contains a set of null-terminated strings, starting with an empty string (hence, just a null byte).  It is, however, XOR-encoded with this repeating "key": `0x95, 0x3A, 0xC5, 0x2A, 0x95, 0x7A, 0x95, 0x6A`

**Note**: After reading the string hash, ensure that the file pointer is 4-byte aligned prior to reading any fragments.

# Fragment

Each fragment has a common header:

- u32 size -- Size of the fragment in bytes, including any padding (all fragments are padded to be a multiple of 4 bytes) but not counting the `size` and `type` fields.  That is, it's the entire length of the fragment minus 8
- u32 type -- Type of the fragment
- i32 nameReference -- If negative, this is the negative index of the fragment's name in the string hash

Reference fragments (this depends on the type of fragment) have an additional feature following their normal header: an i32 reference.  If negative, this is a name reference.  If positive, this references another fragment by their order present in the file (zero indexed).

# Fragment Types

## 0x03 -- Texture Bitmap Names

This references one or more texture files.  All known examples contain only one entry.

- u32 fileCount -- Number of texture files
- FileName[fileCount] filenames -- Texture names

### FileName struct

- u16 nameLength -- Length of the name in bytes (including null terminator)
- byte[nameLength] encodedName -- Name of texture, encoded as String Hash above