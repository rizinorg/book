## Configuring Search Options

The Rizin search engine can be configured through several configuration variables, modifiable with the `e` command.

```
[0x00000000]> ell cmd.hit
             cmd.hit =  (string); Command to run on every search hit. 
         cmd.hitinfo = 1 (integer,bind); Show info when a tracepoint/breakpoint is hit 

[0x00000000]> ell search
        search.align = 1 (integer,bind); Address alignment (searches only if 'address % search.align == 0'). 
search.case_sensitive = smart (string,bind); Set grep(~) as case smart/sensitive/insensitive [insensitive, sensitive, smart]
        search.chunk = 0 (integer); Chunk size for /+ (default size is asm.bits/8) 
   search.contiguous = true (bool,bind); Accept contiguous/adjacent search hits 
     search.distance = 0 (integer); Search string distance 
    search.esilcombo = 8 (integer); Stop search after N consecutive hits 
        search.flags = true (bool,bind); All search results are flagged, otherwise only printed 
         search.from = 0 (integer); Search start address (inclusive) 
           search.in = io.maps (string,bind); Specify search boundaries [io.maps.rw, block, bin.sections.rx, io.maps.rwx, dbg.heap, io.map, dbg.maps.rwx, io.maps.r, bin.sections.r, dbg.maps.r, io.maps.x, analysis.fcn, bin.sections.x, analysis.bb, dbg.maps.rw, dbg.maps.x, dbg.map, io.maps.wx, bin.sections.wx, raw, bin.section, bin.sections.rw, bin.sections.rwx, io.maps, dbg.maps.rx, dbg.maps.wx, bin.sections, dbg.stack, io.maps.rx, dbg.maps]
        search.kwidx = 0 (integer,bind); Store last search index count 
  search.max_threads = 0 (integer,bind); Maximum core number. '0' for all cores. '?' to show available. 
      search.maxhits = 0 (integer); Maximum number of hits ('0' means no limit) 
      search.overlap = false (bool,bind); Look for overlapped search hits 
       search.prefix = hit (string); Prefix name in search hits label 
         search.show = true (bool,bind); Show search results 
search.show_progress = num_hits (string,bind); Show the search process (false, num_hits, intervals) [num_hits, intervals, false]
search.str.check_ascii_freq = 1 (integer,bind); If true, perform check on ASCII frequencies when looking for false positives during string search 
search.str.max_length = 2048 (integer,bind); Maximum string length (in number of characters). 
search.str.max_region_size = 0xa00000 (integer,bind); Maximum allowable size for the string search interval between two memory regions. 
search.str.min_length = 4 (integer,bind); Smallest string length (in number of characters). 
search.str.raw_alignment = 0x10000 (integer,bind); Memory search interval alignment used for the raw string search (RzBin only. Use search.align for /z). 
           search.to = 0xffffffffffffffff (integer,bind); Search end address (exclusive) 
```

The `search.flags` boolean variable instructs the search engine to flag hits so that they can be referenced later.
A currently running search can be interrupted with the `Ctrl-C` keyboard sequence.
