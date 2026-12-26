# Class 4: Linux Sorting, File Backup and Date/Time Commands

**Subtitle: sort, uniq, Numerical Sorting, Field-Based Sorting, File Copying, date, cal, touch, nl and Backup Management**


## Important Concepts Covered in Class 4

1. `sort` – Sorts lines alphabetically.
2. `sort -r` – Sorts lines in reverse order.
3. `sort -u` – Sorts lines and removes duplicates.
4. `sort -n` – Sorts numbers in ascending numerical order.
5. `sort -nr` – Sorts numbers in descending numerical order.
6. `sort -k2 -n` – Sorts records based on the second field numerically.
7. `uniq` – Identifies or removes adjacent duplicate lines.
8. `uniq -c` – Counts occurrences of each line.
9. `uniq -d` – Displays duplicate lines.
10. `>` – Redirects output and overwrites a file.
11. `&&` – Runs the next command only when the previous command succeeds.
12. `date` – Displays the current date and time.
13. `cal` – Displays a calendar.
14. `touch` – Creates an empty file.
15. `$(date ...)` – Executes the date command and inserts its output into another command.
16. `nl` – Displays file contents with line numbers.
17. `head` – Displays the beginning of a file.
18. `tail` – Displays the end of a file.
19. `cp` – Copies files.
20. `cp -r` – Copies directories recursively.

# Vim Editor – Create and Edit Files

Vim is a powerful text editor used in Linux to create, edit, and modify files. It is commonly used by DevOps engineers to edit configuration files, scripts, YAML files, Dockerfiles, and application files on Linux servers.

**Important:** Press `Esc` to return to Normal Mode from Insert or Visual Mode.

## 8.1 Open a file

### Synatax

**vim filename**

````bash
vim student.txt
````
If the file does not exist, Vim opens a new buffer. The file is created when you save it.

### 8.2 Understand Vim modes

Vim has three important modes

### 1. Normal mode

**Press esc** to enter command mode.

Used for navigation, deleting text, copying text, and other editor operations.

### 2. Insert Mode

Used to type or modify text.

**Press i** to enter insert mode.

### 3. Command-Line Mode

Used to save, quit, and execute editor commands.

**press :**  Enter Command-Line Mode

example: 

**:wq** – Save and exit

### 4. Visual Mode

Select text or lines

**press v**  Enter Visual Mode

# 2. Open or Create a File

```bash
vim student.txt
```
This opens the Vim editor. If the file does not exist, Vim creates it when you save it.

copy the below content press i and right click and paste it

```bash
Student Name: Rahul
Course: AWS and DevOps
Operating System: Linux Ubuntu

Learning Topics:
Linux Commands
AWS Cloud
Git and GitHub
Docker
Kubernetes
Jenkins
Terraform
Ansible
CI/CD Pipeline

Practical Projects:
AWS EC2 Deployment
Docker Container Setup
Kubernetes Application Deployment
Jenkins CI/CD Pipeline

Status: Learning DevOps
Goal: Become a DevOps Engineer

```
**press esc key** **:wq!** to save the file 

          1. Normal Mode: Vim opens in Normal Mode by default.
          2. Insert Mode: Press i and type Welcome to Linux.
          3. Normal Mode: Press Esc.
          4. Visual Mode: Press v and use arrow keys to select characters.
          5. Normal Mode: Press Esc again.
          6. Command-Line Mode: Type :wq and press Enter to save and exit.

# 3. Cursor Navigation Commands

These commands are used to move the cursor within a file.

**Press `Esc` before executing these Normal Mode commands.**

| Command | Description |
|---|---|
| `gg` | Move cursor to beginning of file |
| `G` | Move cursor to end of file |
| `w` | Move forward word by word |
| `b` | Move backward word by word |
| `0` | Move to beginning of line |
| `$` | Move to end of line |
| `h` | Move cursor left |
| `j` | Move cursor down |
| `k` | Move cursor up |
| `l` | Move cursor right |
| `10G` | Move to line number 10 |
| `5j` | Move down 5 lines |
| `5k` | Move up 5 lines |

### Examples

```vim
gg
```
Move cursor to the beginning of the file.

```vim
G
```
Move cursor to the end of the file.

```vim
w
```
Move forward word by word.

```vim
b
```
Move backward word by word.

