## Examples

The rz-hash tool can be used to calculate checksums and has functions of byte streams, files, text strings.

```bash
$ rz-hash -h
Usage: rz-hash [-vhBkjLq] [-b S] [-a A] [-c H] [-E A] [-D A] [-s S] [-x S] [-f O] [-t O] [files|-] ...
 -v        Show version information
 -h        Show this help
 -         Input read from stdin instead from a file
 -a algo   Hash algorithm to use and you can specify multiple ones by
           Appending a comma (example: sha1,md4,md5,sha256)
 -B        Output the calculated value for each block
 -b size   Set the block size
 -c value  Compare calculated value with a given one (hexadecimal)
 -e endian Set the endianness (default: 'big' accepted: 'big' or 'little')
 -D algo   Decrypt the given input; use -S to set key and -I to set IV (if needed)
 -E algo   Encrypt the given input; use -S to set key and -I to set IV (if needed)
 -f from   Start the calculation at given offset
 -t to     Stop the calculation at given offset
 -I iv     Set the initialization vector (IV)
 -i times  Repeat the calculation N times
 -j        Output the result as a JSON structure
 -k        Output the calculated value using openssh's randomkey algorithm
 -L        List all algorithms
 -q        Set quiet mode (use -qq to get only the calculated value)
 -S seed   Set the seed for -a, use '^' to append it before the input, use '@'
           Prefix to load it from a file and '-' from read it
 -K key    Set the hmac key for -a and the key for -E/-D, use '@' prefix to
           Load it from a file and '-' from read it
           From stdin (you can combine them)
 -s string Input read from a zero-terminated string instead from a file
 -x hex    Input read from a hexadecimal value instead from a file
           
           All the input (besides -s/-x/-c) can be hexadecimal or strings
           If 's:' prefix is specified
```

To obtain an MD5 hash value of a text string, use the `-s` option:

```bash
$ rz-hash -q -a md5 -s 'hello world'
```
```
string: md5: 5eb63bbbe01eeed093cb22bb8f5acdc3
```

It is possible to calculate hash values for contents of files. But do not attempt to do it for very large files
because rz-hash buffers the whole input in memory before computing the hash.

To apply all algorithms known to rz-hash, use `all` as an algorithm name:

