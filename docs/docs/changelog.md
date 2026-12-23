# Changelog

## 2026.4.12

### bpm publish

* `enable_publish = "False"` in bpm.tml now stops the command : the message was displayed, but the package was built and published anyway. `bpm unpublish` still works

## 2026.4.11

### bpm package, bpm publish

* the `.opk` package (and its `.tar` file) is no longer built : it is replaced by the `.orx` package, installed by `apt` and `dpkg` on Orix

## 2026.4.10

### bpm build, bpm package

* the file of a library is delivered in `usr/lib/<lib>/<lib>.lib`, without `lib` at the end of the name : `curllib` delivers `usr/lib/curl/curl.lib`. It is no longer in `usr/share/<name>/<version>/`
* the old name (`curllib.lib`) is no longer delivered
* the libraries are still found in the packages built with an older bpm. But an older bpm does not find the ones built with this version
* there is no version in this path : `bpm install` and `bpm add` replace the library already in `orixlibs/`

### bpm doc

* the pages generated from the source files are always written in the folder of the version (`<docsfolder>/<version>/`). If this folder already existed, they were written in `docsfolder`. With `mike_management = "True"`, they are still written in `docsfolder`
* the `.hlp` files are built after the generation of the pages, from `docsfolder` (pages written by hand) and from the folder of the version. If a page is in both folders, the one of the version is used
* a page without text (only titles) is no longer converted to `.hlp`, and no page is created for a source file without documentation
* the list of pages to add in mkdocs.yml contains the folder of the version
* if the version of generatedoc set in bpm.tml is not installed, there is a warning instead of an error, and the `.hlp` files are still built
* `docsfolder` without a `/` at the end works

## 2026.4.9

### bpm publish, bpm unpublish

The libraries (codetype = "lib") are also published for `apt` (`tarlib.orx`). They need a valid `orix_minimal_kernel_version` in bpm.tml.

### bpm package

The files with a name which is not in 8.3 format are not added in the `.orx` package, with a warning : `dpkg` could not install the package. They are still in the `.tgz`.

## 2026.4.8

### bpm build

* the file of a library no longer has `lib` at the end of its name : `tarlib` delivers `usr/share/tarlib/<version>/tar.lib`. The name of the package does not change. The new key `libfile` in bpm.tml sets another name
* `tarlib.lib` is still delivered, for the older versions of bpm and the paths in the makefiles. It will be removed later
* the dependencies are linked with the new name, or with the old one if it does not exist
* a ROM (templatecode = "asm_rom_tpl") is linked without `orix-sdk.lib` if this file is not in orixlibs/ (ex : github actions), with a warning

## 2026.4.7

### bpm package, bpm publish

* a `.orx` package (ustar tar file compressed with zx02) is built with the `.tgz` : it is installed by `apt` and `dpkg` on Orix
* `bpm publish` sends it to the repository, in the folder `<orix_minimal_kernel_version>/<cpu>/<name>/<version>/`, and updates the list `Packages.zx2` read by `apt update`. `bpm unpublish` removes it. Libraries (codetype = "lib") are not concerned
* the zx02 tool is needed (https://github.com/dmsc/zx02). Without it, there is only a warning and the `.tgz` is still published
* the publish key is no longer displayed
* new environment variable `BPM_API_URL`, to test another server

### bpm build

An empty `orixsdk_version` in bpm.tml now displays an error.

### bpm plugins install

When the plugin is already installed, `--replace-for-new-project` now updates the main config, and there is a warning if the version for the next projects is empty.

## 2026.4.6

### bpm build

New key `rambank` in bpm.tml : with `rambank = "True"`, a ROM (templatecode = "asm_rom_tpl") is linked with ram.cfg instead of rom.cfg. It is needed when a lib has variables in the BSS segment (`Missing memory area assignment for segment 'BSS'`).

### All commands

Bugfix : bpm no longer fails when the folder of `oricutron_path` does not exist (ex : path of another computer in bpm.tml, with github actions). Submit is installed only if this folder exists.

### bpm doc

* the folder of `docsfolder` is created if it does not exist
* the list of pages to add in mkdocs.yml is now read from `docsfolder`, not from `docs/`

## 2026.4.4

### bpm build

Bugfix for a ROM (codetype = "rom", templatecode = "asm_rom_tpl") :

* the root of the project (folder `macros`) is now an include folder for all the sources, not only for the main file (`Cannot open include file 'macros/rom_cmd.mac'`)
* the main file (src/<name>.s) is no longer assembled into <name>.lib : it was assembled without the root of the project, and it is assembled and linked on its own
* the main file is assembled with the include folders of the dependencies (orixlibs/<lib>/usr/include/asm/)
* the ROM is linked with <name>.lib (other sources of the project) and the libs of the dependencies, not only with orix-sdk.lib. A map file is produced (bpmtmp/<name>.map)
* <name>.lib is deleted before the build, so the modules of removed sources are not linked anymore

## 2026.3.1

### bpm run

Submit is now downloaded automaticly as a plugin. 

It will be installed in oricutron target path if submit is not present.

This behavior is is important to launch "bpm run"

### bpm build

Bugfix when a binary is build : It produces error when there is no dependencies in bpm.tml
