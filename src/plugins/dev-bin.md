# Implementing a new format

## Create a folder with file format name

A bin plugin can be built out of the tree and installed in the user plugin directory
(`rizin -H RZ_USER_PLUGINS`). The example below is a plugin for a made-up format, `MYBIN`, which starts with
the magic `MYB\x01`, followed by the little endian 32 bit entry offset, the little endian 32 bit code size and the code.

**Makefile:**

```Makefile
NAME=bin_mybin
RZ_PLUGIN_PATH=$(shell rizin -H RZ_USER_PLUGINS)
LIBEXT=$(shell rizin -H LIBEXT)
CFLAGS=-g -fPIC $(shell pkg-config --cflags rz_bin)
LDFLAGS=-shared $(shell pkg-config --libs rz_bin)
OBJS=$(NAME).o
LIB=$(NAME).$(LIBEXT)

all: $(LIB)

clean:
	rm -f $(LIB) $(OBJS)

$(LIB): $(OBJS)
	$(CC) $(CFLAGS) $(LDFLAGS) $(OBJS) -o $(LIB)

install:
	mkdir -p $(RZ_PLUGIN_PATH)
	cp -f $(LIB) $(RZ_PLUGIN_PATH)

uninstall:
	rm -f $(RZ_PLUGIN_PATH)/$(LIB)
```

**bin_mybin.c:**

```c
// SPDX-FileCopyrightText: 2025 user
// SPDX-License-Identifier: LGPL-3.0-only

#include <rz_bin.h>
#include <rz_lib.h>

#define MYBIN_MAGIC "MYB\x01"

typedef struct {
	ut32 entry; ///< offset of the first instruction
	ut32 code_size; ///< size of the code that follows the 8 bytes header
} MyBinHeader;

static bool check_buffer(RzBuffer *b) {
	ut8 magic[4];
	if (rz_buf_read_at(b, 0, magic, sizeof(magic)) != sizeof(magic)) {
		return false;
	}
	return !memcmp(magic, MYBIN_MAGIC, sizeof(magic));
}

static bool load_buffer(RzBinFile *bf, RzBinObject *obj, RzBuffer *buf, Sdb *sdb) {
	MyBinHeader *hdr = RZ_NEW0(MyBinHeader);
	if (!hdr) {
		return false;
	}
	if (!rz_buf_read_le32_at(buf, 4, &hdr->entry) || !rz_buf_read_le32_at(buf, 8, &hdr->code_size)) {
		free(hdr);
		return false;
	}
	obj->bin_obj = hdr;
	return true;
}

static void destroy(RzBinFile *bf) {
	free(bf->o->bin_obj);
}

static RzBinInfo *info(RzBinFile *bf) {
	RzBinInfo *ret = RZ_NEW0(RzBinInfo);
	if (!ret) {
		return NULL;
	}
	ret->file = rz_str_dup(bf->file);
	ret->type = rz_str_dup("ROM");
	ret->machine = rz_str_dup("My CPU");
	ret->os = rz_str_dup("mycpu");
	ret->arch = rz_str_dup("mycpu");
	ret->bits = 32;
	ret->has_va = true;
	return ret;
}

static RzPVector /*<RzBinSection *>*/ *sections(RzBinFile *bf) {
	const MyBinHeader *hdr = bf->o->bin_obj;
	RzPVector *ret = rz_pvector_new((RzPVectorFree)rz_bin_section_free);
	RzBinSection *sec = RZ_NEW0(RzBinSection);
	if (!ret || !sec) {
		rz_pvector_free(ret);
		free(sec);
		return NULL;
	}
	sec->name = rz_str_dup("code");
	sec->paddr = 12;
	sec->size = hdr->code_size;
	sec->vaddr = 0x1000;
	sec->vsize = hdr->code_size;
	sec->perm = RZ_PERM_RX;
	rz_pvector_push(ret, sec);
	return ret;
}

static RzPVector /*<RzBinAddr *>*/ *entries(RzBinFile *bf) {
	const MyBinHeader *hdr = bf->o->bin_obj;
	RzPVector *ret = rz_pvector_new((RzPVectorFree)free);
	RzBinAddr *addr = RZ_NEW0(RzBinAddr);
	if (!ret || !addr) {
		rz_pvector_free(ret);
		free(addr);
		return NULL;
	}
	addr->paddr = 12 + hdr->entry;
	addr->vaddr = 0x1000 + hdr->entry;
	rz_pvector_push(ret, addr);
	return ret;
}

RzBinPlugin rz_bin_plugin_mybin = {
	.name = "mybin",
	.desc = "MYBIN format",
	.license = "LGPL3",
	.load_buffer = &load_buffer,
	.destroy = &destroy,
	.check_buffer = &check_buffer,
	.sections = &sections,
	.entries = &entries,
	.info = &info,
};

#ifndef RZ_PLUGIN_INCORE
RZ_API RzLibStruct rizin_plugin = {
	.type = RZ_LIB_TYPE_BIN,
	.data = &rz_bin_plugin_mybin,
	.version = RZ_VERSION,
};
#endif
```

The plugin is selected for a file when its `check_buffer` function returns `true`, the other callbacks of `RzBinPlugin`
(see `librz/include/rz_bin.h`) are optional and give the information shown by `iI`, `iS`, `ie`, `is`, `ii` etc.
After `make && make install` the plugin is listed by `Li` and used when a file with the magic is opened:

```
$ printf 'MYB\x01\x04\x00\x00\x00\x08\x00\x00\x00\x00\x01\x00\x01\x00\x00\x00\x01' > t.myb
$ rizin -q -c 'Li~mybin;iS;ie' t.myb
mybin        LGPL3                     MYBIN format
     paddr size      vaddr vsize align perm name type flags
------------------------------------------------------------
0x0000000c  0x8 0x00001000   0x8   0x0 -r-x code      
     vaddr      paddr     hvaddr      haddr type
----------------------------------------------------
0x00001004 0x00000010 ---------- ---------- program
```

To add the plugin to Rizin itself, put the file in `librz/bin/p/bin_mybin.c` and add `'mybin'` to `bin_plugins_list` and
`'p/bin_mybin.c'` to the sources in `librz/bin/meson.build`, as it is done for `nes` (`librz/bin/p/bin_nes.c`).
The `rizin_plugin` symbol is exported only when `RZ_PLUGIN_INCORE` is not defined.

### Some Examples

* Java - [https://github.com/rizinorg/rizin/commit/7cfddb1da8204587cdc1ba1a26bc07c9fee403dc](https://github.com/rizinorg/rizin/commit/7cfddb1da8204587cdc1ba1a26bc07c9fee403dc)
* Zimgz - [https://github.com/rizinorg/rizin/commit/d1351cf836df3e2e63043a6dc728e880316f00eb](https://github.com/rizinorg/rizin/commit/d1351cf836df3e2e63043a6dc728e880316f00eb)
* OMF - [https://github.com/rizinorg/rizin/commit/44fd8b2555a0446ea759901a94c06f20566bbc40](https://github.com/rizinorg/rizin/commit/44fd8b2555a0446ea759901a94c06f20566bbc40)
