### ENG
File type is unknown. Please place any further research on CAS here.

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