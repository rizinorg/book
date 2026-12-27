# Macros

Rizin allows to write simple macros via command `(`; A macro is essentially a pre-recorded set of instructions that automates tasks.

```
[0x00000000]> (?
Usage: ([-?]   # Manage scripting macros
| ([?]                     # List all defined macros
| (-<macro-name>           # Remove a defined macro named <macro-name>
| (<macro-name> [<macro-arg0> <macro-arg1> ...][; <cmds>])[([<macro-call-arg0> <macro-call-arg1> ...])] # Add a new macro <macro-name>
| (<macro-name> [<macro-arg0> <macro-arg1> ...][; <cmds>])[([<macro-call-arg0> <macro-call-arg1> ...])] # Define a macro <macro-name> and call it with the arguments <macro-call-args>
| .(<macro-name> [<macro-call-arg0> <macro-call-arg1> ...]) # Call macro <macro-name> with the arguments <macro-call-args>
| ..(<macro-name> [<macro-call-arg0> <macro-call-arg1> ...]) # Call macro <macro-name> multiple times with the arguments <macro-call-args>
Examples:
| (                     # List defined macros
| (foo; echo Disassemble 10 bytes at 0x10000; pd 10 @ 0x10000) # Define a new macro 'foo', which executes `?` followed by `pd` when called.
| (foo a b; echo Disassemble ${a} bytes at ${b}; pd ${a} @ ${b}) # Define a new macro 'foo' with two arguments. ${a}/${b} are replaced before execution.
| (-foo                 # Remove previously defined macro named 'foo'
```

Example of macro usage named `qwe`:

```
[0x00001198]> (qwe; pd 4; ao)
```

This will define a macro called `qwe` which runs sequentially first `pd 4` then `ao`.
Calling the macro using syntax `.(macro)` is simple:

```
[0x00001198]> (qwe; pd 4; ao)
[0x00001198]> .(qwe)
|           0x00001198      lea   rax, qword str.Hello                 ; 0x2004 ; "Hello "
|           0x0000119f      mov   qword [var_30h], rax
|           0x000011a3      lea   rax, qword str.world                 ; 0x200b ; "world!"
|           0x000011aa      mov   qword [var_28h], rax
address: 0x1198
opcode: lea rax, qword [rip+0xe65]
disasm: lea rax, qword str.Hello
pseudo: rax = qword str.Hello
mnemonic: lea
mask: ff000000000000
prefix: 0
id: 396
bytes: 488d05650e0000
ptr: 0x00002004
disp: 0x00000e65
refptr: 8
size: 7
sign: false
type: lea
cycles: 1
esil: 0xe65,rip,+,rax,=
rzil: (set rax (cast 64 false (+ (bv 64 0x119f) (bv 64 0xe65))))
opex:
  operands:
    - type: "reg"
      value: "rax"
      write: true
      nbits: 64
    - type: "mem"
      segment: "ds"
      base: "rip"
      scale: 0
      disp: 3685
      nbits: 64
  rex: true
  disp: 3685
direction: ref
family: cpu
```

To list available macros simply call `(`:

```
[0x00001198]> (
(qwe; pd 4; ao)
```

And if you want to remove some macro, just add `-` before the name:

```
[0x00001198]> (-qwe
[0x00001198]> (
```

Moreover, it's possible to create a macro that takes arguments, which comes in handy in some
simple scripting situations. To create a macro that takes arguments you simply add them to macro definition.

```
[0x00001090]> s entry0
[0x00001090]> (foo x y; pd ${x}; sd +${y})
[0x00001090]> .(foo 5 6)
            ;-- section..text:
            ;-- _start:
/ entry0(int64_t arg3 @ rdx);
|           0x00001090      endbr64                                    ; [11] -r-x section size 421 named .text
|           0x00001094      xor   ebp, ebp
|           0x00001096      mov   r9, rdx                              ; arg3
|           0x00001099      pop   rsi
|           0x0000109a      mov   rdx, rsp
[0x00001096]>
```

To run a macro multiple times with different arguments, a convenient way is to use `..(`:

```
[0x00001090]> s entry0
[0x00001090]> ..(foo 3 5 2 4)
            ;-- section..text:
            ;-- _start:
/ entry0();
|           ; var int64_t arg3 @ rdx
|           0x00001090      endbr64                                    ; [11] -r-x section size 421 named .text
|           0x00001094      xor   ebp, ebp
|           0x00001096      mov   r9, rdx                              ; arg3
|           0x00001095      in    eax, dx
|           0x00001096      mov   r9, rdx                              ; arg3
[0x00001099]>
```

# Aliases

Rizin also offers aliases which might help you save time by quickly executing your most used commands; they are under the command `$?`.

```
[0x00000000]> $?
Usage: $[*?]   # Alias commands and strings
| $[alias[=cmd] [args...]] # List all defined aliases / Define alias (see %$? for help on $variables)
| $*                     # List all the aliases as rizin commands in base64
| $**                    # Same as above, but using plain text
Detailed help for $[alias[=cmd] [args...]] is provided by $??.
```

The general usage of the feature is: `$alias=cmd`

```
[0x00001198]> $disas=pdf
```

The above command will create an alias `disas` for `pdf`. The following command prints the disassembly
of a function (here `sym._fini`).

```
[0x00001198]> $disas @ sym._fini
            ;-- section..fini:
/ sym._fini();
|           0x00001238      endbr64                                    ; [12] -r-x section size 13 named .fini
|           0x0000123c      sub   rsp, 0x08
|           0x00001240      add   rsp, 0x08
\           0x00001244      ret
```

Apart from commands, you can also alias a text to be printed, when called.

```
[0x00001198]> $my_alias=$test input
[0x00001198]> $my_alias
test input
```

To undefine alias, use `$alias=`:
```
[0x00001198]> $pmore='b 64;px'
[0x00001198]> $
$pmore
[0x00001198]> $pmore=
[0x00001198]> $
```

A single `$` in the above will list all defined aliases. It's also possible to list the aliases together with their
commands, using `$**` (or `$*` for the same list with base64 encoded commands):

```
[0x00001198]> $pmore='b 64;px'
[0x00001198]> $**
$pmore=b 64;px
```

Can we create an alias contains alias? The answer is yes:

```
[0x00001198]> $pStart='s 0x0;$pmore'
[0x00001198]> $pStart
- offset -   0 1  2 3  4 5  6 7  8 9  A B  C D  E F  0123456789ABCDEF
0x00000000  7f45 4c46 0201 0100 0000 0000 0000 0000  .ELF............
0x00000010  0300 3e00 0100 0000 9010 0000 0000 0000  ..>.............
0x00000020  4000 0000 0000 0000 a037 0000 0000 0000  @........7......
0x00000030  0000 0000 4000 3800 0f00 4000 1f00 1e00  ....@.8...@.....
```
