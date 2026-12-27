## Implementing a new disassembly plugin

Rizin has modular architecture, thus adding support for a new architecture is very easy, if you
are fluent in C. For various reasons it might be easier to implement it out of the tree. For this we
will need two C files mainly, called `asm_mycpu.c` in `librz/arch/p/asm/` , `arch_mycpu.c` in `librz/arch/p/` and declare the asm plugin in architecture plugin file .
Add the newly created architecture plugin file in meson.build file (`librz/arch/meson.build`)

The key thing of RzAsm plugin is a structure

```c
RzAsmPlugin rz_asm_plugin_mycpu = {
	.name = "mycpu",
	.license = "LGPL3",
	.desc = "MYCPU disassembly plugin",
	.arch = "mycpu",
	.bits = 32,
	.endian = RZ_SYS_ENDIAN_LITTLE,
	.disassemble = &disassemble
};
```

where `.disassemble` is a pointer to disassembly function, which accepts the bytes buffer
and length:

```c
static int disassemble(const RzAsm *a, RzAsmOp *op, const ut8 *buf, int len)
```

It sets the instruction text with `rz_asm_op_set_asm()` or `rz_asm_op_setf_asm()`, sets `op->size` and returns the
size of the instruction (or `-1` if the bytes cannot be decoded).

**asm_mycpu.c**

```c
// SPDX-FileCopyrightText: 2025 user
// SPDX-License-Identifier: LGPL-3.0-only

#include <rz_asm.h>
#include <rz_lib.h>

static const char *mnemonics[] = { "nop", "ret" };

static int disassemble(const RzAsm *a, RzAsmOp *op, const ut8 *buf, int len) {
	if (len < 2 || buf[0] >= RZ_ARRAY_SIZE(mnemonics)) {
		return -1;
	}
	rz_asm_op_set_asm(op, mnemonics[buf[0]]);
	op->size = 2;
	return op->size;
}

RzAsmPlugin rz_asm_plugin_mycpu = {
	.name = "mycpu",
	.license = "LGPL3",
	.desc = "MYCPU disassembly plugin",
	.arch = "mycpu",
	.bits = 16 | 32,
	.endian = RZ_SYS_ENDIAN_LITTLE,
	.disassemble = &disassemble,
};
```

The plugin structure is not exported from this file: it is exported by the architecture plugin file below.

**arch_mycpu.c**

This file is an architecture plugin wrapper that ties together assembler, analysis, and (optionally) parsing components into a single `RzArchPlugin` which is registered using macros from `deprecated_arch_helper.h`

```c
// SPDX-FileCopyrightText: 2025 user
// SPDX-License-Identifier: LGPL-3.0-only

#include <deprecated_arch_helper.h>

#include "asm/asm_mycpu.c"

RZ_ARCH_ASM_ONLY_PLUGIN_DEFINE_DEPRECATED(mycpu);
```

The available macros are `RZ_ARCH_ASM_ONLY_PLUGIN_DEFINE_DEPRECATED` (only the assembler/disassembler),
`RZ_ARCH_PLUGIN_DEFINE_DEPRECATED` (assembler and analysis) and `RZ_ARCH_WITH_PARSE_PLUGIN_DEFINE_DEPRECATED`
(assembler, analysis and the `mycpu.pseudo` parse plugin). When the plugin is not built into the library
(`RZ_PLUGIN_INCORE` is not defined) they also export the `rizin_plugin` symbol (an `RzLibStruct` of type `RZ_LIB_TYPE_ARCH`).

**Add your main logic,helper functions in these :**

- `librz/arch/isa/mycpu/` — create this directory with your ISA definition files (instruction tables, opcode maps, disassembler/assembler logic)

- `librz/arch/opcodes/mycpu.sdb.txt` — optional, human-readable instruction descriptions

### Moving plugin into the tree

Pushing a new architecture into the main branch of rizin requires to modify several files in order to make it fit
into the way the rest of plugins are built.

**List of affected files:**

- `librz/arch/p/asm/asm_mycpu.c`
  That's where the main functions lie, the key part is to declare a `RzAsmPlugin` containing a valid `disassemble`
  field, a function pointer to the actual disassembler function.

- `librz/arch/isa/mycpu/` contains all files containing the actual logic (assembler.c, disassembler.c, etc), ISA definitions etc.

- `librz/arch/p/arch_mycpu.c`
  The architecture plugin file, which defines `rz_arch_plugin_mycpu`.

- `librz/arch/meson.build`
  The build is handled by meson, we have to add our plugin to the list of things to be compiled
  (the name in `arch_plugins_list` is the `<name>` of `rz_arch_plugin_<name>`):

```diff
 arch_plugins_list = [
   ...
   'xcore_cs',
+  'mycpu',
   'x86_zydis',
 ]

 arch_plugin_sources = [
   ...
   'p/arch_xcore_cs.c',
+  'p/arch_mycpu.c',
   'p/arch_x86_zydis.c',
 ]

 arch_isa_sources = [
   ...
+  'isa/mycpu/disas.c',
+  'isa/mycpu/mycpu.c', # any other related files if exist
 ]
```

After compiling rizin will list this plugin in the rz-asm output:

```
$ rz-asm -L | grep mycpu
_d___ 16 32      mycpu       LGPL3   MYCPU disassembly plugin
```

Check out how AVR and Alpha architectures have been implemented by having a look at the following files

[RzAsm plugin for AVR](https://github.com/rizinorg/rizin/blob/dev/librz/arch/p/asm/asm_avr.c)

[AVR arch plugin](https://github.com/rizinorg/rizin/blob/dev/librz/arch/p/arch_avr.c)

[RzAsm plugin for Alpha using Capstone](https://github.com/rizinorg/rizin/blob/dev/librz/arch/p/asm/asm_alpha_cs.c)

[Alpha arch plugin](https://github.com/rizinorg/rizin/blob/dev/librz/arch/p/arch_alpha.c)

Note: Create a disassembly parser plugin if needed under `librz/arch/p/parse/` which will be used when specific evaluable variables are set such as `asm.pseudo`, `asm.sub.jmp`, `asm.sub.reg`, `asm.sub.rel` etc
