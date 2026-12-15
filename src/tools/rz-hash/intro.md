# Rz-hash

The `rz-hash` tool can be used to compute checksums of files, disk devices or strings. By block or entirely using
many different hash algorithms.

This tool is also capable of doing some encoding/decoding operations like base64 and xor encoding.

This is an example usage:

```bash
$ rz-hash -a md5 -s "hello world"
```
```
string: 0x00000000-0x0000000b md5: 5eb63bbbe01eeed093cb22bb8f5acdc3
```

Note that rz-hash also permits to read from files in a stream, so you don't need 4GB of ram to compute the hash
of a 4GB file.

## Hashing by blocks

When doing forensics, it is useful to compute partial checksums. The reason for that is because you may want to split
a huge file into small portions that are easier to identify by contents or regions in the disk.

This will spot the same hash for blocks containing the same contents. For example, if is filled with zeros.

It can also be used to find which blocks have changed between more than one sample dump.

This can be useful when analyzing ram dumps from a virtual machine for example. Use this command for this:

```bash
$ rz-hash -b 0x10000 -B -a sha256 /usr/bin/ls
```
```
/usr/bin/ls: 0x00000000-0x00010000 sha256: a4adb9c412f3473cd3628e43778296e9c9173609ae904df0dc63631a9e108bf7
/usr/bin/ls: 0x00010000-0x00020000 sha256: 7bc25d847177639904bc4d0c3286b377f5f85c263cab0303db38a5dcfb20bf84
/usr/bin/ls: 0x00020000-0x00030000 sha256: 21f44c3f963888e06dca87b0e1853620a387209929a5031d594c9ce83b24e116
...
```

## Hashing with rz-bin

The rz-bin tool parses the binary headers of the files, but it also have the ability to use the rhash plugins to compute checksum of sections in the binary.