```vim
0
```
Move to the beginning of the current line.

```vim
$
```
Move to the end of the current line.

# 4. Display Line Numbers

| Command | Description |
|---|---|
| `:set number` | Display line numbers |
| `:set nonumber` | Hide line numbers |
| `:set nu` | Display line numbers (short form) |

### Example

```vim
:set number
```

Displays line numbers in the Vim editor.

# 5. Insert Mode Commands

These commands are used to insert text into a file.

| Command | Description |
|---|---|
| `i` | Insert text before cursor |
| `a` | Insert text after cursor |
| `A` | Move to end of line and enter Insert Mode |
| `I` | Move to beginning of line and enter Insert Mode |
| `o` | Create a new line below and enter Insert Mode |
| `O` | Create a new line above and enter Insert Mode |

### Examples

**1. Insert text before cursor**

```vim
i
```

**2. Insert text after cursor**

```vim
a
```

**3. Move to end of line and enter Insert Mode**

```vim
A
```

**4. Create a new line below**

```vim
o
```

**5. Create a new line above**

```vim
O
```

# 6. Delete Commands

These commands are used to delete characters, words, and lines.

| Command | Description |
|---|---|
| `x` | Delete one character |
| `dd` | Delete current line |
| `2dd` | Delete two lines |
| `dw` | Delete from cursor to the beginning of the next word |
| `D` | Delete from cursor to end of line |
| `:%d` | Delete all lines in the file |

### Examples

**Delete one character**

```vim
x
```

**Delete current line**

```vim
dd
```

**Delete two lines**

```vim
2dd
```

**Delete all lines**

```vim
:%d
```

# 7. Copy and Paste Commands

These commands are used to copy and paste text.

| Command | Description |
|---|---|
| `yy` | Copy current line |
| `2yy` | Copy two lines |
| `p` | Paste below the current line |
| `P` | Paste above the current line |

### Example

1. Move to the `Welcome to AWS` line.
2. Press `yy` to copy the current line.
3. Move to another line.
4. Press `p` to paste below the current line.

# 8. Undo and Redo Commands

These commands help reverse or restore changes.

| Command | Description |
|---|---|
| `u` | Undo the last change |
| `Ctrl + r` | Redo the undone change |

### Examples

**Undo the last change**

```vim
u
```

**Redo the change**

```text
Ctrl + r
```

# 9. Search Commands

These commands are used to search for specific words or text inside a file.

| Command | Description |
|---|---|
| `/Docker` | Search forward for Docker |
| `?Docker` | Search backward for Docker |
| `n` | Move to next matching result |
| `N` | Move to previous matching result |

### Examples

**Search for Docker**

```vim
/Docker
```

Press `Enter`.

**Next matching result**

```vim
n
```

**Previous matching result**

```vim
N
```

# 10. Mouse Settings in Vim

These commands are used to enable or disable mouse support in Vim.

| Command | Description |
|---|---|
| `:set mouse=` | Disable mouse support |
| `:set mouse=a` | Enable mouse support in all modes |

### Examples

**1. Disable mouse support**

```vim
:set mouse=
```

**2. Enable mouse support**

```vim
:set mouse=a
```

# 11. Save and Exit Commands

These commands are used to save changes and exit the Vim editor.

| Command | Explanation |
|---|---|
| `:w` | Save file |
| `:q` | Quit editor |
| `:wq` | Save and quit |
| `:x` | Save and quit if changes exist |
| `:q!` | Exit without saving |
| `:wq!` | Force save and quit, subject to permissions |

### Examples

**Save file**

```vim
:w
```

**Quit editor**

```vim
:q
```

**Save and quit**

```vim
:wq
```

**Exit without saving**

```vim
:q!
```


**Environment:** Ubuntu Linux on AWS EC2

## 1. Create a Directory and Prepare Sample Files

```bash
mkdir devops
# Purpose: Creates a directory named devops.
# Output:
# No output if successful.

cd devops
# Purpose: Changes the current directory to devops.
# Output:
# No output if successful.

vim sort.txt
# Purpose: Creates or opens sort.txt using the Vim editor.
# Output:
# Opens the Vim editor.

# Press i to enter Insert mode.
# Enter the following content:

Ravi
Suresh
Anil
Harathi
Kiran
Mounika
Abhi
Jaswanthi
Suresh
Ravi
Priya
Kiran
Rahul
Sneha

# Press Esc, type :wq! and press Enter to save and exit.
```

