## Assembler

Assembling is the action to take a computer instruction in human-readable form (using mnemonics) and convert that
into a bunch of bytes that can be executed by a machine.

In Rizin, the assembler and disassembler logic is implemented in the rz_asm_* API, and can be used with
the pa and pad commands from the commandline as well as using `rz-asm`.

Rz-asm can be used to quickly copy-paste hexpairs that represent a given machine instruction.
The following line is assembling this mov instruction for x86/32.

```
$ rz-asm -a x86 -b 32 'mov eax, 33'
b821000000
```

Apart from the specifying the input as an argument, you can also pipe it to rz-asm:

```
$ echo 'push eax;nop;nop' | rz-asm -f -
509090
```

As you have seen, rz-asm can assemble one or many instructions. In line by separating them with a semicolon `;`,
but can also read that from a file, using generic nasm/gas/.. syntax and directives. You can check the rz-asm manpage
for more details on this.

The `pa` and `pad` are a subcommands of print, what means they will only print assembly or disassembly.
In case you want to actually write the instruction it is required to use `wa` or `wx` commands with
the assembly string or bytes appended.

The assembler understands the input languages of the plugins that have an `a` in the first column of the `rz-asm -L`
output, for example `x86` (Intel and AT&T variants), `arm`, `mips`, `java` or `wasm`. For Intel syntax,
rz-asm tries to mimic NASM or GAS.

There are several examples in the rz-asm source code directory. Consult them to understand how you can assemble
a raw binary file from a rz-asm description.

Let's create an assembly file called `selfstop.rzasm`:

```asm
;
; Self-Stop shellcode written in rz-asm for x86
;
; --pancake
;

.arch x86
.equ base 0x8048000
.org 0x8048000  ; the offset where we inject the 5 byte jmp

selfstop:
  push 0x8048000
  pusha
  mov eax, 20
  int 0x80

  mov ebx, eax
  mov ecx, 19
  mov eax, 37
  int 0x80
  popa
  ret
;
; The call injection
;

  ret
```

Now we can assemble it in place:

```
[0x00000000]> e asm.bits=32
[0x00000000]> wx `!rz-asm -f a.rzasm`
[0x00000000]> pd 11
            0x00000000      push  0x8048000
            0x00000005      pushad
            0x00000006      mov   eax, 0x14                            ; 20
            0x0000000b      int   0x80
            0x0000000d      mov   ebx, eax
            0x0000000f      mov   ecx, 0x13                            ; 19
            0x00000014      mov   eax, 0x25                            ; '%' ; 37
            0x00000019      int   0x80
            0x0000001b      popad
            0x0000001c      ret
            0x0000001d      ret
```

### Visual mode

Assembling also is accessible in Rizin visual mode through pressing `A` key to insert the assembly in
the current offset.

The cool thing of writing assembly using the visual assembler interface that the changes are done in memory until
you press enter.

So you can check the size of the code and which instructions is overlapping before committing the changes.

