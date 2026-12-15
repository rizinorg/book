## Yank/Paste

Rizin has an internal clipboard to save and write portions of memory loaded from the current io layer.

This clipboard can be manipulated with the `y` command.

The two basic operations are

* copy (yank)
* paste

The yank operation will read N bytes (specified by the argument) into the clipboard. We can later use the `yy` command
to paste what we read before into a file.

You can yank/paste bytes in visual mode selecting them with the cursor mode (`Vc`) and then using the `y` and `Y` key
bindings which are aliases for `y` and `yy` commands of the command-line interface.

```
[0x00000000]> y?
Usage: y[?]   # Yank/paste bytes from/to memory
| y[jq] [<len>]     # Yank bytes / Show yank contents
| ye                # Open cfg.editor to edit the clipboard
| yf <len> <file>   # Yank <len> bytes from file
| yfa <file>        # Yank whole file into clipboard
| yp [<len>]        # Print contents of clipboards as raw data
| ys [<len>]        # Print contents of clipboards as string
| yt <len> <offset> # Copy <len> bytes from current seek to <offset>
| ywx <string>      # Yank from hexpairs string
| yx [<len>]        # Print contents of clipboard in hexadecimal
| yy [<len>]        # Paste <len> bytes from yank clipboard
| yz [<len>]        # Copy NULL-terminated string into clipboard
```

Sample session:

```
[0x00000000]> s 0x100    ; seek at 0x100
[0x00000100]> y 100      ; yanks 100 bytes from here
[0x00000100]> s 0x200    ; seek 0x200
[0x00000200]> yy         ; pastes 100 bytes
```

You can perform a yank and paste in a single line by just using the `yt` command (yank-to). The syntax is as follows:

```
[0x00001090]> px 24
- offset -   0 1  2 3  4 5  6 7  8 9  A B  C D  E F  0123456789ABCDEF
0x00001090  f30f 1efa 31ed 4989 d15e 4889 e248 83e4  ....1.I..^H..H..
0x000010a0  f050 5445 31c0 31c9                      .PTE1.1.

[0x00001090]> yt 8 0x109c @ 0x1090

[0x00001090]> px 24
- offset -   0 1  2 3  4 5  6 7  8 9  A B  C D  E F  0123456789ABCDEF
0x00001090  f30f 1efa 31ed 4989 d15e 4889 f30f 1efa  ....1.I..^H.....
0x000010a0  31ed 4989 31c0 31c9                      1.I.1.1.
```