## 2. Sort Text Files Using sort

```bash
sort sort.txt
# Purpose: Sorts the lines in alphabetical order.
# Output:
Abhi
Anil
Harathi
Jaswanthi
Kiran
Kiran
Mounika
Priya
Rahul
Ravi
Ravi
Sneha
Suresh
Suresh

cat sort.txt
# Purpose: Displays the original contents of sort.txt.
# Output:
# Displays the names in their original order.

sort -r sort.txt
# Purpose: Sorts the lines in reverse alphabetical order.
# Output:
Suresh
Suresh
Sneha
Ravi
Ravi
Rahul
Priya
Mounika
Kiran
Kiran
Jaswanthi
Harathi
Anil
Abhi

sort -u sort.txt
# Purpose: Sorts the lines alphabetically and removes duplicate entries.
# Output:
Abhi
Anil
Harathi
Jaswanthi
Kiran
Mounika
Priya
Rahul
Ravi
Sneha
Suresh

sort -u sort.txt > sresult.txt
# Purpose: Sorts the names, removes duplicates and saves the result in sresult.txt.
# The > operator creates or overwrites the destination file.
# Output:
# No output if successful.

cat sresult.txt
# Purpose: Displays the contents of sresult.txt.
# Output:
Abhi
Anil
Harathi
Jaswanthi
Kiran
Mounika
Priya
Rahul
Ravi
Sneha
Suresh

ls
# Purpose: Lists files and directories in the current directory.
# Output:
# sort.txt  sresult.txt
```

## 3. Sort Numbers Using sort -n and sort -nr

```bash
vim num.txt
# Purpose: Creates or opens num.txt using Vim.

# Press i and enter the following numbers:

100
90
80
70
60
50
50
40
30
20
10
10

# Press Esc, type :wq! and press Enter to save and exit.

sort num.txt
# Purpose: Sorts the numbers as text (lexicographical order).
# Output:
10
10
100
20
30
40
50
50
60
70
80
90

sort -n num.txt
# Purpose: Sorts the numbers in ascending numerical order.
# Output:
10
10
20
30
40
50
50
60
70
80
90
100

sort -nr num.txt
# Purpose: Sorts the numbers in descending numerical order.
# Output:
100
90
80
70
60
50
50
40
30
20
10
10

sort -nr num.txt > newnum.txt
# Purpose: Sorts the numbers in descending order and saves the result in newnum.txt.
# Output:
# No output if successful.

cat newnum.txt
# Purpose: Displays the contents of newnum.txt.
# Output:
100
90
80
70
60
50
50
40
30
20
10
10

cat num.txt
# Purpose: Displays the original contents of num.txt.

sort -n num.txt
# Purpose: Displays numbers in ascending numerical order.

sort -nr num.txt
# Purpose: Displays numbers in descending numerical order.

sort -nr num.txt > newno.txt
# Purpose: Saves the descending numerical sort result in newno.txt.
# Output:
# No output if successful.

ls
# Purpose: Lists files and directories.

cat newno.txt
# Purpose: Displays the contents of newno.txt.
# Output:
# Displays the numbers in descending numerical order.
```

## 4. Remove Duplicate Lines Using uniq

```bash
sort sort.txt
# Purpose: Displays the names in alphabetical order.

vim sort.txt
# Purpose: Opens sort.txt for viewing or editing.
# Press i to make changes if required.
# Press Esc, type :wq! and press Enter to save and exit.

sort sort.txt | uniq -c
# Purpose: Sorts the names and counts the occurrences of each name.
# The pipe (|) sends sorted output to uniq.
# Output:
# 1 Abhi
# 1 Anil
# 1 Harathi
# 1 Jaswanthi
# 2 Kiran
# 1 Mounika
# 1 Priya
# 1 Rahul
# 2 Ravi
# 1 Sneha
# 2 Suresh

sort sort.txt | uniq -d
# Purpose: Displays only duplicate names after sorting.
# Output:
Kiran
Ravi
Suresh

sort -u sort.txt > test.txt && cat test.txt
# Purpose:
# 1. Sorts the names and removes duplicates.
# 2. Saves the result in test.txt.
# 3. Displays test.txt if the sorting and saving command succeeds.
# The && operator executes the next command only if the previous command succeeds.
# Output:
Abhi
Anil
Harathi
Jaswanthi
Kiran
Mounika
Priya
Rahul
Ravi
Sneha
Suresh

ls
# Purpose: Lists files and directories.

vim test.txt
# Purpose: Creates or opens test.txt using Vim.

vim big.html
# Purpose: Creates or opens big.html using Vim.

vim test.txt
# Purpose: Reopens test.txt for editing.
```

