## Sections

The concept of sections is tied to the information extracted from the binary. We can display this information by using
the `i` command.

Displaying information about sections:

```
[0x00001090]> iS
     paddr  size      vaddr vsize align perm name               type       flags         
-----------------------------------------------------------------------------------------
0x00000000   0x0 ----------   0x0   0x0 ----                    NULL       
0x00000388  0x24 0x00000388  0x24   0x0 -r-- .note.gnu.build-id NOTE       alloc
0x000003ac  0x1c 0x000003ac  0x1c   0x0 -r-- .interp            PROGBITS   alloc
0x000003c8  0x1c 0x000003c8  0x1c   0x0 -r-- .gnu.hash          GNU_HASH   alloc
0x000003e8 0x120 0x000003e8 0x120   0x0 -r-- .dynsym            DYNSYM     alloc
0x00000508  0xae 0x00000508  0xae   0x0 -r-- .dynstr            STRTAB     alloc
0x000005b6  0x18 0x000005b6  0x18   0x0 -r-- .gnu.version       VERSYM     alloc
0x000005d0  0x30 0x000005d0  0x30   0x0 -r-- .gnu.version_r     VERNEED    alloc
0x00000600  0xc0 0x00000600  0xc0   0x0 -r-- .rela.dyn          RELA       alloc
0x000006c0  0x90 0x000006c0  0x90   0x0 -r-- .rela.plt          RELA       alloc,info
0x00001000  0x1b 0x00001000  0x1b   0x0 -r-x .init              PROGBITS   alloc,execute
0x00001020  0x70 0x00001020  0x70   0x0 -r-x .plt               PLT        alloc,execute
0x00001090 0x1a5 0x00001090 0x1a5   0x0 -r-x .text              PROGBITS   alloc,execute
0x00001238   0xd 0x00001238   0xd   0x0 -r-x .fini              PROGBITS   alloc,execute
0x00002000  0x12 0x00002000  0x12   0x0 -r-- .rodata            PROGBITS   alloc
0x00002014  0x24 0x00002014  0x24   0x0 -r-- .eh_frame_hdr      PROGBITS   alloc
0x00002038  0x7c 0x00002038  0x7c   0x0 -r-- .eh_frame          PROGBITS   alloc
0x000020b8  0x6c 0x000020b8  0x6c   0x0 -r-- .sframe            0x6ffffff4 alloc
0x00002140  0x40 0x00002140  0x40   0x0 -r-- .note.gnu.property NOTE       alloc
0x00002180  0x20 0x00002180  0x20   0x0 -r-- .note.ABI-tag      NOTE       alloc
0x00002dd0   0x8 0x00003dd0   0x8   0x0 -rw- .init_array        INIT_ARRAY write,alloc
0x00002dd8   0x8 0x00003dd8   0x8   0x0 -rw- .fini_array        FINI_ARRAY write,alloc
0x00002de0 0x1e0 0x00003de0 0x1e0   0x0 -rw- .dynamic           DYNAMIC    write,alloc
0x00002fc0  0x28 0x00003fc0  0x28   0x0 -rw- .got               PROGBITS   write,alloc
0x00002fe8  0x48 0x00003fe8  0x48   0x0 -rw- .got.plt           PROGBITS   write,alloc
0x00003030  0x10 0x00004030  0x10   0x0 -rw- .data              PROGBITS   write,alloc
0x00003040   0x0 0x00004040   0x8   0x0 -rw- .bss               NOBITS     write,alloc
0x00003040  0x1b ----------  0x1b   0x0 ---- .comment           PROGBITS   merge,strings
0x00003060 0x3d8 ---------- 0x3d8   0x0 ---- .symtab            SYMTAB     
0x00003438 0x249 ---------- 0x249   0x0 ---- .strtab            STRTAB     
0x00003681 0x11e ---------- 0x11e   0x0 ---- .shstrtab          STRTAB     
```

As you may know, binaries have sections and maps. The sections define the contents of a portion of the file that can be
mapped in memory (or not). What is mapped is defined by the segments.

Firmware images, bootloaders and binary files usually place various sections of a binary at different addresses in
memory. To represent this behavior, rizin offers the `iS`. Use `iS?` to get the help message. To list all created
sections use `iS` (or `iSj` to get the json format). The `iS=` will show the region bars in ascii-art.

You can create a new mapping using the `om` subcommand as follows:

```
om fd vaddr [size] [paddr] [rwx] [name]
```

For Example:
```
[0x00001090]> om 4 0x00000100 0x00400000 0x0001ae08 rwx test
```

You can also use `oml` command to view information about mapped sections:

```
[0x00001090]> oml
 1 fd: 4 +0x00000000 0x00004050 - 0x000040bf r-- vmap.reloc-targets
 2 fd: 3 +0x00000000 0x00000000 - 0x0000074f r-- fmap.LOAD0
 3 fd: 3 +0x00001000 0x00001000 - 0x00001244 r-x fmap.LOAD1
 4 fd: 3 +0x00002000 0x00002000 - 0x0000219f r-- fmap.LOAD2
 5 fd: 5 +0x00000000 0x00004040 - 0x00004047 rw- mmap.LOAD3
 6 fd: 6 +0x00002dd0 0x00003dd0 - 0x0000403f r-- vmap.LOAD3
 7 fd: 4 +0x0001ae08 0x00000100 * 0x004000ff r-x test
```

Use `om?` to get all the possible subcommands. To list all the defined maps use `oml` (or `omlj` to get the json
format). To get the ascii art view use `oml=`. 

It is also possible to delete the mapped section using the `om- mapid` command.

For Example:

```
[0x00001090]> om- 7
```
