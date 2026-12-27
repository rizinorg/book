## List Libraries

rz-bin can list libraries used by a binary with the `-l` option:

```
$ rz-bin -l `which rizin`
[Libs]
library            
-------------------
librz_util.so.0.10
librz_main.so.0.10
libc.so.6
```

Let's check the output with `ldd` command:

```
$ ldd `which rizin`
	linux-vdso.so.1 (0x00007fe936f1d000)
	librz_util.so.0.10 => /usr/lib64/librz_util.so.0.10 (0x00007fe936a00000)
	librz_main.so.0.10 => /usr/lib64/librz_main.so.0.10 (0x00007fe936eba000)
	libc.so.6 => /usr/lib64/libc.so.6 (0x00007fe9367dd000)
	libm.so.6 => /usr/lib64/libm.so.6 (0x00007fe9366a6000)
	/lib64/ld-linux-x86-64.so.2 => /usr/lib64/ld-linux-x86-64.so.2 (0x00007fe936f1f000)
	librz_demangler.so.0.10 => /usr/lib64/librz_demangler.so.0.10 (0x00007fe936e3a000)
	librz_magic.so.0.10 => /usr/lib64/librz_magic.so.0.10 (0x00007fe936e2b000)
	librz_socket.so.0.10 => /usr/lib64/librz_socket.so.0.10 (0x00007fe936e1a000)
	librz_flag.so.0.10 => /usr/lib64/librz_flag.so.0.10 (0x00007fe936e0d000)
	librz_cons.so.0.10 => /usr/lib64/librz_cons.so.0.10 (0x00007fe936ddd000)
	librz_hash.so.0.10 => /usr/lib64/librz_hash.so.0.10 (0x00007fe93664c000)
	librz_crypto.so.0.10 => /usr/lib64/librz_crypto.so.0.10 (0x00007fe936dc2000)
	librz_il.so.0.10 => /usr/lib64/librz_il.so.0.10 (0x00007fe936610000)
	librz_io.so.0.10 => /usr/lib64/librz_io.so.0.10 (0x00007fe9365a5000)
	librz_reg.so.0.10 => /usr/lib64/librz_reg.so.0.10 (0x00007fe936598000)
	librz_syscall.so.0.10 => /usr/lib64/librz_syscall.so.0.10 (0x00007fe936591000)
	librz_arch.so.0.10 => /usr/lib64/librz_arch.so.0.10 (0x00007fe933400000)
	librz_egg.so.0.10 => /usr/lib64/librz_egg.so.0.10 (0x00007fe93657a000)
	librz_search.so.0.10 => /usr/lib64/librz_search.so.0.10 (0x00007fe936559000)
	librz_debug.so.0.10 => /usr/lib64/librz_debug.so.0.10 (0x00007fe936502000)
	librz_config.so.0.10 => /usr/lib64/librz_config.so.0.10 (0x00007fe9364f0000)
	librz_bin.so.0.10 => /usr/lib64/librz_bin.so.0.10 (0x00007fe933000000)
	librz_sign.so.0.10 => /usr/lib64/librz_sign.so.0.10 (0x00007fe9364dd000)
	librz_core.so.0.10 => /usr/lib64/librz_core.so.0.10 (0x00007fe932c00000)
	librz_diff.so.0.10 => /usr/lib64/librz_diff.so.0.10 (0x00007fe9364cf000)
	libbz2.so.1.0 => /usr/lib64/libbz2.so.1.0 (0x00007fe9364ba000)
	librz_type.so.0.10 => /usr/lib64/librz_type.so.0.10 (0x00007fe933321000)
	librz_lang.so.0.10 => /usr/lib64/librz_lang.so.0.10 (0x00007fe9364af000)
	librz_mark.so.0.10 => /usr/lib64/librz_mark.so.0.10 (0x00007fe9364a8000)
	librz_inquiry.so.0.10 => /usr/lib64/librz_inquiry.so.0.10 (0x00007fe936498000)
```

If you compare the outputs of `rz-bin -l` and `ldd`, you will notice that rz-bin lists fewer libraries than `ldd`.
The reason is that rz-bin does not follow and does not show dependencies of libraries.
Only direct binary dependencies are shown.
