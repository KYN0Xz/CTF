# Python Image Processing
**- Useful library:**
```bash
from PIL import Image
```

**- Open an image:**
```bash
img = Image.open("image.png")
```

**- Get image dimensions:**
```bash
img.size
```

**- Acces pixel values:**
```bash
img.load()
```

**- Get a pixel:**
```bash
pixels[0, 0]
```

**- Create an image:**
```bash
img = Image.new("RBG", (width, height), (r, g, b))
```
Or:
```bash
img = Image.new("RBG", (width, height), "color")
```

**- Save an image:**
```bash
img.save("output.png")
```
