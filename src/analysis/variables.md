# Managing variables

Rizin allows managing local variables, no matter their location, stack or registers.
The variables' auto analysis is enabled by default but can be disabled with `analysis.vars`
configuration option.

The main variables commands are located in `afv` namespace:

```
[0x00001090]> afv?
Usage: afv<?>   # Manipulate arguments/variables in a function
| afvl[jlt]                # List all variables and arguments of the current function
| afv=[j]                  # List function variables and arguments with disasm refs
| afv- <varname|*>         # Remove all variables/arguments or just the specified one
| afva                     # Analyze function arguments/locals
| afvd [<varname>]         # Display the value of arguments/variables
| afvf[j]                  # Show BP relative stackframe variables
| afvn <new_name> [<old_name>] # Rename argument/variable in current function
| afvR[j] [<varname>]      # List addresses where vars are accessed (READ)
| afvW[j] [<varname>]      # List addresses where vars are accessed (WRITE)
| afvt <varname> <type>    # Change type for given argument/local
| afvc[js-]                # Read/change value constraints of arguments/locals
| afvx[jav]                # Show argument/variable xrefs in a function
| afvs[j-gs?]              # Manipulate stack-based arguments/locals
| afvr[j-gs?]              # Manipulate register-based arguments/locals
```

`afvr` and `afvs` commands are uniform but allow manipulation of
register-based arguments and variables, and SP-based arguments and variables respectively.
If we check the help for `afvr` we will get the way two others commands works too:

```
[0x00001090]> afvr?
Usage: afvr[j-gs?]   # Manipulate register-based arguments/locals
| afvr[j] [<reg> <name> [<type>]] # List register-based arguments and locals / Define a new one
| afvr- <varname>            # Delete register-based argument/local with the given name
| afvr-*                     # Delete all register-based arguments/locals
| afvrg <reg> <addr>         # Define register-based arguments and locals get references
| afvrs <reg> <addr>         # Define register-based arguments and locals set references
```

Like many other things variables detection is performed by Rizin automatically, but results
can be changed with those arguments/variables control commands. This kind of analysis
relies heavily on preloaded function prototypes and the calling-convention, thus loading symbols
can improve it. Moreover, after changing something we can rerun variables analysis with
`afva` command. Quite often variables analysis is accompanied by
[types analysis](types.md), see `aft` command.

The most important aspect of reverse engineering - naming things. Of course, you can rename
a variable too, affecting all places it was referenced. This can be achieved with `afvn` for
_any_ type of argument or variable. Or you can simply remove the variable or argument with
`afv-` command.

As mentioned before the analysis loop relies heavily on types information while performing
variables analysis stages. Let's see all variables that found by Rizin:

```
[0x00001189]> afvs
var int64_t var_48h @ stack - 0x48
var int32_t var_3ch @ stack - 0x3c
var int64_t var_30h @ stack - 0x30
var int64_t var_28h @ stack - 0x28
var int64_t var_20h @ stack - 0x20
var int64_t var_18h @ stack - 0x18
var int64_t var_10h @ stack - 0x10
```

`unknown_t` is the "undefined" default type shown for a variable whose exact type can't be inferred (for example
when no type information is loaded). Thus comes very
important command - `afvt`, which allows you to change the type of variable:

```
[0x00001189]> afvt var_48h const char *
[0x00001189]> afvs
var const char *var_48h @ stack - 0x48
var int32_t var_3ch @ stack - 0x3c
var int64_t var_30h @ stack - 0x30
var int64_t var_28h @ stack - 0x28
var int64_t var_20h @ stack - 0x20
var int64_t var_18h @ stack - 0x18
var int64_t var_10h @ stack - 0x10
```

Less commonly used feature, which is still under heavy development - distinction between
variables being read and written. You can list those being read with `afvR` command and those
being written with `afvW` command. Both commands provide a list of the places those operations
are performed:

```
[0x00001189]> afvR
   var_3ch
   var_48h
   var_30h  0x11ae,0x11f0
   var_28h  0x11be,0x1203
   var_20h  0x11ce
   var_18h  0x11d2
   var_10h  0x11e9,0x11f4,0x1207,0x1216,0x1222
      argc  0x1191
      argv  0x1194
[0x00001189]> afvW
   var_3ch  0x1191
   var_48h  0x1194
   var_30h  0x119f
   var_28h  0x11aa
   var_20h  0x11ba
   var_18h  0x11ca
   var_10h  0x11e5
      argc
      argv
```

