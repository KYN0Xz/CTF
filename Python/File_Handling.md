# Python File Handling

### - Reading a binary file
```py
with open("file.bin", "rb") as f:
  f = f.read()
```
---

### - Writing a binary file
```py
with open("output", "wb") as f:
  f.write(binary)
```
---
### Reverse byte order
```py
with open("image.png", "rb") as f:
    data = f.read()

data = data[::-1]

with open("fixed.png", "wb") as f:
    f.write(data)
```
---
### Reverse byte order in x-byte blocks
```py
x = 

with open("image.png", "rb") as f:
    data = bytearray(f.read())

for i in range(0, len(data), x):
    data[i:i+x] = data[i:i+x][::-1]

with open("fixed.png", "wb") as f:
    f.write(data)
```
