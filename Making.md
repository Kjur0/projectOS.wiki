# Make

The easiest way to make the file is though Make.

Just make sure you have all essential components (see [Dependencies](#dependencies)) and run simple command:
```bash
make -s floppy_image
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

# Dependencies

Please use any Debian/Ubuntu based linux (you can use `WSL` if you're on Windows)

You will need:
* [Make](https://www.gnu.org/software/make/) (part of `build-essential`)
* [GCC](https://gcc.gnu.org/) for compiling tools from C (`.c` & `.h`) (part of `build-essential`)
* [libgmp3](https://gmplib.org/), [libmpc](https://www.multiprecision.org/mpc/), [libmpfr](https://www.mpfr.org/) are additional libraries for C (`.c` & `.h`)
* [NASM](http://nasm.us/) for all assembly files (`.asm` & `.inc`)
* [mtools](https://www.gnu.org/software/mtools/manual/mtools.html) for manipulating `.img` file
* [_projectOS toolchain_](#toolchain) is a special set of tools for compiling C (`.c` & `.h`)

#### Dependency install command

```bash
sudo apt install build-essential libgmp3-dev libmpc-dev libmpfr-dev nasm mtools
```

### Toolchain

_projectOS toolchain_ is a special set of tools, compilers, headers and utilities that allow compiling C (`.c` & `.h`) and making `.bin` files targeting `i686-elf` with full support for **`projectOS`**

#### Tools:

* [Binutils](https://www.gnu.org/software/binutils/)
  * using version: `2.41`
  * additional settings:
    * `with-sysroot`
    * `disable-nls`
* [GCC](https://gcc.gnu.org/) Cross Compiler for **`projectOS`**
  * using version: `13.2.0`
  * languages: `C`,`C++`
  * additional settings:
    * `disable-nls`
    * `without-headers`

#### Toolchain dependencies

* [Make](https://www.gnu.org/software/make/) (part of `build-essential`)
* [GCC](https://gcc.gnu.org/) for compiling tools from C (`.c` & `.h`) (part of `build-essential`)
* [bison](https://www.gnu.org/software/bison/) for parsing C (`.c` & `.h`)
* [flex](https://github.com/westes/flex) for lexical analysis
* [libgmp3](https://gmplib.org/), [libmpc](https://www.multiprecision.org/mpc/), [libmpfr](https://www.mpfr.org/) are additional libraries for C (`.c` & `.h`)
* [texinfo](https://www.gnu.org/software/texinfo/) for creating documentation

#### Toolchain deploy command

```bash
sudo apt install build-essential bison flex libgmp3-dev libmpc-dev libmpfr-dev texinfo
make toolchain
```