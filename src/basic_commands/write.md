## Writing Data

To be able to use Rizin in write mode, you need to load your binary as such: `rizin -w bin`.

Rizin can manipulate a loaded binary file in many ways. You can resize the file, move and copy/paste bytes, insert
new bytes (shifting data to the end of the block or file), or simply overwrite bytes. New data may be given as
a wide-string, assembler instructions, or the data may be read in from another file.

Resize the file using the `r` command. It accepts a numeric argument which sets a new size for the file.

```
r 1024      ; resize the file to 1024 bytes
r- 10 @ 33  ; strip 10 bytes at offset 33
```

The `r?` help also lists `r+ <num>` (insert `num` bytes at the current seek and move the following data up), for
example `r+ 4 @ 33`. `r- <num>` removes `num` bytes at the current seek and moves the following data down.

Write bytes using the `w` command. It accepts multiple input formats like inline assembly, endian-friendly dwords,
files, hexpair files, wide strings:

```
[0x00404888]> w?
Usage: w[?]   # Write commands
| w <string>        # Write string
| wB[-]             # Set or unset bits with given value
| wv[1248]          # Write value of given size
| w0 <len>          # Write <len> bytes with value 0x00
| w<1248><+-> [<n>] # Increment/decrement byte, word, ...
| w6<de>            # Write base64 [d]ecoded or [e]ncoded string
| we<nsx>           # Extend write operations (insert bytes instead of replacing)
| wu <file>         # Apply unified hex patch (see output of cu)
| wr <len>          # Write <len> random bytes
| wc[j-+ip?]        # Write cache commands
| wz <string>       # Write zero-terminated string
| wf[xfs]           # Write data from file, socket, offset
| ww <string>       # Write wide (16-bit) little-endian string
| wx[f]             # Write hexadecimal data
| wa[ifo]           # Write opcodes
| wb <hex>          # Write in current block a hexstring cyclically
| wm[-]             # Set binary mask hexpair to be used as cyclic write mask
| wo<?>             # Write a block with a special operation
| wD[/]             # Write de Bruijn pattern
| wd <src> <len>    # Duplicate <len> bytes from <src> offset to current seek
| ws <string>       # Write 1 byte for length and then the string

Detailed help for w <string> is provided by w??.
```

Some examples:

```
 [0x00000000]> wx 123456 @ 0x8048300
 [0x00000000]> wv 0x8048123 @ 0x8049100
 [0x00000000]> wa "jmp 0x8048320"
```

### Write Over

The `wo` command (write over) has many subcommands, each combines the existing data with the new data using
an operator. The command is applied to the current block. Supported operators include XOR, ADD, SUB...

```
[0x4A13B8C0]> wo?
Usage: wo<?>   # Write a block with a special operation
| wo2                     # Swap the endianess of 2-bytes values in the current block
| wo4                     # Swap the endianess of 4-bytes values in the current block
| wo8                     # Swap the endianess of 8-bytes values in the current block
| woa <value>             # Add each existing byte in the block with the given <value>
| woA <value>             # Bitwise-and each existing byte in the block with the given <value>
| wod <value>             # Divide each existing byte in the block with the given <value>
| wol <value>             # Bitwise-shift-left each existing byte in the block with the given <value>
| wom <value>             # Multiply each existing byte in the block with the given <value>
| woo <value>             # Bitwise-or each existing byte in the block with the given <value>
| wor <value>             # Bitwise-shift-right each existing byte in the block with the given <value>
| wos <value>             # Subtract each existing byte in the block with the given <value>
| wox <value>             # Bitwise-xor each existing byte in the block with the given <value>
| woe <from> <to> <step>=1 <value_size>=1 # Write a sequence repeatedly with values from <from> up to <to> in the block
| woD <algo> <key> [<IV>] # Decrypt current block with given <algo>, <key> and optional <IV>
| woE <algo> <key> [<IV>] # Encrypt current block with given <algo>, <key> and optional <IV>

Examples:
| woa 20   # Content before: 1122334455 ; Content after: 3142536475
| wos 2021 # Content before: 1122334455 ; Content after: f101132335
| wo4      # Content before: 1122334455667788; Content after: 4433221188776655
```

It is possible to implement cipher-algorithms using rizin core primitives and `wo`. A sample session performing
xor(90) + add(01, 02):

```
[0x00001090]> px
- offset -   0 1  2 3  4 5  6 7  8 9  A B  C D  E F  0123456789ABCDEF
0x00001090  f30f 1efa 31ed 4989 d15e 4889 e248 83e4  ....1.I..^H..H..
0x000010a0  f050 5445 31c0 31c9 488d 3dda 0000 00ff  .PTE1.1.H.=.....
0x000010b0  150b 2f00 00f4 662e 0f1f 8400 0000 0000  ../...f.........
0x000010c0  488d 3d79 2f00 0048 8d05 722f 0000 4839  H.=y/..H..r/..H9
[0x00001090]> wox 90
[0x00001090]> px
- offset -   0 1  2 3  4 5  6 7  8 9  A B  C D  E F  0123456789ABCDEF
0x00001090  639f 8e6a a17d d919 41ce d819 72d8 1374  c..j.}..A...r..t
0x000010a0  60c0 c4d5 a150 a159 d81d ad4a 9090 906f  `....P.Y...J...o
0x000010b0  859b bf90 9064 f6be 9f8f 1490 9090 9090  .....d..........
0x000010c0  d81d ade9 bf90 90d8 1d95 e2bf 9090 d8a9  ................
[0x00001090]> woa 01 02
[0x00001090]> px
- offset -   0 1  2 3  4 5  6 7  8 9  A B  C D  E F  0123456789ABCDEF
0x00001090  64a1 8f6c a27f da1b 42d0 d91b 73da 1476  d..l....B...s..v
0x000010a0  61c2 c5d7 a252 a25b d91f ae4c 9192 9171  a....R.[...L...q
0x000010b0  869d c092 9166 f7c0 a091 1592 9192 9192  .....f..........
0x000010c0  d91f aeeb c092 91da 1e97 e3c1 9192 d9ab  ................
```
