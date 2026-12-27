## Program Sections

rz-bin called with the `-S` option gives complete information about the sections of an executable.
For each section the index, offset, size, alignment, type and permissions, are shown. The next example demonstrates this:

```
$ rz-bin -S /usr/bin/ls
[Sections]
     paddr    size      vaddr   vsize align perm name               type       flags         
---------------------------------------------------------------------------------------------
0x00000000     0x0 ----------     0x0   0x0 ----                    NULL       
0x00000388    0x24 0x00000388    0x24   0x0 -r-- .note.gnu.build-id NOTE       alloc
0x000003ac    0x1c 0x000003ac    0x1c   0x0 -r-- .interp            PROGBITS   alloc
0x000003c8    0x9c 0x000003c8    0x9c   0x0 -r-- .gnu.hash          GNU_HASH   alloc
0x00000468   0xc60 0x00000468   0xc60   0x0 -r-- .dynsym            DYNSYM     alloc
0x000010c8   0x636 0x000010c8   0x636   0x0 -r-- .dynstr            STRTAB     alloc
0x000016fe   0x108 0x000016fe   0x108   0x0 -r-- .gnu.version       VERSYM     alloc
0x00001808    0xd0 0x00001808    0xd0   0x0 -r-- .gnu.version_r     VERNEED    alloc
0x000018d8   0xb70 0x000018d8   0xb70   0x0 -r-- .rela.dyn          RELA       alloc
0x00002448    0x58 0x00002448    0x58   0x0 -r-- .relr.dyn          NUM        alloc
0x00003000    0x1b 0x00003000    0x1b   0x0 -r-x .init              PROGBITS   alloc,execute
0x00003040 0x19f33 0x00003040 0x19f33   0x0 -r-x .text              PROGBITS   alloc,execute
0x0001cf74     0xd 0x0001cf74     0xd   0x0 -r-x .fini              PROGBITS   alloc,execute
0x0001d000  0x5348 0x0001d000  0x5348   0x0 -r-- .rodata            PROGBITS   alloc
0x00022348   0xa74 0x00022348   0xa74   0x0 -r-- .eh_frame_hdr      PROGBITS   alloc
0x00022dc0  0x2fa0 0x00022dc0  0x2fa0   0x0 -r-- .eh_frame          PROGBITS   alloc
0x00025d60    0x4e 0x00025d60    0x4e   0x0 -r-- .sframe            0x6ffffff4 alloc
0x00025dd0    0x50 0x00025dd0    0x50   0x0 -r-- .note.gnu.property NOTE       alloc
0x00025e20    0x20 0x00025e20    0x20   0x0 -r-- .note.ABI-tag      NOTE       alloc
0x00026d10     0x8 0x00026d10     0x8   0x0 -rw- .init_array        INIT_ARRAY write,alloc
0x00026d18     0x8 0x00026d18     0x8   0x0 -rw- .fini_array        FINI_ARRAY write,alloc
0x00026d20   0xd38 0x00026d20   0xd38   0x0 -rw- .data.rel.ro       PROGBITS   write,alloc
0x00027a58   0x1f0 0x00027a58   0x1f0   0x0 -rw- .dynamic           DYNAMIC    write,alloc
0x00027c48   0x3b8 0x00027c48   0x3b8   0x0 -rw- .got               PROGBITS   write,alloc
0x00028000   0x260 0x00028000   0x260   0x0 -rw- .data              PROGBITS   write,alloc
0x00028260     0x0 0x00028260  0x1318   0x0 -rw- .bss               NOBITS     write,alloc
0x00028260    0x1b ----------    0x1b   0x0 ---- .comment           PROGBITS   merge,strings
0x0002827c    0x10 ----------    0x10   0x0 ---- .gnu_debuglink     PROGBITS   
0x0002828c   0x121 ----------   0x121   0x0 ---- .shstrtab          STRTAB     
```

With the `-Sj` option the sections are printed as JSON, which is easier to process from a script.

```
$ rz-bin -Sj /usr/bin/ls
{"sections":[{"name":"","size":0,"vsize":0,"perm":"----","type":"NULL","paddr":0,"vaddr":18446744073709551615},{"name":".note.gnu.build-id","size":36,...
```

