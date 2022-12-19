header is 4D544142 00020000, length is 0x1C, but it has 16 bytes in front of it
- 0x00 - : Int32
- 0x04 - : Float
- 0x08 - : Int32
- 0x0C - : Int32, A1 amount?
- 0x10 - : header!
- 0x14 - : header!
- 0x18 - : Int32, start offset of A1 block

== A1 block, length is 0xC ==
- 0x00 - : Int32, A2 amount?
- 0x04 - : Int32, start offset of UTF16 string.
- 0x08 - : Int32, start offset of A2 block.

== A2 block, length is 0xC ==
- 0x00 - : Int32, B1 amount?
- 0x04 - : Int32, start offset of ASCII string.
- 0x08 - : Int32, start offset of B1 block.

== B1 block, length is 0x14 ==
- 0x00 - : Int32
- 0x04 - : Int32
- 0x08 - : Int32
- 0x0C - : Int32
- 0x10 - : Int32, start offset of float group. always 16 floats?