### Header:   
`0x00: 'M' 'D' 'B' 0x30`   
`0x04: 0x14 0x0 0x0 0x0`   
`0x08: Possibly size of name table (*4)?`   
`0x0c: Possibly offset to same kind of name table?`   
`0x10: Unknown, possibly some kind of count or size?`   
`0x14: Seems to offset to end of possible name table.`   
`0x1c: Offset to some data?`   
`0x24: Offset to some data?`   
`0x2c: Offset to some data?`   

### Name table (Seems to always start at 0x30), each entry seems to be 4 bytes:
`0x0: Offset to name.   `