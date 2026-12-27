# Rz-Diff (binary and text diffing utility)

## Distance

For bulk processing, you may want to have a higher-level overview of differences.

The `-d` option serves to calculate the distance between the two binaries using the Myers algorithm, the
Levenshtein algorithm, the Myers algorithm over rolling chunks (`lcs-roll`) or the ssdeep comparison.

```
 -d --------> myers (myers algorithm)
       |----> leven (levenshtein algorithm)
       |----> lcs-roll (myers algorithm over FastCDC chunks)
       |----> ssdeep (context triggered piecewise hashing)
```

### Myers algorithm:

In the [Myers](https://epubs.siam.org/doi/10.1137/S0097539794264810) algorithm for edit distance, the cost of
an insertion or deletion is 1 and the cost of a replacement is 2. 
The theorem leads directly to an O(k) algorithm for incrementally computing a new solution from an old one,
as contrasts the O(k2) time required to compute a solution from scratch.
Thus, the algorithm performs well when the two strings are similar. 

```shell
$ rz-diff -d myers /usr/bin/true /usr/bin/false
similarity: 0.999
distance: 90
```

### Levenshtein distance:

[Levenshtein](https://en.wikipedia.org/wiki/Levenshtein_distance) distance is a string metric for measuring
the difference between two sequences. Informally, the Levenshtein distance between two words is the minimum number
of single-character edits (insertions, deletions or substitutions) required to change one word into the other.  

```shell
$ rz-diff -d leven /usr/bin/true /usr/bin/false
similarity: 0.999
distance: 47
```

### Rolling chunks (lcs-roll):

`lcs-roll` splits both inputs in chunks with FastCDC and runs the Myers algorithm on them. The default chunk size is 128
bytes and `-0` changes it. This mode also prints the chunk size.

```shell
$ rz-diff -d lcs-roll /usr/bin/true /usr/bin/false
similarity: 0.796
distance: 15028
chunksize: 128
```

### ssdeep:

`ssdeep` compares two ssdeep fuzzy hashes, so with `-i` the arguments are the hashes (as printed by
`rz-hash -a ssdeep`) and not files.

```shell
$ rz-hash -a ssdeep /usr/bin/true /usr/bin/false
/usr/bin/true: 0x00000000-0x0000a938 ssdeep: 768:zkLGTijp1SsFgdyg2GYPUHeIriqboXEVK:z6Gq1FgdZHYPu
/usr/bin/false: 0x00000000-0x0000a938 ssdeep: 768:nkLGfiZp1SsFgdyg2GYPUHeIriqboXEVK:n6Gw1FgdZHYPu
$ rz-diff -d ssdeep -i 768:zkLGTijp1SsFgdyg2GYPUHeIriqboXEVK:z6Gq1FgdZHYPu 768:nkLGfiZp1SsFgdyg2GYPUHeIriqboXEVK:n6Gw1FgdZHYPu
similarity: 0.909
```

## Hexadecimal Diffing:

`-H` The hexadecimal displays the hexdump of file0 vs file1 in a side-by-side window. Navigational keys allows easily
parsing through the hexdump of the files individually.

 - `1` and `2` : to move to the next or previous page.
 - `Z` and `A` : allows parsing forward and backward through file0, byte by byte. 
 - `C` and `D` : allows parsing forward and backward through file1, byte by byte.
 - `G` and `B` : seeks the end and beginning of the files.
 - `N` and `M` : takes you to the Next and the Previous differing byte in the files respectively.
 - `/\` and `\/` : parsing both binaries simultaneously, 16 bytes a time.
 - `<` and `>` : parsing both binaries simultaneously, by 1 byte.
 - `: <seek address in hex/decimal>` : seeks the address provided and bring the window to start dump from the seeked address.
 - `?` : shows the help screen in the visual mode which can be exited with 'q'/esc keys.

The bytes that differ are: `rz-diff -H /usr/bin/true /usr/bin/false`

```
┌─────────────────────────── [a8c8]( true )─────────────────────────────────────────────────────────────────────────── [a8c8]( false )─────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                                 0  1  2  3  4  5  6  7  8  9  A  B  C  D  E  F                                             0  1  2  3  4  5  6  7  8  9  A  B  C  D  E  F                                                │
│                           0x0000000000000000 | 7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00  | .ELF............ | 0x0000000000000000 | 7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00  | .ELF............ |                          │
│                           0x0000000000000010 | 03 00 3e 00 01 00 00 00 80 26 00 00 00 00 00 00  | ..>......&...... | 0x0000000000000010 | 03 00 3e 00 01 00 00 00 80 26 00 00 00 00 00 00  | ..>......&...... |                          │
│                           0x0000000000000020 | 40 00 00 00 00 00 00 00 88 a1 00 00 00 00 00 00  | @............... | 0x0000000000000020 | 40 00 00 00 00 00 00 00 88 a1 00 00 00 00 00 00  | @............... |                          │
│                           0x0000000000000030 | 00 00 00 00 40 00 38 00 0d 00 40 00 1d 00 1c 00  | ....@.8...@..... | 0x0000000000000030 | 00 00 00 00 40 00 38 00 0d 00 40 00 1d 00 1c 00  | ....@.8...@..... |                          │
│                           0x0000000000000040 | 06 00 00 00 04 00 00 00 40 00 00 00 00 00 00 00  | ........@....... | 0x0000000000000040 | 06 00 00 00 04 00 00 00 40 00 00 00 00 00 00 00  | ........@....... |                          │
│                           0x0000000000000050 | 40 00 00 00 00 00 00 00 40 00 00 00 00 00 00 00  | @.......@....... | 0x0000000000000050 | 40 00 00 00 00 00 00 00 40 00 00 00 00 00 00 00  | @.......@....... |                          │
│                           0x0000000000000060 | d8 02 00 00 00 00 00 00 d8 02 00 00 00 00 00 00  | ................ | 0x0000000000000060 | d8 02 00 00 00 00 00 00 d8 02 00 00 00 00 00 00  | ................ |                          │
│                           0x0000000000000070 | 08 00 00 00 00 00 00 00 03 00 00 00 04 00 00 00  | ................ | 0x0000000000000070 | 08 00 00 00 00 00 00 00 03 00 00 00 04 00 00 00  | ................ |                          │
│                           0x0000000000000080 | 18 03 00 00 00 00 00 00 18 03 00 00 00 00 00 00  | ................ | 0x0000000000000080 | 18 03 00 00 00 00 00 00 18 03 00 00 00 00 00 00  | ................ |                          │
│                           0x0000000000000090 | 18 03 00 00 00 00 00 00 1c 00 00 00 00 00 00 00  | ................ | 0x0000000000000090 | 18 03 00 00 00 00 00 00 1c 00 00 00 00 00 00 00  | ................ |                          │

...

│                           0x0000000000000360 | 07 00 00 00 00 00 00 00 01 00 01 c0 04 00 00 00  | ................ | 0x0000000000000360 | 07 00 00 00 00 00 00 00 01 00 01 c0 04 00 00 00  | ................ |                          │
│                           0x0000000000000370 | 19 00 00 00 00 00 00 00 02 00 01 c0 04 00 00 00  | ................ | 0x0000000000000370 | 19 00 00 00 00 00 00 00 02 00 01 c0 04 00 00 00  | ................ |                          │
└──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
 1 2 -/+0x390 | Z A file0 +/-1 | C D file1 +/-1 | G B end/begin | N M next/prev | ᐯ ᐱ  +/-16 | ᐸ ᐳ  +/-1 | : seek
```

`-S` mode allows you to adjust the window size of the hexadecimal view to your preference.
Minimmum: `W = 120 H = 20`

Example : `rz-diff -HS 120x20 /usr/bin/true /usr/bin/false`

### File Type Based Diffing

`t` option computes the difference between two files based on its type.

```
 -t bytes     Compare raw bytes in the files (only for small files)
 -t lines     Compare text files
 -t functions Compare functions found in the files
              optional -0 <fcn name|offset> to compare only one function
 -t classes   Compare classes found in the files
 -t command   Compare command output returned when executed in both files
              requires -0 <cmd> and -1 <cmd> is optional
 -t entries   Compare entries found in the files
 -t fields    Compare fields found in the files
 -t graphs    Compare 2 functions and outputs in graphviz/dot format
              requires -0 <fcn name|offset> and -1 <fcn name|offset> is optional
 -t imports   Compare imports found in the files
 -t libraries Compare libraries found in the files
 -t sections  Compare sections found in the files
 -t strings   Compare strings found in the files
 -t symbols   Compare symbols found in the files
```

### Diffing ASCII-text files:

```
$ rz-diff -t lines genuine cracked
--- genuine
+++ cracked
@@ -1,1 +1,1 @@
-hello1234567890
+1234567890hello
```

### Diffing functions in binaries:

It this mode, it will give you three columns for all functions: "First file offset", "Percentage of matching" and "Second file offset".

```
$ rz-diff -t functions /usr/bin/true /usr/bin/false
┌───────────────────────────────────────────────────────────────────────────────────────────────┐
│ name0        │ size0 │      addr0 │ type     │ similarity │      addr1 │ size1 │ name1        │
│───────────────────────────────────────────────────────────────────────────────────────────────│
│ fcn.00002040 │   125 │ 0x00002040 │ COMPLETE │ 1.000000   │ 0x00002040 │   125 │ fcn.00002040 │
│ fcn.00002135 │    42 │ 0x00002135 │ COMPLETE │ 1.000000   │ 0x00002135 │    42 │ fcn.00002135 │
│ fcn.0000215f │   107 │ 0x0000215f │ COMPLETE │ 1.000000   │ 0x0000215f │   107 │ fcn.0000215f │
│ sym.error    │   173 │ 0x000021ca │ COMPLETE │ 1.000000   │ 0x000021ca │   173 │ sym.error    │
│ fcn.00002277 │   263 │ 0x00002277 │ COMPLETE │ 1.000000   │ 0x00002277 │   263 │ fcn.00002277 │
│ fcn.000025c0 │    34 │ 0x000025c0 │ COMPLETE │ 1.000000   │ 0x000025c0 │    34 │ fcn.000025c0 │
│ fcn.000026c0 │  1227 │ 0x000026c0 │ COMPLETE │ 1.000000   │ 0x000026c0 │  1227 │ fcn.000026c0 │
│ fcn.00002ba0 │   841 │ 0x00002ba0 │ PARTIAL  │ 0.989298   │ 0x00002ba0 │   841 │ fcn.00002ba0 │
│ fcn.00002fe0 │    12 │ 0x00002fe0 │ COMPLETE │ 1.000000   │ 0x00002fe0 │    12 │ fcn.00002fe0 │
│ fcn.00002ff0 │   131 │ 0x00002ff0 │ COMPLETE │ 1.000000   │ 0x00002ff0 │   131 │ fcn.00002ff0 │
│ fcn.00003080 │   367 │ 0x00003080 │ COMPLETE │ 1.000000   │ 0x00003080 │   367 │ fcn.00003080 │
│ fcn.00003200 │  6866 │ 0x00003200 │ PARTIAL  │ 0.998835   │ 0x00003200 │  6866 │ fcn.00003200 │
│ fcn.00004c00 │   551 │ 0x00004c00 │ COMPLETE │ 1.000000   │ 0x00004c00 │   551 │ fcn.00004c00 │
│ fcn.000054a0 │  1056 │ 0x000054a0 │ COMPLETE │ 1.000000   │ 0x000054a0 │  1056 │ fcn.000054a0 │
│ fcn.00005920 │  1308 │ 0x00005920 │ COMPLETE │ 1.000000   │ 0x00005920 │  1308 │ fcn.00005920 │
│ fcn.00005f50 │   221 │ 0x00005f50 │ COMPLETE │ 1.000000   │ 0x00005f50 │   221 │ fcn.00005f50 │
│ fcn.00006030 │   223 │ 0x00006030 │ COMPLETE │ 1.000000   │ 0x00006030 │   223 │ fcn.00006030 │
│ fcn.00006170 │   483 │ 0x00006170 │ COMPLETE │ 1.000000   │ 0x00006170 │   483 │ fcn.00006170 │
│ fcn.00006360 │   352 │ 0x00006360 │ COMPLETE │ 1.000000   │ 0x00006360 │   352 │ fcn.00006360 │
│ fcn.000064c0 │   304 │ 0x000064c0 │ COMPLETE │ 1.000000   │ 0x000064c0 │   304 │ fcn.000064c0 │
│ fcn.000065f0 │    80 │ 0x000065f0 │ COMPLETE │ 1.000000   │ 0x000065f0 │    80 │ fcn.000065f0 │
│ fcn.00006640 │   103 │ 0x00006640 │ COMPLETE │ 1.000000   │ 0x00006640 │   103 │ fcn.00006640 │
│ fcn.000066b0 │  1594 │ 0x000066b0 │ COMPLETE │ 1.000000   │ 0x000066b0 │  1594 │ fcn.000066b0 │
│ fcn.00006d50 │    53 │ 0x00006d50 │ COMPLETE │ 1.000000   │ 0x00006d50 │    53 │ fcn.00006d50 │
│ fcn.00006d90 │   122 │ 0x00006d90 │ COMPLETE │ 1.000000   │ 0x00006d90 │   122 │ fcn.00006d90 │
│ fcn.00006e10 │    43 │ 0x00006e10 │ COMPLETE │ 1.000000   │ 0x00006e10 │    43 │ fcn.00006e10 │
│ fcn.00006e40 │    10 │ 0x00006e40 │ COMPLETE │ 1.000000   │ 0x00006e40 │    10 │ fcn.00006e40 │
│ fcn.00006e50 │     9 │ 0x00006e50 │ COMPLETE │ 1.000000   │ 0x00006e50 │     9 │ fcn.00006e50 │
│ fcn.00006e80 │   166 │ 0x00006e80 │ COMPLETE │ 1.000000   │ 0x00006e80 │   166 │ fcn.00006e80 │
│ fcn.00006f40 │    19 │ 0x00006f40 │ COMPLETE │ 1.000000   │ 0x00006f40 │    19 │ fcn.00006f40 │
└───────────────────────────────────────────────────────────────────────────────────────────────┘
```

### Diffing classes in binaries:

```
$ rz-diff -t classes /usr/bin/true /usr/bin/false
--- /usr/bin/true
+++ /usr/bin/false
```

### Commands


### Diffing entries in binaries

```
$ rz-diff -t entries /usr/bin/true /usr/bin/false
--- /usr/bin/true
+++ /usr/bin/false
```

### Diffing fields in binaries:

```
$ rz-diff -t fields /usr/bin/true /usr/bin/false
--- /usr/bin/true
+++ /usr/bin/false
```

### Diffing sections in binaries:

```
$ rz-diff -t sections /usr/bin/true /usr/bin/false
--- /usr/bin/true
+++ /usr/bin/false
```

### Diffing strings in binaries:

```
$ rz-diff -t strings /usr/bin/yes /usr/bin/echo
--- /usr/bin/yes
+++ /usr/bin/echo
@@ -1,20 +1,27 @@
+  \\      backslash
  \a      alert (bell)
  \b      backspace
  \c      produce no further output
  \e      escape
  \f      form feed
  \n      new line
  \r      carriage return
  \t      horizontal tab
  \v      vertical tab

+
Your shell may have its own version of %s, which usually supersedes
the version described here.  Please refer to your shell's documentation
for details about the options it supports.

 License GPLv3+: GNU GPL version 3 or later <%s>.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

-Repeatedly output a line with all specified STRING(s), or 'y'.


+  \0NNN   byte with octal value NNN (1 to 3 digits)
  \xHH    byte with hexadecimal value HH (1 to 2 digits)

+
...
```

### Diffing symbols in binaries:

```
$ rz-diff -t symbols /usr/bin/yes /usr/bin/echo
--- /usr/bin/yes
+++ /usr/bin/echo
@@ -0,6 +0,7 @@
 (null) (null) _ITM_deregisterTMCloneTable
 (null) (null) _ITM_registerTMCloneTable
+(null) (null) __assert_fail
 (null) (null) __ctype_b_loc
 (null) (null) __ctype_get_mb_cur_max
 (null) (null) __cxa_atexit
@@ -18,10 +19,8 @@
 (null) (null) __vfprintf_chk
 (null) (null) _exit
 (null) (null) abort
-(null) (null) aligned_alloc
 (null) (null) bindtextdomain
 (null) (null) calloc
-(null) (null) close
 (null) (null) dcgettext
 (null) (null) error
 (null) (null) error_at_line
...
```
