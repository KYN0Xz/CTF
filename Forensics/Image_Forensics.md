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
| `file` | Identifies the file type and format. |
| `exiftool`| Extracts image metadata. |
| `strings` | Extracts readable text from the image file. |
| `binwalk` | Detects embedded files and hidden data. |
| `xxd` | Displays the file contents in hexadecimal format. |
| `hexedit` | Opens the file in a hexadecimal editor. |
| `steghide extract -sf` | Extracts hidden data from supported image and audio files. |
| `zsteg` | Analyzes PNG files for hidden data. |

* Note:
Extract hidden data (steghide)

## 3. Image Analysis Techniques

### - LSB / MSB

Extracting hidden information from the least/most significant bits of pixel values.

**LSB (Least Significant Bit):**

```python
channel_x & 1
```

**MSB (Most Significant Bit):**

```python
(channel_x >> 7) & 1
```

### - RGB Channel Analysis

Analyzing Red, Green, and Blue channels separately to detect hidden information.

### - Pixel Manipulation

Analyzing or modifying pixel values to reveal hidden information.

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


