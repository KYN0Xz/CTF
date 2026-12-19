# Pillow

### Simple image scan
```py
from PIL import Image
img = Image.open(" ")
width, heigth = img.size
pixels = img.load()

for x in range(width):
  for y in range(height):
    r, g, b = pixels[x, y]
    # r, g, b, a = pixels[x, y]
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
width, heigth = img.size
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
img = Image.open(" ")
width, height = img.size
pixels = img.load()

bits = ""

for x in range(width):
  for y in range(height):
    r, g, b = pixels[x, y]

    bits += str(r & 1)
    # bits += str(g & 1)
    # bits += str(b & 1)

print(bits)
```
---

### Extract MSB
```py
from PIL import Image
img = Image.open(" ")
width, height = img.size
pixels = img.load()

bits = ""

for x in range(width):
  for y in range(height):
    r, g, b = pixels[x, y]

    bits += str((r >> 7) & 1)
    # bits += str((g >> 7) & 1)
    # bits += str((b >> 7) & 1)

print(bits)
```
---

### Create new image

```py
from PIL import Image
#img = Image.new("RGB", (width, height), "color")
#img = Image.new("RBG", (width, height), (r, g, b))
w, h = img.size
pixels = img.load()

for y in range(h):
    for x in range(w):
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

### Reverse pixels scanning
```py
from PIL import Image
img = Image.open(" ")
w,h = img.size
pixels = img.load()

for y in range(h-1, -1, -1):
    for x in range(w-1, -1, -1):
        r, g, b = pixels[x, y]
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
