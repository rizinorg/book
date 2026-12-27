## Print Modes

One of the key features of Rizin is displaying information in many formats. The goal is to offer a selection of display
choices to interpret binary data in the best possible way.

Binary data can be represented as integers, shorts, longs, floats, timestamps, hexpair strings, or more complex formats
like C structures, disassembly listings, decompilation listing, be a result of an external processing...

Below is a list of available print modes listed by `p?`:

```
[0x00001090]> p?
Usage: p<?>   # Print commands
| p2 [<n>]               # Print 8x8 2bpp tiles.
| p8[jf]                 # Print 8bit hexpair list of bytes.
| pb[?] <n> <skip>=0     # Print bitstream of <n> bits, skipping the first <skip> bits.
| pB[?] <n>              # Print bitstream of <n> bytes
| pa[ed?]                # Print (dis)assembly of given hexpairs/assembly
| pc[?]                  # Print bytes as code byte arrays.
| pD[jqt] [<n_bytes>]    # Disassemble N bytes (can be negative)
| pC<dDaAxw>             # Print disassembly in columns
| pd[?]                  # Print Disassembly
| pf[?]                  # Print formatted data
| pF<abpx8A>             # Deserializes ASN.1, PKCS, X509, ProtoBuf, AXML, etc.. formats
| ph[l]                  # Print hash/message digest or entropy
| pi[?]                  # Print instructions
| pI[f]                  # Print instructions
| pj                     # Parse, format and print JSON at current offset.
| pl<fF>                 # Print RzIL
| pp<?>                  # Print patterns
| pt[.dhn]               # Print timestamps
| pk [<len>]             # Print cryptographic key in randomart
| pK [<len>]             # Print cryptographic key in randomart mosaic
| pm[j] [<file/directory>] # Search magics and print the long description of them.
| po<?>                  # Print operation applied on the data
| pr[cgxz]               # Print raw bytes in different representations
| ps[?]                  # Print string at the current offset.
| pv[j1248]              # Print bytes based on current bitness and endianness
| px[?]                  # Show hexdump
| p6<ed>                 # Base64 decoding/encoding
| pu[w0]                 # URL-encoded strings
| p-[jeh]                # Blocks information representation as a horisontal bar and summary
| p=[?]                  # Blocks information representation as a histogram
```

Tip: when using json output, you can append the `~{}` to the command to get a pretty-printed version of the output:

```
[0x00000000]> olj
[{"raised":true,"fd":3,"uri":"malloc://512","from":0,"writable":true,"size":512}]
[0x00000000]> olj~{}
[
  {
    "raised": true,
    "fd": 3,
    "uri": "malloc://512",
    "from": 0,
    "writable": true,
    "size": 512
  }
]
```

For more on the magical powers of `~` see the help in `?@?`, and the [Rizin Command-line](../first_steps/commandline_rizin.md)
chapter earlier in the book.

### Hexadecimal View

`px` gives a user-friendly output showing 16 pairs of numbers per row with offsets and raw representations:

```
[0x00001090]> px
- offset -   0 1  2 3  4 5  6 7  8 9  A B  C D  E F  0123456789ABCDEF
0x00001090  f30f 1efa 31ed 4989 d15e 4889 e248 83e4  ....1.I..^H..H..
0x000010a0  f050 5445 31c0 31c9 488d 3dda 0000 00ff  .PTE1.1.H.=.....
0x000010b0  150b 2f00 00f4 662e 0f1f 8400 0000 0000  ../...f.........
```

#### Show Hexadecimal Words Dump (32 bits)

