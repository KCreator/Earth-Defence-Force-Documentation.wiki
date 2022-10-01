### ENG
File type is unknown. Please place any further research on CAS here.

header is 43415300, length is 0x30
- 0x04 - : version, 4.1 is 00020000, 5 is 03020000.
- 0x08 - : UInt32, start offset of CANM data.
- 0x0C - : UInt32, TControl amount
- 0x10 - : UInt32, start offset of TControl block.
- 0x14 - : UInt32, VControl amount
- 0x18 - : UInt32, start offset of VControl block.
- 0x1C - : UInt32, AnmGroup amount
- 0x20 - : UInt32, start offset of AnmGroup block.
- 0x24 - : UInt32, Bone amount
- 0x28 - : UInt32, start offset of Bone block.
- 0x2C - : UInt32, start offset of UnnamedC block. note: structure is CasDataGroup.

TControl, length is 0x0C
- 0x00 - : UInt32, start offset of string.
- 0x04 - : UInt32, Number amount.
- 0x08 - : UInt32, start offset of Number.
Number is Int32.

VControl, length is 0x14
- 0x00 - : UInt32, start offset of string.
- 0x04 - : Int32
- 0x08 - : Int32
- 0x0C - : Float
- 0x10 - : Int32

AnmGroup, length is 0x0C
- 0x00 - : UInt32, start offset of string.
- 0x04 - : UInt32, MCAnm amount.
- 0x08 - : UInt32, start offset of MCAnm.

MCAnm, length is 0x24
- 0x00 - : UInt32, start offset of string.
- 0x04 - : UInt32, start offset of AnmData1.
- 0x08 - : UInt32, AnmData2 amount.
- 0x0C - : UInt32, start offset of AnmData2.
- 0x10 - : UInt32, start offset of OF1. note: structure is CasDataGroup.
- 0x14 - : UInt32, start offset of OF2. note: structure is CasDataGroup.
- 0x18 - : UInt32, start offset of OF3. note: structure is CasDataGroup.
- 0x1C - : Int32
- 0x20 - : Int32

AnmData1, length is 0x1C
- 0x00 - : Int32
six 4-bytes data, mixed Int32 and Float.

AnmData2, length is 0x20
- 0x00 - : Int32
six 4-bytes data, mixed Int32 and Float.
- 0x1C - : Unknown.

CasDataGroup, length is 0x08
- 0x00 - : UInt32, CasDataCommon amount.
- 0x04 - : UInt32, start offset of CasDataCommon.

CasDataCommon, length is 0x24
- 0x00 - : Int32
eight 4-bytes data, mixed Int32 and Float.

Bone, length is 0x04
- 0x00 - : UInt32, start offset of string.

Note: 5's CasDataCommon has more data.



AUK233 notes:
header is 4341 5300

0x4: 4.1 is 0002? 5 is 0302?

0x8: 1003 0000 is start offset of CANM

====   
0xC: 0200 0000 is amount of t_animations, each animation has three 4-bytes.   
0x10: 3000 0000 is start offset of t_animation names   

I guess the t_animation name data structure is:   
{   
str, //a relative offset from its position(as A)   
int, //is amount of number connected, each number is 4-bytes.   
linked number //a relative offset from A, read length is determined by int.   
}   

====   
0x14: 0000 0000 is amount of roter animations, each has five 4-bytes.   
0x18: 5000 0000 is start offset of roter animations?   

if 0x14: int = 0   

0x18 will pointer to 00000000 08000000   

00000000 08000000 maybe means null.   

====   
0x1C: 0100 0000 is amount of animation groups, each group has three 4-bytes.   
0x20: 5800 0000 is start offset of animation groups   

so group data structure is:   
{   
str, //a relative offset from its position(as A)   
int, //is amount of animation groups, each animation group has three 4-bytes.   
[ag1, ag2, ag3, ag...] //a relative offset from A, read amount is determined by int.   
}   

then   
ag:   
{   
str, //a relative offset from its position(as A)   
int, //is amount of animations, each animation has nine 4-bytes.   
[animation1, animation2, animation3, animation...] //a relative offset from A, read amount is determined by int.   
}   

animation:   
{   
str, //a relative offset from its position(as A)   
offset1,   
offset2?   
offset3,   
offset4?   
offset5,   
offset6?   
int, //seems it = 0200 0000   
int, //seems it is number.   
}   

====   
0x24: 0000 0000 is amount of uknA, each is 4-bytes.   
0x28: 5000 0000 is start offset of uknA   

uknA is a relative offset.   

====   
0x2C: 5000 0000 is start offset of uknB   

00000000 08000000   
xxxxxxxx yyyyyyyy   

x maybe means there are several part, each part has nine 4-bytes.   

### JP
ファイルの種類は不明です。 CASに関する詳細な調査はこちらに掲載してください。
### CN
文件类型未知。请在此处对CAS进行任何进一步的研究。