```bash
$ rz-bin -K md5 -S /usr/bin/ls
```
```
[Sections]
     paddr    size      vaddr   vsize align perm name               type       flags         md5                              
------------------------------------------------------------------------------------------------------------------------------
0x00000000     0x0 ----------     0x0   0x0 ----                    NULL       
0x00000388    0x24 0x00000388    0x24   0x0 -r-- .note.gnu.build-id NOTE       alloc         d0427311dde8619de9aa9e39044b6781
0x000003ac    0x1c 0x000003ac    0x1c   0x0 -r-- .interp            PROGBITS   alloc         91476dafa5ef669483350538fa6ec4cb
0x000003c8    0x9c 0x000003c8    0x9c   0x0 -r-- .gnu.hash          GNU_HASH   alloc         e9496a5cd5eb5df07b87b35e5dd57ad0
0x00000468   0xc60 0x00000468   0xc60   0x0 -r-- .dynsym            DYNSYM     alloc         312ec394f4fe5d1ecd4ad707a509d40d
0x000010c8   0x636 0x000010c8   0x636   0x0 -r-- .dynstr            STRTAB     alloc         13aaee9d6a9353efc89895c6a5663e95
0x000016fe   0x108 0x000016fe   0x108   0x0 -r-- .gnu.version       VERSYM     alloc         a1bd749c2482f31ef8de4d764cb20d8c
0x00001808    0xd0 0x00001808    0xd0   0x0 -r-- .gnu.version_r     VERNEED    alloc         fad8772a481a6ba00333fec65aa9f7c2
0x000018d8   0xb70 0x000018d8   0xb70   0x0 -r-- .rela.dyn          RELA       alloc         e6666f51ab6d76b5e39d0cff69887bca
0x00002448    0x58 0x00002448    0x58   0x0 -r-- .relr.dyn          NUM        alloc         bab438d1b25f403706a05943599c2eef
0x00003000    0x1b 0x00003000    0x1b   0x0 -r-x .init              PROGBITS   alloc,execute 349bf327bba0dc7d42d1a44800ac6893
0x00003040 0x19f33 0x00003040 0x19f33   0x0 -r-x .text              PROGBITS   alloc,execute 021a249477df7ac5b0e8cf985683bdac
0x0001cf74     0xd 0x0001cf74     0xd   0x0 -r-x .fini              PROGBITS   alloc,execute 7f954257b760b556cf4c5678b9b1ba6c
0x0001d000  0x5348 0x0001d000  0x5348   0x0 -r-- .rodata            PROGBITS   alloc         756a9710e4cdb5851135127f3fd93ceb
0x00022348   0xa74 0x00022348   0xa74   0x0 -r-- .eh_frame_hdr      PROGBITS   alloc         b5f93f0edb85de0674346f2d9ca297ed
0x00022dc0  0x2fa0 0x00022dc0  0x2fa0   0x0 -r-- .eh_frame          PROGBITS   alloc         399e2c7e4dfdb07a9f888784a80aa68e
0x00025d60    0x4e 0x00025d60    0x4e   0x0 -r-- .sframe            0x6ffffff4 alloc         216f9c63c2d3a9d486ab7c0135badc46
0x00025dd0    0x50 0x00025dd0    0x50   0x0 -r-- .note.gnu.property NOTE       alloc         814181628c1d35a8a935df163ef1862a
0x00025e20    0x20 0x00025e20    0x20   0x0 -r-- .note.ABI-tag      NOTE       alloc         c558a5a6e591e673a112fbce866ca37c
0x00026d10     0x8 0x00026d10     0x8   0x0 -rw- .init_array        INIT_ARRAY write,alloc   4764fa683dce09ae38ef93beff4f6c14
0x00026d18     0x8 0x00026d18     0x8   0x0 -rw- .fini_array        FINI_ARRAY write,alloc   8702fdf2abca2d1920db6f28babfa101
0x00026d20   0xd38 0x00026d20   0xd38   0x0 -rw- .data.rel.ro       PROGBITS   write,alloc   f47d93dcd8f99fa90a0418afe88fc6bd
0x00027a58   0x1f0 0x00027a58   0x1f0   0x0 -rw- .dynamic           DYNAMIC    write,alloc   c574fcf80364db08e73e7dd02b6c27ed
0x00027c48   0x3b8 0x00027c48   0x3b8   0x0 -rw- .got               PROGBITS   write,alloc   fd723eea5056e7b8fb2fbc49c92e244f
0x00028000   0x260 0x00028000   0x260   0x0 -rw- .data              PROGBITS   write,alloc   2c71686a18d0115abfbba040524b8c0b
0x00028260     0x0 0x00028260  0x1318   0x0 -rw- .bss               NOBITS     write,alloc
0x00028260    0x1b ----------    0x1b   0x0 ---- .comment           PROGBITS   merge,strings ab7a755b70d594ed441b9c0070b6711b
0x0002827c    0x10 ----------    0x10   0x0 ---- .gnu_debuglink     PROGBITS                 f4cdf8d0943fc6035469adfb6ea639ff
0x0002828c   0x121 ----------   0x121   0x0 ---- .shstrtab          STRTAB                   c37614cc3399bf1f536d93e207588c71
```

## Obtaining hashes within rizin session

To calculate a checksum of current block when running Rizin, use the `ph` command. Pass an algorithm name to it
as a parameter. An example session:

```bash
$ rizin /usr/bin/ls
[0x00005620]> bf entry0
[0x00005620]> ph md5
6334c2ae05c2421c687f516772b817da
```

You can use all hashing algorithms supported by `rz-hash`:

```bash
[0x00000000]> phl
adler32        LGPL3      deroad                         Adler-32 checksum
blake2b        LGPL3      Farhan-25                      BLAKE2b cryptographic hash
blake2bp       LGPL3      Farhan-25                      BLAKE2bp cryptographic hash
blake2s        LGPL3      Farhan-25                      BLAKE2s cryptographic hash
blake2sp       LGPL3      Farhan-25                      BLAKE2sp cryptographic hash
blake2xb       LGPL3      Farhan-25                      BLAKE2xb cryptographic hash
blake2xs       LGPL3      Farhan-25                      BLAKE2xs cryptographic hash
blake3         CC0        Samuel Neves,Jack O'Connor     BLAKE3 cryptographic hash
chisquare      LGPL3      xvilka                         Chi-square goodness-of-fit vs uniform
crc15can       LGPL3      deroad                         CRC-15 CAN checksum
crc16          LGPL3      deroad                         CRC-16 IBM/ARC checksum
crc16augccitt  LGPL3      deroad                         CRC-16 AUG-CCITT checksum
crc16buypass   LGPL3      deroad                         CRC-16 BUYPASS checksum
crc16cdma2000  LGPL3      deroad                         CRC-16 CDMA-2000 checksum
crc16citt      LGPL3      deroad                         CRC-16 CITT checksum
crc16dds110    LGPL3      deroad                         CRC-16 DDS110 checksum
crc16dectr     LGPL3      deroad                         CRC-16 DECT-R checksum
crc16dectx     LGPL3      deroad                         CRC-16 DECT-X checksum
crc16dnp       LGPL3      deroad                         CRC-16 DNP checksum
crc16en13757   LGPL3      deroad                         CRC-16 EN-13757 checksum
crc16genibus   LGPL3      deroad                         CRC-16 GENIBUS checksum
crc16hdlc      LGPL3      deroad                         CRC-16 HDLC checksum
crc16kermit    LGPL3      deroad                         CRC-16 KERMIT checksum
crc16maxim     LGPL3      deroad                         CRC-16 MAXIM checksum
crc16mcrf4xx   LGPL3      deroad                         CRC-16 MCRF4XX checksum
crc16modbus    LGPL3      deroad                         CRC-16 MODBUS checksum
crc16riello    LGPL3      deroad                         CRC-16 RIELLO checksum
crc16t10dif    LGPL3      deroad                         CRC-16 T10-DIF checksum
crc16teledisk  LGPL3      deroad                         CRC-16 TELEDISK checksum
crc16tms37157  LGPL3      deroad                         CRC-16 TMS37157 checksum
crc16usb       LGPL3      deroad                         CRC-16 USB checksum
crc16x25       LGPL3      deroad                         CRC-16 X25 checksum
crc16xmodem    LGPL3      deroad                         CRC-16 XMODEM checksum
crc24          LGPL3      deroad                         CRC-24 checksum
crc32          LGPL3      deroad                         CRC-32 checksum
crc32bzip2     LGPL3      deroad                         CRC-32 BZIP2 checksum
crc32c         LGPL3      deroad                         CRC-32C checksum
crc32d         LGPL3      deroad                         CRC-32D checksum
crc32ecma267   LGPL3      deroad                         CRC-32 ECMA-267 checksum (EDC for DVD sectors)
crc32jamcrc    LGPL3      deroad                         CRC-32 JAMCRC checksum
crc32mpeg2     LGPL3      deroad                         CRC-32 MPEG2 checksum
crc32posix     LGPL3      deroad                         CRC-32 POSIX checksum
crc32q         LGPL3      deroad                         CRC-32Q checksum
crc32xfer      LGPL3      deroad                         CRC-32 XFER checksum
crc64          LGPL3      deroad                         CRC-64 checksum
crc64ecma182   LGPL3      deroad                         CRC-64 ECMA-182 checksum
crc64iso       LGPL3      deroad                         CRC-64 ISO checksum
crc64we        LGPL3      deroad                         CRC-64 WE checksum
crc64xz        LGPL3      deroad                         CRC-64 XZ checksum
crc8cdma2000   LGPL3      deroad                         CRC-8 CDMA-2000 checksum
crc8darc       LGPL3      deroad                         CRC-8 DARC checksum
crc8dvbs2      LGPL3      deroad                         CRC-8 DVB-S2 checksum
crc8ebu        LGPL3      deroad                         CRC-8 EBU checksum
crc8icode      LGPL3      deroad                         CRC-8 I-CODE checksum
crc8itu        LGPL3      deroad                         CRC-8 ITU checksum
crc8maxim      LGPL3      deroad                         CRC-8 MAXIM checksum
crc8rohc       LGPL3      deroad                         CRC-8 ROHC checksum
crc8smbus      LGPL3      deroad                         CRC-8 SMBUS checksum
crc8wcdma      LGPL3      deroad                         CRC-8 WCDMA checksum
crca           LGPL3      deroad                         CRC-16/CRCA checksum
entropy        LGPL3      deroad                         Entropy [0.0-8.0] range
entropy_fract  LGPL3      deroad                         Fractional entropy [0.0-1.0] range
fletcher16     LGPL3      deroad                         Fletcher16 checksum
fletcher32     LGPL3      deroad                         Fletcher32 checksum
fletcher64     LGPL3      deroad                         Fletcher64 checksum
fletcher8      LGPL3      deroad                         Fletcher8 checksum
fnv1a          LGPL3      cheese-cakee                   FNV-1a 32-bit non-cryptographic hash
ioc            LGPL3      xvilka                         Index of coincidence [0.0-1.0] range
jenkins        LGPL3      shessaanand                    Jenkins non-cryptographic hash
keccak-256     BSD-3      Andrey Jivsov                  KECCAK-256 cryptographic hash
keccak-384     BSD-3      Andrey Jivsov                  KECCAK-384 cryptographic hash
keccak-512     BSD-3      Andrey Jivsov                  KECCAK-512 cryptographic hash
md2            LGPL3      swedenspy                      MD2 cryptographic hash
md4            LGPL3      deroad                         MD4 cryptographic hash
md5            LGPL2      Alan DeKok                     MD5 cryptographic hash
minentropy     LGPL3      xvilka                         Min-entropy [0.0-8.0] range
mod255         LGPL3      deroad                         Modulo 255 checksum
murmur3-x64-128 MIT        Austin Appleby                 MurmurHash3 x64 128-bit non-cryptographic hash
murmur3-x86-128 MIT        Austin Appleby                 MurmurHash3 x86 128-bit non-cryptographic hash
murmur3-x86-32 MIT        Austin Appleby                 MurmurHash3 x86 32-bit non-cryptographic hash
parity         LGPL3      deroad                         Parity checksum
serialcorr     LGPL3      xvilka                         Serial correlation coefficient [-1.0-1.0]
sha1           LGPL3      deroad                         SHA-1 cryptographic hash
sha256         BSD-3      Aaron D. Gifford               SHA-256 cryptographic hash
sha3-224       BSD-3      Andrey Jivsov                  SHA3-224 cryptographic hash
sha3-256       BSD-3      Andrey Jivsov                  SHA3-256 cryptographic hash
sha3-384       BSD-3      Andrey Jivsov                  SHA3-384 cryptographic hash
sha3-512       BSD-3      Andrey Jivsov                  SHA3-512 cryptographic hash
sha384         BSD-3      Aaron D. Gifford               SHA-384 cryptographic hash
sha512         BSD-3      Aaron D. Gifford               SHA-512 cryptographic hash
shake-128      BSD-3      Andrey Jivsov                  SHAKE-128 extendable-output function
shake-256      BSD-3      Andrey Jivsov                  SHAKE-256 extendable-output function
sm3            LGPL2      FSF/deroad                     ShangMi 3 (SM3) cryptographic hash
ssdeep         LGPL3      deroad                         SSDeep Context Triggered Piecewise Hash (CTPH, fuzzy hash)
temperature    LGPL3      Seva                           Binary temperature [0.0-1.0] range
xor16          LGPL3      deroad                         XOR-16 checksum
xor8           LGPL3      deroad                         XOR-8 checksum
xxhash32       LGPL3      deroad                         xxHash32 non-cryptographic hash
xxhash64       LGPL3      cheese-cakee                   xxHash64 non-cryptographic hash
```

The `ph` command hashes the current block. Use `@!` to specify the length of the byte range to be hashed, instead of the
default block size. For example:

```bash
[0x00005620]> ph md5 @! 32
2e778e7c1b11f8ed716feca1cb0f9bc1
[0x00005620]> ph md5 @! 64
dc33f4ea4e4047e9de749cc3f423c2dc
[0x00005620]> ph md5 @! 1024
e258a4bd8f658d20a3bb9e73edb976e3
```