```
[0x00001090]> pxw
0x00001090  0xfa1e0ff3 0x8949ed31 0x89485ed1 0xe48348e2  ....1.I..^H..H..
0x000010a0  0x455450f0 0xc931c031 0xda3d8d48 0xff000000  .PTE1.1.H.=.....
0x000010b0  0x002f0b15 0x2e66f400 0x00841f0f 0x00000000  ../...f.........

[0x00001090]> e asm.arch=arm

[0x00001090]> e cfg.bigendian
false

[0x00001090]> e cfg.bigendian=true

[0x00001090]> pxw
0x00001090  0xf30f1efa 0x31ed4989 0xd15e4889 0xe24883e4  ....1.I..^H..H..
0x000010a0  0xf0505445 0x31c031c9 0x488d3dda 0x000000ff  .PTE1.1.H.=.....
0x000010b0  0x150b2f00 0x00f4662e 0x0f1f8400 0x00000000  ../...f.........

[0x00001090]> e cfg.bigendian=false
```

Not every architecture can be switched to big endian: with `asm.arch=x86`, `e cfg.bigendian=true` fails with
`cannot change to big endian (arch 'x86' supports only little endian)`, which is why `asm.arch=arm` is selected above.

#### 8 bits Hexpair List of Bytes

```
[0x00001090]> p8 16
f30f1efa31ed4989d15e4889e24883e4
```

#### Show Hexadecimal Quad-words Dump (64 bits)

```
[0x00001090]> pxq
0x00001090  0x8949ed31fa1e0ff3  0xe48348e289485ed1   ....1.I..^H..H..
0x000010a0  0xc931c031455450f0  0xff000000da3d8d48   .PTE1.1.H.=.....
0x000010b0  0x2e66f400002f0b15  0x0000000000841f0f   ../...f.........
0x000010c0  0x4800002f793d8d48  0x394800002f72058d   H.=y/..H..r/..H9
```

### Date/Time Formats

Currently supported timestamp output modes are:

```
[0x00404888]> pt?
Usage: pt[.dhn]   # Print timestamps
| pt  # Print UNIX epoch time (32 bit `cfg.bigendian`, since January 1, 1970)
| pt. # Print the current time
| ptd # Print MS-DOS time (32 bit `cfg.bigendian`, since January 1, 1980)
| pth # Print Mac HFS time (32 bit `cfg.bigendian`, since January 1, 1904)
| ptn # Print NTFS time (64 bit `cfg.bigendian`, since January 1, 1601)
```

The timestamp commands take no arguments, they read the data at the current seek and print as many timestamps as fit
in the current block (4 bytes for `pt`, `ptd` and `pth`, 8 bytes for `ptn`). For example, you can 'view' the
current buffer as timestamps in the ntfs time:

```
[0x00001090]> b 8
[0x00001090]> ptn
Thu Jul 16 17:29:08 2054 UTC
```

As you can see, the endianness affects the result (here using an architecture which supports both):

```
[0x00001090]> e asm.arch=arm
[0x00001090]> b 4
[0x00001090]> e cfg.bigendian=false
[0x00001090]> pt
Fri Dec 22 23:42:43 2102 UTC
[0x00001090]> e cfg.bigendian=true
[0x00001090]> pt
Sun Mar 22 09:20:58 2099 UTC
```

Once you have printed a timestamp, you can grep the output, for example, by year:

```
[0x00001090]> e cfg.bigendian=false
[0x00001090]> b 64
[0x00001090]> pt ~2102
Fri Dec 22 23:42:43 2102 UTC
```

Timestamps are printed in UTC. The `time.zone` variable (offset in hours relative to GMT) shifts the printed time:

```
[0x00001090]> b 4
[0x00001090]> e time.zone=2
[0x00001090]> pt
Sat Dec 23 01:42:43 2102 UTC
```

### Basic Types

There are print modes available for all basic types. If you are interested in a more complex structure, type `pf?`
for the list of format characters and examples (`pf??` prints only the format reference and the examples):

```
[0x00001090]> pf?
Usage: pf[?]   # Print formatted data
| pf[jq] <format>          # Show data using given format string
| pf- <formatname>         # Remove named format
| pf-*                     # Remove all named formats
| pfa <format>             # Apply format string at given address and define flags for each field
| pfc <format>             # Show data using given format string with C syntax
| pfd <format>             # Show data using given format string as DOT
| pf.[jq] [<formatname>]   # Show data using given named format
| pfn[j] [<formatname> [<formatstring>]] # List named formats/Print named format string/Define a new named format
| pfo [<file>]             # Load a Format Definition File (FDF)
| pfs <format>             # Print the size of format in bytes
| pfv <format>             # Print the value for named format
| pfw <format> [<value>]   # Write data using given format string

Sized integers (lowercase=LE UPPER=BE):
| x1 / x2 / x4 / x8 # hex unsigned, N bytes
...
```

