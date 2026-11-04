# Steganography

## 1. Steganography Commands

### steghide
Extracts hidden data from supported image and audio files.

*Check for embedded data:*
```bash
steghide info image.jpg
```
*Extract hidden data:*
```bash
steghide extract -sf image.jpg
```
### zsteg
Analyzes PNG and BMP files for hidden data

*Analyze an image:*
```bash
zsteg image.png
```

*Check all known methods:*
```bash
zsteg -a image.png
```

## 2. Image Steganography Techniques

**- LSB/MSB**

Extracting hidden information from the least/most significant bits of pixels values.

*LSB:*
```bash
channel_x & 1
```
*MSB:*
```bash
(channel_x >> 7) & 1
```

**- RGB Channel Analysis**

Analyzing Red, Green, and Blue channels separately.

**- Pixel Manipulation**

Analyzing or modifying pixel values to reveal hidden information.


