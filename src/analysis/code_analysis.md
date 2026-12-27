# Code Analysis

Code analysis is a common technique used to extract information from assembly code.

Rizin has different code analysis techniques implemented in the core and available in different commands.

All features of Rizin are available from the library APIs as well as from commands.
This gives you the ability to implement your own analysis loops using any programming language, even with Rizin
one-liners, shell scripts, or analysis/core native plugins.

The analysis will show up the internal data structures to identify basic blocks, function trees and to extract
opcode-level information.

The most common rizin analysis sequence utilizes is **analyze all** command (`aa`), which examines all symbols and
entry-points. If the binary is stripped, using advance automated analysis `aaa` will be necessary; advanced analysis
steps can be invoked manually with commands like `aar`, `aac`, or `aad`.

Let's analyse simple [hello_world](https://github.com/rizinorg/book/tree/master/examples/hello_world) program:

```
[0x00001090]> aa
[x] Analyze all flags starting with sym. and entry0 (aa)

[0x00001090]> pdf @ main
            ; DATA XREF from entry0 @ 0x10a8
/ int main(int argc @ rdi, char **argv @ rsi, char **envp);
|           ; var int64_t var_48h @ stack - 0x48
|           ; var int32_t var_3ch @ stack - 0x3c
|           ; var int64_t var_30h @ stack - 0x30
|           ; var int64_t var_28h @ stack - 0x28
|           ; var int64_t var_20h @ stack - 0x20
|           ; var int64_t var_18h @ stack - 0x18
|           ; var int64_t var_10h @ stack - 0x10
|           0x00001189      push  rbp
|           0x0000118a      mov   rbp, rsp
|           0x0000118d      sub   rsp, 0x40
|           0x00001191      mov   dword [var_3ch], edi                 ; argc
|           0x00001194      mov   qword [var_48h], rsi                 ; argv
|           0x00001198      lea   rax, qword str.Hello                 ; 0x2004 ; "Hello "
|           0x0000119f      mov   qword [var_30h], rax
|           0x000011a3      lea   rax, qword str.world                 ; 0x200b ; "world!"
|           0x000011aa      mov   qword [var_28h], rax
|           0x000011ae      mov   rax, qword [var_30h]
|           0x000011b2      mov   rdi, rax
|           0x000011b5      call  sym.imp.strlen                       ; size_t strlen(const char *s)
|           0x000011ba      mov   qword [var_20h], rax
|           0x000011be      mov   rax, qword [var_28h]
|           0x000011c2      mov   rdi, rax
|           0x000011c5      call  sym.imp.strlen                       ; size_t strlen(const char *s)
|           0x000011ca      mov   qword [var_18h], rax
|           0x000011ce      mov   rdx, qword [var_20h]
|           0x000011d2      mov   rax, qword [var_18h]
|           0x000011d6      add   rax, rdx
|           0x000011d9      add   rax, 0x01
|           0x000011dd      mov   rdi, rax
|           0x000011e0      call  sym.imp.malloc                       ; void *malloc(size_t size)
|           0x000011e5      mov   qword [var_10h], rax
|           0x000011e9      cmp   qword [var_10h], 0x00
|       ,=< 0x000011ee      jz    0x122e
|       |   0x000011f0      mov   rdx, qword [var_30h]
|       |   0x000011f4      mov   rax, qword [var_10h]
|       |   0x000011f8      mov   rsi, rdx
|       |   0x000011fb      mov   rdi, rax
|       |   0x000011fe      call  sym.imp.strcpy                       ; char *strcpy(char *dest, const char *src)
|       |   0x00001203      mov   rdx, qword [var_28h]
|       |   0x00001207      mov   rax, qword [var_10h]
|       |   0x0000120b      mov   rsi, rdx
|       |   0x0000120e      mov   rdi, rax
|       |   0x00001211      call  sym.imp.strcat                       ; char *strcat(char *s1, const char *s2)
|       |   0x00001216      mov   rax, qword [var_10h]
|       |   0x0000121a      mov   rdi, rax
|       |   0x0000121d      call  sym.imp.puts                         ; int puts(const char *s)
|       |   0x00001222      mov   rax, qword [var_10h]
|       |   0x00001226      mov   rdi, rax
|       |   0x00001229      call  sym.imp.free                         ; void free(void *ptr)
|       `-> 0x0000122e      mov   eax, 0x00
|           0x00001233      leave
\           0x00001234      ret
```

In this example, we analyze the whole file (via `aa`) and then print disassembly of the `main()` function (via `pdf`).
The `aa` command belongs to the family of auto analysis commands and performs only the most basic
auto analysis steps. In Rizin there are many different types of auto analysis commands with a
different analysis depth, including partial emulation: `aa`, `aaa`, `aaaa`, ...
There is also a mapping of those commands to the rizin CLI options: `rizin -A`, `rizin -AA`, and so on.

It is common sense that completely automated analysis can produce non sequitur results, thus
Rizin provides separate commands for the particular stages of the analysis allowing fine-grained
control of the analysis process. Moreover, there is a treasure trove of configuration variables
for controlling the analysis outcomes. You can find them via command `el` under `analysis.*` and `emu.*`
variables namespaces.

## Analyze functions

One of the most important "basic" analysis commands is the set of `af` subcommands. `af` means
"analyze function". Using this command you can either allow automatic analysis of the particular
function or perform a completely manual one.

```
[0x00001090]> af?
Usage: af[?]   # Analyze Functions commands
| af [<name>]             # Analyze functions recursively (honors `analysis.calls`)
| afr [<name>]            # Analyze functions recursively
| af+ <name> [<type>]     # Hand craft a function (requires `afb+`)
| af-                     # Delete function
| af-*                    # Delete all function analysis data
| afj <tbl_addr> <elements> # Analyze function jumptable
| afa                     # Analyze function arguments in a call
| afal                    # Analyze function arguments in a call (honors `dbg.funcarg`)
| afb[?]                  # Basic blocks commands
| afB <bits>              # Set asm.bits for the current function
| afs[jb!r]               # Function signatures commands
| afT[j]                  # Show the type of the function at current address
| afo[j]                  # Show address of current function
| afu <addr>              # Resize and analyze function from current address until addr
| afx[j]                  # List function references
| afS <size>              # Set stack frame size for function at current address
| afv<?>                  # Manipulate arguments/variables in a function
| afl[?]                  # List functions
| afi[jtis]               # Show/edit function information
| afn[as]                 # Analyze function names
| aft                     # Type matching analysis for the function in current seek
| afM                     # Print functions map
| afm <addr>              # Merge two functions
| afc[lor]                # Calling convention
| afd[j]                  # Show function + delta for given offset
```

You can use `afl` to list the functions found by the analysis.

There are a lot of useful commands under `afl` such as `aflj` (lists the function in JSON format; `j` is a common
command suffix to provide JSON output), `aflm` (lists the calls made by each function), or
`afll` (lists all functions in verbose mode). 

There's also `afl=`, which displays ASCII-art bars with function ranges.

You can find the rest of them under `afl?`.

Some of the most challenging tasks while performing a function analysis are merge, crop, and resize.
As with other analysis commands, you have two modes: semi-automatic and manual.
For the semi-automatic, you can use `afm <address>` to merge the function at the given address into
the current function, and `afu <address>` to do the resize and analysis of the current function until the
specified address.

Apart from those semi-automatic ways to edit/analyze the function, you can handcraft it in the manual mode with
`af+` command and edit basic blocks of it using `afb` commands.
Before changing the basic blocks of the function it is recommended to check the already presented ones:

```
[0x00001189]> afb
0x00001189 0x000011f0 00:0000 103 j 0x0000122e f 0x000011f0
0x000011f0 0x0000122e 00:0000 62 j 0x0000122e
0x0000122e 0x00001235 00:0000 7
```

### Handcraft function

Before starting, let's prepare a binary file first, for example:

```C
int code_block()
{
  int result = 0;

  for(int i = 0; i < 10; ++i)
    result += 1;

  return result;
}
```

Then compile it with `gcc -c example.c -m32 -O0 -fno-pie`, we will get the object file `example.o`. Open it with rizin.

Since we haven't analyzed it yet, the `pdf` command will not print out the disassembly here:

```
$ rizin example.o
[0x08000034]> pdf
ERROR: Cannot find function at 0x08000034
[0x08000034]> pd 13
            ;-- section..text:
            ;-- .text:
            ;-- code_block:
            0x08000034      push  ebp                                  ; RELOC TARGET 32 .text @ 0x08000034 - 0x80000c4 ; [01] -r-x section size 41 named .text
            0x08000035      mov   ebp, esp
            0x08000037      sub   esp, 0x10
            0x0800003a      mov   dword [ebp-0x08], 0x00
            0x08000041      mov   dword [ebp-0x04], 0x00
        ,=< 0x08000048      jmp   0x8000052
       .--> 0x0800004a      add   dword [ebp-0x08], 0x01
       :|   0x0800004e      add   dword [ebp-0x04], 0x01
       :`-> 0x08000052      cmp   dword [ebp-0x04], 0x09
       `==< 0x08000056      jle   0x800004a
            0x08000058      mov   eax, dword [ebp-0x08]
            0x0800005b      leave
            0x0800005c      ret

