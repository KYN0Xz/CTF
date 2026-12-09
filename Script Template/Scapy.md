# Scapy

### Simple scapy scan and print
```py
from scapy.all import *
packets = rdpcap(' ')

for p in packets:
  p.show()
```

---

### Reading packets and indexes
```py
from scapy.all import *
packets = rdpcap(' ')

for i,p in enumerate(packets): # p will be a packet every time and i will be 0,1,2,3,4,5
  print(f"\n\n\n --- {i} --->")
  p.show()
```

---

Check if a packet has a layer or not
```py
if p.haslayer(TCP):
```

Accessing layer attributes 
```py
p[IP].dst # IP layer -> dst attribute
```

---
## Accessing and getting packet information (basic)
```py
print(p.time)       # Timestamp
print(p.summary())  # Short summary
print(p.len)        # Packet length
print(p.src)        # Source (if available)
print(p.dst)        # Destination (if available)
```
---

### Extract Raw payload
```py
from scapy.all import *
packets = rdpcap(" ")

for p in packets:
    if p.haslayer(Raw):
        print(p[Raw].load)
```

for example if you want extract TCP layer payload:
```py
for p in packets:
    if p.haslayer(TCP) and p.haslayer(Raw):
        print(p[Raw].load)
```


if you want extract load to a specific file:
```py
from scapy.all import *
packets = rdpcap(" ")

data = b''

for p in packets:
    if p.haslayer(Raw):
        data += p[Raw].load

with open(" ", "wb") as f:
    f.write(data)
```
