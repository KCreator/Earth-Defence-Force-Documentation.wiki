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
| 0x10 | 4 | When Data type is 0, this offset has no meaning?<br>When Data type is 1 or 2, it indicates the offset to the start of the next data. |
| 0x14 | 4 | Data Type?<br>0:Used for enemy (no orientation specified) and AiRoute without checkpoints.<br>1:Used for player and vehicle (orientation is specified) and the start and finish points of AiRoute with checkpoints.<br>2:Used for AiRoute checkpoints.<br><br>Enemy has only one xyz coordinate and cannot specify orientation,<br> while Player and vehicle can specify orientation by setting two xyz coordinates.|