```

Our goal is to handcraft a function with the following structure

![analyze_one](analyze_one.png)


Create a function at 0x8000034 named code_block:

```
[0x08000034]> af+ code_block @ 0x8000034
```

In most cases, we use jump or call instructions as code block boundaries. So the range of first block is from
`0x08000034 push ebp` to `0x08000048 jmp 0x8000052`. Use `afb+` command to add it.

```
[0x08000034]> afb+ code_block 0x8000034 0x800004a-0x8000034 0x8000052
```

Note that the basic syntax of `afb+` is `afb+ function_address block_address block_size [jump] [fail]`.
The final instruction of this block points to a new address (jmp 0x8000052), thus we add the address of jump target
(0x8000052) to reflect the jump info.

The next block (0x08000052 ~ 0x08000056) is more likely an if conditional statement which has two branches. It will
jump to 0x800004a if `less or equal`, otherwise (the fail condition) jump to next instruction - 0x08000058:

```
[0x08000034]> afb+ code_block 0x8000052 0x8000058-0x8000052 0x800004a 0x8000058
```

Follow the control flow and create the remaining two blocks (two branches):

```
[0x08000034]> afb+ code_block 0x800004a 0x8000052-0x800004a 0x8000052
[0x08000034]> afb+ code_block 0x8000058 0x800005d-0x8000058
```

Check our work:

```
[0x08000034]> afb
0x08000034 0x0800004a 00:0000 22 j 0x08000052
0x0800004a 0x08000052 00:0000 8 j 0x08000052
0x08000052 0x08000058 00:0000 6 j 0x0800004a f 0x08000058
0x08000058 0x0800005d 00:0000 5
[0x08000034]> VV
```

![handcraft_one](handcraft_one.png)

There are two very important commands for this: `afc` and `afB`. The latter is a must-know command for some platforms
like ARM. It provides a way to change the "bitness" of a particular function by allowing to select between ARM and
Thumb modes.

`afc` on the other side, allows to manually specify function calling convention. You can find more information on its
usage in [calling_conventions](calling_conventions.md).

## Recursive analysis

There are 4 important program-wide half-automated analysis commands:

- `aac` - analyze function calls (`aaci` only the calls to imports)
- `aaf` - analyze all functions
- `aar` - analyze xrefs in the current section or in the given number of bytes
- `aad` - analyze data references to code

Those are only generic semi-automated reference searching algorithms. Rizin provides a
wide choice of manual references' creation of any kind. For this fine-grained control,
you can use `ax` commands.

```
[0x00001090]> ax?
Usage: ax[?]   # Cross references (xrefs)
| ax <addr>           # Add custom xref to addr from current seek
| axc <addr>          # Add generic code xref to addr from current seek
| axC <addr>          # Add call code xref to addr from current seek
| axd <addr>          # Add data xref to addr from current seek
| axs <addr>          # Add string xref to addr from current seek
| axl[jq]             # List all xrefs
| axt[jql]            # List xrefs to current seek
| axf[jq]             # List xrefs from current seek
| axtg                # Display commands to generate graphs according to xrefs
| ax- <addr> [<from>] # Delete xrefs to addr
| ax-*                # Delete all xrefs
| axm <addr>          # Copy xrefs pointing to addr to also point to curseek
| axg[j]              # Show xrefs graph to reach function at current seek