## Type inference

The type inference for local variables and arguments is well integrated with the command `aft`.

Let's see an example of this with a simple
[hello_world](https://github.com/rizinorg/book/tree/master/examples/hello_world) binary:

```
[0x00001090]> aa
[x] Analyze all flags starting with sym. and entry0 (aa)

[0x00001090]> s main

[0x00001189]> pdf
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

After applying `aft`:

```
[0x00001189]> aeim
[0x00001189]> aft
[0x00001189]> pdf
            ; DATA XREF from entry0 @ 0x10a8
            ;-- rip:
/ int main(int argc @ rdi, char **argv @ rsi, char **envp);
|           ; var char **var_48h @ stack - 0x48
|           ; var int var_3ch @ stack - 0x3c
|           ; var const char *src @ stack - 0x30
|           ; var const char *s2 @ stack - 0x28
|           ; var size_t var_20h @ stack - 0x20
|           ; var size_t size @ stack - 0x18
|           ; var char *dest @ stack - 0x10
|           0x00001189      push  rbp
|           0x0000118a      mov   rbp, rsp
|           0x0000118d      sub   rsp, 0x40
|           0x00001191      mov   dword [var_3ch], edi                 ; argc
|           0x00001194      mov   qword [var_48h], rsi                 ; argv
|           0x00001198      lea   rax, qword str.Hello                 ; 0x2004 ; "Hello "
|           0x0000119f      mov   qword [src], rax
|           0x000011a3      lea   rax, qword str.world                 ; 0x200b ; "world!"
|           0x000011aa      mov   qword [s2], rax
|           0x000011ae      mov   rax, qword [src]
|           0x000011b2      mov   rdi, rax                             ; const char *s
|           0x000011b5      call  sym.imp.strlen                       ; size_t strlen(const char *s)
|           0x000011ba      mov   qword [var_20h], rax
|           0x000011be      mov   rax, qword [s2]
|           0x000011c2      mov   rdi, rax                             ; const char *s
|           0x000011c5      call  sym.imp.strlen                       ; size_t strlen(const char *s)
|           0x000011ca      mov   qword [size], rax
|           0x000011ce      mov   rdx, qword [var_20h]
|           0x000011d2      mov   rax, qword [size]
|           0x000011d6      add   rax, rdx
|           0x000011d9      add   rax, 0x01
|           0x000011dd      mov   rdi, rax                             ; size_t size
|           0x000011e0      call  sym.imp.malloc                       ; void *malloc(size_t size)
|           0x000011e5      mov   qword [dest], rax
|           0x000011e9      cmp   qword [dest], 0x00
|       ,=< 0x000011ee      jz    0x122e
|       |   0x000011f0      mov   rdx, qword [src]
|       |   0x000011f4      mov   rax, qword [dest]
|       |   0x000011f8      mov   rsi, rdx                             ; const char *src
|       |   0x000011fb      mov   rdi, rax                             ; char *dest
|       |   0x000011fe      call  sym.imp.strcpy                       ; char *strcpy(char *dest, const char *src)
|       |   0x00001203      mov   rdx, qword [s2]
|       |   0x00001207      mov   rax, qword [dest]
|       |   0x0000120b      mov   rsi, rdx                             ; const char *s2
|       |   0x0000120e      mov   rdi, rax                             ; char *s1
|       |   0x00001211      call  sym.imp.strcat                       ; char *strcat(char *s1, const char *s2)
|       |   0x00001216      mov   rax, qword [dest]
|       |   0x0000121a      mov   rdi, rax                             ; const char *s
|       |   0x0000121d      call  sym.imp.puts                         ; int puts(const char *s)
|       |   0x00001222      mov   rax, qword [dest]
|       |   0x00001226      mov   rdi, rax                             ; void *ptr
|       |   0x00001229      call  sym.imp.free                         ; void free(void *ptr)
|       `-> 0x0000122e      mov   eax, 0x00
|           0x00001233      leave
\           0x00001234      ret
```

It also extracts type information from format strings like `printf ("fmt : %s , %u , %d", ...)`,
the format specifications are extracted from `spec.sdb` (see `librz/arch/types/` in the Rizin sources)

You could create a new profile for specifying a set of format chars depending on different libraries/operating
systems/programming languages like this:

```
win=spec
spec.win.u32=unsigned int
```

Then change your default specification to a newly created one using this config variable `e analysis.types.spec=win`

For more information about primitive and user-defined types support in Rizin refer to [types](types.md) chapter.
