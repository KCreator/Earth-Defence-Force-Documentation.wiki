#GST = Global Save Table?
EDF uses the same IV and keys for encryption 4.1-6

## Header

| Offset | Size | Description |
|-|-|-|
|0x0|0x4|File Type, MDB0|
|0x4|0x4|GST Version EDF6=03000000?|
|0x8|0x4|Unknown|
|0xc|0x4|Unknown|
|0x10|0x4|Unknown|
|0x14|0x4|Ranger Armor Points as total crate picked up in total|
|0x18|0x4|Wing Diver Armor Points as total crate picked up in total|
|0x1C|0x4|Air Raider Armor Points as total crate picked up in total|
|0x20|0x4|Fencer Armor Points as total crate picked up in total|
|-|-|-|
|0x134|0x4|Ranger Armor Points as current AP amount available|
|0x138|0x4|Wing Diver Armor Points as current AP amount available|
|0x13C|0x4|Air Raider Armor Points as current AP amount available|
|0x140|0x4|Fencer Armor Points as current AP amount available|


# Trophy.dat
## Header
| Offset | Size | Description |
|-|-|-|
|0x0|0x4|File Type, MDB0|
|0x4|0x4|DAT Version EDF6=03000000?|
|0x160|0x4| (VALUE/0x34bc0)Hours : (VALUE/0xe10)Minutes |


# DEFP_XXX.MST
## Header
| Offset | Size | Description |
|-|-|-|
|0x0|0x4|File Type, MDB0|
|0x4|0x4|MST Version EDF6=03000000?|
|0x1C|0x512|Ranger Mission Save Table|
|0x21C|0x512|Wing Diver Mission Save Table|
|0x41C|0x512|Air Raider Mission Save Table|
|0x61C|0x512|Fencer Mission Save Table|
|0x81C|0x3070|UNKNOWN VOID|
|0x141B|0x5C|Lobby Name (UTF-16LE, max 92 bytes)|
|0x1477|0x04|Flag 1 (likely difficulty or visibility)|
|0x147B|0x04|Flag 2 (e.g. max players = 0x97 = 151?)|
|0x1480|0x08|64-bit flag (commonly all 0xFF = sentinel)|
|0x1487|0x01|Boolean flag A|
|0x148B|0x01|Boolean flag B|
|0x1490|0x04|Dword A (e.g., player count?)|
|0x1497|0x04|Dword B (mirrored?)|
|0x149B|0x10|Password (UTF-16LE, max 8 chars)|
|0x14AB|0x01|Version byte or session ID|
|0x16C7|0x01|Flag C (likely boolean)|
|0x16CB|0x04|DWORD (e.g., UID/timestamp/hash)|
|0x16D0|0x7|End of File 00|

#### Per-byte Encoding for Mission Entries
Each class chunk (512 bytes) uses additive difficulty flags per mission:

| Size | Additive Value | Description |
|-|-|-|
|0x01|0x01|Easy|
|0x01|0x02|Normal|
|0x01|0x04|Hard|
|0x01|0x08|Hardest|
|0x01|0x10|Inferno|
