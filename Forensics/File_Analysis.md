# File Analysis

## 1. File Inspection

### strings
Extracts readable strings from binary files.
```bash
strings filename
```

### xxd
Displays file contents in hexadecimal format.
```bash
xxd filename
```

### hexedit
Opens a file in a hexadecimal editor.
```bash
hexedit filename
```

### exiftool
Extracts metadata from files.
```bash
exiftool filename
```

# 2. File Extraction

### binwalk
Identifies embedded files and data inside other files.
```bash
binwalk filename
```
*Extract embedded files:*
```bash
binwalk -e filename
```
*Recursive extraction:*
```bash
binwalk -Me filename
```

### foremost
Recovers file based on their file signatures.
```bash
foremost -i input_file -o output_file
```
*Quick mode:*
```bash
foremost -q -i input_file -o output_file
```

### dd
**1. skip**

Skips a specified number of input blocks before starts to read.
```bash
dd if=input_file of=output_file bs=1 skip=10
```
*Skips the first 10 bytes and starts reading from byte 11.*

**2. count**

Specifies the number of input blocks to copy.
```bash
dd if=input_file of=output_file bs=1 count=20
```
*Copies the first 20 bytes of the input file.*

**3. skip+count**

Skips a specified number of blocks and copies the specified number of subsequent blocks.
```bash
dd if=input_file of=output_file bs=1 skip=10 count=20
```
*Skips the first 10 bytes and extracts the next 20 bytes (bytes 11-30).*

## 3. PDF Analysis

### pdfextract
Extracts embedded resources from PDF files.
```bash
pdfextract filename.pdf
```
Other useful commands in PDF files:
```bash
exiftool filename.pdf
strings filename.pdf
binwalk filename.pdf
```

## 4. Image Analysis
Useful tools:
- Pillow (Python)
- GIMP
- ImageMagick

Useful commands:
```bash
exiftool image.png
strings image.png
binwalk image.png
hexedit image.png
xxd image.png
```

Useful techniques:
- RGB channel seperation
- Pixels manipulation
- Image resizing and cropping
- Header and footer inspection
