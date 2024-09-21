EDF5 .SHKT files can be opened in Havok Content Tools by changing the file format to .HKX.

The installer of Havok Content Tools I tested with is called "HavokContentTools_2014-1-0_20140830_64Bit_PcXs.exe", other tools that can open Havok files from other games like Skyrim, Fallout 4 and Breath of the Wild can sometimes open these renamed .HKX files too.

There is a google drive with various versions of Havok Content Tools [here.](https://drive.google.com/drive/folders/0B8SgSQGjqypSaUxIT2ptUVVwVVk?resourcekey=0-auzKqYyyhxEMzdQNNA23sA) 

# GUIDE:

In your extracted EDF files, find the .SHKT file you would like to modify and change the .SHKT part of the filename to .HKX.


![explorer_zpBehk4gw3](https://github.com/KCreator/Earth-Defence-Force-Documentation/assets/49492152/71dcc6e0-1cbd-486f-8655-a2fd755a28cf)


Open the application "Havok Standalone Filter Manager". It will immediately ask you which file to open, find your .HKX file and press "Load", it will ask you for another file with the same looking window, just press "Done". On the next small window that pops up, just press "OK" and the main tool will finally open.


![Animation](https://github.com/KCreator/Earth-Defence-Force-Documentation/assets/49492152/daff7a8f-5e12-4d65-992e-f0dd67ffcb50)


In the tool, select the "Write to Platform" filter, then "Add" and set the format to "XML". Press "Run Configuration" and a new .HKT file will be made alongside the original .HKX. This file is a readable and editable XML, open it in Notepad++ or whatever editor you like to use and make the changes you want!


![Animation2](https://github.com/KCreator/Earth-Defence-Force-Documentation/assets/49492152/099b4cca-3331-4cfa-9e20-a4902e166e27)


To re-import the file to EDF5, open the .HKT in the same way you opened the original .HKX but select "Binary" instead of "XML". The .HKT that you just modified will be overwritten with a game-ready file.


![Animation3](https://github.com/KCreator/Earth-Defence-Force-Documentation/assets/49492152/3be7c58c-d509-4472-91d9-99d6ddab2206)


The final step is to rename the generated .HKT to same name as the original file you wanted to modify, then placing it in your mods folder in the correct subfolder. When you launch the game, the .SHKT will be loaded and the changes you made should show up ingame! If you modify a setting that havok does not like, it will show an error during the previous step.


![Animation4](https://github.com/KCreator/Earth-Defence-Force-Documentation/assets/49492152/8333e349-8563-43e7-b7a0-cab092c94532)

<br>

# SHKT format structure
The structure of the SHKT format, which is not necessary if you can find a havoc tool for EDF5,6.<br>
* The first 4 bytes indicate the end-of-file position.
* The bottom row has blocks beginning with “TPAD”.

## TPAD table
| Offset | Size | Description |
|-|-|-|
| 0x00 | 4 | "TPAD" header |
| 0x04 | 4 | Offset to TPAD table end |
| 0x08 | 4 | Unknown |
| 0x0C | 4 | Unknown |
| 0x10 | 4 | Unknown |
| 0x14- | - | TPAD data |


### TPAD data : 0x0C bytes
| Offset | Size | Description |
|-|-|-|
| 0x00 | 1 | Data type |
| 0x01 | 1 | 00 |
| 0x02 | 1 | 00 |
| 0x03 | 1 | 10 or 20 (Data start position? Header size?)|
| 0x04 | 4 | Data address(absolute) |
| 0x08 | 4 | Data count (Depending on the data type, it may be the number of blocks or the number of characters.) |

#### Data type (this is not all) : EDF5
| Value | Data size | Description |
|-|-|-|
| 0x95 | 0x04 * 12 | Body collision setting |
| 0x14 | 0x04 * 4 | Bullet collision setting |
| 0x0D | 0x01 | string data |

#### Data type (this is not all) : EDF6
| Value | Data size | Description |
|-|-|-|
| 0x76 | 0x04 * 3 | Body collision setting |
| 0x3E | 0x04 * 4 | Bullet collision setting |
| 0x0C | 0x01 | string data |