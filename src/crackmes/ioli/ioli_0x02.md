# IOLI 0x02

This is the third one.

```
$ ./crackme0x02
IOLI Crackme Level 0x02
Password: hello
Invalid Password!
```

Firstly, let's check it with rz-bin.

```
$ rz-bin -z ./crackme0x02
[Strings]
     paddr      vaddr len size section type  string                    
-----------------------------------------------------------------------
0x00000235 0x08048235  14   15 .dynstr ascii __gmon_start__
0x00000244 0x08048244   9   10 .dynstr ascii libc.so.6
0x0000024e 0x0804824e   6    7 .dynstr ascii printf
0x00000255 0x08048255   5    6 .dynstr ascii scanf
0x0000025b 0x0804825b  14   15 .dynstr ascii _IO_stdin_used
0x0000026a 0x0804826a  17   18 .dynstr ascii __libc_start_main
0x0000027c 0x0804827c   9   10 .dynstr ascii GLIBC_2.0
0x00000548 0x08048548  24   25 .rodata ascii IOLI Crackme Level 0x02\n
0x00000561 0x08048561  10   11 .rodata ascii Password: 
0x0000056f 0x0804856f  15   16 .rodata ascii Password OK :)\n
0x0000057f 0x0804857f  18   19 .rodata ascii Invalid Password!\n
```

Similar to 0x01, there's no explicit password string here. So, it's time to analyze it with Rizin.

```
$ rizin ./crackme0x02
[0x08048330]> aa
[x] Analyze all flags starting with sym. and entry0 (aa)
[0x08048330]> pdf @ main
            ; DATA XREF from entry0 @ 0x8048347
/ int main(int argc, char **argv, char **envp);
|           ; var int32_t var_18h @ stack - 0x18
|           ; var int32_t var_10h @ stack - 0x10
|           ; var int32_t var_ch @ stack - 0xc
|           ; var int32_t var_8h @ stack - 0x8
|           0x080483e4      push  ebp
|           0x080483e5      mov   ebp, esp
|           0x080483e7      sub   esp, 0x18
|           0x080483ea      and   esp, 0xfffffff0
|           0x080483ed      mov   eax, 0x00
|           0x080483f2      add   eax, 0x0f                            ; 0xf ; 15
|           0x080483f5      add   eax, 0x0f                            ; 0xf ; 15
|           0x080483f8      shr   eax, 0x04
|           0x080483fb      shl   eax, 0x04
|           0x080483fe      sub   esp, eax
|           0x08048400      mov   dword [esp], str.IOLI_Crackme_Level_0x02 ; [0x8048548:4]=0x494c4f49 ; "IOLI Crackme Level 0x02\n"
|           0x08048407      call  sym.imp.printf                       ; int printf(const char *format)
|           0x0804840c      mov   dword [esp], str.Password:           ; [0x8048561:4]=0x73736150 ; "Password: "
|           0x08048413      call  sym.imp.printf                       ; int printf(const char *format)
|           0x08048418      lea   eax, dword [var_8h]
|           0x0804841b      mov   dword [var_18h], eax
|           0x0804841f      mov   dword [esp], 0x804856c               ; [0x804856c:4]=0x50006425
|           0x08048426      call  sym.imp.scanf                        ; int scanf(const char *format)
|           0x0804842b      mov   dword [var_ch], 0x5a                 ; 'Z' ; 90
|           0x08048432      mov   dword [var_10h], 0x1ec               ; 492
|           0x08048439      mov   edx, dword [var_10h]
|           0x0804843c      lea   eax, dword [var_ch]
|           0x0804843f      add   dword [eax], edx
|           0x08048441      mov   eax, dword [var_ch]
|           0x08048444      imul  eax, dword [var_ch]
|           0x08048448      mov   dword [var_10h], eax
|           0x0804844b      mov   eax, dword [var_8h]
|           0x0804844e      cmp   eax, dword [var_10h]
|       ,=< 0x08048451      jnz   0x8048461
|       |   0x08048453      mov   dword [esp], str.Password_OK_:       ; [0x804856f:4]=0x73736150 ; "Password OK :)\n"
|       |   0x0804845a      call  sym.imp.printf                       ; int printf(const char *format)
|      ,==< 0x0804845f      jmp   0x804846d
|      |`-> 0x08048461      mov   dword [esp], str.Invalid_Password    ; [0x804857f:4]=0x61766e49 ; "Invalid Password!\n"
|      |    0x08048468      call  sym.imp.printf                       ; int printf(const char *format)
|      |    ; CODE XREF from main @ 0x804845f
|      `--> 0x0804846d      mov   eax, 0x00
|           0x08048472      leave
\           0x08048473      ret
```

