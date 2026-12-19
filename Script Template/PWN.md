# PWN

## 1. Basic PWN
```python
from pwn import *
import sys

fileName = './chall'
e = ELF(fileName)
p = process(fileName)
context.arch = 'amd64'

if 'r' in sys.argv:
    p = remote('IP', PORT)

if 'd' in sys.argv:
    gdb.attach(p, '''
        b *main
    ''')

payload = b''

p.sendline(payload)
p.interactive()
```

## 2. 
