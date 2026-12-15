# Debugging

It is common to have an issues when you write a plugin, especially if you do this for the first
time. This is why debugging them is very important. The first step for debugging is
to set an environment variable (`RZ_LOGLEVEL`, see `rizin -h`) to show the informational messages
(`2`) when running Rizin instance. The plugin directories can be shown with `rizin -H` (`RZ_USER_PLUGINS`,
`RZ_LIB_PLUGINS`), plugins are loaded from those directories and from the one set in the `RZ_LIB_PLUGINS`
environment variable:

```
$ RZ_LOGLEVEL=2 rizin /bin/ls
INFO: Cannot open directory '/usr/lib/rizin/plugins'
INFO: Loading /home/user/.local/lib/rizin/plugins/asm_mycpu.so
INFO: Loading /home/user/.local/lib/rizin/plugins/nosym.so
INFO: Cannot find symbol 'rizin_plugin' in library '/home/user/.local/lib/rizin/plugins/nosym.so'
...
```

A plugin that was built for a different Rizin version (only the major and minor numbers are compared) is skipped,
and this is reported only with the debug level (`RZ_LOGLEVEL=0`):

```
$ RZ_LOGLEVEL=0 rizin /bin/ls
...
INFO: Loading /home/user/.local/lib/rizin/plugins/asm_oldcpu.so
DEBUG: rz_lib_open: skip plugin /home/user/.local/lib/rizin/plugins/asm_oldcpu.so because for a different Rizin version (0.9.0 vs 0.10.0)
...
```
