All offsets are relative to the beginning of their table entries.  little endian  
Since the header is always at the beginning of the file, the offsets there are also absolute file offsets.  

**Header:** 48 (0x30) bytes
| Offset | Size | Description |
|-|-|-|
| 0x00 | 4 | Always 'MDB0' |
| 0x04 | 4 | Always 0x14 (Version?) |
| 0x08 | 4 | Name table count |
| 0x0C | 4 | Name table offset (Always 0x30) |
| 0x10 | 4 | Bone count |
| 0x14 | 4 | Bone offset |
| 0x18 | 4 | Object count |
| 0x1C | 4 | Object offset |
| 0x20 | 4 | Material count |
| 0x24 | 4 | Material offset |
| 0x28 | 4 | Texture count |
| 0x2C | 4 | Texture offset |


**Name table:**
| Offset | Size | Description |
|-|-|-|
| 0x30 | 4 | String offset (Offset, UTF-16) |


**Bone table:** 192 (0xC0) bytes
| Offset | Size | Description |
|-|-|-|
| 0x40 | 4 | Bone index (Also name table index?) |
| 0x44 | 4 | Bone parent (-1 for no parent) |
| 0x48 | 4 | Unknown |
| 0x4C | 4 | Unknown |
| 0x50 | 4 | Bone index? (Same as above index, unused?) |
| 0x54 | 4 | Unknown |
| 0x58 | 1 | Unknown |
| 0x59 | 1 | Unknown |
| 0x5A | 1 | Unknown bool (value == 1) |
| 0x5B | 1 | Always zero (Unused?) |
| 0x5C | 4 | Always zero (Unused?) |
| 0x60 | 4 | Unknown (Likely floats) |
| ... | ... | ... |
| 0xFC | 4 | Unknown (Likely floats) |


**Texture table:** 16 (0x10) bytes
| Offset | Size | Description |
|-|-|-|
| 0x100 | 4 | Texture index |
| 0x104 | 4 | Texture name (Offset, UTF-16) |
| 0x108 | 4 | Texture filename (Offset, UTF-16) |
| 0x10C | 4 | Always zero |


**Material table:** 32 (0x20) bytes
| Offset | Size | Description |
|-|-|-|
| 0x110 | 2 | Index |
| 0x112 | 1 | Unknown |
| 0x113 | 1 | Unknown |
| 0x114 | 4 | Material name (Name table index) |
| 0x118 | 4 | Shader (Offset, UTF-16) |
| 0x11C | 4 | Material ST1 offset |
| 0x120 | 4 | Material ST1 count |
| 0x124 | 4 | Material textures offset |
| 0x128 | 4 | Material textures count |
| 0x12C | 4 | Unknown (Usually 3) |


**Material SubTable 1:** 32 (0x20) bytes
| Offset | Size | Description |
|-|-|-|
| 0x130 | 4 | Unknown float (R?) |
| 0x134 | 4 | Unknown float (G?) |
| 0x138 | 4 | Unknown float (B?) |
| 0x13C | 4 | Unknown float (A?) |
| 0x140 | 4 | Always zero |
| 0x144 | 4 | Always zero |
| 0x148 | 4 | String (Offset, ASCII) |
| 0x14C | 4 | Unknown |


**Material Textures:** 28 (0x1C) bytes
| Offset | Size | Description |
|-|-|-|
| 0x150 | 4 | Texture (Texture index) |
| 0x154 | 4 | Type (Offset, ASCII) |
| 0x158 | 4 | Unknown (Usually zero) |
| 0x15C | 4 | Always zero |
| 0x160 | 4 | Always zero |
| 0x164 | 4 | Always zero |
| 0x168 | 4 | Unknown (Usually zero) |


**Object table:** 16 (0x10) bytes
| Offset | Size | Description |
|-|-|-|
| 0x170 | 4 | Object index |
| 0x174 | 4 | Name (Name table index) |
| 0x178 | 4 | Mesh count |
| 0x17C | 4 | Mesh info (Offset) |


**Mesh info:** 40 (0x28) bytes
| Offset | Size | Description |
|-|-|-|
| 0x180 | 4 | Unknown |
| 0x184 | 4 | Material |
| 0x188 | 4 | Always zero |
| 0x18C | 4 | Vertex layout info (Offset) |
| 0x190 | 2 | Size of vertices |
| 0x192 | 2 | Layout count |
| 0x194 | 4 | Number of vertices |
| 0x198 | 4 | Mesh index |
| 0x19C | 4 | Vertex data (Offset) |
| 0x1A0 | 4 | Number of indices |
| 0x1A4 | 4 | Indice data (Offset) |


**Vertex layout info:** 16 (0x10) bytes
| Offset | Size | Description |
|-|-|-|
| 0x1B0 | 4 | Type |
| 0x1B4 | 4 | Offset in vertex data |
| 0x1B8 | 4 | Channel (Indicates texcoord0 vs texcoord1) |
| 0x1BC | 4 | Name (Offset, ASCII) |


**Vertex types:**
| Type | Description |
|-|-|
| 1 | float4 (16 bytes) |
| 4 | float3 (12 bytes) |
| 7 | half4 (8 bytes) |
| 12 | float2 (8 bytes) |
| 21 | ubyte4 (4 bytes) |


**Indice data:** 2 bytes
| Offset | Size | Description |
|-|-|-|
| 0x00 | 2 | Vertex index |


**Vertex data:** Variable length  
Format of data depends on the vertex layout info