```

The most commonly used `ax` commands are `axt` and `axf`, especially as a part of various rz-pipe
scripts. Let's say we see the string in the data or a code section and want to find all places
it was referenced from, we should use `axt`:

```
[0x00002004]> pd 2
            ; DATA XREF from main @ 0x1198
            ;-- str.Hello:
            0x00002004     .string "Hello " ; len=7
            ; DATA XREF from main @ 0x11a3
            ;-- str.world:
            0x0000200b     .string "world!" ; len=7
[0x00002004]> axt
main 0x1198 [DATA] lea rax, qword str.Hello
```

There are also some useful commands under `axt`. Use `axtg` to generate rizin commands which will help you to create
graphs according to the XREFs.

```
[0x00001090]> s main
[0x00001189]> axtg
agn 0x10a8 "entry0 + 24"
agn 0x1189 "main"
age 0x10a8 0x1189
```

Also under `ax` is `axg`, which finds the path between two points in the file by showing an XREFs graph to reach
the location or function. For example:

```
[0x00001189]> axg
- 0x00001189 fcn 0x00001189 main
  - 0x000010a8 fcn 0x00001090 entry0
```

Apart from predefined algorithms to identify functions there is a way to specify
a function prelude with a configuration option `analysis.prelude`. For example, like
`e analysis.prelude=0x554889e5` which means

```
push rbp
mov rbp, rsp
```

on x86\_64 platform. It should be specified _before_ any analysis commands.

## Configuration

Rizin allows changing the behavior of almost any analysis stages or commands.
There are different kinds of configuration options:

- Flow control
- Basic blocks control
- References control
- IO/Ranges
- Jump tables analysis control
- Platform/target-specific options

### Control flow configuration

The two most commonly used options for changing the behavior of control flow analysis in rizin are
`analysis.hasnext` and `analysis.jmp.after`. The first one allows forcing rizin to continue the analysis
after the end of the function, even if the next chunk of the code wasn't called anywhere, thus
analyzing all the available functions. The latter one allows forcing rizin to continue
the analysis even after unconditional jumps.

In addition to those we can also set `analysis.jmp.indir` to follow the indirect jumps, continuing analysis;
`analysis.pushret` to analyze `push ...; ret` sequence as a jump; `analysis.nopskip` to skip the NOP
sequences at a function beginning.

Analysis limits function size to `analysis.fcn_max_size` option.
The default value just works in most use cases, but it's useful to increase that for example when
dealing with obfuscated code. Beware that some of the basic block
control options may disappear in the future in favor of more automated ways to set those.

### Reference control

The most crucial options that change the analysis results drastically. Sometimes some can be
disabled to save time and memory when analyzing big binaries.

- `analysis.jmp.ref` - to allow references creation for unconditional jumps
- `analysis.jmp.cref` - same, but for conditional jumps
- `analysis.datarefs` - to follow the data references in code
- `analysis.refstr` - search for strings in data references
- `analysis.strings` - search for strings and creating references

Note that strings references control is disabled by default because it increases the analysis time.

### Analysis ranges

There are a few options for this:

- `analysis.limits` - enables the range limits for analysis operations
- `analysis.from` - starting address of the limit range
- `analysis.to` - the corresponding end of the limit range
- `analysis.in` - specify search boundaries for analysis. You can set it to `io.maps`, `bin.sections`, `dbg.maps`
  and many more. For example:
  - To analyze a specific memory map with `analysis.from` and `analysis.to`, set `analysis.in=dbg.maps`.
  - To analyze in the boundaries set by `analysis.from` and `analysis.to`, set `analysis.in=range`.
  - To analyze in the current mapped segment or section, you can put `analysis.in=bin.segment` or
    `analysis.in=bin.section`, respectively.
  - To analyze in the current memory map, specify `analysis.in=dbg.map`.
  - To analyze in the stack or heap, you can set `analysis.in=dbg.stack` or `analysis.in=dbg.heap`.
  - To analyze in the current function or basic block, you can specify `analysis.in=analysis.fcn` or
    `analysis.in=analysis.bb`.

Please see `e analysis.in=?` for the complete list.

### Jump tables

Jump tables are one of the trickiest targets in binary reverse engineering. There are hundreds
of different types, the end result depending on the compiler/linker and LTO stages of optimization.
Thus, Rizin allows toggling the jump tables detection algorithms using the `analysis.jmp.tbl`
option (enabled by default). Eventually, algorithms moved into the default analysis loops once they start to work on
every supported platform/target/test-case.
Two more options can affect the jump tables analysis results too:

- `analysis.jmp.indir` - follow the indirect jumps, some jump tables rely on them
- `analysis.datarefs` - follow the data references, some jump tables use those

### Platform specific controls

There are two common problems when analyzing embedded targets: ARM/Thumb detection and MIPS GP
value. In the case of ARM binaries rizin supports some auto-detection of ARM/Thumb mode switches, but
beware that it uses partial ESIL emulation, thus slowing the analysis process. If you do not
like the results, particular functions' mode can be overridden with `afB` command.

The MIPS GP problem is even trickier. It is basic knowledge that GP value can be different not only
for the whole program but also for some functions. To partially solve that there are options
`analysis.gp` and `analysis.gpfixed`. The first one sets the GP value for the whole program or particular
function. The latter allows to "constantify" the GP value if some code is willing to change its
value, always resetting it if the case. Those are heavily experimental and might be changed in the
future in favor of more automated analysis.

## Visuals

One of the easiest ways to see and check the changes of the analysis commands and variables
is to perform scrolling in a `Vv` special visual mode, allowing functions preview:

![vv](code_analysis_vv.png)

When we want to check how analysis changes affect the result in the case of big functions, we can
use minimap instead, allowing us to see a bigger flow graph on the same screen size. To get into
the minimap mode type `VV` then press `p` twice:

![vv2](code_analysis_vv2.png)

This mode allows you to see the disassembly of each node separately, just navigate between them using the `Tab` key.

## Analysis hints

It is not an uncommon case that analysis results are not perfect even after you tried every single
configuration option. This is where the "analysis hints" rizin mechanism comes in. It allows
to override some basic opcode or meta-information properties, or even to rewrite the whole opcode
string. These commands are located under `ah` namespace:

```
[0x00001090]> ah?
Usage: ah<?>   # Analysis hints
| ahl[j]              # List all analysis hints
| ahl.[j]             # List analysis hints at current seek
| ah- [<size>]        # Delete analysis hints in region starting from current seek
| ah-*                # Delete all analysis hints
| aha <arch>          # Set arch hint
| aha-                # Delete arch hint
| ahb <bits>          # Set bits hint
| ahb-                # Delete bits hint
| ahh                 # Set highlight hint
| ahh-                # Delete highlight hint
| ahc <addr>          # Set jump/call address hint
| ahc-                # Delete jump/call address hint
| ahe <string>        # Set ESIL string hint
| ahe-                # Delete ESIL string hint
| ahd <opcode>        # Set opcode hint
| ahd-                # Delete opcode hint
| ahs <size>          # Set opcode size hint
| ahs-                # Delete opcode size hint
| ahf <addr>          # Set fallback address hint
| ahf-                # Delete fallback address hint
| ahF <size>          # Set stackframe size hint
| ahF-                # Delete stackframe size hint
| ahS <string>        # Set asm syntax hint
| ahS-                # Delete asm syntax hint
| ahp <pointer>       # Set pointer hint
| ahp-                # Delete pointer hint
| ahr <return>        # Set function return value hint
| ahr-                # Delete function return value hint
| ahv <value>         # Set opcode value hint
| ahv-                # Delete opcode value hint
| aho <string>        # Set opcode type hint
| aho-                # Delete opcode type hint
| ahi[-e?]            # Manage immediate operand hints
| aht <struct.member> # Set structure offset hint
| aht-                # Delete structure offset hint
| ahts[j] <offset>    # List all matching structure offsets
```

One of the most common cases is to set a particular numeric base for immediate:

```
[0x000011d9]> ahi??
Usage: ahi[?] <type> [<nword>]   # Set immediate base hint
| ahi <type> [<nword>]     # Set immediate base hint
| ahi <base> # Set numeric <base> (2, 8, 10, 16)
| ahi 10|d   # Set base to signed decimal (10), sign bit should depend on receiver size
| ahi 10u|du # Set base to unsigned decimal (11)
| ahi b      # Set base to binary (2)
| ahi o      # Set base to octal (8)
| ahi h      # Set base to hexadecimal (16)
| ahi i      # Set base to IP address (32)
| ahi p      # Set base to htons(port) (3)
| ahi S      # Set base to syscall (80)
| ahi s      # Set base to string (1)

