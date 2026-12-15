## Pattern Matching Search

The `/p` command allows you to apply repeated pattern searches on IO backend storage. It is possible to identify
repeated byte sequences without explicitly specifying them. The only command's parameter sets minimum detectable
pattern length.
Here is an example, searching for the repeated patterns of 3 bytes in a 18 bytes buffer (`rizin malloc://18`) that
holds the bytes `ABCDABCDABCDXYXYXY`:

```
[0x00000000]> wx 414243444142434441424344585958595859
[0x00000000]> /p 3
-- 0 12
Searching patterns between 0x00000000 and 0x00000012

bytes: 0: 414243
found: 0: 0x00000000 0x00000004 0x00000008 
count: 0: 3

bytes: 1: 444142
found: 1: 0x00000003 0x00000007 
count: 1: 2

```

For every pattern found more than once, the command prints:

- `bytes`: the bytes of the pattern;
- `found`: the addresses where the pattern was found, starting from the first one;
- `count`: how many times the pattern was found.

The report is printed on the standard error, together with the `Searching patterns` message.
