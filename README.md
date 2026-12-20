# Linux Commands and File Management

## 📌 About

This repository contains practical exercises on basic Linux commands performed using Ubuntu. It covers file and directory management, system information, text processing, searching, sorting, output redirection, and pipes.

## 🎯 Objectives

- Understand basic Linux terminal commands.
- Learn file and directory operations.
- Practice viewing and managing file contents.
- Understand file permissions and directory listings.
- Learn text searching and sorting operations.
- Understand input/output redirection and pipes.

## 🛠️ Environment Used

- Operating System: Ubuntu Linux
- Platform: Windows Subsystem for Linux (WSL)
- Terminal: Ubuntu Terminal
- Shell: Bash

## 💻 Commands Practiced

### 1. Directory Navigation and Listing Commands

| Command | Description |
|---|---|
| `pwd` | Displays the current working directory |
| `ls` | Lists files and directories |
| `ls -l` | Displays detailed file information |
| `ls -a` | Displays all files, including hidden files |
| `clear` | Clears the terminal screen |

### 2. File and Directory Management Commands

| Command | Description |
|---|---|
| `touch` | Creates an empty file |
| `mkdir` | Creates a directory |
| `rmdir` | Removes an empty directory |
| `cat` | Displays file contents |
| `cp` | Copies files |
| `mv` | Renames or moves files |
| `rm` | Deletes files |

### 3. File Viewing Commands

| Command | Description |
|---|---|
| `more` | Displays file contents page by page |
| `head` | Displays the beginning of a file |
| `tail` | Displays the end of a file |
| `cat` | Displays the complete file contents |

### 4. Date and Calendar Commands

The `date` command displays the current system date and time.

```bash
date
date "+%d-%m-%Y"
date "+%H:%M:%S"
```

The `cal` command displays the calendar.

```bash
cal
cal -y
cal 12 2026
```

### 5. User Information Commands

The `who` command displays information about logged-in users.

```bash
who
who -H
who -q
who -b
```

The `whoami` command displays the current username.

```bash
whoami
```

### 6. Echo Command

The `echo` command displays text on the terminal.

```bash
echo "Hello"
echo -e "Hello\nBhargavi"
echo -n "Hello"
echo $HOME
```

- `-e` – Enables interpretation of escape characters.
- `\n` – Creates a new line.
- `-n` – Prevents the trailing newline.
- `$HOME` – Displays the home directory path.

### 7. History Command

The `history` command displays previously executed commands.

```bash
history
```

Useful keyboard shortcuts:

- Up Arrow – Previous command.
- Down Arrow – Next command.
- Ctrl + R – Search command history.
- `!!` – Executes the previous command.

### 8. Word Count Command (wc)

The `wc` command counts lines, words, and bytes in a file.

```bash
wc name.txt
wc -l name.txt
wc -w name.txt
wc -c name.txt
```

- `-l` – Counts lines.
- `-w` – Counts words.
- `-c` – Counts bytes.

### 9. Sort Command

The `sort` command arranges file contents alphabetically or numerically.

Create a sample file:

```bash
echo -e "Mango\nApple\nOrange\nBanana\nApple" > fruits.txt
```

Sorting operations:

```bash
sort fruits.txt
sort -r fruits.txt
sort -u fruits.txt
sort -f fruits.txt
```

For numerical sorting:

```bash
echo -e "1\n89\n45\n23" > numbers.txt
sort -n numbers.txt
sort -nr numbers.txt
```

- `-r` – Sorts in reverse order.
- `-u` – Displays unique lines.
- `-f` – Ignores case differences.
- `-n` – Sorts numerically.

### 10. Grep Command

The `grep` command searches for specific words or patterns in a file.

Create a sample file:

```bash
echo -e "Bhargavi CSE\nsri satya AIML\nAbhiram DSE\nAnjali ECE\nAkhil AIML" > mydatails.txt
```

Grep operations:

```bash
grep "CSE" mydatails.txt
grep -i "cse" mydatails.txt
grep -n "CSE" mydatails.txt
grep -c "CSE" mydatails.txt
grep -v "CSE" mydatails.txt
grep -w "CSE" mydatails.txt
grep -o "CSE" mydatails.txt
```

- `-i` – Ignores case sensitivity.
- `-n` – Displays matching line numbers.
- `-c` – Counts matching lines.
- `-v` – Displays non-matching lines.
- `-w` – Matches whole words.
- `-o` – Displays only matched text.

### 11. Find Command

The `find` command searches for files and directories.

```bash
find . -name "name.txt"
find . -name "*.txt"
find . -type f
find . -type d
find . -iname "name.TXT"
find ~ -name "*.txt"
```

- `.` – Searches in the current directory.
- `~` – Searches in the home directory.
- `-name` – Searches by filename.
- `-iname` – Searches without case sensitivity.
- `-type f` – Finds regular files.
- `-type d` – Finds directories.

### 12. Input and Output Redirection

Redirection is used to save command output into files.

**Overwrite Operator (`>`)**

Creates a file or replaces its existing contents.

```bash
date > date.txt
echo "Hello Linux" > hello.txt
```

**Append Operator (`>>`)**

Adds output to the end of an existing file.

```bash
echo "Welcome to Ubuntu" >> hello.txt
date >> date.txt
```

**Pipe Operator (`|`)**

Sends the output of one command as input to another command.

```bash
who | wc -l
cat fruits.txt | sort
cat mydatails.txt | grep "CSE"
find . -name "*.txt" | sort
```

## 📚 Practical Exercises

The following operations were performed:

1. Created files and directories using `touch` and `mkdir`.
2. Listed files using `ls`, `ls -l`, and `ls -a`.
3. Created and removed directories using `mkdir` and `rmdir`.
4. Copied and renamed files using `cp` and `mv`.
5. Deleted files using `rm`.
6. Viewed file contents using `cat`, `more`, `head`, and `tail`.
7. Displayed date and calendar information using `date` and `cal`.
8. Checked logged-in users using `who` and `whoami`.
9. Created text files using `echo` and `cat`.
10. Counted file contents using `wc`.
11. Sorted text and numerical data using `sort`.
12. Searched for specific text using `grep`.
13. Located files and directories using `find`.
14. Saved command output using `>` and `>>`.
15. Combined commands using the pipe (`|`) operator.
16. Viewed previously executed commands using `history`.

## 🎯 Learning Outcomes

Through these practical exercises, I learned:

- Basic Linux command-line operations.
- Creating and managing files and directories.
- Copying, renaming, moving, and deleting files.
- Reading and displaying file contents.
- Understanding file permissions and directory listings.
- Working with date, calendar, and user information commands.
- Searching and sorting file contents.
- Counting lines, words, and bytes.
- Redirecting command output into files.
- Combining multiple commands using pipes.

## 👩‍💻 Author

**Bhargavi Endur**

Computer Science Engineering Student