## 5. Sort Student Records Based on Names and Marks

```bash
cd devops
# Purpose: Changes into the devops directory.
# Note: If you are already inside devops, do not run this command again.
# Use pwd to verify your current location.

ls
# Purpose: Lists files and directories.

vim test.txt
# Purpose: Opens test.txt using Vim.

cp test.txt new.txt
# Purpose: Creates a copy of test.txt named new.txt.
# Output:
# No output if successful.

vim new.txt
# Purpose: Opens new.txt for editing.

# Press i to enter Insert mode.
# Enter the following student records:

Ravi 85
Suresh 72
Anil 95
Harathi 88
Kiran 65
Mounika 91
Abhi 78
Jaswanthi 98
Priya 82
Rahul 90
Sneha 75

# Press Esc, type :wq! and press Enter to save and exit.

sort new.txt
# Purpose: Sorts student records alphabetically by student name.
# Output:
Abhi 78
Anil 95
Harathi 88
Jaswanthi 98
Kiran 65
Mounika 91
Priya 82
Rahul 90
Ravi 85
Sneha 75
Suresh 72

sort -r new.txt
# Purpose: Sorts student records in reverse alphabetical order.

sort -k2 -n new.txt
# Purpose: Sorts student records by the second field (marks) in ascending numerical order.
# Output:
Kiran 65
Suresh 72
Sneha 75
Abhi 78
Priya 82
Ravi 85
Harathi 88
Rahul 90
Mounika 91
Anil 95
Jaswanthi 98

sort -k2 -nr new.txt
# Purpose: Sorts student records by the second field (marks) in descending numerical order.
# Output:
Jaswanthi 98
Anil 95
Mounika 91
Rahul 90
Harathi 88
Ravi 85
Priya 82
Abhi 78
Sneha 75
Suresh 72
Kiran 65

sort -k2 -nr new.txt > newnum.txt
# Purpose: Sorts student records by marks in descending order and saves the result in newnum.txt.
# Output:
# No output if successful.

cat newnum.txt
# Purpose: Displays the sorted student records.
```

## 6. Sort Existing Files in Different Orders

```bash
sort test.txt
# Purpose: Displays test.txt in alphabetical order.

cat test.txt
# Purpose: Displays the original contents of test.txt.

sort -r test.txt
# Purpose: Displays test.txt in reverse alphabetical order.

sort sort.txt
# Purpose: Displays sort.txt in alphabetical order.

sort -r test.txt
# Purpose: Displays test.txt in reverse alphabetical order.

vim test.txt
# Purpose: Opens test.txt for viewing or editing.

sort new.txt
# Purpose: Displays new.txt in alphabetical order.

clear
# Purpose: Clears the terminal screen.
```

## 7. Sort Files Using Different Options

```bash
vim jassu.txt
# Purpose: Creates or opens jassu.txt using Vim.
# Enter the required content and save using Esc followed by :wq!.

sort jassu.txt
# Purpose: Sorts the contents in alphabetical order.

sort -r jassu.txt
# Purpose: Sorts the contents in reverse alphabetical order.

sort -nr jassu.txt
# Purpose: Sorts numerical values in descending order.
# Note: This option is intended for numerical data.

clear
# Purpose: Clears the terminal screen.

sort jassu.txt
# Purpose: Displays the contents in alphabetical order.

sort -nr jassu.txt
# Purpose: Displays numerical values in descending order.

sort -nr jassu.txt > backupjassu.txt
# Purpose: Saves the descending numerical sort result in backupjassu.txt.
# Output:
# No output if successful.

sort -nr jassu.txt > backupmouni.txt && nl backupmouni.txt
# Purpose:
# 1. Sorts numerical values in descending order.
# 2. Saves the result in backupmouni.txt.
# 3. Displays the saved contents with line numbers.
# Output:
# Displays the sorted values with line numbers.
```

