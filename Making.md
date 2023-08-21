# Make

The easiest way to make the file is though Make.

Just make sure you have all essential components (see [Dependencies](#dependencies)) and run simple command:
```bash
make all
```

# Options

All make options are:
* `all` - makes Floppy Disk image with all tools
* `floppy_image` - makes Floppy Disk image without any tools
* `kernel` - only makes kernel files
* `bootloader` - only makes bootloader files
* `clean` - cleans build folder (THIS WILL PERNAMENTLY DELETE ALL FILES FROM `build` FOLDER)
* `always` - makes working environment (creates folders)
* `tools_fat` - makes tools related to FAT filesystem

Additionally, you can enter `src` directory to make specific parts (just go to folder with specific part):
* `all` - makes specifical part
* `clean` - deletes specific part component file (`.bin`) from `build` folder

# Dependencies

Please use any Debian/Ubuntu based linux (you can use `WSL` if you're on Windows)

You will need:
* [Make](https://www.gnu.org/software/make/)
* [NASM](http://nasm.us/) for all assembly files (`.asm`)
* [GCC](https://gcc.gnu.org/) for compiling tools from C (`.c` inside `tools`)
* [Open Watcom Copiler & Linker](https://open-watcom.github.io/) for compiling and linking system from C (`.c`&`.h`&`.lnk` inside `src`)

### Open Watcom

Please install [THIS EXACT Open Watcom v2 Fork build](https://github.com/open-watcom/open-watcom-v2/releases/tag/Current-build)

To install you will need to `chmod +x ` the installer and then run it in `sudo` mode. Make sure to choose this settings:
1. Must install to `usr/bin/watcom`
2. Must be `Selective install`
3. Must:
  * `Include 16-bit compilers: ` Please select all the compilers
  * `Host operating system: ` Please choose: `Linux x64 64-bit (experimental)`

If you install Open Watcom without needed components it will not compile


