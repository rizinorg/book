# Data and Code Analysis

Rizin has a very rich set of commands and configuration options to perform data and code analysis,
to extract useful information from a binary, like pointers, string references,
basic blocks, opcode data, jump targets, cross-references, and much more.
These operations are handled by the `a` (analyze) command family:

```
[0x00001090]> a?
Usage: a<?>   # Analysis commands
| aa[?]                  # Analysis commands
| ad[jfkt?]              # Analyze data
| af[?]                  # Analyze Functions commands
| aF                     # Analyze function non-recursively
| aeC <args1> <args2> ... # appcall in esil
| aec[bscu?]             # continue until ^C
| aei[-pm]               # ESIL VM state
| aes[pbosu?]            # ESIL emulated debugger step
| aets<+->               # ESIL Trace session
| aez<isv?>              # RzIL Emulation
| ag<?>                  # Analysis graph commands
| ar[?]                  # Emulation Registers
| ai[ji]                 # analysis/address information/imports
| av[jDgrx?]             # C++ vtables and RTTI
| ax[?]                  # Cross references (xrefs)
| ah<?>                  # Analysis hints
| ac[?]                  # Classes
| a8[j] <hexpairs>       # Analyze bytes
| aO[jeds]               # Analyze next block as instructions
| ao[?]                  # Analyze N instructions
| an[j] [<name>]         # Show/rename/create whatever flag/function is used at addr
| ab<ilt>                # Basic blocks
| as[lcnr?]              # Syscalls
| aL[jc]                 # List all asm/analysis plugins (e asm.arch=?)
| ae[?]                  # ESIL analysis commands
| aI<fa>                 # Experimental RzIL based analysis
```

In fact, `a` namespace is one of the biggest in rizin tool and allows to control
very different parts of the analysis:

 - Code flow analysis
 - Data references analysis
 - Using loaded symbols
 - Managing different type of graphs, like CFG and call graph
 - Manage variables
 - Manage types
 - Emulation using ESIL VM
 - Opcode introspection
 - Objects information, like virtual tables
