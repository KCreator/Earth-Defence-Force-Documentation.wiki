All offsets are relative to the beginning of their table entries.  
Since the header is always at the beginning of the file, the offsets there are also absolute file offsets.

File format largely derived from EDF5, EDF4.1 might have unknown differences.

**Header:** 32 (0x20) bytes
| Offset | Size | Type | Description |
|-|-|-|-|
| 0x00 | 4 | String | Always 'CANM' |
| 0x04 | 4 | UInt | Always 512 0x00020000 (Version?) |
| 0x08 | 4 | UInt | Animation Data table count |
| 0x0C | 4 | UInt | Animation Data table offset |
| 0x10 | 4 | UInt | AnmPoint table count |
| 0x14 | 4 | UInt | AnmPoint table offset |
| 0x18 | 4 | UInt | BoneName table count |
| 0x1C | 4 | UInt | BoneName table offset |

**Animation Data Table:** 28 (0x1C) bytes
| Offset | Size | Type | Description |
|-|-|-|-|
| 0x00 | 4 | Int | Unknown (Loop anim if 1?) |
| 0x04 | 4 | UInt | Name string offset |
| 0x08 | 4 | Float | Animation length |
| 0x0C | 4 | Float | Result of: 0x08 / (0x10 - 1) |
| 0x10 | 4 | Int | Multiplier (but add one?) |
| 0x14 | 4 | UInt | DataGroup table Count |
| 0x18 | 4 | Int | DataGroup table Offset |

**DataGroup:** 8 bytes
| Offset | Size | Type | Description |
|-|-|-|-|
| 0x00 | 2 | Int16 | Bone Index |
| 0x02 | 2 | Int16 | Position AnmPoint Index (-1 if none) |
| 0x04 | 2 | Int16 | Rotation AnmPoint Index (-1 if none) (Radians!) |
| 0x06 | 2 | Int16 | Scaling AnmPoint Index (-1 if none) |

AnmPoint, length is 0x20
- 0x00 - : Int16, keyframe type. 0 is none, 1 has keyframe.
- 0x02 - : Int16, keyframe amount.
- 0x04 - : Float, initial transformation axis x.
- 0x08 - : Float, initial transformation axis y.
- 0x0C - : Float, initial transformation axis z.
- 0x10 - : Float, x axis transformation speed.
- 0x14 - : Float, y axis transformation speed.
- 0x18 - : Float, z axis transformation speed.
- 0x1C - : Int32, keyframe offset.

Keyframe, length is 0x6, they are UINT16 converted to float.
- 0x00 - : x axis maximum transformation at the current frame.
- 0x02 - : y axis maximum transformation at the current frame.
- 0x04 - : z axis maximum transformation at the current frame.

Positional algorithm for output: next keyframe (x,y,z,1) - current keyframe (x,y,z,1) * ([rsp+30] to (x,y,z,w)) + current keyframe (x,y,z,1) * axis transformation speed (x,y,z,1) + initial axis (x,y,z,1)
All of the above are step-by-step operations without the laws of basic arithmetic.

BoneName, length is 0x04
- 0x00 - : UInt32, start offset of string.