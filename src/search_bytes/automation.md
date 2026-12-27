## Search Automation

The `cmd.hit` configuration variable is used to define a Rizin command to be executed when a matching entry
is found by the search engine. If you want to run several commands, separate them with `;`. Alternatively, you can
arrange them in a separate script, and then invoke it as a whole with `. script-file-name` command.
For example:

```
[0x00000000]> e cmd.hit="p8 8"
[0x00000000]> /z lib l ascii
6c696236342f6c64
6c6962635f737461
6c69626361702e73
6c6962632e736f2e
6c6962732f002200
WARNING: |lib| < search.str.min_length so some search hits may be hidden. Set search.str.min_length to 3 to see them.
```
