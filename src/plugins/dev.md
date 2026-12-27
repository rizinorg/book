## Implementing a new architecture

Rizin splits the logic of a CPU into several modules. You should write more than one plugin to get full support
for a specific arch. Let's see which are those:

* rz_asm : assembler and disassembler (`RzAsmPlugin`)
* rz_analysis : code analysis (opcode,type,esil,..) (`RzAnalysisPlugin`)
* rz_parse : pseudo syntax (optional) (`RzParsePlugin`)
* rz_reg : registers (the register profile returned by the analysis plugin)
* rz_syscall : system calls
* rz_debug : debugger

The asm, analysis and parse plugins of an architecture are bundled into one `RzArchPlugin` (see `librz/include/rz_arch.h`),
which is what is registered, and is part of the `rz_arch` library.

The most basic feature you usually want to support from a specific architecture is the disassembler. You first need to
read into a human-readable form the bytes in there.

Bear in mind that plugins can be compiled static or dynamically, this means that the arch will be embedded inside
the core libraries (`RZ_PLUGIN_INCORE` is defined), or it will distribute as a separated shared library, which exports the
`rizin_plugin` symbol.

You may find some examples of external plugins in [rizin-extras](https://github.com/rizinorg/rizin-extras) repository.

## Writing the rz_asm plugin

The official way to make third-party plugins is to distribute them into a separate repository. This is a sample
disasm plugin:

`meson.build` file:

```meson
project('rizin-mycpu', 'c')

rz_arch_dep = dependency('rz_arch')

plugin_dir = get_option('prefix') / 'lib' / 'rizin' / 'plugins'

shared_library('asm_mycpu', ['mycpu.c'],
    dependencies: [rz_arch_dep],
    name_prefix: '',
    install: true,
    install_dir: plugin_dir,
)
```

`mycpu.c` file:

```c
/* example rz_asm plugin by pancake at 2014 */

#include <rz_asm.h>
#include <rz_arch.h>
#include <rz_lib.h>

#define OPS 17

static const char *ops[OPS * 2] = {
	"nop", NULL,
	"if", "r",
	"ifnot", "r",
	"add", "rr",
	"addi", "ri",
	"sub", "ri",
	"neg", "ri",
	"xor", "ri",
	"mov", "ri",
	"cmp", "rr",
	"load", "ri",
	"store", "ri",
	"shl", "ri",
	"br", "r",
	"bl", "r",
	"ret", NULL,
	"sys", "i"
};

/* Main function for disassembly: buf is the input, len its length */
static int disassemble(const RzAsm *a, RzAsmOp *op, const ut8 *buf, int len) {
	if (len < 2) {
		return -1;
	}
	op->size = 2;
	int idx = (buf[0] & 0xf) * 2;
	if (idx >= (OPS * 2)) {
		rz_asm_op_set_asm(op, "invalid");
		return op->size;
	}
	const char *fmt = ops[idx + 1];
	if (!fmt) {
		rz_asm_op_set_asm(op, ops[idx]);
	} else if (!strcmp(fmt, "rr")) {
		rz_asm_op_setf_asm(op, "%s r%d, r%d", ops[idx], buf[1] >> 4, buf[1] & 0xf);
	} else if (!strcmp(fmt, "i")) {
		rz_asm_op_setf_asm(op, "%s %d", ops[idx], (char)buf[1]);
	} else if (!strcmp(fmt, "r")) {
		rz_asm_op_setf_asm(op, "%s r%d", ops[idx], buf[1] >> 4);
	} else {
		rz_asm_op_setf_asm(op, "%s r%d, %d", ops[idx], buf[1] >> 4, buf[1] & 0xf);
	}
	return op->size;
}

/* Structure of exported functions and data */
RzAsmPlugin rz_asm_plugin_mycpu = {
	.name = "mycpu",
	.arch = "mycpu",
	.license = "LGPL3",
	.bits = 32,
	.desc = "My CPU disassembler",
	.disassemble = &disassemble,
};

RzArchPlugin rz_arch_plugin_mycpu = {
	.p_asm = &rz_asm_plugin_mycpu,
};

#ifndef RZ_PLUGIN_INCORE
RZ_API RzLibStruct rizin_plugin = {
	.type = RZ_LIB_TYPE_ARCH,
	.data = &rz_arch_plugin_mycpu,
	.version = RZ_VERSION,
};
#endif
```

To build and install this plugin just type this (the prefix `~/.local` installs it in the user plugin
directory `~/.local/lib/rizin/plugins`, which is the one printed by `rizin -H RZ_USER_PLUGINS`; the build finds the `rz_arch`
dependency through `pkg-config`):

```bash
meson setup build --prefix=$HOME/.local
ninja -C build && ninja -C build install
```

Rizin loads the plugin at start up, if it is not found check `RZ_LOGLEVEL=2 rizin` (see [Debugging plugins](debug.md)):

```
$ rz-asm -L | grep mycpu
_d___ 32         mycpu       LGPL3   My CPU disassembler
$ rz-asm -a mycpu -d 888eb2a53f677ef6270198269b
mov r8, 14
ifnot r10
ret
bl r15
xor r0, 1
mov r2, 6
```
