# Types

Rizin supports C-syntax data type definitions. Most of the related commands are located in `t` namespace:

```
[0x00001090]> t?
Usage: t[?]   # Types, noreturn, signatures, C parser and more
| t[jl] [<type>] # List all types / Show type information
| t- <type>      # Remove the type
| t-*            # Remove all types
| tc[dc]         # List loaded types in C format
| td[f]          # Define types from a C definition or a pf format string
| te[jbcdf]      # List loaded enums
| tf[j-c?]       # List loaded functions definitions
| tn[j-?]        # Manage noreturn function attributes and marks
| to[es]         # Open C header file and load types from it
| tp[jvx]        # Print formatted type casted to the address
| tr <old> <new> # Rename a type and update every type and function type that references it
| ts[jlcd]       # List loaded structures
| tt[jc]         # List loaded typedefs
| tu[jlcd]       # List loaded unions
| tx[jfgl]       # Type xrefs
| tk[ls]         # Manage the typeclasses of types
```

Note that the basic (atomic) types are not those from the C standard -
not `char`, `_Bool`, or `short`. Because those types can be different
from one platform to another, Rizin uses `definite` types like as
`int8_t` or `uint64_t` and will convert `int` to `int32_t` or `int64_t`
depending on the binary or debuggee platform/compiler.

Basic types can be listed using the `t` command. For structured types, you 
can use `ts`, `tu`, or `te` for structs, unions, and enums, respectively:

```
[0x00001090]> t
FILE
_Bool
__div_t
__idtype
__imaxdiv_t
__ldiv_t
__lldiv_t
__siginfo_t
__sigset_t
_fd_set
access_perm
bin16_t
...
```

### Loading types

There are three easy ways to define or load a new type:
* Passing a string to the `td` command
* Passing a C header file with the `to <filename>` command (an SDB file can be loaded with `tos <filename>`)
* Editing an already defined type with your defined `cfg.editor` by calling the `toe <type>` command

```
[0x00001090]> td "struct foo {char* a; int b;}"
[0x00001090]> cat s3.h
struct S1 {
    int x[3];
    int y[4];
    int z;
};
[0x00001090]> to s3.h
[0x00001090]> ts~foo,S1
S1
foo
```

Also, note there is a config option to specify include directories for types parsing

```
[0x00000000]> el~dir.type
dir.types: Default path to look for cparse type files
[0x00000000]> e dir.types
/usr/include
```

### Printing types

Notice below we have used `ts` command, which basically converts the C type 
description into the sequence of `pf` commands. See more about 
[print format](../basic_commands/print_modes.md).

The `tp` command uses the `pf` string to print all the members of type at the current offset/given address:

```
[0x00002004]> ts foo
pf "zd4 a b"
[0x00002004]> tp foo
0x00002004 : a = "Hello "
0x0000200b : b = 1819438967 [LE]
[0x00002004]> tp foo 0x200b
0x0000200b : a = "world!"
0x00002012 : b = 453050368 [LE]
[0x00002004]> tpx foo 41414141414141414141420010000000
0x00002004 : a = "AAAAAAAAAAB"
0x00002010 : b = 16 [LE]
```

### Linking Types

The `tp` command only performs a temporary cast. We can use the `avga` command to 
define a global variable of a specified type, which is linked to an address.

```
[0x00001090]> avga struct_1 S1 @ 0x10a0
[0x00001090]> avgl
global struct S1 struct_1 @ 0x10a0
```

Moreover, the link will be shown in the disassembly output or visual mode:

