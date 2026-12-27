## Rz-sign

The `rz-sign` tool allows you to quickly create FLIRT signature files. To create a signature file named
`libc_sigs.sig` for the `libc.so.6` binary, simply run:

```
$ rz-sign -o libc_sigs.sig libc.so.6
```

The tool analyzes the binary and writes one signature for every function it discovers. The output format is chosen
from the extension of the output file, which must be either `.sig` (the binary format) or `.pat` (the text
format). For example, for a small `hello_world` binary:

```
$ rz-sign -o hello_world.sig hello_world
rz-sign: written 8 signatures to hello_world.sig.
[ ] Analyze all flags starting with sym. and entry0 (aa)
[
[x] Analyze all flags starting with sym. and entry0 (aa)
```

The above is equivalent to:

```
$ rizin hello_world
[0x00001090]> aa  # analyze the file finding functions
[x] Analyze all flags starting with sym. and entry0 (aa)
[0x00001090]> Fc hello_world.sig  # create the FLIRT file from the discovered functions
```

The `-a` flag can be added to increase the amount of analysis performed. This will result in more functions discovered
and more signatures created. It can be given twice (`-aa`) to add one more level.

```
$ rz-sign -a -o hello_world.sig hello_world
rz-sign: written 8 signatures to hello_world.sig.
[ ] Analyze all flags starting with sym. and entry0 (aa)
[
[x] Analyze all flags starting with sym. and entry0 (aa)
[ ] Analyze function calls
[
[x] Analyze function calls
[ ] Analyze len bytes of instructions for references
[
[x] Analyze len bytes of instructions for references
[ ] Analyze local variables and arguments
[
[x] Analyze local variables and arguments
[ ] Type matching analysis for all functions
[
[x] Type matching analysis for all functions
[ ] Propagate noreturn information
[
[x] Propagate noreturn information
[ ] Check for classes
[
[x] Check for classes
[ ] Integrate dwarf function information.
[
[x] Integrate dwarf function information.
[ ] Recover global variables from symbols
[
[x] Recover global variables from symbols
[ ] Resolve pointers to data sections
[
[x] Resolve pointers to data sections
[ ] Mark data-referenced bytes outside functions
[
[x] Mark data-referenced bytes outside functions
[x] Use -AA or aaaa to perform additional experimental analysis.
```

### Dumping and converting signatures

The `-d` flag parses a FLIRT file (`.sig` or `.pat`) and dumps its content.

```
$ rz-sign -d hello_world.sig
SIG format
Signature:    Built with rizin 0.10.0, 8 modules
Version:      10
Architecture: 0 (x86)
48............48............48:
 29FE4889F048C1EE3F48C1F8034801C648:
  0. 03 A4C0 0039 0000:register_tm_clones
 39F874..48............4885C074..FF:
  0. 09 D088 0029 0000:deregister_tm_clones
554889E54883EC40897DCC488975C048............488945D848..........:
 0. 00 0000 00AC 0000:main
F30F1EFA:
 31ED4989D15E4889E24883E4F050544531C031C948............FF:
  0. 00 0000 0026 0000:entry0
 4883EC0848:
  83C408C3:
   0. 00 0000 000D 0000:_fini
  ............4885C074..FFD04883C408C3:
   0. 00 0000 001B 0000:_init
 80............75..5548..............4889E574..48........:
  0. 00 0000 0041 0000:__do_global_dtors_aux
 E9:
  0. 00 0000 0009 0000:entry.init0
```

The `-c` flag converts a signature file into the other format, the output file goes first:

```
$ rz-sign -c hello_world.pat hello_world.sig
rz-sign: hello_world.sig was converted to hello_world.pat.
```

The signatures can then be loaded in Rizin with `Fs`, see the chapter about signatures.

See the help menu for more details:

```
$ rz-sign -h
Usage: rz-sign [-aqv] [-e k=v] (-c pat sig | -o sig bin | -d sig)
 -h                      Show this help
 -a, -aa                 Add extra 'a' to analysis command (available only with -o option)
 -e k=v                  Set an evaluable config variable (available only with -o option)
 -c output.pat input.sig Parse a FLIRT signature and convert it to its other format
 -o output.sig input.bin Perform an analysis on the binary and generate the FLIRT signature
 -d flirt.sig            Parse a FLIRT signature and dump its content
 -q                      Quiet mode
 -v                      Show version information
Examples:
  rz-sign -d signature.sig
  rz-sign -c new_signature.pat old_signature.sig
  rz-sign -o libc.sig libc.so.6
```
