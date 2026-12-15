# Loops

One of the most common task in automation is looping through something,
there are multiple ways to do this in rizin. You can find all these loops
under `@@?`.

We can loop over flags:

```
@@f:flag-glob
```

For example, we want to see function information with `afi` command:

```
[0x00001189]> afi
offset: 0x00001189
name: main
size: 172
is-pure: false
realsz: 172
stackframe: 72
call-convention: amd64
cyclomatic-cost: 62
cyclomatic-complexity: 2
loops: 0
bits: 64
type: sym
num-bbs: 3
edges: 3
end-bbs: 1
call-refs: 0x00001060 C 0x00001060 C 0x00001070 C 0x00001040 C 0x00001080 C 0x00001050 C 0x00001030 C
data-refs: 0x00002004 0x0000200b
code-xrefs:
noreturn: false
in-degree: 0
out-degree: 7
data-xrefs: 0x000010a8
locals: 7
args: 2
arg int argc @ rdi
arg char **argv @ rsi
var int64_t var_48h @ stack - 0x48
var int32_t var_3ch @ stack - 0x3c
var int64_t var_30h @ stack - 0x30
var int64_t var_28h @ stack - 0x28
var int64_t var_20h @ stack - 0x20
var int64_t var_18h @ stack - 0x18
var int64_t var_10h @ stack - 0x10
```
Now let's say, for example, that we'd like see a particular field from this output for all functions found by analysis.
We can do that with a loop over all function flags (whose names begin with `sym.`):

```
[0x00001189]> afi @@f:sym.* ~name
name: sym._init
name: sym.imp.free
name: sym.imp.strcpy
name: sym.imp.puts
name: sym.imp.strlen
name: sym.imp.malloc
name: sym.imp.strcat
name: entry0
name: sym.deregister_tm_clones
name: sym.register_tm_clones
name: sym.__do_global_dtors_aux
name: entry.init0
name: main
name: sym._fini
```

This command will extract the `name` field from the `afi` output of every flag with a name
matching the glob `sym.*` (the flags can be listed with `fl`; the `fs` command restricts them to a flagspace).

There are other loops, for example one called `@@F` runs your command on every function found by rizin:

```
[0x00001189]> afi @@F ~name
name: entry0
name: sym.deregister_tm_clones
name: sym.register_tm_clones
name: sym.__do_global_dtors_aux
name: entry.init0
name: sym._fini
name: main
name: sym.imp.strlen
name: sym.imp.malloc
name: sym.imp.strcpy
name: sym.imp.strcat
name: sym.imp.puts
name: sym.imp.free
name: sym._init
```

We can also loop over a list of offsets, using the following syntax:

```
@@=1 2 3 ... N
```
For example, say we want to see the opcode information for 2 offsets: the current one, and at current + 2
(the `rzil` and `opex` parts of the output are omitted here):

```
[0x000011ee]> ao @@=$$ $$+2
address: 0x11ee
opcode: jz 0x122e
disasm: jz 0x122e
pseudo: jz 0x122e 
mnemonic: jz
mask: ff00
prefix: 0
id: 324
bytes: 743e
refptr: 0
size: 2
sign: false
type: cjmp
cycles: 2
esil: zf,?{,4654,rip,=,}
...
jump: 0x0000122e
fail: 0x000011f0
cond: eq
family: cpu
address: 0x11f0
opcode: mov rdx, qword [rbp-0x28]
disasm: mov rdx, qword [var_30h]
pseudo: rdx = qword [var_30h]
mnemonic: mov
mask: ffffffff
prefix: 0
id: 436
bytes: 488b55d8
disp: 0xffffffffffffffd8
refptr: 8
size: 4
sign: false
type: mov
cycles: 1
ireg: none
esil: 0x28,rbp,-,[8],rdx,=
...
direction: read
family: cpu
stackop: get
stackptr: 8
```

Note we're using the `$$` variable which evaluates to the current offset. Also note
that `$$+2` is evaluated before looping, so we can use the simple arithmetic expressions.

A third way to loop is by having the offsets be loaded from a file. This file should contain
one offset per line.

```
[0x000011ee]> %v $$ > offsets.txt
[0x000011ee]> %v $$+2 >> offsets.txt
[0x000011ee]> !cat offsets.txt
0x11ee
0x11f0
[0x000011ee]> pi 1 @@.offsets.txt
jz 0x122e
mov rdx, qword [var_30h]
```

If you want to iterate over all instructions of a basic block, you can do:

```
[0x00001189]> pi 1 @@i
push rbp
mov rbp, rsp
sub rsp, 0x40
mov dword [var_3ch], edi
mov qword [var_48h], rsi
lea rax, qword str.Hello
mov qword [var_30h], rax
lea rax, qword str.world
mov qword [var_28h], rax
mov rax, qword [var_30h]
mov rdi, rax
call sym.imp.strlen
mov qword [var_20h], rax
mov rax, qword [var_28h]
mov rdi, rax
call sym.imp.strlen
mov qword [var_18h], rax
mov rdx, qword [var_20h]
mov rax, qword [var_18h]
add rax, rdx
add rax, 0x01
mov rdi, rax
call sym.imp.malloc
mov qword [var_10h], rax
cmp qword [var_10h], 0x00
jz 0x122e
```

In this example the command `pi 1` runs over all the instructions in the current basic block.

If you want to iterate over all instructions of all basic blocks of the current function, you can do:
```
[0x00001189]> pi 1 @@i @@b
push rbp
mov rbp, rsp
sub rsp, 0x40
mov dword [var_3ch], edi
mov qword [var_48h], rsi
lea rax, qword str.Hello
mov qword [var_30h], rax
lea rax, qword str.world
[... cut for example ...]
mov rax, qword [var_10h]
mov rdi, rax
call sym.imp.puts
mov rax, qword [var_10h]
mov rdi, rax
call sym.imp.free
mov eax, 0x00
leave
ret
```

Or if you want to make the split between basic blocks clearer:

```
[0x00001189]> (_;pi 1 @@i; echo)() @@b
push rbp
mov rbp, rsp
sub rsp, 0x40
mov dword [var_3ch], edi
mov qword [var_48h], rsi
lea rax, qword str.Hello
[... cut for example ...]
mov qword [var_10h], rax
cmp qword [var_10h], 0x00
jz 0x122e

mov rdx, qword [var_30h]
mov rax, qword [var_10h]
mov rsi, rdx
mov rdi, rax
call sym.imp.strcpy
[... cut for example ...]
mov rax, qword [var_10h]
mov rdi, rax
call sym.imp.free

mov eax, 0x00
leave
ret
```
