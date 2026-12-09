# File Analysis

## 1. File Inspection
| Command | Description |
|---|---|
| `strings` | Extracts readable text from the image file. |
| `xxd`| Displays the file contents in hexadecimal format. |
| `exiftool` | Extracts metadata from files. |
| `hexedit` | Opens the file in a hexadecimal editor. |



## 2. File Extraction

| Command | Description |
|---|---|
| `binwalk`<br>`binwalk -e`<br>`binwalk -Me` | Identifies embedded files and data inside other files.<br>Extracts embedded files.<br>Recursive extraction. |
| `foremost -i input_file -o output_file` | Recovers file based on their file signatures. |
| `dd if=input_file of=output_file bs=1 skip=10`<br>`dd if=input_file of=output_file bs=1 count=10`<br>`dd if=input_file of=output_file bs=1 skip=10 count=20`| Skips the first 10 bytes.<br>Copies the first 10 bytes.<br>Skips the first 10 bytes and copies the next 20 bytes (11-30) |

## 3. PDF Analysis
`pdfextract`

Extracts embedded resources from PDF files.
