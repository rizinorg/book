## Flags

Flags are conceptually similar to bookmarks. They associate a name with a given offset in a file. Flags can be grouped
into 'flagspaces'. A flagspace is a namespace for flags, grouping together flags of similar characteristics or type.
Examples for flagspaces: sections, registers or symbols.

To create a flag:

```
[0x100003ba0]> f flag_name @ offset
```

You can remove a flag by appending the `-` character to command. Most commands accept `-` as argument-prefix as
an indication to delete something.

```
[0x100003ba0]> f- flag_name
```

To switch between or create new flagspaces use the `fs` command:

```
[0x100003ba0]> fs?
Usage: fs[l-mrs?]   # Manage flagspaces
| fs <name>     # Add the flagspace
| fsl[jq]       # Display flagspaces
| fs- <name>    # Remove the flagspace
| fs-*          # Remove all flagspaces
| fsm           # Move the flags at the current address to the current flagspace
| fsr <newname> # Rename the flag space
| fss<+-l>      # Manage the flagspace stack
[0x100003ba0]> fsl
    0 * classes
    6 * imports
   22 * relocs
   26 * sections
   16 * segments
   16 * strings
   28 * symbols
```

Here you can find some command examples using flagspaces:

```
[0x100003ba0]> fs symbols     ; select only flags in symbols flagspace
[0x100003ba0]> fsl
    0 . classes
    6 . imports
   22 . relocs
   26 . sections
   16 . segments
   16 . strings
   28 * symbols              ; symbols are selected
[0x100003ba0]> fl            ; list only flags in symbols flagspace
[0x100003ba0]> fs *          ; select all flagspaces
[0x100003ba0]> f myflag      ; create a new flag called 'myflag'
[0x100003ba0]> f- myflag     ; delete the flag called 'myflag'
```

You can rename flags with `fr`.

### Local flags

Every flag name should be unique for addressing reasons. But it is quite a common need to have the flags, for example
inside the functions, with simple and ubiquitous names like `loop` or `return`. For this purpose you can use so-called
"local" flags, which are tied to the function where they reside. It is possible to add them using `f.` command:

```
[0x000011e9]> pd 4
|           0x000011e9      cmp   qword [var_10h], 0x00
|       ,=< 0x000011ee      jz    0x122e
|       |   0x000011f0      mov   rdx, qword [var_30h]
|       |   0x000011f4      mov   rax, qword [var_10h]
[0x000011e9]> f. localflag @ 0x122e
[0x000011e9]> f.l
0x0000122e localflag   [main + 165]
[0x000011e9]> pd 4
|           0x000011e9      cmp   qword [var_10h], 0x00
|       ,=< 0x000011ee      jz    .localflag                           ; main.localflag
|       |   0x000011f0      mov   rdx, qword [var_30h]
|       |   0x000011f4      mov   rax, qword [var_10h]
[0x000011e9]> pd 3 @ 0x1226
|           0x00001226      mov   rdi, rax
|           0x00001229      call  sym.imp.free
|            .localflag:
|           0x0000122e      mov   eax, 0x00
```

### Flag Zones

Rizin offers flag zones, which lets you label different offsets on the scrollbar, for making it easier to navigate
through large binaries. You can set a flag zone on the current seek using:

```
[0x00001090]> fz flag-zone-name
```

Set `e scr.scrollbar=1` and go to the Visual mode, to see your flag zone appear on the scrollbar on the right end of
the window.

See `fz?` for more information.