Some examples are below:

```
[0x00001090]> pf d4
0x00001090 = -98693133 [LE]

[0x00001090]> pf f4
0x00001090 = -2.05176598e+35 [LE]
```

Note that the bare format letters (like `i`, `f`, `x`, `w`) are deprecated: they still work, but print a warning
asking to use the sized forms (`d4`, `f4`, `x4`, `x2`).

### High-level Languages Views

Valid print code formats for human-readable languages are:

```
[0x00001090]> pc?
Usage: pc[?]   # Print bytes as code byte arrays.
| pc [<len>]  # Generate a C/C++ byte array.
| pch         # Generate a C/C++ 16 bits array.
| pcw         # Generate a C/C++ 32 bits array.
| pcd         # Generate a C/C++ 64 bits array.
| pca [<len>] # Generate a byte array in GAS assembly.
| pcA [<len>] # Generate a byte array in GAS assembly with instructions in comments.
| pcb [<len>] # Generate a bash script with the byte array.
| pcg [<len>] # Generate a Golang byte array.
| pcJ [<len>] # Generate a Java byte array.
| pcj [<len>] # Generate a JSON byte array.
| pck [<len>] # Generate a Kotlin byte array.
| pcn [<len>] # Generate a NodeJS buffer.
| pco [<len>] # Generate a Objective-C/C++ byte array.
| pcp [<len>] # Generate a Python byte array.
| pcr [<len>] # Generate a Rust byte array.
| pcs [<len>] # Generate a Swift byte array.
| pcy [<len>] # Generate a Yara match pattern.
| pc* [<len>] # Generate a rizin commands for writing the byte array.

Useful modifiers:
| pch @e:cfg.bigendian=<true|false> # Change endianness for pch, pcw and pcd commands
| pc @! <n>                     # Change the N of bytes (i.e. block size).

Example of usages:
| pch @! 64 @e:cfg.bigendian=true # Generate a C 32 bits array in big endian format, using 64 bytes
| pcp 1024                   # Generate a Python byte array of size 1024
| pcj 10                     # Generate a JSON bytes array of size 10
```

If we need to create a .c file containing a binary blob, use the `pc` command, that creates this output. The default
size is like in many other commands: the block size, which can be changed with the `b` command.

We can also just temporarily override this block size by expressing it as an argument.

```
[0x00001090]> pc 32
#define ARRAY_SIZE 32
const uint8_t array[ARRAY_SIZE] = {
  0xf3, 0x0f, 0x1e, 0xfa, 0x31, 0xed, 0x49, 0x89, 0xd1, 0x5e, 0x48, 0x89, 0xe2, 0x48, 0x83, 0xe4,
  0xf0, 0x50, 0x54, 0x45, 0x31, 0xc0, 0x31, 0xc9, 0x48, 0x8d, 0x3d, 0xda, 0x00, 0x00, 0x00, 0xff
};
```

### Strings

Strings are probably one of the most important entry points when starting to reverse engineer a program because they
usually reference information about functions' actions (asserts, debug or info messages...). Therefore, Rizin supports
various string formats:

```
[0x00001090]> ps?
Usage: ps[?]   # Print string at the current offset.
| ps[j] <encoding>=settings <delimiter>=null # Print the string at the current offset in the block.
| ps+[j]                     # Print libc++ std::string (same-endian, ascii, zero-terminated)
| psb[jq]                    # Print all the strings in current block
| psc[?]                     # Generate a C/C++ string
| psi[j]                     # Print the first string in the current block
| psp[j] <bits>=8            # Print the pascal string at the current offset
| pss[?]                     # Print string at the current offset in screen (wrap width)
| psu[j]                     # Print buffer as a utf8 string (alias for 'ps utf8 null').
| psm[j]                     # Print buffer as a utf16be string (alias for 'ps utf16be null').
| psM[j]                     # Print buffer as a utf32be string (alias for 'ps utf32be null').
| psn[j]                     # Print string with escaped new lines
| psw[j]                     # Print buffer as a utf16le string (alias for 'ps utf16le null').
| psW[j]                     # Print buffer as a utf32le string (alias for 'ps utf32le null').

Detailed help for ps <encoding>=settings <delimiter>=null is provided by ps??.
```

Most strings are zero-terminated. Below there is an example using the debugger to continue the execution of a program
until it executes the 'open' syscall. When we recover the control over the process, we get the arguments passed to the
syscall, pointed by %ebx. In the case of the 'open' call, it is a zero terminated string which we can inspect using
`ps`.

```
[0x4A13B8C0]> dcs open
0x4a14fc24 syscall(5) open ( 0x4a151c91 0x00000000 0x00000000 ) = 0xffffffda
[0x4A13B8C0]> dr
  eax  0xffffffda    esi  0xffffffff    eip    0x4a14fc24
  ebx  0x4a151c91    edi  0x4a151be1    oeax   0x00000005
  ecx  0x00000000    esp  0xbfbedb1c    eflags 0x200246
  edx  0x00000000    ebp  0xbfbedbb0    cPaZstIdor0 (PZI)
[0x4A13B8C0]>
[0x4A13B8C0]> ps @ 0x4a151c91
/etc/ld.so.cache
```

### Print Memory Contents

It is also possible to print various packed data types using the `pf` command:

```
[0x00001090]> pf x4x4p
0x00001090 = 0xfa1e0ff3 [LE]
0x00001094 = 0x8949ed31 [LE]
0x00001098 = 0xe48348e289485ed1
```

This can be used to look at the arguments passed to a function (for example, by using `@ rsp` while debugging). To achieve this, simply pass a 'format memory string'
as an argument to `pf`, and temporally change the current seek position/offset using `@`. It is also possible to define
arrays of structures with `pf`. To do this, prefix the format string with a numeric value. You can also define a name
for each field of the structure by appending them as a space-separated arguments list.

```
[0x00001090]> pf 2x4x2 pointer type
0x00001090 : pointer = 0xfa1e0ff3 [LE]
0x00001094 :    type = 0xed31 [LE]
0x00001096 : pointer = 0x5ed18949 [LE]
0x0000109a :    type = 0x8948 [LE]
```

A practical example for using `pf` on a binary of a GStreamer plugin:

```
$ rizin /usr/lib/gstreamer-1.0/libgsttcp.so
 -- Move the comments to the right changing their margin with asm.cmt.margin
[0x00005020]> aa; pdf @ sym.gst_plugin_tcp_get_desc
[x] Analyze all flags starting with sym. and entry0 (aa)
┌ 8: sym.gst_plugin_tcp_get_desc ();
│ bp: 0 (vars 0, args 0)
│ sp: 0 (vars 0, args 0)
│ rg: 0 (vars 0, args 0)
│           0x000127f0      lea rax, section..data.rel.ro              ; 0x1d460
└           0x000127f7      ret
[0x00005020]> s section..data.rel.ro
[0x0001d460]> pf ii*z*zp*z*z*z*z*z*z major minor name desc init version license source package origin release_datetime
            major : 0x0001d460 = 1
            minor : 0x0001d464 = 18
             name : (*0x15c8e)0x0001d468 = "tcp"
             desc : (*0x17c88)0x0001d470 = "transfer data over the network via TCP"
             init : 0x0001d478 = (qword)0x0000000000011430
          version : (*0x15d0b)0x0001d480 = "1.18.2"
          license : (*0x15d3e)0x0001d488 = "LGPL"
           source : (*0x15d2d)0x0001d490 = "gst-plugins-base"
          package : (*0x17cb0)0x0001d498 = "GStreamer Base Plugins (Arch Linux)"
           origin : (*0x15d12)0x0001d4a0 = "https://www.archlinux.org/"
 release_datetime : (*0x15d43)0x0001d4a8 = "2020-12-06"
```

