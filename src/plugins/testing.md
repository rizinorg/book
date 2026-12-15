# Testing the plugin

This plugin is used by rz-asm and rizin. You can verify that the plugin is properly loaded with this command:

```
$ rz-asm -L | grep mycpu
_d___ 32         mycpu       LGPL3   My CPU disassembler
```

Let's open an empty file using the 'mycpu' arch and write some random code there.

```
$ rizin =
[0x00000000]> e asm.arch=mycpu
[0x00000000]> wr 20
[0x00000000]> pd 10
        ,=< 0x00000000      br    r9
        |   0x00000002      if    r8
        |   0x00000004      store r9, 13
        |   0x00000006      xor   r4, 13
        |   0x00000008      nop
        |   0x0000000a      addi  r7, 10
        |   0x0000000c      shl   r5, 10
        |   0x0000000e      load  r5, 11                               ; 0x184de61b
        |   0x00000010      store r4, 13
        |   0x00000012      mov   r13, 6
```
Yay! It works... and the mandatory oneliner too!

```
rizin -qamycpu -c'wr 20' -c'pd 10' =
```
