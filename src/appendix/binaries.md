# Binaries used in this book

The commands and outputs shown in this book were checked against Rizin 0.10.0. This page lists the binaries that were
used to run them, so the examples can be reproduced.

Rizin ships a collection of test files in the `test/bins` directory of its source tree (the
[rizin-testbins](https://github.com/rizinorg/rizin-testbins) repository). The paths below are relative to the
`rizin` source directory, for example `test/bins/elf/ioli/crackme0x00`.

## Files from the Rizin test binaries

### IOLI crackmes

The [IOLI crackme](../crackmes/ioli/intro.md) chapters use the Linux x86 (32 bit ELF) binaries. They are the same
files that are inside the `IOLI-crackme.tar.gz` archive that comes with the book (the content is byte-identical, so
there is no need to download anything else).

| Chapter | Rizin path | sha256 (first 16 digits) |
|---|---|---|
| [IOLI 0x00](../crackmes/ioli/ioli_0x00.md) | `test/bins/elf/ioli/crackme0x00` | `3aed9a3821134a2a` |
| [IOLI 0x01](../crackmes/ioli/ioli_0x01.md) | `test/bins/elf/ioli/crackme0x01` | `081c706bb2ec4b35` |
| [IOLI 0x02](../crackmes/ioli/ioli_0x02.md) | `test/bins/elf/ioli/crackme0x02` | `90ec4d354b34bbb4` |
| [IOLI 0x03](../crackmes/ioli/ioli_0x03.md) | `test/bins/elf/ioli/crackme0x03` | `8700fb75d437186a` |
| [IOLI 0x04](../crackmes/ioli/ioli_0x04.md) | `test/bins/elf/ioli/crackme0x04` | `e76a675caadef4d1` |
| [IOLI 0x05](../crackmes/ioli/ioli_0x05.md) | `test/bins/elf/ioli/crackme0x05` | `65c61e5dfd016ef2` |
| [IOLI 0x06](../crackmes/ioli/ioli_0x06.md) | `test/bins/elf/ioli/crackme0x06` | `4608b28e4df8b0e9` |
| [IOLI 0x07](../crackmes/ioli/ioli_0x07.md) | `test/bins/elf/ioli/crackme0x07` | `eff7dff758b8b023` |
| [IOLI 0x08](../crackmes/ioli/ioli_0x08.md) | `test/bins/elf/ioli/crackme0x08` | `b92b792ad1804692` |
| [IOLI 0x09](../crackmes/ioli/ioli_0x09.md) | `test/bins/elf/ioli/crackme0x09` | `29a8336b5c3695ed` |

The chapters 0x08 and 0x09 also compare these binaries with [rz-diff](../tools/rz-diff/intro.md)
(`crackme0x07` with `crackme0x08`, and `crackme0x08` with `crackme0x09`).

### Other files

| Used in | Rizin path | sha256 (first 16 digits) | What it is used for |
|---|---|---|---|
| [Initial scripts](../configuration/initial_scripts.md) | `test/bins/avr/usbasp.atmega8.2009-02-28.hex` | `cdb4a305fcb0a765` | The Intel HEX file was converted to the raw `firmware.bin` (3826 bytes) used as the AVR firmware example. |
| [Initial scripts](../configuration/initial_scripts.md) | `test/bins/jmptbl/test_msvc_1900_32.exe` | `e79401b1a3f5e2d2` | A PE file, used to check that `i~format` prints `format   pe`. |
| [Overview](../introduction/overview.md) | `test/bins/other/rz-gg/hi.c` | `617d89c47ef31fb7` | The C source of the `rz-gg` "Hello!" example (it is a source file, not a binary). |
| [Memory maps](../debugger/memory_maps.md) | `test/bins/elf/core/core-linux-x86_64` | `3548ef57ad928b0e` | A Linux core dump, used to check the output format of the `dm` and `dmm` commands. |

## Binaries not taken from the Rizin test files

Most of the examples run on the programs installed in the system (`/usr/bin/ls`, `/usr/bin/true`,
`/usr/bin/false`, `/usr/bin/echo`, `/usr/bin/yes`, `/bin/bash`, ...) or on small programs compiled from the
sources in the book, such as `examples/hello_world/hello_world.c`. Their addresses, sizes, sections and hashes depend
on the distribution and on the version of the package, so the output on another machine can differ from the one
printed in the book. When an example depends on a specific file, the text says so.

## Binaries that were not available

The binaries below are not part of the Rizin test files and could not be found when the book was updated. The
commands of these chapters were updated to the syntax of Rizin 0.10.0, but the outputs obtained from these binaries
are the original ones and were not regenerated:

- `reverse4`, the [Avatao R3v3rs3 4](../crackmes/avatao/01-reverse4/intro.md) crackme;
- `EasyPass.exe`, the [Hack The Box Find The Easy Pass](../crackmes/hackthebox/find-the-easy-pass/intro.md) challenge.
