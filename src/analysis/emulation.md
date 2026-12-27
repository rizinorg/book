# Emulation

One of the most important things to remember in reverse engineering is
the core difference between static analysis and dynamic analysis. As many already
know, static analysis suffers from the path explosion problem, which is impossible
to solve even in the most basic way without at least a partial emulation.

Thus, many professional reverse engineering tools use code emulation while
performing an analysis of binary code, and Rizin is no different here.

For partial emulation (or imprecise full emulation) Rizin uses its own [RzIL intermediate language](../disassembling/rzil.md), designed
to replace current [ESIL](../disassembling/esil.md).

Rizin supports this kind of partial emulation for all platforms that
implement ESIL uplifting (x86/x86_64, ARM, arm64, MIPS, PowerPC, SPARC, AVR, 8051, Game Boy, ...).

One of the most common usages of such emulation is to calculate
indirect jumps and conditional jumps.

To see the ESIL representation of the program one can use the `ao` command or enable the `asm.esil` configuration
variable, to check if the program uplifted correctly, and to grasp how ESIL works:

```
[0x000010c0]> pdf
            ; CALL XREF from sym.__do_global_dtors_aux @ 0x1158
/ sym.deregister_tm_clones();
|           0x000010c0      lea   rdi, qword obj.completed.0           ; obj.__TMC_END
|                                                                      ; 0x4040
|           0x000010c7      lea   rax, qword obj.completed.0           ; obj.__TMC_END
|                                                                      ; 0x4040
|           0x000010ce      cmp   rax, rdi
|       ,=< 0x000010d1      jz    0x10e8
|       |   0x000010d3      mov   rax, qword [reloc._ITM_deregisterTMCloneTable] ; [0x3fc8:8]=0x4088 reloc.target._ITM_deregisterTMCloneTable
|       |   0x000010da      test  rax, rax
|      ,==< 0x000010dd      jz    0x10e8
|      ||   0x000010df      jmp   rax
..
\      ``-> 0x000010e8      ret
[0x000010c0]> e asm.esil=true
[0x000010c0]> pdf
            ; CALL XREF from sym.__do_global_dtors_aux @ 0x1158
/ sym.deregister_tm_clones();
|           0x000010c0      0x2f79,rip,+,rdi,=                         ; obj.__TMC_END
|                                                                      ; 0x4040
|           0x000010c7      0x2f72,rip,+,rax,=                         ; obj.__TMC_END
|                                                                      ; 0x4040
|           0x000010ce      rdi,rax,==,$z,zf,:=,64,$b,cf,:=,$p,pf,:=,63,$s,sf,:=,rdi,0x8000000000000000,-,!,63,$o,^,of,:=,3,$b,af,:=
|       ,=< 0x000010d1      zf,?{,4328,rip,=,}
|       |   0x000010d3      0x2eee,rip,+,[8],rax,=                     ; reloc._ITM_deregisterTMCloneTable
|       |                                                              ; [0x3fc8:8]=0x4088 reloc.target._ITM_deregisterTMCloneTable
|       |   0x000010da      0,rax,rax,&,==,$z,zf,:=,$p,pf,:=,63,$s,sf,:=,0,cf,:=,0,of,:=
|      ,==< 0x000010dd      zf,?{,4328,rip,=,}
|      ||   0x000010df      rax,rip,=
..
\      ``-> 0x000010e8      rsp,[8],rip,=,8,rsp,+=
```

To manually setup the ESIL imprecise emulation you need to run this command sequence:

- `aei` to initialize ESIL VM
- `aeim` to initialize ESIL VM memory (stack)
- `aeip` to set the initial ESIL VM IP (instruction pointer)
- a sequence of `ar <register>=<value>` commands to set the initial register values.

While performing emulation, please remember, that ESIL VM cannot emulate external calls
or system calls, along with SIMD instructions. Thus, the most common scenario is to
emulate only a small chunk of the code, like encryption/decryption, unpacking or
calculating something.

