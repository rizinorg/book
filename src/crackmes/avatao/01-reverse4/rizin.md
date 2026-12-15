## .rizin

I've decided to solve the reversing challenges using
[rizin](http://rizin.re), a free and open source reverse engineering
framework. I have first learned about rizin back in 2011. during a huge project,
where I had to reverse a massive, 11MB statically linked ELF. I simply needed
something that I could easily patch Linux ELFs with. Granted, back then I've
used rizin alongside IDA, and only for smaller tasks, but I loved the whole concept
at first sight. Since then, rizin evolved a lot, and I was planning for some
time now to solve some crackmes with the framework, and write writeups about
them. Well, this CTF gave me the perfect opportunity :)

Because this writeup aims to show some of rizin's features besides how the crackmes
can be solved, I will explain every rizin command I use in blockquote paragraphs
like this one:

> ***rizin tip:*** Always use ? or -h to get more information!

If you know rizin, and just interested in the crackme, feel free to skip those
parts! Also keep in mind please, that because of this tutorial style I'm going
to do a lot of stuff that you just don't do during a CTF, because there is no
time for proper bookkeeping (e.g. flag every memory area according to its
purpose), and with such small executables you can succeed without doing these
stuff.

A few advice if you are interested in learning rizin (and frankly, if you are
into RE, you should be interested in learning rizin :) ):

The framework has a lot of supplementary executables and a vast amount of
functionality - and they are very well documented. I encourage you to read the
available docs, and use the built-in help (by appending a ? to any command)
extensively! E.g.:

```
[0x00000000]> ?
Usage: [.][times][cmd][~grep][@[@iter]addr][|>pipe] ; ...
| ![!]                     # Run command via system(3)
| #!<interpreter-name> [<arg1> <arg2> ...] # Run interpreter
| $[*?]                    # Alias commands and strings
| %[?]                     # Math commands
| &[jt=b-&?]               # Manage tasks
| ([-?]                    # Manage scripting macros
| *<addr>[=<expr>|<hexstring>] # Pointer read/write data/values
| .[ .-*(?]                # Interpret commands

...

[0x00000000]> a?
Usage: a<?>   # Analysis commands
| aa[?]                  # Analysis commands
| ad[jfkt?]              # Analyze data
| af[?]                  # Analyze Functions commands
| aF                     # Analyze function non-recursively
| aeC <args1> <args2> ... # appcall in esil
| aec[bscu?]             # continue until ^C
| aei[-pm]               # ESIL VM state
| aes[pbosu?]            # ESIL emulated debugger step

...
```

Also, the project is under heavy development, there is no day
without commits to the GitHub repo. So, as the readme says, you should always
use the git version!

Some highly recommended reading materials:

- [Rizin Book](https://book.rizin.re)
- [Rizin Blog](https://rizin.re/posts/)
