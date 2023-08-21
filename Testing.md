# Emulating

To emulate I recommend using [QEMU](http://qemu.org/)

## Configuration

Just install `qemu-system`

## Usage

```bash
qemu-system-i386 -fda build/main_floppy.img
```

# Debugging

To debug I use [bochs](https://bochs.sourceforge.io/)

## Configuration

`bochs_config` file should look like this:
```yaml
megs: 128
romimage: file=/usr/share/bochs/BIOS-bochs-latest, address=0xfffe0000
vgaromimage: file=/usr/share/bochs/VGABIOS-lgpl-latest
floppya: 1_44=build/main_floppy.img, status=inserted
boot: floppy
mouse: enabled=0
display_library: sdl2, options="gui_debug"
```

## Usage

```bash
bochs -f bochs_config
```