## File Properties Identification

File type identification is done using `-I`. With this option, rz-bin prints information on a binary type,
like its encoding, endianness, class, operating system:

```
$ rz-bin -I /usr/bin/ls
[Info]
arch           x86
cpu            N/A
features       N/A
baddr          0x00000000
binsz          0x000283ad
bintype        elf
bits           64
class          ELF64
compiler       GCC: (GNU) 16.2.1 20260810
dbg_file       N/A
endian         LE
hdr.csum       N/A
guid           N/A
intrp          /lib64/ld-linux-x86-64.so.2
laddr          0x00000000
lang           c
machine        AMD x86-64 architecture
maxopsz        16
minopsz        1
os             linux
cc             N/A
pcalign        1
relro          full
rpath          NONE
subsys         linux
stripped       true
havecode       true
va             true
static         false
linenum        false
lsyms          false
canary         true
pie            true
relrocs        false
nx             true
fortify_source true
```

To process the information from a script, pass the `-j` option to get it as JSON:

```
$ rz-bin -Ij /bin/ls
{"info":{"arch":"x86","baddr":0,"binsz":164781,"bintype":"elf","bits":64,"class":"ELF64",...
```

