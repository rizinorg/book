# Visual Disassembly

## Navigation

Move within the Disassembly using arrow keys or `hjkl`. Use `g` to seek directly to a flag or an offset, type it
when requested by the prompt: `[offset]>`.
Follow a jump or a call using the `number` of your keyboard `[0-9]` and the number on the right in disassembly
to follow a call or a jump. In this example typing `1` on the keyboard would follow the call to
`sym.imp.strlen` and therefore, seek at the offset of this symbol.

```
0x000011b5      call  sym.imp.strlen                       ;[1]
```

Seek back to the previous location using `u`, `U` will allow you to redo the seek.

## `d` as define

`d` can be used to change the type of data of the current block, several basic types/structures are available
as well as more advanced one using `pf` template:

```
d → ...
0x00001189      push  rbp
d → b
0x00001189      .byte 0x55
d → B
0x00001189      .word 0x4855
d → d
0x00001189 hex length=450 delta=0
0x00001189  5548 89e5 4883 ec40 897d cc48 8975 c048  UH..H..@.}.H.u.H
...
```

To improve code readability you can change how Rizin presents numerical values in disassembly, by default most
disassembly display numerical value as hexadecimal. Sometimes you would like to view it as a decimal, binary or even
custom defined constant. To change value format you can use `d` following by `i` then choose what base to work in,
this is the equivalent to `ahi`:

```
d → i → ...
0x0000118d      sub   rsp, 0x40
d → i →  10
0x0000118d      sub   rsp, 64
d → i →  2
0x0000118d      sub   rsp, 1000000b
d → i →  s
0x0000118d      sub   rsp, '@'
```

### Usage of the Cursor for Inserting/Patching...

Remember that, to be able to actually edit files loaded in rizin, you have to start it with the `-w` option.
Otherwise, a file is opened in read-only mode.

Pressing lowercase `c` toggles the cursor mode. When this mode is active, the currently selected byte (or byte range)
is highlighted.

![Cursor at 0x00404896](cursor.png)

The cursor is used to select a range of bytes or simply to point to a byte. You can use the cursor to create
a named flag at specific location. To do so, seek to the required position, then press `f` and enter a name for a flag.
If the file was opened in write mode using the `-w` flag or the `o+` command, you can also use the cursor to overwrite
a selected range with new values. To do so, select a range of bytes (with HJKL and SHIFT key pressed), then press `i`
and enter the hexpair values for the new data. The data will be repeated as needed to fill the range selected.
For example:

```
<select 10 bytes in visual mode using SHIFT+HJKL>
<press 'i' and then enter '12 34'>
```

The 10 bytes you have selected will be changed to "12 34 12 34 12 ...".

The Visual Assembler is a feature that provides a live-preview while you type in new instructions to patch
into the disassembly. To use it, seek or place the cursor at the wanted location and hit the 'A' key. To provide
multiple instructions, separate them with semicolons, `;`.

## XREF

When rizin has discovered a XREF during the analysis, it will show you the information in the Visual Disassembly using
`XREF` tag:

```
; DATA XREF from main @ 0x1198
;-- str.Hello:
```

To see where this string is used, press `x`, which opens a browser with the references (use `TAB`/`jk` to move and
`q` to leave it). (This functionality is similar to `axt`)

`X` corresponds to the reverse operation aka `axf`.

## Function Argument display

To enable this view use this config var `e dbg.funcarg=true`

![funcarg](funcarg.png)

## Add a comment

To add a comment press `;`.

## Type other commands

Quickly type commands using `:`.

## Search

`/`: allows highlighting of strings in the current display.
`:cmd` allows you to use one of the "/?" commands that perform more specialized searches.

## The HUDS

### The "UserFriendly HUD"

The "UserFriendly HUD" can be accessed by pressing `?` (visual help menu), `?` again (full list of key bindings), `?`
to leave the full list and then `q`. This HUD acts as an interactive Cheat Sheet
that one can use to more easily find and execute commands. This HUD is particularly useful for newcomers.
For experienced users, the other HUDS which are more activity-specific may be more useful.

### The "flag/comment/functions/.. HUD"

This HUD can be displayed using the `_` key, it shows a list of all the flags defined and lets you jump to them.
Using the keyboard you can quickly filter the list down to a flag that contains a specific pattern.

Hud input mode can be closed using ^C. It will also exit when backspace is pressed when the user input string is empty.

## Tweaking the Disassembly

The disassembly's look-and-feel is controlled using the "asm.* configuration keys, which can be
changed using the `e` command. All configuration keys can also be edited through the Visual Configuration Editor.

## Visual Configuration Editor

This HUD can be accessed using the `e` key in visual mode. The editor allows you to easily examine and change Rizin's
configuration. For example, if you want to change something about the disassembly display, select `asm` from the list,
navigate to the item you wish to modify it, then select it by hitting `Enter`.
If the item is a boolean variable, it will toggle, otherwise you will be prompted to provide a new value.

![First Select asm](select_asm.png)

Example switch to pseudo disassembly:

![Pseudo disassembly disabled](pseudo_disable.png)

![Pseudo disassembly enabled](pseudo_enable.png)

Following are some example of eval variable related to disassembly.

## Examples

The examples below show the opcode bytes, which are hidden by default (`e asm.bytes=true`).

#### asm.arch: Change Architecture && asm.bits: Word size in bits at assembler

You can view the list of all arch using `e asm.arch=?`

```
e asm.arch=dalvik
0x00001094      31ed4989       cmp-long v237, v73, v137
0x00001098      d15e4889       rsub-int v14, v5, 0x8948
0x0000109c      e24883e4       ushr-int/lit8 v72, v131, 0xe4
0x000010a0      f050544531c0   +invoke-object-init-range {v1, v3, v0, v12, v0}, method+17748
0x000010a6      31c9488d       cmp-long v201, v72, v141
```

```
e asm.bits=16
0000:1094      31ed           xor   bp, bp
0000:1096      49             dec   cx
0000:1097      89d1           mov   cx, dx
0000:1099      5e             pop   si
0000:109a      48             dec   ax
0000:109b      89e2           mov   dx, sp
```

This latest operation can also be done using `&` in Visual mode.

#### asm.pseudo: Enable pseudo syntax

```
e asm.pseudo=true
0x00001094      31ed           ebp = 0
0x00001096      4989d1         r9 = rdx
0x00001099      5e             pop rsi
0x0000109a      4889e2         rdx = rsp
0x0000109d      4883e4f0       rsp &= 0xfffffffffffffff0
```

#### asm.syntax: Select assembly syntax (intel, att, masm...)

```
e asm.syntax=att
0x00001094      31ed           xor   %ebp, %ebp
0x00001096      4989d1         mov   %rdx, %r9
0x00001099      5e             pop   %rsi
0x0000109a      4889e2         mov   %rsp, %rdx
0x0000109d      4883e4f0       and   $-0x10, %rsp
```

#### asm.describe: Show opcode description

```
e asm.describe=true
0x00404870  xor ebp, ebp   ; logical exclusive or
0x00404872  mov r9, rdx    ; moves data from src to dst
0x00404875  pop rsi        ; pops last element of stack and stores the result in argument
0x00404876  mov rdx, rsp   ; moves data from src to dst
0x00404879  and rsp, -0xf  ; binary and operation between src and dst, stores result on dst
```
