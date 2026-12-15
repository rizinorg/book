# Creating an rz-pm package of the plugin

::: {.callout-warning}
The `rz-pm` described in this chapter (the bash based script and its `RZPM_*` package files) was removed from Rizin
before the 0.7.0 release, see [rz-pm](../tools/rz-pm/intro.md). The new, separate `rz-pm`
([rizinorg/rz-pm](https://github.com/rizinorg/rz-pm)) reads packages from the `rz-pm-db` repository, where
a package is a YAML-style file with the fields `name`, `version`, `summary`, `description` and `source` (`url`, `hash`,
`directory`, `build_system`, e.g. `meson`, and `build_arguments`). Check its README for the current format: the package
format below is kept for reference only.
:::

Rizin has its own [packaging manager](../tools/rz-pm/intro.md), and we can easily
add newly written plugin for everyone to access.

All packages are located in [rizin-pm](https://github.com/rizinorg/rizin-pm) repository, and have
very simple text format.

```
RZPM_BEGIN

RZPM_GIT "https://github.com/user/mycpu"
RZPM_DESC "[rizin-arch] MYCPU disassembler and analyzer plugins"

RZPM_INSTALL() {
	${MAKE} clean
	${MAKE} all || exit 1
	${MAKE} install RZPM_PLUGDIR="${RZPM_PLUGDIR}"
}

RZPM_UNINSTALL() {
	rm -f "${RZPM_PLUGDIR}/asm_mycpu."*
	rm -f "${RZPM_PLUGDIR}/analysis_mycpu."*
}

RZPM_END
```

Then add it in the `/db` directory of rizin-pm repository and send a pull request to the mainline.


