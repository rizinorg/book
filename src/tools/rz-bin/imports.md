## Imports

rz-bin is able to find imported objects by an executable, as well as their offsets in its PLT.
This information is useful, for example, to understand what external function is invoked by `call` instruction.
Pass `-i` flag to rz-bin to get a list of imports. An example:

```
$ rz-bin -i /usr/bin/ls
[Imports]
nth      vaddr bind   type   lib name                        
-------------------------------------------------------------
  1 ---------- GLOBAL FUNC       __ctype_toupper_loc
  2 ---------- GLOBAL FUNC       getenv
  3 ---------- GLOBAL FUNC       cap_to_text
  4 ---------- GLOBAL FUNC       sigprocmask
  5 ---------- GLOBAL FUNC       __snprintf_chk
  6 ---------- GLOBAL FUNC       raise
  7 ---------- GLOBAL FUNC       free
  8 ---------- GLOBAL FUNC       __vfprintf_chk
  9 ---------- GLOBAL FUNC       __libc_start_main
 10 ---------- GLOBAL FUNC       __mempcpy_chk
 11 ---------- GLOBAL FUNC       abort
 12 ---------- GLOBAL FUNC       __errno_location
 13 ---------- GLOBAL FUNC       strncmp
 14 ---------- WEAK   NOTYPE     _ITM_deregisterTMCloneTable
 15 ---------- GLOBAL FUNC       localtime_r
 16 ---------- GLOBAL FUNC       _exit
 17 ---------- GLOBAL FUNC       __fpending
 18 ---------- GLOBAL FUNC       flistxattr
 19 ---------- GLOBAL FUNC       isatty
 20 ---------- GLOBAL FUNC       sigaction
 21 ---------- GLOBAL FUNC       iswcntrl
...
```
