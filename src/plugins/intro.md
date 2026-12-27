# Plugins

Rizin is implemented on top of a bunch of libraries, almost every of those
libraries support plugins to extend the capabilities of the library or add
support for different targets.

This section aims to explain what are the plugins, how to write them and use them

## Types of plugins
```
$ ls librz/*/p | grep : | awk -F / '{ print $2 }'
arch      # architecture plugins (assembler/disassembler, analysis and parse plugins)
bin       # binary format parsing plugins
core      # core plugins (implement new commands)
crypto    # encrypt/decrypt/encode/decode
debug     # debugger backends
egg       # shellcode encoders, etc
hash      # hash and checksum algorithms
io        # io plugins
lang      # embedded scripting languages
```

The assembler/disassembler, analysis and parse plugins of an architecture live in the `analysis`, `asm` and `parse`
subdirectories of `librz/arch/p`, and are tied together by one `arch_<name>.c` file.

## Listing plugins

Some Rizin tools have the `-L` flag to list all the plugins associated to the
functionality.

```
rz-asm -L   # list asm plugins
rizin -L    # list io plugins
rz-bin -L   # list bin plugins
rz-hash -L  # list hash/crypto/encoding plugins
```

There are more plugins in Rizin ecosystem, we can list them from inside Rizin, and this is
done by using the `L` suffix.

Those are some of the commands:

```
Lc         # list core plugins
Li         # list bin plugins
Ld         # list debug plugins
La         # list asm/analysis plugins
phl        # print support hash algorithms
woD?/woE?  # print support crypto/encoding algorithms
```

You can use the `?` as value to get the possible values in the associated eval vars.

```
e asm.arch=?   # list assembler/disassembler plugins
e analysis.arch=?  # list analysis plugins
```

## Notes

Note there are some inconsistencies that most likely will be fixed in the future Rizin versions.

