# FAT

Tool for reading files stored on Floppy Image

## Usage

```bash
<tool> <pathToIMG> <fileName>
<tool> <pathToIMG> <folderName> <fileName>
```

### IMPORTANT

Make sure to enter file/folder names as 12-byte strings.

Any excess should be padded with spaces and make sure to place file extension at the end of it.

### Example

```bash
./build/tools/fat "./build/main_floppy.img" "TEST    TXT"
```
