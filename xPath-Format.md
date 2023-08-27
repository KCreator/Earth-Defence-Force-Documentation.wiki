This is the format for EDF2017 Coordinates data.<br>
Considered to have a role similar to that of the [RMPA Format](https://github.com/KCreator/Earth-Defence-Force-Documentation/wiki/RMPA-format).<br>
Each offset starts at the beginning of the table.

# Header table
| Offset | Size | Description |
|-|-|-|
| 0x00 | 4 | "XPTH" header |
| 0x04 | 4 | Group table Count |
| 0x08 | 4 | Group table Offset |
| 0x0C | 4 | unknown |
| 0x10 | 4 | unknown(header size?) |

# Group table
| Offset | Size | Description |
|-|-|-|
| 0x00 | 4 | Offset to Group Name |
| 0x04 | 4 | Data Count |
| 0x08 | 4 | Data Offset |

# Data table
| Offset | Size | Description |
|-|-|-|
| 0x00 | 4 | Offset to Data Name |
| 0x04 | 4 | Coordinate x |
| 0x08 | 4 | Coordinate y |
| 0x0C | 4 | Coordinate z |
| 0x10 | 4 | unknown Offset(Appears to indicate data start position or group name.) |
| 0x14 | 4 | unknown |