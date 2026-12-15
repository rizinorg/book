# IOLI 0x00

This is the first IOLI crackme, and the easiest one.

```
$ ./crackme0x00
IOLI Crackme Level 0x00
Password: 1234
Invalid Password!
```

The first thing to check is if the password is just plaintext inside the file. In this case, we don't need to do
any disassembly, and we can just use rz-bin with the -z flag to search for strings in the binary.

```
$ rz-bin -z ./crackme0x00
[Strings]
     paddr      vaddr len size section type  string                    
-----------------------------------------------------------------------
0x00000249 0x08048249  14   15 .dynstr ascii __gmon_start__
0x00000258 0x08048258   9   10 .dynstr ascii libc.so.6
0x00000262 0x08048262   6    7 .dynstr ascii printf
0x00000269 0x08048269   6    7 .dynstr ascii strcmp
0x00000270 0x08048270   5    6 .dynstr ascii scanf
0x00000276 0x08048276  14   15 .dynstr ascii _IO_stdin_used
0x00000285 0x08048285  17   18 .dynstr ascii __libc_start_main
0x00000297 0x08048297   9   10 .dynstr ascii GLIBC_2.0
0x00000568 0x08048568  24   25 .rodata ascii IOLI Crackme Level 0x00\n
0x00000581 0x08048581  10   11 .rodata ascii Password: 
0x0000058f 0x0804858f   6    7 .rodata ascii 250382
0x00000596 0x08048596  18   19 .rodata ascii Invalid Password!\n
0x000005a9 0x080485a9  15   16 .rodata ascii Password OK :)\n
```

The strings in the `.dynstr` section are the names of the imported functions and libraries, so we focus on the ones in `.rodata`.
We know what the following string is: it is the header shown when the application is run.

```
0x00000568 0x08048568  24   25 .rodata ascii IOLI Crackme Level 0x00\n
```

Here we have the prompt for the password.

```
0x00000581 0x08048581  10   11 .rodata ascii Password: 
```

This is the error on entering an invalid password.

```
0x00000596 0x08048596  18   19 .rodata ascii Invalid Password!\n
```

This is the message on the password being accepted.

```
0x000005a9 0x080485a9  15   16 .rodata ascii Password OK :)\n
```

What is this? It's a string, but we haven't seen it in running the application yet.

```
0x0000058f 0x0804858f   6    7 .rodata ascii 250382
```

Let's give this a shot.

```
$ ./crackme0x00
IOLI Crackme Level 0x00
Password: 250382
Password OK :)
```

So we now know that 250382 is the password, and have completed this crackme.
