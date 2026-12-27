# Rz-ax

The `rz-ax` utility comes with the Rizin framework and aims to be a minimalistic expression evaluator for the shell.
It is useful for making base conversions between floating point values, hexadecimal representations, hexpair strings
to ascii, octal to integer. It supports endianness and can be used as a shell if no arguments are given.

This is the help message of rz-ax, this tool can be used in the command-line or interactively
(reading the values from stdin), so it can be used as a multi-base calculator.

Inside Rizin, the functionality of rz-ax is available under the `%` command. For example:

```bash
[0x00000000]> % 3+4
int32   7
uint32  7
hex     0x7
octal   07
unit    7
segment 0000:0007
string  "\a"
fvalue  7.0
float   7.000000f
double  7.000000
binary  0b00000111
trits   0t21
```

As you can see, the numeric expressions can contain mathematical expressions like addition, subtraction,
as well as group operations with parenthesis.

The syntax in which the numbers are represented define the base, for example:

* 3 : decimal, base 10
* 0xface : hexadecimal, base 16
* 0472 : octal, base 8
* 2M : units, 2 megabytes
* ...

This is the help message of rz-ax -h (`rz-ax -H` prints the long help with the conversion table, the expression syntax and the operators):

```bash
$ rz-ax -h
Usage: rz-ax [options] [expression ...]

Converts numbers between bases and evaluates RzNum expressions.
Without an expression, reads one per line from stdin.

Options
 =N  print the result in base N   ;  rz-ax =10 0x46
 -a  show the ascii table         ;  rz-ax -a
 -b  bin -> str                   ;  rz-ax -b 01000101 01110110
 -B  str -> bin                   ;  rz-ax -B hello
 -d  print integers in base 10    ;  rz-ax -d 3           # 3, not 0x3
 -D  base64 decode                ;  rz-ax -D cml6aW4=
 -e  swap endianness              ;  rz-ax -e 0x33
 -E  base64 encode                ;  rz-ax -E rizin
 -f  keep the fractional part     ;  rz-ax -f 6.3+2.1
 -F  slurp code from stdin as hex ;  rz-ax -F < shellcode.[c/py/js]
 -h  show this help
 -H  show the long help           ;  conversions, syntax, operators
 -i  dump as a C byte array       ;  rz-ax -i < bytes
 -I  IP address <-> LONG          ;  rz-ax -I 3530468537
 -k  keep the input base          ;  rz-ax -k 33+3       # 36
 -l  append a newline to output   ;  for -E / -D / -r / ...
 -L  bin -> hex (big number)      ;  rz-ax -L 111111111  # 0x1ff
 -m  MS-DOS timestamp -> str      ;  rz-ax -m 1234567890
 -n  int -> hex pairs             ;  rz-ax -n 0x1234     # 34120000
 -N  int -> escaped raw bytes     ;  rz-ax -N 0x1234     # \x34\x12\x00\x00
 -o  octal str -> raw             ;  rz-ax -o \162 \172   # rz
 -p  positions of the set bits    ;  rz-ax -p 0xb3
 -r  rizin command output         ;  rz-ax -r 0x1234
 -s  hex str -> raw               ;  rz-ax -s 43 4a 50
 -S  raw -> hex str               ;  rz-ax -S < /bin/ls > ls.hex
 -t  Unix timestamp -> str        ;  rz-ax -t 1234567890
 -u  human readable units         ;  rz-ax -u 389289238  # 371.3M
 -v  show the version
 -w  sign-extend a signed word    ;  rz-ax -w 16 0xffff
 -W  Win32 timestamp -> str       ;  rz-ax -W 1234567890
 -x  djb2 hash of a string        ;  rz-ax -x linux osx

Run rz-ax -H for the conversion table, the expression
syntax and the operator list, or see the rz-ax(1) man page.
```

Some examples:

```bash
$ rz-ax 3+0x80
0x83

$ rz-ax 0x80+3
0x83

$ echo 0x80+3 | rz-ax
0x83

$ rz-ax -s 4142
AB

$ rz-ax -S AB
4142

$ rz-ax -S < bin.foo
...

$ rz-ax -e 33
0x21000000

$ rz-ax -e 0x21000000
0x21
```
