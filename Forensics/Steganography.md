# Steganography

## 1. Image Steganography

### - steghide

Extracts hidden data from supported image and audio files.

Check for embedded data:

```bash
steghide info image.jpg
```

Extract hidden data:

```bash
steghide extract -sf image.jpg
```

### - zsteg

Analyzes PNG and BMP files for hidden data.

Analyze an image:

```bash
zsteg image.png
```

Check all known methods:

```bash
zsteg -a image.png
```

## Image Steganography Techniques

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

## 2. Audio Steganography

### Useful Tools

| Tool | Description |
| --- | --- |
| Audacity | Analyzes audio signals and spectrograms. |
| Sonic Visualiser | Visualizes and analyzes audio signals. |
| `steghide` | Extracts hidden data from supported audio formats. |


## Audio Steganography Techniques

* Spectrogram Analysis

Visualizing audio frequencies over time to identify hidden patterns or text.
* Waveform Analysis

Inspecting the amplitude of an audio signal over time.
* Frequency Analysis

Identifying unusual frequency components.
* Channel Separation

Analyzing left and right audio channels independently.
* Audio Reversal

Reversing audio playback to reveal hidden messages.
* Speed and Pitch Adjustment

Changing playback speed or pitch to identify hidden information.

