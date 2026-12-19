# Python Encoding Conversions

## 1. ASCII to Character

### chr()
Converts an ASCII/Unicode code point into a character.
```bash
chr(117)
```
*Output:*
```bash
u
```
### ord()
Converts a character into its Unicode code point.
```bash
ord('u')
```
*Output:*
```bash
117
```

## 2. Integer to Hexadecimal

### hex()
Converts an integer to a hexadecimal string.
```bash
hex(10)
```
*Output:*
```bash
0xa
```

## 3. Hexadecimal to Integer

### int()
Converts a string containing a hexadecimal number into an integer.
```bash
a = '0x75'
int(a, 16)
```
*Output:*
```bash
117
```
***Note: The second argument (16) specifies the base***

## 4. Hexadecimal String to Bytes

### bytes.fromhex()
Converts a hexadecimal string into bytes.
```bash
bytes.fromhex('666c6167')
```
*Output:*
```bash
b'flag'
```

## 5. Integer to Binary
### bin()
Converts an integer into a binary string.
```bash
bin(17)
```
*Output:*
```bash
0b10001
```
---
## 6. utf-8 to latin-1
```py
data = data.decode("utf-8").encode("latin-1")
```
