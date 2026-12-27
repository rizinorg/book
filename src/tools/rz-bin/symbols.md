## Symbols (Exports)

With rz-bin, the generated symbols list format is similar to the imports list. Use the `-s` option to get it:

```
$ rz-bin -s /usr/bin/ls | head
[Symbols]
nth      paddr      vaddr bind   type   size lib name                            
---------------------------------------------------------------------------------
117 ---------- 0x00028280 GLOBAL OBJ       8     optarg
118 ---------- 0x00028270 GLOBAL OBJ       4     optind
119 ---------- 0x000293f0 GLOBAL OBJ       8     error_print_progname
120 ---------- 0x00028260 WEAK   OBJ       8     program_invocation_short_name
121 ---------- 0x00028288 WEAK   OBJ       8     program_invocation_name
122 0x000281f8 0x000281f8 GLOBAL OBJ       8     obstack_alloc_failed_handler
123 ---------- 0x00028268 GLOBAL OBJ       8     stdout
```

With the `-sj` option the symbols are printed as JSON, which is easier to process from a script.

```
$ rz-bin -sj /usr/bin/ls
{"symbols":[{"name":"optarg","flagname":"obj.optarg","realname":"optarg","ordinal":117,"bind":"GLOBAL","size":8,"type":"OBJ","vaddr":164480,...
```