```
[0x00001090]> pd 12
            ;-- entry0:
            ;-- section..text:
            ;-- _start:
            0x00001090      endbr64                                    ; [11] -r-x section size 421 named .text
            0x00001094      xor   ebp, ebp
            0x00001096      mov   r9, rdx
            0x00001099      pop   rsi
            0x0000109a      mov   rdx, rsp
            0x0000109d  ~   and   rsp, 0xfffffffffffffff0
(S1 struct_1)
0x000010a0 : x = [ 1163153648, -919486415, -633500344 ] [LE]
0x000010ac : y = [ -16777216, 3083029, 778499072, 8658703 ] [LE]
0x000010bc : z = 0 [LE]
            ;-- deregister_tm_clones:
            0x000010c0      lea   rdi, qword obj.completed.0           ; obj.__TMC_END
                                                                       ; 0x4040
            0x000010c7      lea   rax, qword obj.completed.0           ; obj.__TMC_END
                                                                       ; 0x4040
            0x000010ce      cmp   rax, rdi
            0x000010d1      jz    0x10e8
            0x000010d3      mov   rax, qword [reloc._ITM_deregisterTMCloneTable] ; [0x3fc8:8]=0x4088 reloc.target._ITM_deregisterTMCloneTable
```

Once the struct is linked, Rizin tries to propagate structure offset in the function at the current 
offset, to run this analysis on the whole program or at any targeted functions after all structs are 
linked you have `aat` command:

```
[0x00000000]> aat?
Usage: aat [<func_name>]   # Analyze all/given function to convert immediate to linked structure offsets
```

Note sometimes the emulation may not be accurate, for example as below:

````
|0x000006da  push rbp
|0x000006db  mov rbp, rsp
|0x000006de  sub rsp, 0x10
|0x000006e2  mov edi, 0x20               ; "@"
|0x000006e7  call sym.imp.malloc         ;  void *malloc(size_t size)
|0x000006ec  mov qword [var_8h], rax
|0x000006f0  mov rax, qword [var_8h]

````

The return value of `malloc` may differ between two emulations, so you have to set the hint for return 
value manually using `ahr` command, so run `aat` command after setting up the return value hint.

```
[0x000006da]> ahr?
Usage: ahr <return>   # Set function return value hint
```

### Structure Immediates

There is one more important aspect of using types in rizin - using `aht` you
can change the immediate in the opcode to the structure offset.
Let's see a simple example of [R]SI-relative addressing

```
[0x00000000]> pd 1
            0x00000000      mov   rax, qword [rsi+0x08]
```
Here `8` - is some offset in the memory, where `rsi` probably holds
some structure pointer. Imagine that we have the following structures
```

[0x00000000]> td "struct ms { char b[8]; int member1; int member2; };"
[0x00000000]> td "struct ms1 { uint64_t a; int member1; };"
[0x00000000]> td "struct ms2 { uint16_t a; int64_t b; int member1; };"
```
Now we need to set the proper structure member offset instead of `8` in this instruction.
At first, we need to list available types matching this offset:

```
[0x00000000]> ahts 8~ms
ms.member1
ms1.member1
```

Note, that `ms2` is not listed, because it has no members with offset `8` (the `~ms` filter only hides the
matching members of the other types that are loaded by default, like the libc ones).
After listing available options we can link it to the chosen offset at
the current address:

```
[0x00000000]> aht ms1.member1
[0x00000000]> pd 1
            0x00000000      mov   rax, qword [rsi+ms1.member1]
```

### Managing enums

* Printing all fields in enum using `te` command

```
[0x00001090]> td "enum Foo {COW=1,BAR=2};"
[0x00001090]> te Foo
COW = 0x1
BAR = 0x2
```

* Finding matching enum member for given bitfield and vice-versa

```
[0x00001090]> te Foo 0x1
COW
[0x00001090]> teb Foo COW
0x1
```

## Golang Runtime Types

Rizin includes definitions for standard Go runtime types such as `stringStruct` (with the `string` typedef), `slice`, `eface`, `iface`, and `hmap`, along with `runtime.*`-prefixed aliases (`runtime.stringStruct`, `runtime.slice`, `runtime.eface`, `runtime.iface`, `runtime.hmap`).
During `aaa` (for `bin.lang=go`) or `aalg` on binaries with a valid `gopclntab`, Rizin automatically loads the appropriate pointer-width type database (`types-golang-64` or `types-golang-32`).

You can print these types using the `t` (types) and `tc` commands once they are loaded:
```rz
[0x00000000]> tc stringStruct
struct stringStruct {
	char *str;
	size_t len;
};
```
