## Searching Backwards

Sometimes you want to find a keyword backwards. This is, before the current offset. There is no dedicated command for
this anymore (the old `/b` command does not exist), but you can search only the range which precedes the current
offset by restricting the search with `search.from` and `search.to`:

```
[0x00001669]> e search.from=0
[0x00001669]> e search.to=0x1669
[0x00001669]> /x 90
0x000006a8 1 hit.bytes.0
```

The same restriction works for the other search subcommands (`/z`, `/a`, ...), since they all honor `search.from`,
`search.to` and `search.in`. To search again forward from the current offset, set `search.from` to it and restore
`search.to`:

```
[0x00001669]> e search.from=0x1669
[0x00001669]> e search.to=0xffffffffffffffff
[0x00001669]> /x 90
0x00001968 1 hit.bytes.0
0x00001c68 1 hit.bytes.1
0x00001f68 1 hit.bytes.2
...
```
