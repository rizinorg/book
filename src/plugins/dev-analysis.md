## Implementing a new analysis plugin

After implementing disassembly plugin, you might have noticed that output
is far from being good - no proper highlighting, no reference lines
and so on. This is because Rizin requires every architecture plugin
to provide also analysis information about every opcode. At the moment
the implementation of disassembly and opcodes analysis is separated between
two modules - RzAsm and RzAnalysis. Thus, we need to write an analysis plugin too.
The principle is very similar - you just need to create a C file in `librz/arch/p/analysis/`, declare it in corresponding architecture plugin file `librz/arch/p/arch_mycpu.c` and make sure your architecture plugin file is listed in the `librz/arch/meson.build` file .

The structure of RzAnalysis plugin looks like

```c
RzAnalysisPlugin rz_analysis_plugin_mycpu = {
	.name = "mycpu",
	.desc = "MYCPU code analysis plugin",
	.license = "LGPL3",
	.arch = "mycpu",
	.bits = 32,
	.op = &mycpu_anop,
	.esil = true,
	.get_reg_profile = &get_reg_profile,
};
```

Like with disassembly plugin there is a key function - `mycpu_anop` which scans the opcode and builds
RzAnalysisOp structure. On the other hand, a analysis plugin can also perform uplifting to
ESIL, which is enabled in `.esil = true` statement. Thus, `mycpu_anop` is obliged to fill the
corresponding RzAnalysisOp ESIL field for the opcodes when `RZ_ANALYSIS_OP_MASK_ESIL` is set in the `mask` argument.
New plugins should also provide the RzIL lifting through the `.il_config` callback (see the RzIL chapter).
Second important thing for ESIL uplifting and
emulation - register profile, like in debugger, which is returned by the `get_reg_profile` function.

**analysis_mycpu.c:**
This is a dummy example please go check real life examples
[in the source](https://github.com/rizinorg/rizin/blob/dev/librz/arch/p/analysis/analysis_snes.c).

```c
// SPDX-FileCopyrightText: 2025 user
// SPDX-License-Identifier: LGPL-3.0-only

#include <rz_analysis.h>
#include <rz_lib.h>

static int mycpu_anop(RzAnalysis *analysis, RzAnalysisOp *op, ut64 addr, const ut8 *data, int len, RzAnalysisOpMask mask) {
	if (len < 2) {
		return -1;
	}
	op->size = 2;
	op->addr = addr;
	switch (data[0]) {
	case 0x00:
		op->type = RZ_ANALYSIS_OP_TYPE_NOP;
		break;
	case 0x01:
		op->type = RZ_ANALYSIS_OP_TYPE_RET;
		break;
	default:
		op->type = RZ_ANALYSIS_OP_TYPE_UNK;
		break;
	}
	return op->size;
}

static char *get_reg_profile(RzAnalysis *analysis) {
	return rz_str_dup(
		"=PC	pc\n"
		"=SP	sp\n"
		"=A0	r0\n"
		"gpr	pc	.32	0	0\n"
		"gpr	sp	.32	4	0\n"
		"gpr	r0	.32	8	0\n");
}

RzAnalysisPlugin rz_analysis_plugin_mycpu = {
	.name = "mycpu",
	.desc = "MYCPU code analysis plugin",
	.license = "LGPL3",
	.arch = "mycpu",
	.bits = 16 | 32,
	.op = &mycpu_anop,
	.get_reg_profile = &get_reg_profile,
};
```

After creating the plugin, include this file in corresponding `librz/arch/p/arch_mycpu.c` and use a macro that also
defines the analysis plugin:

```c
#include <deprecated_arch_helper.h>

#include "analysis/analysis_mycpu.c"
#include "asm/asm_mycpu.c"

RZ_ARCH_PLUGIN_DEFINE_DEPRECATED(mycpu);
```

After compiling rizin will list this plugin in the rz-asm output:

```
$ rz-asm -L | grep mycpu
_dA__ 16 32      mycpu       LGPL3   MYCPU disassembly plugin
```

Note the `A` just appeared on the left column (a=asm, d=disasm, A=analyze, e=ESIL).

Examples:

- [RzAnalysis plugin for Alpha architecture using Capstone](https://github.com/rizinorg/rizin/blob/dev/librz/arch/p/analysis/analysis_alpha_cs.c)
- [RzAnalysis plugin for Loongarch architecture using Capstone](https://github.com/rizinorg/rizin/blob/dev/librz/arch/p/analysis/analysis_loongarch_cs.c)
- [RzAnalysis plugin for AVR architecture](https://github.com/rizinorg/rizin/blob/dev/librz/arch/p/analysis/analysis_avr.c)
