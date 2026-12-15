## Basic Search 

A basic search for a plain text string in a file would be something like (`/z` is the string search; with the
default `str.encoding=guess` rizin warns about the cost of guessing the encoding, giving an explicit one such as
`ascii` avoids it):

```shell
$ rizin -q -c "/z lib l ascii" /bin/ls
0x000003ad 3 hit.string.ascii.0 3
0x00001440 3 hit.string.ascii.1 3
0x0000165d 3 hit.string.ascii.2 3
0x00001669 3 hit.string.ascii.3 3
0x0001f9c8 3 hit.string.ascii.4 3
WARNING: |lib| < search.str.min_length so some search hits may be hidden. Set search.str.min_length to 3 to see them.
```

As can be seen from the output above, Rizin generates a "hit" flag for every entry found (named
`hit.string.<encoding>.<index>`, the prefix is set by `search.prefix`). You can then use the `ps` command to see the
strings stored at the offsets marked by the flags in this group:

```
[0x00000000]> /z lib l ascii
...
[0x00000000]> ps ascii @ hit.string.ascii.0
lib64/ld-linux-x86-64.so.2
```

You can search for wide-char strings (e.g., Unicode letters) by giving the encoding to `/z`, for instance
`utf16le`:

```
[0x00000000]> /z Hello l utf16le
```

Using Rizin, you can also automatically search for magic signatures in the file. This can be done using `/m`.
The offset and the file format will be displayed after the search.

```
[0x00000000]> /m
-- 0 b1606
0x00000000 1 JPEG image , EXIF standard
0x0000000c 1 TIFF image data, big-endian
0x000b1510 1 7-zip archive data, version 0.3
```

To perform a case-insensitive search for strings use the `i` regex flag of `/z` (`l` is the literal comparison, `i`
makes it caseless):

```
[0x00000000]> /z stallman li
0x0001f1fa 8 hit.string.ascii.0 8
```

To search for the bytes of a string given with hexadecimal escape sequences, use the `/x` command (or give the
string with an explicit encoding to `/z`, as in `/z \x7FELF l ascii`) :

```
[0x00000000]> /x 7F454C46
0x00000000 4 hit.bytes.0
```

Once the search is done, the results are stored in the `search` flag space.

```
[0x00000000]> fsl
    0 * classes
  244 * relocs
    5 * search
   25 * sections
   16 * segments
  721 * strings
   19 * symbols

[0x00000000]> fs search
[0x00000000]> fl
0x000003ad 3 hit.string.ascii.0
0x00001440 3 hit.string.ascii.1
0x0000165d 3 hit.string.ascii.2
0x00001669 3 hit.string.ascii.3
0x0001f9c8 3 hit.string.ascii.4
```

To remove "hit" flags after you do not need them anymore, use the `f- hit*` command.
