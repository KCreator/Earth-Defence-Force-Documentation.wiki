This is the format for EDF2017 model data(It is in a file with extension [dxb or dxm](https://github.com/KCreator/Earth-Defence-Force-Documentation/wiki/DXB-and-DXM-Format)).<br>
Each offset starts at the beginning of the table.<br>

# Header table : 0x20 bytes
| Offset | Size | Description |
|-|-|-|
| 0x00 | 4 | "DXM" header |
| 0x04 | 4 | 01 01 00 00 |
| 0x08 | 4 | Group A Count |
| 0x0C | 4 | Group A Offset |
| 0x10 | 4 | Group B Count |
| 0x14 | 4 | Group B Offset |
| 0x18 | 4 | Group C Count |
| 0x1C | 4 | Group C Offset |

## Group A table : 0x1C bytes
| Offset | Size | Description |
|-|-|-|
| 0x00 | 4 | Offset to string |
| 0x04 | 4 | Offset to string |
| 0x08 | 4 | Offset to string |
| 0x0C | 4 | Data A Count |
| 0x10 | 4 | Data A Offset |
| 0x14 | 4 | Unknown |
| 0x18 | 4 | Unknown |

### Data A : 0x10 bytes
| Offset | Size | Description |
|-|-|-|
| 0x00 | 4 | Offset to string |
| 0x04 | 4 | Data Type?<br>0:RGBA(float32 * 4)<br>1:value(float32 * 1)<br>2:Offset to string(int32 * 1) |
| 0x08 | 4 | Unknown |
| 0x0C | 4 | Offset to Data.<br>Data size depends on the value of 0x04.|

## Group B table : 0x5C bytes
The data of size 0x5C is repeated as many times as the number of bones, regardless of the number of Group B in the header.

| Offset | Size | Description |
|-|-|-|
| 0x00 - 0x48 | Unknown | Unknown |
| 0x4C | 4 | Offset to string (maybe Bone name) |
| 0x50 | 4 | Unknown |
| 0x54 | 4 | Offset to Next Data ? (which is a multiple of 0x5C) |
| 0x58 | 4 | Unknown |

## Group C table : 0x28 bytes
| Offset | Size | Description |
|-|-|-|
| 0x00 | 4 | Offset to string |
| 0x04 | 4 | Data C Count |
| 0x08 | 4 | Data C Offset |
| 0x0C | 4 | Unknown |
| 0x10 | 4 | Unknown |
| 0x14 | 4 | Unknown |
| 0x18 | 4 | Unknown |
| 0x1C | 4 | Unknown |
| 0x20 | 4 | Unknown |
| 0x24 | 4 | Unknown |

### Data C : 0x2C bytes
| Offset | Size | Description |
|-|-|-|
| 0x00 | 4 | Offset to string |
| 0x04 | 4 | Unknown |
| 0x08 | 4 | SubDataC1 Count |
| 0x0C | 4 | SubDataC1 Offset |
| 0x10 | 4 | SubDataC2 Count |
| 0x14 | 4 | SubDataC2 Offset |
| 0x18 | 4 | Unknown |
| 0x1C | 4 | Unknown |
| 0x20 | 4 | SubDataC3 Count |
| 0x24 | 4 | SubDataC3 Offset |
| 0x28 | 4 | Unknown |

#### SubData C1 : 0x0C bytes
| Offset | Size | Description |
|-|-|-|
| 0x00 | 4 | Unknown |
| 0x04 | 4 | Unknown |
| 0x08 | 4 | Unknown |

#### SubData C2 : 0x60 bytes
| Offset | Size | Description |
|-|-|-|
| 0x00 - 0x5c | Unknown | Unknown |

#### SubData C3 : 0x02 bytes
| Offset | Size | Description |
|-|-|-|
| 0x00 | 2 | Unknown |

