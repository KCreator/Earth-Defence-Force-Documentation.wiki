### mp-s note:  
0x00 : 4bytes `"CMPL" header`  
0x04 : 4bytes `original file size(Big Endian)`  
0x08 : 1byte `type?`  
0x09 : compressed contents  
- `type`:  
    dds file using: `0xDF`  
    mdb file using: `0x5F`  
    bvm file using: `0xAF`
    rmpa file using: `0xAF`