Set base of the N-th immediate (indexing starts from 0):
| ahi 16 1 # Set base of the 1-st immediate to hexadecimal

[0x000011d9]> pd 2
|           0x000011d9      add   rax, 0x01
|           0x000011dd      mov   rdi, rax
[0x000011d9]> ahi d
[0x000011d9]> pd 2
|           0x000011d9      add   rax, 1
|           0x000011dd      mov   rdi, rax
[0x000011d9]> ahi b
[0x000011d9]> pd 2
|           0x000011d9      add   rax, 1b
|           0x000011dd      mov   rdi, rax
```

It is notable that some analysis stages or commands add the internal analysis hints,
which can be checked with `ahl` command:

```
[0x000011d9]> ahl
 0x000011d9 => immbase=2
```

Sometimes we need to override jump or call address, for example in case of tricky
relocation, which is unknown for Rizin, thus we can change the value manually.
The current analysis information about a particular opcode can be checked with `ao` command.
We can use `ahc` command for performing such a change:

```
[0x000011fe]> pd 2
|           0x000011fe      call  sym.imp.strcpy                       ; char *strcpy(char *dest, const char *src)
|           0x00001203      mov   rdx, qword [var_28h]
[0x000011fe]> ao
address: 0x11fe
opcode: call 0x1040
disasm: call sym.imp.strcpy
pseudo: sym.imp.strcpy ()
mnemonic: call
mask: ff00000000
prefix: 0
id: 71
bytes: e83dfeffff
refptr: 0
size: 5
sign: false
type: call
cycles: 3
esil: 4160,rip,8,rsp,-=,rsp,=[],rip,=
rzil: (seq (set final (- (var rsp) (bv 64 0x8))) (storew 0 (var final) (cast 64 false (bv 64 0x1203))) (set rsp (var final)) (jmp (bv 64 0x1040)))
opex:
  operands:
    - type: "imm"
      value: 4160
      read: true
      nbits: 64
