## Strings

The `-z` option is used to list readable strings found in the .rodata section of ELF binaries, or the .text section
of PE files. Example:

```
$ rz-bin -z /usr/bin/ls | head
[Strings]
     paddr      vaddr len size section type    string                                                                                                                                                                                                                                                                                                                                                                                                  
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
0x000010c9 0x000010c9  27   28 .dynstr ascii   _ITM_deregisterTMCloneTable
0x000010e5 0x000010e5  14   15 .dynstr ascii   __gmon_start__
0x000010f4 0x000010f4  25   26 .dynstr ascii   _ITM_registerTMCloneTable
0x0000110e 0x0000110e  14   15 .dynstr ascii   _IO_stdin_used
0x0000111d 0x0000111d   8    9 .dynstr ascii   cap_free
0x00001126 0x00001126  12   13 .dynstr ascii   cap_get_file
0x00001133 0x00001133  11   12 .dynstr ascii   cap_to_text
```

To process the strings from a script, use the `-zj` option, which prints them as JSON, with the address, size,
section and type of each string.

```
$ rz-bin -zj /usr/bin/ls
{"strings":[{"vaddr":4297,"paddr":4297,"size":28,"length":27,"section":".dynstr","type":"ascii","string":"_ITM_deregisterTMCloneTable"},...
```
