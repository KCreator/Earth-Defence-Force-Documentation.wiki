### mp-s note:

0x00 : 4bytes `"CMPL" header`

0x04 : 4bytes `original file size`

0x08 : 1byte `type?`

0x09 : compressed contents

- guess:
  ```
  huffman
  lzss
  lz77
  lzw
  lzss + huffman
  ```