# Image Forensics

## 1. Useful Tools

| Tool | Description |
|---|---|
| Pillow | Image processing and pixel manipulation |
| GIMP | Image editing and channel inspection |
| ImageMagick | Image analysis and manipulation |
| Stegsolve | Bit-plane and color channel analysis |

## 2. Useful Commands

| Command | Description |
|---|---|
| `file image.png` | Identifies the file type and format. |
| `exiftool image.png`| Extracts image metadata. |
| `strings image.png` | Extracts readable text from the image file. |
| `binwalk image.png` | Detects embedded files and hidden data. |
| `xxd image.png` | Displays the file contents in hexadecimal format. |
| `hexedit image.png` | open the file in a hexadecimal editor. |


## 3. Image Analysis Techniques

### - **RGB Channel Separation** 
Analyze Red, Green, and Blue channels independently.

### - **Pixel Manipulation** 
Inspect and modify individual pixel values.

### - **Header and Footer Inspection** 
Check file signatures and extra data.

### - **Image Resizing and Cropping** 
Investigate hidden image regions.

### - **Color Inversion** 
Reveal hidden visual patterns.

### - **Contrast Adjustment** 
Make hidden details more visible.

### - **Bit Depth Analysis** 
Inspect the number of bits used per color channel.


