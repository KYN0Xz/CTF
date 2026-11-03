# Linux Basic Commands

## 1. Navigation Commands

### pwd
Display the current path:
```bash
pwd
```

### cd
Change the current directory:
```bash
cd folder_name
```
Go back to the parent directory:
```bash
cd ..
```
Go to the home directory:
```bash
cd ~
```

## 2. File Operations

### cat
Display the contents of a file:
```bash
cat file.txt
```

### touch
Create an empty file:
```bash
touch file.txt
```

### rm
Remove a file:
```bash
rim file.txt
```

## rm -rf
Remove files and directories forcefully:
```bash
rm -rf folder_name
```

## 3. Directory Management

### mkdir
Create a new directory:
```bash
mkdir folder_name
```

### rmdir
Remove an empty directory:
```bash
rmdir folder_name
```

## 4. File Identification

### file
Identify the type of a file:
```bash
file filename
```

## 5. Searching in files

### grep -r
Search throught files in a directory:
```bash
grep -r "pattern"
```
### grep -v
Display lines that do NOT match the specified pattern:
```bash
grep -v "pattern" file.txt
```
Combine commands using a pipe:
```bash
grep -r "flag" | grep -v "fake"
```

## 6. Writing to Files

### echo
***Write text to a file***

Overwrite file content:
```bash
echo "Hello World" > file.txt
```
Append text to an existing file:
```bash
echo "Hello World" >> file.txt
```
