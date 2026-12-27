## Exports

rz-bin is able to find exports. For example:

```
$ rz-bin -E /usr/lib64/librz_bin.so | head
ERROR: Cannot determine entrypoint, using 0x00037840.
[Exports]
 nth      paddr      vaddr bind   type  size lib name                                           
------------------------------------------------------------------------------------------------
 460 0x000989d0 0x000989d0 GLOBAL FUNC  2200     rz_bin_dex_symbols
 461 0x002000b0 0x002000b0 GLOBAL FUNC    81     FSEv06_buildDTable_raw
 462 0x0020d7a0 0x0020d7a0 GLOBAL FUNC   175     ZSTDv07_decompressBlock
 463 0x001d7520 0x001d7520 GLOBAL FUNC  7058     LZ4_compress_fast_extState
 464 0x00044970 0x00044970 GLOBAL FUNC    73     rz_bin_object_get_imports
 465 0x0020b9b0 0x0020b9b0 GLOBAL FUNC    24     HUFv07_decompress1X2_usingDTable
```
