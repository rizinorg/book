# Visual Mode

The visual mode is a more user-friendly interface alternative to Rizin's command-line prompt. It allows easy navigation,
has a cursor mode for selecting bytes, and offers numerous key bindings to simplify debugger use.
To enter visual mode, use `V` command. To exit from it back to command line, press `q`.

## Navigation

Navigation can be done using HJKL or arrow keys and PgUp/PgDown keys. It also understands usual Home/End keys.
Like in Vim the movements can be repeated by preceding the navigation key with the number, for
example `5j` will move down for 5 lines, or `2l` will move 2 characters right. (In the disassembly panel the digits
`[1-9]` are used instead to follow the jump or call with that shortcut number, see
[Visual Disassembly](visual_disassembly.md).)

![Visual Mode](visualmode.png)

## Print modes aka panels

The Visual mode uses "print modes" which are basically different panel that you can rotate. By default, those are:

↻ **Hexdump panel** (`xc`) -> **Disassembly panel** (`pd $r`) → **Debugger panel** → **Overview panel** (`prc`, op
analysis color map) → **HexII panel** (`pxi`) ↺.

Press `p` (or `P`) to rotate between them. Pressing `TAB` rotates between the different configurations of the
current panel (for example the different hexdump formats).

Notice that the top of the panel contains the command which is used, for example for the disassembly panel:

```
[0x00001090 [xAdvc]0 25% 450 hw]> pd $r @ entry0
```

## Getting Help

To see the help of visual mode press `?`. It opens a small menu (`Visual Help`) with the help of each group of
commands (`a` analysis, `b` browse, `c` cursor, `d` debugger, `e` configurations, `i` insert, `m` moving around,
`p` print modes, `v` views) and `?` there shows the full list of key bindings:

```
Visual mode help:
 ?        show visual help menu
 ??       show this help
 $        set the program counter to the current offset + cursor
 &        rotate asm.bits between 8, 16, 32 and 64 applying hints
 %        in cursor mode finds matching pair, otherwise toggle autoblocksz
 ^        seek to the beginning of the function
 !        enter into the visual panels mode
 TAB      switch to the next print mode (or element in cursor mode)
 _        enter the flag/comment/functions/.. hud (same as VF_)
 =        set cmd.vprompt (top row)
 |        set cmd.cprompt (right column)
 .        seek to program counter
 #        toggle decompiler comments in disasm (see pdd* from jsdec)
 \        toggle visual split mode
 "        toggle the column mode (uses pC..)
 /        in cursor mode search in current block
 )        toggle emu.str
 :cmd     run rizin command
 ;[-]cmt  add/remove comment
 0        seek to beginning of current function
 [1-9]    follow jmp/call identified by shortcut (like ;[1])
 ,file    add a link to the text file
 /*+-[]   change block size, [] = resize hex.cols
 <,>      seek aligned to block size (in cursor slurp or dump files)
 a/A      (a)ssemble code, visual (A)ssembler
 b        browse evals, symbols, flags, evals, classes, ...
 B        toggle breakpoint
 c/C      toggle (c)ursor and (C)olors
 d[f?]    define function, data, code, ..
 D        enter visual diff mode (set diff.from/to)
 f/F      set/unset or browse flags. f- to unset, F to browse, ..
 hjkl     move around (left-down-up-right)
 HJKL     select in cursor mode (left-down-up-right)
 i        insert hex or string (in hexdump) use tab to toggle
 I        insert hexpair block
 mK/'K    mark/go to Key (any key)
 n/N      seek next/prev function/flag/hit (scr.nkey)
 g        go/seek to given offset (g[g/G]<enter> to seek begin/end of file)
 o/O      rotate between different formats (next/prev)
 p/P      rotate print modes (hex, disasm, debug, words, buf)
 q        back to rizin shell
 r        toggle call/jmp/lea hints
 R        changes the theme or randomizes colors if scr.randpal option is true.
 sS       step / step over
 tT       tt new tab, t[1-9] switch to nth tab, t= name tab, t- close tab
 uU       undo/redo seek
 v        visual function/vars code analysis menu
 V        (V)iew interactive ascii art function graph (agfv)
 wW       seek cursor to next/prev word
 xX       show xrefs/refs of current function from/to data/code
 yY       copy and paste selection
 Enter    follow address of jump/call
Function Keys: (See 'e key.'), defaults to:
 F2  toggle breakpoint
 F4  run to cursor
 F7  single step
 F8  step over
 F9  continue
```
