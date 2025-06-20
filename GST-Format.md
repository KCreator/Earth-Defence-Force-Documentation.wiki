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
|0x160|0x4| (VALUE/0x34bc0)Hours : (VALUE/0xe10)Minutes |


# DEFP_XXX.MST
## Header
| Offset | Size | Description |
|-|-|-|
|0x0|0x4|File Type, MDB0|
|0x1C|0x512|Ranger Mission Save Table|
|0x21C|0x512|Wing Diver Mission Save Table|
|0x41C|0x512|Air Raider Mission Save Table|
|0x61C|0x512|Fencer Mission Save Table|

#### Per byte is a mission
| Size | Additive Value | Description |
|-|-|-|
|0x01|0x01|Easy|
|0x01|0x02|Normal|
|0x01|0x04|Hard|
|0x01|0x08|Hardest|
|0x01|0x10|Inferno|
