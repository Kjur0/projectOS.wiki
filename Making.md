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
* [Make](https://www.gnu.org/software/make/) (part of `build-essential`)
* [NASM](http://nasm.us/) for all assembly files (`.asm`)
* [GCC](https://gcc.gnu.org/) for compiling tools from C (`.c` & `.h`) (part of `build-essential`)
* _projectOS toolchain_ (should build itself on first run of `make`, it's `binutils` & `gcc cross` for `i686-elf`)