With the experience of solving crackme0x01, we can first locate the position of `cmp` instruction by using
this simple oneliner:

```
[0x08048330]> pdf @ main~cmp
| 0x0804844e      cmp   eax, dword [var_10h]
```

Unfortunately, the variable compared to `eax` is stored in the stack. We can't check the value of this variable
directly. It's a common case in reverse engineering that we have to derive the value of the variable from
the previous sequence. As the amount of code is relatively small, it can be easily done.

for example:

```
|           0x080483ed      mov   eax, 0x00
|           0x080483f2      add   eax, 0x0f                            ; 0xf ; 15
|           0x080483f5      add   eax, 0x0f                            ; 0xf ; 15
|           0x080483f8      shr   eax, 0x04
|           0x080483fb      shl   eax, 0x04
|           0x080483fe      sub   esp, eax
```

We can easily get the value of `eax`. It's 16.

Directly looking at the disassembly gets hard when the scale of program grows. Rizin's flagship decompiler
[rz-ghidra](https://github.com/rizinorg/rz-ghidra) might be of help, here.

To install rz-ghidra, we need [rz-pm](https://github.com/rizinorg/rz-pm), the Rizin package manager, which is distributed separately from Rizin.

If rz-pm is not installed on your system, download the binary for your operating system and architecture from the [latest release page](https://github.com/rizinorg/rz-pm/releases/latest) and place it in an appropriate directory.

For example, on x86-64 Linux:

```
curl -fL https://github.com/rizinorg/rz-pm/releases/latest/download/rz-pm-linux-x86_64 -o rz-pm
sudo install -m 755 rz-pm /usr/local/bin/rz-pm
```

Once rz-pm is installed, install rz-ghidra with the following command:

```
rz-pm install rz-ghidra
```

Decompile `main()` with the following command (like `F5` in IDA):

```
[0x080483e4]> pdg @ main

undefined4 main(void)
{
    int32_t var_18h;
    int32_t var_10h;
    int32_t var_ch;
    int32_t var_8h;
    
    sym.imp.printf("IOLI Crackme Level 0x02\n");
    sym.imp.printf("Password: ");
    sym.imp.scanf(0x804856c, &var_8h);
    if (var_8h == 0x52b24) {
        sym.imp.printf("Password OK :)\n");
    } else {
        sym.imp.printf("Invalid Password!\n");
    }
    return 0;
}
```

It's more human-readable now. To check the string in `0x804856c`, we can:
* Seek
* Print the string
* 

```
[0x080483e4]> s 0x804856c
[0x0804856c]> ps
%d
```

It's exactly the format string of `scanf()`. And rz-ghidra recognizes that the second argument (eax) is a pointer,
and it points to `var_8h`. Which means our input will be stored in `var_8h`.

We can easily write out the pseudocode here.

```C
var_ch = (var_8h + var_ch)^2;
if (var_ch == our_input)
  printf("Password OK :)\n");
```

Given the initial status that `var_8h` is `0x5a`, `var_ch` is `0x1ec`, we have
var_ch = 338724 (0x52b24):

```
$ rz-ax '=10' '(0x5a+0x1ec)*(0x5a+0x1ec)'
338724

$ ./crackme0x02
IOLI Crackme Level 0x02
Password: 338724
Password OK :)
```

And we finish the crackme0x02.
