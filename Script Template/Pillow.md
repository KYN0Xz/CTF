# Pillow

### Simple image scan
```py
from PIL import Image
img = Image.open(" ")
width, height = img.size
pixels = img.load()

for x in range(width):
  for y in range(height):
    r, g, b = pixels[x, y]
    # r, g, b, a = pixels[x, y]
```

---

### Reverse pixels scanning
```py
from PIL import Image
img = Image.open(" ")
width,height = img.size
pixels = img.load()

for x in range(width-1, -1, -1):
    for y in range(height-1, -1, -1):
        r, g, b = pixels[x, y]
```

---

### Print unrepeated pixels
```py
from PIL import Image
img = Image.open(" ")
width, height = img.size
pixels = img.load()

pix = set()

for x in range(width):
  for y in range(height):
    pix.add(pixels[x,y])

print(pix)
```
---

### Change pixels
```py
from PIL import Image
img = Image.open(" ")
width, height = img.size
pixels = img.load()

for x in range(width):
  for y in range(height):
    r, g, b = pixels[x, y]
    if <condition>:
        pixels[x, y] = (<r,g,b>)

img.save("out.png")
```
---

### Extract LSB
```py
from PIL import Image

img = Image.open(" ").convert("RGB")

width, height = img.size
pixels = img.load()

bits = []

for x in range(width):
    for y in range(height):
        r, g, b = pixels[x, y]

        # Mode 1: Red
        bits.append(str(r & 1))

        # Mode 2: Green
        #bits.append(str(g & 1))

        # Mode 3: Blue
        #bits.append(str(b & 1))

        # Mode 4: RGB
        #bits.append(str(r & 1))
        #bits.append(str(g & 1))
        #bits.append(str(b & 1))


binary = ''.join(bits)

print(binary)

```
---

### Extract MSB
```py
from PIL import Image

img = Image.open("chall.png").convert("RGB")

width, height = img.size
pixels = img.load()

bits = []

for x in range(width):
    for y in range(height):
        r, g, b = pixels[x, y]

        # Mode 1: Red
        bits.append(str((r >> 7) & 1))

        # Mode 2: Green
        #bits.append(str((g >> 7) & 1))

        # Mode 3: Blue
        #bits.append(str((b >> 7) & 1))

        # Mode 4: RGB
        #bits.append(str((r >> 7) & 1))
        #bits.append(str((g >> 7) & 1))
        #bits.append(str((b >> 7) & 1))


binary = ''.join(bits)

print(binary)

```
---

### Create new image

```py
from PIL import Image
#img = Image.new("RGB", (width, height), "color")
#img = Image.new("RBG", (width, height), (r, g, b))
width, height = img.size
pixels = img.load()

for x in range(width):
    for y in range(height):
        pixels[x, y] = (255, 0, 0)

img.save(" ")
```

---
### Inspect image before starting
```py
from PIL import Image
img = Image.open(" ")

print(img.format)  # image format
print(img.mode)    # image colors mode -> like rgb , rgba , grayscale
print(img.size)    # width and height
```

### Convert modes
```py
img = Image.open(" ")

img = img.convert("RGB")
# img = img.convert("RGBA")
# img = img.convert("L")
```

---

### Split RGB channels

```py
from PIL import Image
img = Image.open(" ").convert("RGB")

r, g, b = img.split()

r.save("red.png")
g.save("green.png")
b.save("blue.png")
```
