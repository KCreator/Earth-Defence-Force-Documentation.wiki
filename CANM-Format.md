header is 43414E4D 00020000, length is 0x20
- 0x08 - : UInt32, AnmData amount
- 0x0C - : UInt32, start offset of AnmData block.
- 0x10 - : UInt32, AnmPoint amount
- 0x14 - : UInt32, start offset of AnmPoint block.
- 0x18 - : UInt32, BoneName amount
- 0x1C - : UInt32, start offset of BoneName block.

AnmData, length is 0x1C
- 0x00 - : Int32
- 0x04 - : UInt32, start offset of string.
- 0x08 - : Float, animation time.
- 0x0C - : Float. Value = 0x08's value / (0x10's value - 1). 
- 0x10 - : Int32, multiplier, but add 1.
- 0x14 - : UInt32, DataGroup amount
- 0x18 - : Int32, start offset of DataGroup block.

DataGroup, length is 0x08
- 0x00 - : Int16, Bone Index.
- 0x02 - : Int16, may AnmPoint Index.
- 0x04 - : Int16, may AnmPoint Index.
- 0x06 - : Int16, always  -1.

AnmPoint, length is 0x20
- 0x00 - : Int16, start keyframe?
- 0x02 - : Int16, keyframe amount.
float6?
- 0x1C - : Int32, keyframe offset.

Keyframe, length is 0x6
Unknown value type.

BoneName, length is 0x04
- 0x00 - : UInt32, start offset of string.