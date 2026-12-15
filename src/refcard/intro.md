# Rizin Reference Card

This chapter is based on the Radare 2 reference card by Thanat0s, which is under the GNU GPL. Original license is as follows:

```
This card may be freely distributed under the terms of the GNU
general public licence — Copyright by Thanat0s - v0.1 -
```

## Survival Guide

Those are the basic commands you will want to know and use for moving
around a binary and getting information about it.

| Command                 | Description                             |
|:------------------------|:----------------------------------------|
| help                    | First introduction                      |
| s (tab)                 | Seek to a different place               |
| aa[a]                   | Auto analyze (three `a` for more)       |
| afl                     | List functions                          |
| afvl                    | List function local vars and args       |
| avgl                    | List globals                            |
| t                       | List types                              |
| iz[z]                   | List strings (two `z` for more)         |
| pdf @ [funcname](Tab)   | Disassemble function (main, fcn, etc)   |
| x [nbytes]              | Hexdump of nbytes, $b by default        |
| wx <hex>                | Write hexadecimal string                |
| axt @ [flag/address]    | Find cross reference to a flag/address  |

## Flags

Flags are like bookmarks, but they carry some extra information like size, tags or associated flagspace. Use `f` commands to set, get and list (`fl`) them.

| Command             | Description           |
|:--------------------|:----------------------|
| f name              | Add flag "name"       |
| f- name             | Remove flag "name"    |
| fl                  | List flags            |
| fd @ offset         | Describe an offset    |
| fN [name]           | Show the real name    |
| fx <name>           | Show hexdump of flag  |
| fC <name> [comment] | Set flag comment      |

## Functions and variables

Functions appear after auto-analysis or after adding them manually with the `af` command.

| Command             | Description               |
|:--------------------|:--------------------------|
| af                  | Analyze function          |
| af-                 | Remove function at the current offset (`af- @ name` to remove "name") |
| afb                 | List basic blocks         |
| afi                 | Show function information |
| afs                 | Show function signature   |
| afvl                | Show function variables   |
| agf                 | Show function graph       |

## Global variables

Global variables appear after auto-analysis or after adding them manually.

| Command             | Description               |
|:--------------------|:--------------------------|
| avgl                | Show all globals          |
| avgl name           | Show global "name"        |
| avga name type      | Add global variable       |
| avgp name           | Print global variable     |
| avgx name           | Show xrefs to the global  |

## Information

Binary files have information stored inside the headers. The `i` command uses the RzBin API and allows us to the same things rz-bin does. Those are the most common ones.

| Command | Description                 |
|:--------|:----------------------------|
| ii      | Information on imports      |
| iI      | Info on binary              |
| ie      | Display entrypoint          |
| iS      | Display sections            |
| ir      | Display relocations         |

## Print string

There are different ways to represent a string in memory. The `ps` command
allows us to print it in UTF8, UTF-16, Pascal, zero-terminated, .. formats.

| Command        | Description                            |
|:---------------|:---------------------------------------|
| ps @ [offset]  | Print auto-detected string             |
| psb @ [offset] | Print all strings in the current block |
| psp @ [offset] | Print Pascal string                    |
| psw @ [offset] | Print UTF-16 LE string                 |
| psm @ [offset] | Print UTF-16 BE string                 |
| psW @ [offset] | Print UTF-32 LE string                 |
| psM @ [offset] | Print UTF-32 BE string                 |

## Visual mode

The visual mode is the standard interactive interface of rizin.

To enter in visual mode use the `v` or `V` command, and then you'll only
have to press keys to get the actions happen instead of commands.