jump: 0x00001040
direction: exec
fail: 0x00001203
family: cpu
[0x000011fe]> ahc 0x5382
[0x000011fe]> pd 2
|           0x000011fe      call  sym.imp.strcpy                       ; char *strcpy(char *dest, const char *src)
|           0x00001203      mov   rdx, qword [var_28h]
[0x000011fe]> ao
address: 0x11fe
opcode: call 0x1040
disasm: call sym.imp.strcpy
pseudo: sym.imp.strcpy ()
mnemonic: call
mask: ff00000000
prefix: 0
id: 71
bytes: e83dfeffff
refptr: 0
size: 5
sign: false
type: call
cycles: 3
esil: 4160,rip,8,rsp,-=,rsp,=[],rip,=
rzil: (seq (set final (- (var rsp) (bv 64 0x8))) (storew 0 (var final) (cast 64 false (bv 64 0x1203))) (set rsp (var final)) (jmp (bv 64 0x1040)))
opex:
  operands:
    - type: "imm"
      value: 4160
      read: true
      nbits: 64
jump: 0x00005382
direction: exec
fail: 0x00001203
family: cpu
[0x000011fe]> ahl
 0x000011fe => jump=0x00005382
```

As you can see, despite the unchanged disassembly view the jump address in opcode was changed
(`jump` option).

If anything of the previously described didn't help, you can simply override shown disassembly with anything you
like:

```
[0x000011d9]> pd 2
|           0x000011d9      add   rax, 1b
|           0x000011dd      mov   rdi, rax
[0x000011d9]> ahd "myopcode bla, foo"
[0x000011d9]> pd 2
|           0x000011d9      myopcode bla, foo
|           0x000011dd      mov   rdi, rax
```
