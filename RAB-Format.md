Unknown format. Further research is required.

Appears to be an archive, contains evidence of CMPL compression. Stores textures and "MBD" data from initial glance.

### s. note:  
0x00 Header: SSA\0  
0x04 some symbol  
- can Calculate RAB file size? 
    - 0x08 archived file contents start position  
    - 0x0c UNK  
    - 0x10 UNK  

0x14 how many files
0x18 always "0x28", file info chunk start  
0x1c file tree struct info position  
0x20 how many folders  
0x24 name table, including folder flags.   

- 0x18 ->  0x20 length block:
    - 0x00 file name relative position
    - 0x04 file size
    - 0x08 parent directory name
    - 0x0C bool?
    - 0x10 FILETIME 
    - 0x18 file content absolute start position

- 0x1c -> 0x08 length block:
    - unk

- 0x24 -> table:
    - start with 0x04 length, folder's flag, and folder name relative postion
    - name table