| Command        | Description                                       |
|:---------------|:--------------------------------------------------|
| V              | Enter visual mode                                 |
| p/P            | Rotate modes (hex, disasm, debug, words, buf)     |
| c              | Toggle (c)ursor                                   |
| q              | Back to rizin shell                               |
| hjkl           | Move around (HJKL select in cursor mode) (left-down-up-right) |
| Enter          | Follow address of jump/call                       |
| sS             | Step/step over                                    |
| o/O            | Rotate between different formats (next/prev)      |
| .              | Seek to program counter                           |
| /              | In cursor mode, search in current block           |
| :cmd           | Run rizin command                                 |
| ;[-]cmt        | Add/remove comment                                |
| /*+-[]         | Change block size, [] = resize hex.cols           |
| <,>            | Seek aligned to block size                        |
| i/a/A          | (i)nsert hex or string, (a)ssemble code, visual (A)ssembler |
| b              | Browse evals, symbols, flags, classes, ...        |
| B              | Toggle breakpoint                                 |
| d[f?]          | Define function, data, code, ..                   |
| D              | Enter visual diff mode (set diff.from/to)         |
| e              | Edit eval configuration variables                 |
| f/F            | Set/unset flag                                    |
| g              | Go seek to given offset (`gg`/`gG` seek to begin/end of file) |
| mK/’K          | Mark/go to Key (any key)                          |
| n/N            | Seek next/prev function/flag/hit (scr.nkey)       |
| C              | Toggle (C)olors                                   |
| R              | Change the theme or randomize colors if scr.randpal is true |
| tT             | Tab related. see also [tab](../visual_mode/visual_panels.md)     |
| v              | Visual code analysis menu                         |
| V              | (V)iew interactive ascii art function graph (agfv) |
| wW             | Seek cursor to next/prev word                     |
| uU             | Undo/redo seek                                    |
| xX             | Show xrefs of current func from/to data/code      |
| yY             | Copy and paste selection                          |

## Searching

There are many situations where we need to find a value inside a binary
or in some specific regions. Use the `e search.in=?` command to choose
where the `/` command may search for the given value.

| Command        | Description                                   |
|:---------------|:----------------------------------------------|
| /z foo         | Search for string ’foo’                       |
| /x 666f6f00    | Search for bytes of string ’foo\0’            |
| /z foo l utf16le | Search for wide string ’f\0o\0o\0’         |
| /z foo li utf16le | Search for wide string ignoring case       |
| /z foo li      | Search for string ’foo’ ignoring case         |
| /z E.F ri      | Match regular expression ignoring case        |
| /x a1b2c3      | Search for bytes; uppercase nibbles are allowed (`/x A1B2C3`), spaces are not|
| /x a1..c3      | Search for bytes ignoring some nibbles (auto-generates mask, in this example: ff00ff)|
| /x a1b2:fff3   | Search for bytes with mask (specify individual bits)|
| /d 101112      | Search for a deltified sequence of bytes      |
| /aa jmp [esp]  | Search for approximated asm code (case insensitive) |
| /a jmp eax     | Assemble opcode and search its bytes          |
| /cm aes128     | Search for AES expanded keys (also aes192, aes256) |
| /r sym.printf  | Analyze opcode reference an offset            |
| /R             | Search for ROP gadgets                        |
| /o [n]         | Show offset of n instructions backward        |
| /m magicfile   | Search for matching magic file                |
| /p patternsize | Search for pattern of given size              |
| /P patternsize | Search similar blocks                         |
| /v4 num        | Look for a cfg.bigendian 32bit value          |

## Usable variables in expression

The `%$?` command will display the variables that can be used in any math
operation inside the rizin shell. For example, using the `% $$` command to evaluate
a number or `%v` to just the value in one format.

All commands in rizin that accept a number supports the use of those variables.

| Command       | Description                                                 |
|:--------------|:------------------------------------------------------------|
| $$            | here (current virtual seek)                                 |
| $?            | last comparison value                                       |
| $B            | base address (aligned lowest map address)                   |
| $b            | block size                                                  |
| $D            | current debug map base address %v $D @ rsp                  |
| $DB           | same as dbg.baddr, progam base address                      |
| $Fb           | begin of basic block                                        |
| $FB           | begin of function                                           |
| $Fe           | end of basic block                                          |
| $FE           | end of function                                             |
| $FS           | function size (linear length)                               |
| $Fs           | size of the current basic block                             |
| $FSS          | function size (sum bb sizes)                                |
| $s            | file size                                                   |
| $S            | section offset                                              |
| $SS           | section size                                                |
| ${ev}         | get value of eval <config variable <ev>                     |
| $r{reg}       | get value of named register <reg>                           |
