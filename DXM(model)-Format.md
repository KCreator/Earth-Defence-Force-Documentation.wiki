This is the format for EDF2017 model data(It is in a file with extension dxb or dxm).<br>
Each offset starts at the beginning of the table.<br>

# Header table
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

## Group A table
| Offset | Size | Description |
|-|-|-|
| 0x00 | 4 | Offset to string |
| 0x04 | 4 | Offset to string |
| 0x08 | 4 | Offset to string |
| 0x0C | 4 | Data A Count |
| 0x10 | 4 | Data A Offset |
| 0x14 | 4 | Unknown |
| 0x18 | 4 | Unknown |

### Data A
| Offset | Size | Description |
|-|-|-|
| 0x00 | 4 | Offset to string |
| 0x04 | 4 | Data Type?<br>0:RGBA(float32 * 4)<br>1:value(float32 * 1)<br>2:Offset to string(int32 * 1) |
| 0x08 | 4 | Unknown |
| 0x0C | 4 | Offset to Data.<br>Data size depends on the value of 0x04.|

## Group B table
| Offset | Size | Description |
|-|-|-|
| 0x00 | 4 | Unknown |
| 0x04 | 4 | Unknown |
| 0x08 | 4 | Unknown |
| 0x0C | 4 | Unknown |
| 0x10 | 4 | Unknown |
| 0x14 | 4 | Unknown |
| 0x18 | 4 | Unknown |
| 0x1C | 4 | Unknown |
| 0x20 | 4 | Unknown |
| 0x24 | 4 | Unknown |
| 0x28 | 4 | Unknown |
| 0x2C | 4 | Unknown |
| 0x30 | 4 | Unknown |
| 0x34 | 4 | Unknown |
| 0x38 | 4 | Unknown |
| 0x3C | 4 | Unknown |
| 0x40 | 4 | Unknown |
| 0x44 | 4 | Unknown |
| 0x48 | 4 | Unknown |
| 0x4C | 4 | Offset to string (maybe Bone name) |
| 0x50 | 4 | Unknown |
| 0x54 | 4 | Unknown |
| 0x58 | 4 | Unknown |

## Group C table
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

### Data C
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

#### SubData C1
| Offset | Size | Description |
|-|-|-|
| 0x00 | 4 | Unknown |
| 0x04 | 4 | Unknown |
| 0x08 | 4 | Unknown |

#### SubData C2
| Offset | Size | Description |
|-|-|-|
| 0x00 | 4 | Unknown |
| 0x04 | 4 | Unknown |
| 0x08 | 4 | Unknown |
| 0x0C | 4 | Unknown |
| 0x10 | 4 | Unknown |
| 0x14 | 4 | Unknown |
| 0x18 | 4 | Unknown |
| 0x1C | 4 | Unknown |
| 0x20 | 4 | Unknown |
| 0x24 | 4 | Unknown |
| 0x28 | 4 | Unknown |
| 0x2C | 4 | Unknown |
| 0x30 | 4 | Unknown |
| 0x34 | 4 | Unknown |
| 0x38 | 4 | Unknown |
| 0x3C | 4 | Unknown |
| 0x40 | 4 | Unknown |
| 0x44 | 4 | Unknown |
| 0x48 | 4 | Unknown |
| 0x4C | 4 | Unknown |
| 0x50 | 4 | Unknown |
| 0x54 | 4 | Unknown |
| 0x58 | 4 | Unknown |
| 0x5C | 4 | Unknown |

#### SubData C3
| Offset | Size | Description |
|-|-|-|
| 0x00 | 2 | Unknown |

