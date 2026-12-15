# Changelog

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
