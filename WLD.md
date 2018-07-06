WLD is the original EverQuest zone, object, light, etc format.  Most of this data is coming from Windcatcher's 2004 wlddoc.pdf

# Notes

Bit numbers are zero indexed, with 0 being the least significant bit.

Datapair type is a u32 followed by a float.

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

- u32 fileCount -- Number of texture files minus 1
- FileName[fileCount + 1] filenames -- Texture names

### FileName struct

- u16 nameLength -- Length of the name in bytes (including null terminator)
- byte[nameLength] encodedName -- Name of texture, encoded as String Hash above

## 0x04 -- Texture Bitmap Info

This is a single texture set instance.  It can reference one 0x03 fragment for a static texture or multiple 0x03 fragments for an animated texture.

- u32 flags -- Texture flags
    - Bit 2 -- Unknown, usually set.  If set, `unknown` field exists
    - Bit 3 -- If set, this is an animated texture and the `frameTime` field exists
- u32 referenceCount -- Number of texture references.  Should be 1 if not animated, and >1 if animated
- u32 unknown -- Unknown (**only exists if bit 2 of `flags` is set**)
- u32 frameTime -- Time in milliseconds per frame of animation (**only exists if bit 3 of `flags` is set**)
- i32[referenceCount] references -- References to 0x03 fragments

## 0x05 -- Texture Bitmap Info Reference -- Reference

Refers to an 0x04 fragment.

- u32 unknown -- Always seems to be 0x50

## 0x15 -- Placeable Object Location -- Reference

Refers to a placable object by name. (TODO: Explain `ACTORDEF` asshattery.)  This fragment can also be used for something related to zones, but that can be ignored.

- u32 flags -- Typically `0x32E` in object files
- u32 unknown -- Typically zero
- vec3 position -- Object's position
- vec3 rotation -- Rotation around various axes, in reverse (ZYX) order.  It's scaled as `degrees * (512 / 360)`
- float unknown -- Typically zero
- float unknown -- Typically zero
- vec3 scale -- Reverse order.  If Z (first field) is zero, set scale to one (TODO: Fix this, because there's some oddity here)
- i32 colorReference -- Refers to an 0x33 fragment
- u32 unknown -- Typically zero.  Only exists if colorReference points to a fragment

## 0x30 -- Texture

Represents a texture.  It's a reference, but the reference is at the end.

- u32 existenceFlags -- Semi-unknown flags
    - Bit 1 -- If set to 1, `pair` field exists
- u32 textureFlags -- (Highly redundant) Actual flags for the texture
    - Bit 0 -- If set to 1, texture is not transparent
    - Bit 1 -- If set to 1, texture is masked
    - Bit 2 -- If set to 1, texture is translucent but not masked
    - Bit 3 -- If set to 1, texture is masked and translucent
    - Bit 4 -- If set to 1, texture is masked but not translucent
    - Bit 31 -- If set to 1, texture is not transparent
- u32 unknown -- Might be RGB specular color? Typically `0x004E4E4E`, sometimes `0x00B2B2B2`
- float unknown -- Usually 0
- float unknown -- Usually 0 for transparent textures, 0.75 for others
- datapair pair -- Typically 0 for both fields (**only exists if bit 1 of `existenceFlags` is set**)
- i32 reference -- Refers to an 0x05 fragment

## 0x31 -- Texture List

Contains a list of 0x30 texture references.  Typically for zones this will be a list of all the textures used in the zone.  For placeable objects, it'll only be a list of the textures used for that object.

- u32 flags -- Must be zero
- u32 referenceCount -- Number of textures
- i32[referenceCount] references -- References to 0x30 fragments