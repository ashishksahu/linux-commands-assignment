# Linux Commands Assignment

This repository contains solutions for basic Linux command tasks.

## Tasks Covered

### 1. Creating and Renaming Files/Directories
```bash
mkdir test_dir
cd test_dir
touch example.txt
mv example.txt renamed_example.txt
```

### 2. Viewing File Contents
```bash
cat /etc/passwd
head -n 5 /etc/passwd
tail -n 5 /etc/passwd
```

### 3. Searching for Patterns
```bash
grep "root" /etc/passwd
```

### 4. Zipping and Unzipping
```bash
cd ..
zip -r test_dir.zip test_dir
unzip test_dir.zip -d unzipped_dir
```

### 5. Downloading Files
```bash
wget https://example.com/sample.txt
```

### 6. Changing Permissions
```bash
touch secure.txt
chmod 444 secure.txt
```

### 7. Working with Environment Variables
```bash
export MY_VAR="Hello, Linux!"
echo $MY_VAR
```

---

## Submission
- **Linux_Assignment.docx** contains commands + explanations with screenshots (to be added).
- Push both `.docx` and this `README.md` to your GitHub repository.

