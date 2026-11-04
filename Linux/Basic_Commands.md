# Linux Basic Commands

## 1. Navigation Commands

### - pwd
Displays the current path.
```bash
pwd
```

### - cd
Changes the current directory.
```bash
cd folder_name
```
Moves back to the parent directory.
```bash
cd ..
```
Moves to the home directory.
```bash
cd ~
```

## 2. File Operations

### - cat
Displays the contents of a file.
```bash
cat file.txt
```

### - touch
Creates an empty file.
```bash
touch file.txt
```

### - rm
Removes a file.
```bash
rm file.txt
```

Remove files and directories forcefully:
```bash
rm -rf folder_name
```

## 3. Directory Management

### - mkdir
Creates a new directory.
```bash
mkdir folder_name
```

### - rmdir
Removes an empty directory.
```bash
rmdir folder_name
```

## 4. File and Directory Information

### - file
Identifies the type of a file.
```bash
file filename
```
### - stat
Displays detailed file information, including size and permissions.
```bash
stat filename
```
### - head
Displays the first x lines.
```bash
head -n x
```
### - tail
Displays the last x lines.
```bash
tail -n x
```

## 5. Searching in Files

### - grep
Displays lines that match the specified pattern.
```bash
grep "pattern"
```

Search through files in a directory for the specified pattern:
```bash
grep -r "pattern"
```
Displays lines that do **NOT** match the specified pattern:
```bash
grep -v "pattern"
```

## 6. Writing to Files

### - echo
**Writes text to a file.**

Overwrite file content:
```bash
echo "Hello World" > file.txt
```
Append text to an existing file:
```bash
echo "Hello World" >> file.txt
```
