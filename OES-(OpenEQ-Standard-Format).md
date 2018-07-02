The OES (OpenEQ Standard Format) is designed to encompass every feature of the legacy EverQuest file formats, while greatly simplifying loading and rendering.

# Overall structure

OES is set up as a tree of atoms, each one having the structure:

- byte[4] typecode -- This is the type of atom
- u32 id -- Atom ID (**must** be unique per file)
- u32 dataSize -- Size of atom data in bytes
- u32 childSize -- Total size of children in bytes
- u32 childCount -- Number of children
- byte[dataSize] data -- Atom-specific data
- Atom[childCount] children -- Child atoms

# Types of atoms

N.B. If the typecode listed here is <4 bytes, it is padded with spaces (0x20).

- mat -- Material
- tex -- Texture
- zone -- Zone
- regn -- Region
- obj -- Object
- inst -- Object instance
- lit -- Light
- skin -- Skin
- mesh -- Static mesh
- amsh -- Animated mesh
- smsh -- Skeletal mesh
- anim -- Skeletal animation