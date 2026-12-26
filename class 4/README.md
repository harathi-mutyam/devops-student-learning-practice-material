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
