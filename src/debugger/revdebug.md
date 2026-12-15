# Reverse Debugging

Rizin has reverse debugger, that can seek the program counter backward (e.g. reverse-next, reverse-continue in gdb).
Firstly you need to save program state at the point that you want to start recording.
The syntax for recording is:

```
[0x004028a0]> dts+
```

You can use `dts` commands for recording and managing program states.
After recording the states, you can seek pc back and forth to any points after saved address.
So after recording, you can try single step back:

```
[0x004028a0]> 2dso
[0x004028a0]> dr rip
rip = 0x00000000004028ae
[0x004028a0]> dsb
[0x004028a0]> dr rip
rip = 0x00000000004028a2
```

When you run `dsb`, reverse debugger restores the recorded state of the previous instruction
(`dsb <num>` goes back `<num>` instructions).

Or you can also try to continue back:

```
[0x004028a0]> db @ 0x004028a2
[0x004028a0]> 10dso
[0x004028a0]> dr rip
rip = 0x00000000004028b9
[0x004028a0]> dcb
[0x004028a0]> dr rip
rip = 0x00000000004028a2
```

`dcb` seeks program counter until hit the latest breakpoint.
So once set a breakpoint, you can back to it any time. When it finds the breakpoint, it prints
`hit breakpoint at: <address> cnum: <n>` (on stderr), where `<n>` is the number of the recorded state.

Use `dts-` to stop the recording and discard the recorded states, and `dtsm` to list the hash of every
readable and writable memory map of the process.

NOTE: Program records can be saved at any moments. These are diff style format
that save only different memory area from previous. It saves memory space rather
than entire dump.

`dsb` and `dcb` commands restore the program state from latest record if there are
many records.

Program records can be exported to file and of course imported it.
Export/Import records to/from a directory, which has to exist already (`session.sdb` and one `.sdb` file for
each of the `registers`, `memory` and `checkpoints` namespaces are written into it):

```
[0x004028c2]> dtst records_for_test
[0x004028c2]> dtsf records_for_test
```

Moreover, you can do reverse debugging in ESIL mode.
In ESIL mode, program state can be managed by `aets` commands.

```
[0x00001090]> aets+
```

And step back by `aesb` (the emulation has to be initialized first, e.g. with `aei` and `aeim`):

```
[0x00001090]> ar rip
rip = 0x0000000000001090
[0x00001090]> 5aeso
[0x00001090]> ar rip
rip = 0x000000000000109d
[0x00001090]> aesb
[0x00001090]> ar rip
rip = 0x000000000000109a
```

In addition to the native reverse debugging capabilities in Rizin, it's also possible to
use gdb's remote protocol to reverse debug a target gdbserver that supports it.
`R!dsb` and `R!dcb` are available as `dsb` and `dcb` replacements for this purpose,
see [remote gdb's documentation](../remote_access/remote_gdb.md) for more information.