### Disassembly

The `pd` command is used to disassemble code. It accepts a numeric value to specify how many instructions should be
disassembled. The `pD` command is similar but instead of a number of instructions, it decompiles a given number of
bytes.

* `pd` : Disassemble N instructions (can be negative)
* `pD` : Disassemble N bytes (can be negative)

```
[0x00001090]> pd 1
            ;-- entry0:
            ;-- section..text:
            ;-- _start:
            0x00001090      endbr64                                    ; [11] -r-x section size 421 named .text
```

### Selecting Target Architecture

The architecture flavor for the disassembler is defined by the `asm.arch` eval variable. You can use `e asm.arch=?` to list all available architectures.

```
[0x00001090]> e asm.arch=?
_dAeI 8 16       6502        LGPL3   6502/NES/C64/Tamagotchi/T-1000 CPU
adAeI 8          8051        PD      Intel 8051 disassembler
_dA__ 32 64      alpha       LGPL3   DEC Alpha Capstone-based disassembler
_dA__ 32         amd29k      LGPL3   AMD 29k RISC disassembler (by deroad)
_dA__ 16 32      arc         GPL3    Argonaut RISC Core
adAeI 16 32 64   arm         BSD     ARM Capstone-based disassembler
a____ 16 32 64   arm.as      LGPL3   as ARM Assembler (use RZ_ARM32_AS and RZ_ARM64_AS environment) (by pancake)
adAeI 8 16       avr         LGPL3   Atmel AVR disassembler
adA_I 16 32 64   bf          LGPL3   Brainfuck (by pancake, nibble) v4.0.0
_dA__ 64         bpf         LGPL3   eBPF disassembler (by Jagath-P)
_dA__ 16         c166        LGPL3   Siemens/Infineon C166 microcontroller disassembler
_dA__ 32         cbpf        LGPL3   cBPF disassembler (by Jagath-P)
_dA__ 32         chip8       LGPL3   Chip8 disassembler
_dA__ 16 32 64   cil         LGPL3   .NET CIL/MSIL (Common Intermediate Language) bytecode disassembler
_dA__ 16         cr16        LGPL3   CompactRISC CR16 disassembler
_dA__ 32         cris        GPL3    Axis Communications 32-bit embedded processor disassembler (by pancake)
adA__ 32 64      dalvik      LGPL3   Dalvik (Android VM) bytecode disassembler
ad___ 16         dcpu16      PD      Mojang's DCPU-16 disassembler
_dA__ 32 64      ebc         LGPL3   EFI bytecode disassembler (by Fedor Sakharov)
adAeI 16         gb          LGPL3   GameBoy(TM) (z80-like) (by condret)
_dAeI 16         h8300       LGPL3   Hitachi/Renesas H8/300 disassembly plugin
_dA__ 16         h8500       LGPL3   Hitachi/Renesas H8/500 disassembler (by billow)
_dA_I 32         hexagon     LGPL3   Qualcomm Hexagon (QDSP6) V6 (by Rot127)
_dA__ 32 64      hppa        LGPL3   HP PA-RISC Capstone-based disassembler (by xvilka)
...
```

### Configuring the Disassembler

There are multiple options which can be used to configure the output of the disassembler. All these options are
described in `el asm.`

```
[0x00001090]> el asm.
        asm.analysis: Analyze code and refs while disassembling (see analysis.strings)
            asm.arch: Set the arch to be used by asm
       asm.assembler: Set the plugin name to use when assembling
         asm.bb.line: Show empty line after every basic block
       asm.bb.middle: Realign disassembly if a basic block starts in the middle of an instruction
            asm.bits: Word size in bits at assembler
           asm.bytes: Display the bytes of each instruction
     asm.bytes.right: Display the bytes at the right of the disassembly
     asm.bytes.space: Separate hexadecimal bytes with a whitespace
           asm.calls: Show callee function related info as comments in disasm
      asm.capitalize: Use camelcase at disassembly
         asm.cmt.col: Column to align comments
        asm.cmt.esil: Show ESIL expressions as comments
     asm.cmt.flgrefs: Show comment flags associated to branch reference
...
```

