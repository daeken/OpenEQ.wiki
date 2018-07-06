WLD is the original EverQuest zone, object, light, etc format.  Most of this data is coming from Windcatcher's 2004 wlddoc.pdf 

# Overall Structure

WLD files are composed of a header, a string hash, and an array of fragments.

# Header

- u32 magic -- Always `0x54503D02`
- u32 version -- For old-format .WLD files, this always contains 0x00015500. For new-format .WLD files, this always contains 0x1000C800.
- u32 fragmentCount -- Number of fragments in the file, minus 1.
- u32 bspRegionCount -- Number of 0x22 BSP Regions in the file.
- u32 unknown -- Always `0x000680D4` ???
- u32 stringHashSize -- Size of the string hash in bytes
- u32 unknown -- Windcatcher's guess: it should contain the number of fragments in the file, minus the number of 0x03 fragments, minus 6.

# String Hash

This contains a set of null-terminated strings, starting with an empty string (hence, just a null byte).  It is, however, XOR-encoded with this repeating "key": `0x95, 0x3A, 0xC5, 0x2A, 0x95, 0x7A, 0x95, 0x6A`