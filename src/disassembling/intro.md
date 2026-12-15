# Disassembling

Disassembling in Rizin is just a way to represent an array of bytes. It is handled as a special print mode within
`p` command.

```
$ rz-asm -L
```

Or from inside Rizin:

```
> e asm.arch=?
```

This was many years before capstone appeared. So Rizin was using udis86 and olly disassemblers,
many gnu (from binutils).

Nowadays, the disassembler support is one of the basic features of Rizin. It now has many options, endianness,
including target architecture flavor and disassembler variants, among other things.

To see the disassembly, use the `pd` command. It accepts a numeric argument to specify how many opcodes
of current block you want to see. Most of the commands in Rizin consider the current block size as the default limit
for data input. If you want to disassemble more bytes, set a new block size using the `b` command.

```
[0x00000000]> b 100    ; set block size to 100
[0x00000000]> pd       ; disassemble 100 bytes
[0x00000000]> pd 3     ; disassemble 3 opcodes
[0x00000000]> pD 30    ; disassemble 30 bytes
```
You can also pass negative numbers as the numeric argument, if you want to disassemble something that lies before
the current offset:

```
[0x00001090]> pd -2
        :   0x00001086      push  0x05
        `=< 0x0000108b      jmp   section..plt
[0x00001090]> pd 2
            ;-- entry0:
            ;-- section..text:
            ;-- _start:
            0x00001090      endbr64                                    ; [11] -r-x section size 421 named .text
            0x00001094      xor   ebp, ebp
```

The `pD` command works like `pd` but accepts the number of input bytes as its argument, instead of the number of opcodes.

You can also get information about the pointer chains using the command `pdp`. This can be helpful while dealing
with ROP chains.

The "pseudo" syntax may be somewhat easier for a human to understand than the default assembler notations.
But it can become annoying if you read lots of code. To play with it:

```
[0x0000118d]> e asm.pseudo=true
[0x0000118d]> pd 3
            0x0000118d      rsp -= 0x40
            0x00001191      dword [rbp-0x34] = edi
            0x00001194      qword [rbp-0x40] = rsi

[0x0000118d]> e asm.pseudo=false
[0x0000118d]> e asm.syntax=intel
[0x0000118d]> pd 3
            0x0000118d      sub   rsp, 0x40
            0x00001191      mov   dword [rbp-0x34], edi
            0x00001194      mov   qword [rbp-0x40], rsi

[0x0000118d]> e asm.syntax=att
[0x0000118d]> pd 3
            0x0000118d      sub   $0x40, %rsp
            0x00001191      movl  %edi, -0x34(%rbp)
            0x00001194      movq  %rsi, -0x40(%rbp)
```

And as always, you can print the disassembly in JSON using `pdj` and get more information about the other associated
commands by running `pd?`:

```
[0x00000000]> pd?
Usage: pd[?]   # Print Disassembly
| pd[jqt] [<n_instrs>]  # Disassemble N instructions (can be negative)
| pda[jq=]              # Disassemble all possible opcodes (byte per byte)
| pdb[jJ]               # Disassemble basic block
| pdC[j] [<n_instrs>]   # Prints the comments found in N instructions
| pde[jqQ] [<n_instrs>] # Disassemble N instructions following execution flow from current PC
| pdf[js]               # Disassemble a function
| pdJ[?] [<n_instrs>]   # Disassemble N instructions as json containing the printed text
| pdk                   # Disassemble all methods of a class
| pdl[j] [<n_instrs>]   # Disassemble N instructions and prints its sizes
| pdp[jq] [<limit>]     # Disassemble instructions and follows pointers to read ropchains
| pdr[j.]               # Disassemble recursively across the function graph
| pdR[jq]               # Disassemble recursively the block size bytes without analyzing functions
| pds[jfb]              # Summarize N bytes or current block or a function (strings, calls, jumps, refs)
| pdg[?]                # Native Ghidra decompiler and Sleigh Disassembler plugin
```
