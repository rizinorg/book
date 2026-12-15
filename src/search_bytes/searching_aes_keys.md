## Searching for AES Keys

Thanks to Victor Muñoz, Rizin now has support of the algorithm he developed, capable of finding **expanded AES** keys
with the `/cm aes128`, `/cm aes192` and `/cm aes256` commands (`/cm` alone searches for all the supported
cryptographic material, see `/cm?`). It searches the whole range defined by `search.in`, `search.from` and `search.to`
(not just from the current seek position) until the end of the range is reached. You can interrupt current search by
pressing `Ctrl-C`. For example, to look for AES keys in physical memory of your system:

```
$ sudo rizin /dev/mem
[0x00000000]> /cm aes128
```

When a key is found it is reported (and flagged) like any other search hit, for example for a file with an expanded
128-bit AES key stored at offset 0x64:

```
[0x00000000]> /cm aes128
0x00000064 16 hit.aes128.0
```

If you are simply looking for plaintext AES keys in your binary, `/cm` will not find them, but you might want to search
with `is~AES` instead if the programmer left those hints for you:

```
[0x00000000]> /cm aes128
[0x00000000]> is~AES
 27 0x00003010 0x00004010 GLOBAL OBJ      16     AES_KEY
```

Other than that, AES keys might show up in different ways in the binary: encrypted, hidden by another
encrypting routine, so there's no absolute way other than understanding the binary being analyzed. For instance,
`p=e` might give some hints if high(er) entropy sections are found trying to cover up a hardcoded secret.
As an example on entropy searching, there is the possibility to search for blocks above a given entropy level with
`/ce <min_entropy> <max_entropy> <block_size>`; every block found is flagged for later use like so:

```
[0x00000000]> b
0x100
[0x00000000]> /ce 6 8 4096
0x00003000 4096 hit.entropy.0 6.0432
0x00004000 4096 hit.entropy.1 6.1734
0x00005000 4096 hit.entropy.2 6.1975
0x00006000 4096 hit.entropy.3 6.2124
0x00007000 4096 hit.entropy.4 6.1013
(...)
```

The block size is given as the last argument of `/ce` (the default is 256 bytes) so that the entropy search can work
on reasonably sized chunks for entropy analysis. The flags created (`hit.entropy.<n>`) can then be looped through
with `px 32 @@f:hit.entropy.*`.

Moreover, AES keys might be referenced from strings or pointed from the imports, for instance,
so the `/` and other search-related commands can come in handy in this regard.
