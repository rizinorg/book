## Scripting

Rizin provides a wide set of a features to automate boring work.
It ranges from the simple sequencing of the commands to the calling
scripts/another programs via IPC (Inter-Process Communication), called rz-pipe.

As mentioned a few times before there is an ability to sequence commands
using `;` semicolon operator.

```
[0x00001198]> pd 1 ; ao 1
|           0x00001198      lea   rax, qword str.Hello                 ; 0x2004 ; "Hello "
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
[0x00001198]>
```

It simply runs the second command after finishing the first one, like in a shell.

The second important way to sequence the commands is with a simple pipe `|`

```
ao|grep address
```

Note, the `|` pipe only can pipe output of rizin commands to external (shell)
commands, like system programs or builtin shell commands.

There is a similar way to sequence rizin commands, using the backtick operator `` `command` ``. The quoted part will
undergo command substitution and the output will be used as an argument of the command line.

For example, we want to see a few bytes of the memory at the address referred to
by the 'lea rax, [addr]' instruction. We can do that without jumping to it, using
a sequence of commands:

```
[0x00001198]> pd 1
|           0x00001198      lea   rax, qword str.Hello                 ; 0x2004 ; "Hello "
[0x00001198]> ao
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
[0x00001198]> ao~ptr[1]
0x00002004
8
[0x00001198]> px 10 @ `ao~ptr[1]`
- offset -   0 1  2 3  4 5  6 7  8 9  A B  C D  E F  0123456789ABCDEF
0x00002004  4865 6c6c 6f20 0077 6f72                 Hello .wor
```

And of course it's possible to redirect the output of a rizin command into a file, using the `>` and `>>`
commands

```
[0x00001198]> px 10 @ `ao~ptr[1]` > example.txt
[0x00001198]> px 10 @ `ao~ptr[1]` >> example.txt
```

The `%$?` command describes several helpful variables you can use to do similar actions even more
easily, like the `$v` "immediate value" variable, or the `$m` opcode memory reference variable.