After we successfully set up the ESIL VM we can interact with it like with a usual debugging mode.
The commands interface for ESIL VM is almost identical to the debugging one:

- `aes` to step (or `s` key in visual mode)
- `aeso` to step over the function calls
- `aesu <address>` to step until some specified address
- `aesue <ESIL expression>` to step until some specified ESIL expression met
- `aec` to continue until an exception (or break with Ctrl-C), this one is rarely used though, due to the omnipresence of external calls

In visual mode, all the debugging hotkeys will work also in ESIL emulation mode.

Along with usual emulation, there is a possibility to record and replay mode:

- `aets+` to start a new ESIL R&R (trace) session
- `aets-` to stop the current ESIL R&R session
- `aesb` to step back in the current ESIL R&R session

More about this operation mode you can read in [Reverse Debugging](../debugger/revdebug.md) chapter.

## Emulation in analysis loop

Apart from the manual emulation mode, it can be used automatically in the analysis loop.
For example, the `aaaa` command performs the ESIL emulation stage along with others.
To disable or enable its usage you can use `analysis.esil` configuration variable.
There is one more important option, though setting it might be quite dangerous,
especially in the case of malware - `emu.write` which allows ESIL VM to modify memory.
Sometimes it is required though, especially in the process of deobfuscating or unpacking code.

To show the process of emulation you can set `asm.emu` variable, which will show calculated
register and memory values in disassembly comments:

```
[0x000010c0]> e asm.emu=true
[0x000010c0]> pdf
            ; CALL XREF from sym.__do_global_dtors_aux @ 0x1158
/ sym.deregister_tm_clones();
|           0x000010c0      lea   rdi, qword obj.completed.0           ; obj.__TMC_END
|                                                                      ; 0x4040 ; rdi=0x4040 -> 0x464c457f
|           0x000010c7      lea   rax, qword obj.completed.0           ; obj.__TMC_END
|                                                                      ; 0x4040 ; rax=0x4040 -> 0x464c457f
|           0x000010ce      cmp   rax, rdi                             ; zf=0x1 -> 0x2464c45 ; cf=0x0 ; pf=0x1 -> 0x2464c45 ; sf=0x0 ; of=0x0 ; af=0x0
|       ,=< 0x000010d1      jz    0x10e8                               ; rip=0x10e8 -> 0x801f0fc3 ; likely
|       |   0x000010d3      mov   rax, qword [reloc._ITM_deregisterTMCloneTable] ; [0x3fc8:8]=0x4088 reloc.target._ITM_deregisterTMCloneTable ; rax=0x4088 -> 0x464c457f reloc.target._ITM_deregisterTMCloneTable
|       |   0x000010da      test  rax, rax                             ; zf=0x0 ; pf=0x1 -> 0x2464c45 ; sf=0x0 ; cf=0x0 ; of=0x0
|      ,==< 0x000010dd      jz    0x10e8                               ; unlikely
|      ||   0x000010df      jmp   rax                                  ; rip=0x4088 -> 0x464c457f reloc.target._ITM_deregisterTMCloneTable
..
\      ``-> 0x000010e8      ret                                        ; rip=0x10102464c457f ; rsp=0x8 -> 0x464c457f
```

Note here `likely` comments, which indicates that ESIL emulation predicted for particular
conditional jump to happen.

Apart from the basic ESIL VM setup, you can change the behavior with other options located
in `emu.` and `esil.` configuration namespaces.

For manipulating ESIL working with memory and stack you can use the following options:

- `emu.stack` to enable or disable temporary stack for `asm.emu` mode
- `esil.stack.addr` to set stack address in ESIL VM (like `aeim` command)
- `esil.stack.size` to set stack size in ESIL VM (like `aeim` command)
- `esil.stack.depth` limits the number of PUSH operations into the stack
- `esil.romem` specifies read-only access to the ESIL memory
- `esil.fillstack` allows you to use a various pattern (random, debrujn, sequence, zeros, ...) for filling ESIL VM
	stack upon initialization
- `esil.noNULL` when set prevents ESIL memory reads and writes at the NULL pointer.