Currently, there are 130 `asm.` configuration variables so we do not list them all.

### Disassembly Syntax

The `asm.syntax` variable is used to change the flavor of the assembly syntax used by a disassembler engine. To switch
between Intel and AT&T representations:

```
e asm.syntax=intel
e asm.syntax=att
```

You can also check `asm.pseudo`, which is an experimental pseudocode view,
and `asm.esil` which outputs [ESIL](../disassembling/esil.md) ('Evaluable Strings Intermediate Language').
ESIL's goal is to have a human-readable representation of every opcode semantics. Such representations can be evaluated
(interpreted) to emulate effects of individual instructions.

### Print Patterns

The `pp` command group generates deterministic patterns that are handy for fuzzing, debugging, and exploit development.

```
[0x00000000]> pp?
Usage: pp<?>   # Print patterns
| pp0 [<len>]  # Print buffer filled with zeroes
| pp1 [<len>]  # Print incremental byte pattern (honor lower bits of current address and block size)
| pp2 [<len>]  # Print incremental word pattern
| pp4 [<len>]  # Print incremental dword pattern
| pp8 [<len>]  # Print incremental qword pattern
| ppa [<len>]  # Print Latin alphabet pattern
| ppd [<len>]  # Print De Brujin pattern
| ppd/ <value> # Return the offset where <value> appears in the default De Bruijn pattern
| ppf [<len>]  # Print buffer filled with 0xFF
| ppn [<len>]  # Print numeric pin pattern
```

#### De Bruijn patterns

De Bruijn sequences are cyclic patterns in which every substring of the chosen width appears exactly once. They’re perfect for recovering overwrite offsets after a crash.

**Generate a De Bruijn pattern**

`ppd` prints the pattern as hexpairs (the bytes are ASCII text):

```
[0x00000000]> ppd 100
4141414241414341414441414541414641414741414841414941414a41414b41414c41414d41414e41414f41415041415141415241415341415441415541415641415741415841415941415a414161414162414163414164414165414166414167414168
```

The same bytes written to memory with `wD 100` show the text pattern:

```
[0x00000000]> wD 100
[0x00000000]> b 100
[0x00000000]> ps ascii block
AAABAACAADAAEAAFAAGAAHAAIAAJAAKAALAAMAANAAOAAPAAQAARAASAATAAUAAVAAWAAXAAYAAZAAaAAbAAcAAdAAeAAfAAgAAh
```

**Locate an observed value**

Use `ppd/ <value>` to look up where a value appears in the De Bruijn pattern. This is the fastest way to translate a register/memory capture back into an offset.
The value is a sequence of ASCII bytes. In the example below it searches for "AWAA".

```
[0x00000000]> e asm.arch=arm
[0x00000000]> e cfg.bigendian=false
[0x00000000]> ppd/ 0x41574141
64
```

The command respects `cfg.bigendian`, so flip it if your target is big-endian. The value is converted to an 8-byte representation according to the endianness setting, then any leading zero bytes are skipped before searching the pattern. For example, `0x41574141` is written as 8 bytes, but only the non-zero portion is searched:

```
[0x00000000]> e cfg.bigendian=true
[0x00000000]> ppd/ 0x41574141
65
```

**Writing the pattern**

You can also write the De Bruijn pattern directly to memory. The `wD <len>` command writes a pattern of the specified length at the current offset, and `wD/ <value>` finds the offset of a value in the pattern (identical to `ppd/ <value>`):

```
[0x00000000]> wD 100        # Write 100 bytes of the pattern to memory
[0x00000000]> wD/ 0x41574141 # Find offset (doesn't write, only searches)
64
```

See [Writing Data](write.md#writing-data) for more on `wD`.

