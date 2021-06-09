Unknown format type, further research required.
Found embedded in weapon SGO data.

# Notes
Credit to AUK223!   
```all offset are absolutely offset.
header is 4D414200 0F000000 03000000, length is 0x24
- 0x0C - : UInt16, BoneAdjust amount
- 0x0E - : UInt16, AnimationAdjust amount
- 0x10 - : UInt16, FloatGroup amount
- 0x12 - : UInt16, String block length
- 0x14 - : UInt32, start offset of BoneAdjust block
- 0x18 - : UInt32, start offset of AnimationAdjust block
- 0x1C - : UInt32, start offset of FloatGroup block
- 0x20 - : UInt32, start offset of String block

BoneAdjust, length is 0x08
- 0x00 - : Int16
- 0x02 - : UInt16, BAGroup amount
- 0x04 - : UInt32, start offset of BAGroup. but if 0x02 = 0, the value is pointer to AnimationAdjust block

BAGroup, length is 0x20
- 0x00 - : UInt32, start offset of string.
- 0x04 - : UInt32, start offset of string.
- 0x08 - : UInt32? determine the type of the next three 4-bytes. Prevent accidents, use uint16 + int16.
|-------------------------------------------------------------|
if 0x08 = 0
- 0x0C - : UInt32, start offset of FloatGroup.
- 0x10 - : Float
- 0x14 - : Int32
|-------------------------------------------------------------|
if 0x08 = 2
- 0x0C - : UInt32, start offset of FloatGroup.
- 0x10 - : UInt32, start offset of FloatGroup.
- 0x14 - : UInt32, start offset of FloatGroup.
|-------------------------------------------------------------|
- 0x18 - : Int32
- 0x1C - : UInt32, start offset of SGO data

FloatGroup, length is 0x10, has 4 floats.

AnimationAdjust, length is 0x10
- 0x00 - : UInt32, start offset of OFGroup1. if 0x0C = 0, it pointer to BABABABA
- 0x04 - : is a offset, but i only see it pointer to BABABABA
- 0x08 - : UInt32, start offset of string.
- 0x0C - : UInt32, OFGroup1 amount

OFGroup1, length is 0x10
- 0x00 - : UInt32, start offset of string.
- 0x04 - : Float
- 0x08 - : Unknown
- 0x0C - : UInt32, start offset of SGO data

---------------------------------------------------------------
old
---------------------------------------------------------------
use41_2.mab
0x14: 2400 0000 is start offset of bone adjust block
0x18: 9C00 0000 is start offset of animation adjust block
0x1C: C000 0000 is start offset of value block
0x20: A802 0000 is start offset of name block

0x14: 2400 0000 point 0x24: xxxx 0100 3C000000
i think xxxx is data group number, 0100 is data group type.
maybe it is:
{
str,
str,
value type:[FloatGroup1, FloatGroup2, FloatGroup3, null?, ExtraSGO]
}
but i see 0000 in ranger1.mab, then it pointer to animation adjust block.

0x18: 9C00 0000 point 0x9C
then data group maybe is:
{data1, data2, name, xxxxyyyy?}
if data no parameters, need to point BABABABA.
--------------------------------------------
if data has parameters, like edf5.mab:
0x9C: DC000000 point 0xDC: 1E050000 00000000 00000000 04030000
1E05 point name se, 0403 point a sgo.
maybe it is:
{str, null?, null?, ExtraSGO}
--------------------------------------------
and in edf5.mab, has xxxx = 0200 or 0300
maybe it is data group number, too. but can use 0000
so, yyyy maybe is data group type, too. but i only find 0000

They are absolutely offset.

Maybe 0x0C: xxxx yyyy
xxxx is bone adjust group amount
yyyy is animation adjust group amount
if animation adjust block no data, also need to pointer to BABABABA.

maybe 0x10: xxxx yyyy
xxxx is float group amount.
yyyy is name block length?