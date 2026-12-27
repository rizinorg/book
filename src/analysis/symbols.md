# Symbols

Rizin automatically parses available imports and exports sections in the binary,
moreover, it can load additional debugging information if present.
Two main formats are supported: DWARF and PDB (for Windows binaries).
Note that, unlike many tools rizin doesn't rely on Windows API to parse
PDB files, thus they can be loaded on any other supported platform - e.g.
Linux or OS X.

DWARF debug info loads automatically by default because usually it's stored
right in the executable file. PDB is a bit of a different beast - it is always
stored as a separate binary, thus the different logic of handling it.

At first, one of the common scenarios is to analyze the file from Windows distribution.
In this case, all PDB files are available on the Microsoft server, which is by default
is in options. See all pdb options in rizin:

```
[0x00000000]> ell pdb
        pdb.autoload = false (bool); Automatically load the required pdb files for loaded DLLs 
         pdb.extract = true (bool); Avoid extract of the pdb file, just download 
          pdb.server = https://msdl.microsoft.com/download/symbols (string); Semi-colon separated list of base URLs for Microsoft symbol servers 
        pdb.symstore = /home/user/.local/share/rizin/pdb (string); Path to downstream symbol store 
```

Using the variable `pdb.server` you can change the address where Rizin will try to
download the PDB file by the GUID stored in the executable header.
You can make use of multiple symbol servers by separating each URL with a semicolon:

```
[0x00000000]> e pdb.server=https://msdl.microsoft.com/download/symbols;https://symbols.mozilla.org/
```

On Windows,  you can also use local network share paths (UNC paths) as symbol servers.

Because those PDB files are stored as "cab" archives on the server, `pdb.extract=1`
says to automatically extract them.

Note that no external tools are needed: Rizin downloads the file with its own HTTP client and extracts the archive itself.

Sometimes you don't need to do that from the Rizin itself, thus - two handy rz-bin options:

```
 -P           Show debug/pdb information
 -PP          Download pdb file for binary
```

where `-PP` automatically downloads the pdb for the selected binary, using those
`pdb.*` config options. `-P` will dump the contents of the PDB file, which is useful
sometimes for a quick understanding of the symbols stored in it.

Apart from the basic scenario of just opening a file, PDB information can be additionally
manipulated by the `id` commands:

```
[0x000051c0]> id?
Usage: id[jqp]   # Debug commands
| id[jq]    # Show DWARF source lines information
| idp[jidx] # PDB commands
```

The `idp` subcommands are:

```
[0x000051c0]> idp?
Usage: idp[jidx]   # PDB commands
| idp[j] [<file.pdb>]         # Load PDB file information
| idpi[j] [<file.pdb>]        # Show PDB file information
| idpd[j]                     # Download PDB file on remote server
| idpx <file.pdb> <output_dir> # Extracts a compressed PDB file to a folder
```

Where `idpi` is basically the same as `rz-bin -P`.
Note that `idp` can be also used not only in the static analysis mode but also
in the debugging mode, even if connected via WinDbg.

For simplifying the loading PDBs, especially for the processes with many linked DLLs,
Rizin can autoload all required PDBs automatically - you need just set the
`e pdb.autoload=true` option. Then, if you load some file in debugging mode
in Windows, using `rizin -d file.exe` or `rizin -d 2345` (attach to pid 2345), all
related PDB files will be loaded automatically.

DWARF information loading, on the other hand, is completely automated. You don't
need to run any commands/change any options:

```
$ rizin hello_world
[0x00001090]> aa
[0x00001090]> s main
[0x00001189]> pdf
            ; DATA XREF from entry0 @ 0x10a8
/ int main(int argc @ rdi, char **argv @ rsi);
|           ; var int64_t var_48h @ stack - 0x48
|           ; var int32_t var_3ch @ stack - 0x3c
|           ; var int64_t var_30h @ stack - 0x30
|           ; var int64_t var_28h @ stack - 0x28
|           ; var int64_t var_20h @ stack - 0x20
|           ; var int64_t var_18h @ stack - 0x18
|           ; var int64_t var_10h @ stack - 0x10
|           0x00001189      push  rbp                                  ; hello_world.c:16 {
|           0x0000118a      mov   rbp, rsp
|           0x0000118d      sub   rsp, 0x40
|           0x00001191      mov   dword [var_3ch], edi                 ; argc
|           0x00001194      mov   qword [var_48h], rsi                 ; argv
|           0x00001198      lea   rax, qword str.Hello                 ; hello_world.c:17 const char *str1 = "Hello "; ; 0x2004 ; "Hello "
|           0x0000119f      mov   qword [var_30h], rax
|           0x000011a3      lea   rax, qword str.world                 ; hello_world.c:18 const char *str2 = "world!"; ; 0x200b ; "world!"
|           0x000011aa      mov   qword [var_28h], rax
|           0x000011ae      mov   rax, qword [var_30h]                 ; hello_world.c:20 size_t str1_size = strlen(str1);
|           0x000011b2      mov   rdi, rax
|           0x000011b5      call  sym.imp.strlen                       ; size_t strlen(const char *s)
|           0x000011ba      mov   qword [var_20h], rax
|           0x000011be      mov   rax, qword [var_28h]                 ; hello_world.c:21 size_t str2_size = strlen(str2);
|           0x000011c2      mov   rdi, rax
|           0x000011c5      call  sym.imp.strlen                       ; size_t strlen(const char *s)
|           0x000011ca      mov   qword [var_18h], rax
|           0x000011ce      mov   rdx, qword [var_20h]                 ; hello_world.c:23 char *output = malloc(str1_size + str2_size + 1);
|           0x000011d2      mov   rax, qword [var_18h]
|           0x000011d6      add   rax, rdx
|           0x000011d9      add   rax, 0x01
|           0x000011dd      mov   rdi, rax
|           0x000011e0      call  sym.imp.malloc                       ; void *malloc(size_t size)
|           0x000011e5      mov   qword [var_10h], rax
|           0x000011e9      cmp   qword [var_10h], 0x00                ; hello_world.c:24 if (output)
|       ,=< 0x000011ee      jz    0x122e
|       |   0x000011f0      mov   rdx, qword [var_30h]                 ; hello_world.c:26 strcpy(output, str1);
|       |   0x000011f4      mov   rax, qword [var_10h]
|       |   0x000011f8      mov   rsi, rdx
|       |   0x000011fb      mov   rdi, rax
|       |   0x000011fe      call  sym.imp.strcpy                       ; char *strcpy(char *dest, const char *src)
|       |   0x00001203      mov   rdx, qword [var_28h]                 ; hello_world.c:27 strcat(output, str2);
|       |   0x00001207      mov   rax, qword [var_10h]
|       |   0x0000120b      mov   rsi, rdx
|       |   0x0000120e      mov   rdi, rax
|       |   0x00001211      call  sym.imp.strcat                       ; char *strcat(char *s1, const char *s2)
|       |   0x00001216      mov   rax, qword [var_10h]                 ; hello_world.c:29 puts(output);
|       |   0x0000121a      mov   rdi, rax
|       |   0x0000121d      call  sym.imp.puts                         ; int puts(const char *s)
|       |   0x00001222      mov   rax, qword [var_10h]                 ; hello_world.c:30 free(output);
|       |   0x00001226      mov   rdi, rax
|       |   0x00001229      call  sym.imp.free                         ; void free(void *ptr)
|       `-> 0x0000122e      mov   eax, 0x00                            ; hello_world.c:33 return 0;
|           0x00001233      leave                                      ; hello_world.c:34 }
\           0x00001234      ret
```

As you can see, it loads function names and source line information.

