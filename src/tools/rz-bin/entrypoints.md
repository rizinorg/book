## Code Entrypoints

The `-e` option passed to rz-bin will show entrypoints for given binary.

```
$ rz-bin -e /usr/bin/ls
[Entries]
     vaddr      paddr     hvaddr      haddr type    
----------------------------------------------------
0x00005620 0x00005620 0x00000018 0x00000018 program
0x00005710 0x00005710 0x00026d10 0x00026d10 init
0x000056c0 0x000056c0 0x00026d18 0x00026d18 fini
```
