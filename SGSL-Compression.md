This is the compression format used for each file in EDF2017.<br>
It is basically the same as [CMPL Compression](https://github.com/KCreator/Earth-Defence-Force-Documentation/wiki/CMPL-Compression), with some differences in the initial position of the buffer and the method of copying to the buffer.<br>
I am still not sure if this is the right method, as there are still some scattered SGOs that cannot be converted after SGSL decompression.<br>
| Offset | Size | Description |
|-|-|-|
| 0x00 | 4 | "SGSL" header |
| 0x04 | 4 | original file size(Little Endian) |
| 0x08 | - | compressed contents |

# How to decompress
1. The initial position of the buffer is set to 3823.<br>
2. Read/write to buffer is done in 16-byte skips.<br>
3. If the read/write destination is a value greater than 4096,<br>
(a)If the value is 4096-4110, the value minus 4095 is the next read/write destination.<br>
(b)If the value is 4111 (i.e.,the previous is 4095), then 0 is the next read/write destination.<br><br>
![loopimage](https://github.com/KCreator/Earth-Defence-Force-Documentation/assets/90551149/96791207-969d-4c0f-b30a-8adb46a3ac3a)