## 8. Display Current Date, Time and Calendar

```bash
date
# Purpose: Displays the current system date and time.
# Sample output:
# Mon Dec 22 07:37:10 UTC 2026
# Note: The actual date and time depend on the system clock and timezone.

cal
# Purpose: Displays the current month's calendar.
# Sample output:
# December 2026
# Mo Tu We Th Fr Sa Su
#     1  2  3  4  5  6
#  7  8  9 10 11 12 13
# 14 15 16 17 18 19 20
# 21 22 23 24 25 26 27
# 28 29 30 31
```

## 9. Create Files Using Date and Time

```bash
touch "backup_$(date).txt"
# Purpose: Creates an empty file using the current date and time in its filename.
# Note: Spaces and colons in the date output become part of the filename.
# Output:
# No output if successful.

ls
# Purpose: Lists files and directories.

touch "b_$(date +%Y-%m-%d).js"
# Purpose: Creates an empty JavaScript file with the current date in its filename.
# Example:
# b_2026-12-22.js
# Output:
# No output if successful.

ls
# Purpose: Lists files and directories.

touch "b_$(date +%H-%M-%S).js"
# Purpose: Creates an empty JavaScript file with the current time in its filename.
# Example:
# b_07-37-10.js
# Output:
# No output if successful.

touch "b_$(date +%H-%M-%S).js" && ls -la
# Purpose:
# 1. Creates a time-stamped JavaScript file.
# 2. Displays all files, including hidden files, in detailed format.
# Note: If executed within the same second as the previous command, it may refer to the same filename.
```

## 10. Display First and Last Lines with Line Numbers

```bash
nl new.txt | head -n 2
# Purpose:
# 1. Adds line numbers to new.txt.
# 2. Displays the first two numbered lines.
# Output:
# Displays the first two student records with line numbers.

nl new.txt | head -n 2 && nl new.txt | tail -n 3
# Purpose:
# 1. Displays the first two numbered lines.
# 2. Displays the last three numbered lines.
# The && operator executes the second command only if the first succeeds.

date
# Purpose: Displays the current date and time.

ls
# Purpose: Lists files and directories.
```

## 11. Create a Backup File with a Date and Time

```bash
cp new.txt "new-backup-$(date +%H-%M-%S-%Y-%m-%d).txt"
# Purpose: Copies new.txt into a backup file with the current time and date in its filename.
# Example:
# new-backup-07-37-10-2026-12-22.txt
# Output:
# No output if successful.

ls -la
# Purpose: Displays all files, including hidden files, with detailed information.

ls
# Purpose: Lists files and directories.
```

## 12. Create a Directory Backup Using cp -r

```bash
cd ..
# Purpose: Moves one directory level up to the parent directory.

ls
# Purpose: Lists files and directories in the parent directory.

cp -r devops/ "backup_$(date +%H-%M-%S-%Y-%m-%d)"
# Purpose:
# 1. Copies the complete devops directory recursively.
# 2. Creates a backup directory using the current time and date.
# 3. Copies all files and subdirectories inside devops.
# The -r option means recursive copying.
# Output:
# No output if successful.

ls
# Purpose: Lists files and directories.
# Sample output:
# devops
# backup_07-37-10-2026-12-22

ls backup_07-37-10-2026-12-22
# Purpose: Lists the contents of the specified backup directory.
# Note: Replace the sample timestamp with the actual directory name created by your command.

ls devops
# Purpose: Lists the contents of the original devops directory.
```

---


## Important Notes

- `sort` without `-n` treats numbers as text. Use `sort -n` for numerical sorting.
- `sort -u` removes duplicate lines after sorting.
- `uniq` detects adjacent duplicates. Use `sort file.txt | uniq` when duplicates may appear anywhere in the file.
- `-k2` selects the second field. In the student example, the second field contains marks.
- `date +%Y-%m-%d` generates a date in year-month-day format.
- `date +%H-%M-%S` generates the time in hour-minute-second format.
- `$(date ...)` is command substitution. It inserts the output of the date command into a filename.
- `cp -r` is useful for creating directory backups.
- Always verify the backup directory using `ls` after copying.