```bash
$ rz-hash -a all /usr/bin/ls
```
```
/usr/bin/ls: 0x00000000-0x00028af0 adler32: db9eceb7
/usr/bin/ls: 0x00000000-0x00028af0 blake2b: fb50a80a40557c67294953604183e702639424b781afa50f4bcee65fa9306e7e1ec880b9c5d6905683bdea6b3472c75a2abd273a51df5b67923489ebc22eee7f
/usr/bin/ls: 0x00000000-0x00028af0 blake2bp: 8facbe7fcaa785a71dc8bd01effe0500b0eeae70918be399182f02c87e26c21ce944a8e4b9fb760fee425976d2236e091f7245a8d03bc2427a30fc13a78eba8d
/usr/bin/ls: 0x00000000-0x00028af0 blake2s: 59685cebab57af213ddd8e21e3e5e7b73b98ae91baa8ac010c475564a17dcf6a
/usr/bin/ls: 0x00000000-0x00028af0 blake2sp: 22495b51d703c9bb1e2d1a6949daf6d4878d0c36a5317126390bd4a7219ad865
/usr/bin/ls: 0x00000000-0x00028af0 blake2xb: ee0bf89ff370accf469623bcf77a43e69d886090b5a2b3b52dd3ce3863365ad8aeb1869c589ce34b9fae5945eaa73e008922f30568a411dda3e875d178972578
/usr/bin/ls: 0x00000000-0x00028af0 blake2xs: 36deecbbbefd64bcbb9d40fcd86d999852feaee0ec1a0763adcbe9306af72c79
/usr/bin/ls: 0x00000000-0x00028af0 blake3: 2e68841133d3b0b7ba40a7d71f3b1a27adb68eb6e1b1fd1adb8a648cc5ae268d
/usr/bin/ls: 0x00000000-0x00028af0 chisquare: 2808753.17369179
/usr/bin/ls: 0x00000000-0x00028af0 crc15can: 3de6
/usr/bin/ls: 0x00000000-0x00028af0 crc16: a628
/usr/bin/ls: 0x00000000-0x00028af0 crc16augccitt: 1184
/usr/bin/ls: 0x00000000-0x00028af0 crc16buypass: 51a8
/usr/bin/ls: 0x00000000-0x00028af0 crc16cdma2000: 48df
/usr/bin/ls: 0x00000000-0x00028af0 crc16citt: d256
/usr/bin/ls: 0x00000000-0x00028af0 crc16dds110: 7a61
/usr/bin/ls: 0x00000000-0x00028af0 crc16dectr: d3e7
/usr/bin/ls: 0x00000000-0x00028af0 crc16dectx: d3e6
/usr/bin/ls: 0x00000000-0x00028af0 crc16dnp: d7b2
/usr/bin/ls: 0x00000000-0x00028af0 crc16en13757: 97b9
/usr/bin/ls: 0x00000000-0x00028af0 crc16genibus: 2da9
/usr/bin/ls: 0x00000000-0x00028af0 crc16hdlc: 672f
/usr/bin/ls: 0x00000000-0x00028af0 crc16kermit: f02d
/usr/bin/ls: 0x00000000-0x00028af0 crc16maxim: 59d7
/usr/bin/ls: 0x00000000-0x00028af0 crc16mcrf4xx: 98d0
/usr/bin/ls: 0x00000000-0x00028af0 crc16modbus: e31a
/usr/bin/ls: 0x00000000-0x00028af0 crc16riello: 0273
/usr/bin/ls: 0x00000000-0x00028af0 crc16t10dif: 85f6
/usr/bin/ls: 0x00000000-0x00028af0 crc16teledisk: 4b59
/usr/bin/ls: 0x00000000-0x00028af0 crc16tms37157: d397
/usr/bin/ls: 0x00000000-0x00028af0 crc16usb: 1ce5
/usr/bin/ls: 0x00000000-0x00028af0 crc16x25: 672f
/usr/bin/ls: 0x00000000-0x00028af0 crc16xmodem: 6d40
/usr/bin/ls: 0x00000000-0x00028af0 crc24: 000ffa90
/usr/bin/ls: 0x00000000-0x00028af0 crc32: 3debf0f3
/usr/bin/ls: 0x00000000-0x00028af0 crc32bzip2: 504b0d69
/usr/bin/ls: 0x00000000-0x00028af0 crc32c: d6c40ab4
/usr/bin/ls: 0x00000000-0x00028af0 crc32d: 2670ca66
/usr/bin/ls: 0x00000000-0x00028af0 crc32ecma267: 2e5cc86e
/usr/bin/ls: 0x00000000-0x00028af0 crc32jamcrc: c2140f0c
/usr/bin/ls: 0x00000000-0x00028af0 crc32mpeg2: afb4f296
/usr/bin/ls: 0x00000000-0x00028af0 crc32posix: 84c9473f
/usr/bin/ls: 0x00000000-0x00028af0 crc32q: 1f7e7761
/usr/bin/ls: 0x00000000-0x00028af0 crc32xfer: e4d1bb9e
/usr/bin/ls: 0x00000000-0x00028af0 crc64: 4794af0628422770
/usr/bin/ls: 0x00000000-0x00028af0 crc64ecma182: 4794af0628422770
/usr/bin/ls: 0x00000000-0x00028af0 crc64iso: 0fb48ab839defa77
/usr/bin/ls: 0x00000000-0x00028af0 crc64we: 9dc7dd520ffec048
/usr/bin/ls: 0x00000000-0x00028af0 crc64xz: 745e163ced449f84
/usr/bin/ls: 0x00000000-0x00028af0 crc8cdma2000: 4d
/usr/bin/ls: 0x00000000-0x00028af0 crc8darc: 89
/usr/bin/ls: 0x00000000-0x00028af0 crc8dvbs2: 4b
/usr/bin/ls: 0x00000000-0x00028af0 crc8ebu: 36
/usr/bin/ls: 0x00000000-0x00028af0 crc8icode: 94
/usr/bin/ls: 0x00000000-0x00028af0 crc8itu: 2d
/usr/bin/ls: 0x00000000-0x00028af0 crc8maxim: 7b
/usr/bin/ls: 0x00000000-0x00028af0 crc8rohc: 77
/usr/bin/ls: 0x00000000-0x00028af0 crc8smbus: 78
/usr/bin/ls: 0x00000000-0x00028af0 crc8wcdma: 8d
/usr/bin/ls: 0x00000000-0x00028af0 crca: e4f9
/usr/bin/ls: 0x00000000-0x00028af0 entropy: 6.04822276
/usr/bin/ls: 0x00000000-0x00028af0 entropy_fract: 0.75602785
/usr/bin/ls: 0x00000000-0x00028af0 fletcher16: 3bb6
/usr/bin/ls: 0x00000000-0x00028af0 fletcher32: e654f0ea
/usr/bin/ls: 0x00000000-0x00028af0 fletcher64: 61b86c653bbe0c83
/usr/bin/ls: 0x00000000-0x00028af0 fletcher8: 3b
/usr/bin/ls: 0x00000000-0x00028af0 fnv1a: 2b7b78e4
/usr/bin/ls: 0x00000000-0x00028af0 ioc: 0.06974135
/usr/bin/ls: 0x00000000-0x00028af0 jenkins: a4df2b5f
/usr/bin/ls: 0x00000000-0x00028af0 keccak-256: 79cf541960593e9dddbf14f9ea1dfea3df87c0505bc08737d9a6396489af2233
/usr/bin/ls: 0x00000000-0x00028af0 keccak-384: d1b27a26c4fad5fbc08d3b06facf00519322aa9788e31b2289ac5ce65d54ba158da8f273ca31bb98c2c14f80860a39b1
/usr/bin/ls: 0x00000000-0x00028af0 keccak-512: a20cd5805bb7fd0caf800ed6acc731c52244b64a314cfe55146554e5bc215fd81ae74be67a36c10b0f8b358fd49d850ddd90f0f86ab303373bd74d2908869a7c
/usr/bin/ls: 0x00000000-0x00028af0 md2: e7cfa0b9f0d58b32c69b2e3ad4d4af21
/usr/bin/ls: 0x00000000-0x00028af0 md4: 1e0b5b47ba1d21968b43fd05bbda3670
/usr/bin/ls: 0x00000000-0x00028af0 md5: b4ca8d1925af1f687d8c5d96528a81e0
/usr/bin/ls: 0x00000000-0x00028af0 minentropy: 2.02959873
/usr/bin/ls: 0x00000000-0x00028af0 mod255: c9000000
/usr/bin/ls: 0x00000000-0x00028af0 murmur3-x64-128: 1069e1b7a164795faf44cff7a8b71168
/usr/bin/ls: 0x00000000-0x00028af0 murmur3-x86-128: 0dc2fb331145ac19e23109dd7e055707
/usr/bin/ls: 0x00000000-0x00028af0 murmur3-x86-32: d08a196a
/usr/bin/ls: 0x00000000-0x00028af0 parity: 00
/usr/bin/ls: 0x00000000-0x00028af0 serialcorr: 0.41113050
/usr/bin/ls: 0x00000000-0x00028af0 sha1: c5c96c01e42072bab552db96c544787022a067a8
/usr/bin/ls: 0x00000000-0x00028af0 sha256: 8dbd8e6147992dfde2d00c68583c0b1b9073f91aff1e080bea74f742eb18279b
/usr/bin/ls: 0x00000000-0x00028af0 sha3-224: 7386d0df7973aff579539d0bbe5697b5b739c08b8871c7e79182e980
/usr/bin/ls: 0x00000000-0x00028af0 sha3-256: fea86c9fe2b000f70304e591ff14ccfe263c610314dd9f56bcb4a6de7516379b
/usr/bin/ls: 0x00000000-0x00028af0 sha3-384: 0fc3861ae157ea8ceb984b5c4d153b4ed10a0f30d7b6f59eba4cb1c13226e3f7e181df60f05300b606e8eba8e2217a94
/usr/bin/ls: 0x00000000-0x00028af0 sha3-512: 6dac3a5276073ea8325a660d77e3192145e58d3d18b3da5ed048240f44ff2991e4dbd07a7a83ec93745aab835d00be9bd1839f6656a07394780970e89975466c
/usr/bin/ls: 0x00000000-0x00028af0 sha384: f4fc994bf9c0d3b9adfb33dddcfe8a245d75288ece721405efd1dba9bc3a1f998ba7a5689d3abadf645d04e0d21ce50f
/usr/bin/ls: 0x00000000-0x00028af0 sha512: c0b7a32b43023a67658500a3f84ce0eda895052e4ac9165b801c9a3780387a40edfef39a783e80dae1171b2b65830129cbefb75c189d43140bc7656e2806056f
/usr/bin/ls: 0x00000000-0x00028af0 shake-128: c4176105b7cef88fc2e716e7d034a0a04846b8a0561d6c7db5920e828b8f599e
/usr/bin/ls: 0x00000000-0x00028af0 shake-256: c1d469f706413e8408635fed8d32469e786525a4b6e0e26defbec9a9bd94dd753c19f061a8e06a4fda4c46716fa7912a4eaa212141649886a2581f39c1569529
/usr/bin/ls: 0x00000000-0x00028af0 sm3: d20f7b619571fc49830123d283165a64cab3d99aa72c260a9b93acf7edfba448
/usr/bin/ls: 0x00000000-0x00028af0 ssdeep: 3072:uLI8msB59P7G45yowt4DnqDBupTUfIb22Q06O63IEj:/8zdp5yo8B8BQKt
/usr/bin/ls: 0x00000000-0x00028af0 temperature: 0.34867358
/usr/bin/ls: 0x00000000-0x00028af0 xor16: 96e2
/usr/bin/ls: 0x00000000-0x00028af0 xor8: 9f
/usr/bin/ls: 0x00000000-0x00028af0 xxhash32: bcd2db2c
/usr/bin/ls: 0x00000000-0x00028af0 xxhash64: 9dc08d61f4844338
```
