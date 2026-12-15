## Assembler Search

If you want to search for a certain assembler opcodes, you can use `/a` commands.

The command `/ad/ jmp qword.*rdx` searches for the instructions matching the given regular expression:

```
[0x00000000]> /ad/ jmp qword.*rdx
0x00021ecb   # 3: jmp qword [rdx+0x53]
0x00022217   # 7: jmp qword [rdi+rdx*4-0x68030001]
0x0002267f   # 4: jmp qword [rbx+rdx*1]
0x000226bf   # 7: jmp qword [rsp+rdx*1+0x6dc80000]
0x00022ab7   # 7: jmp qword [rdx+rbp*1+0x5ff80000]
```

The command `/a jmp rax` assembles a string to machine code, and then searches for the resulting bytes:

```
[0x00000000]> /a jmp rax
0x000036b2 2 hit.asm_text.0
0x0000566f 2 hit.asm_text.1
0x000056b0 2 hit.asm_text.2
...
```
