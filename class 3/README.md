# Class 3: Linux File Viewing, Searching and Text Processing

### Log Monitoring, head, tail, less, more, cat, grep, sort, uniq, wc, nl, sed and Linux Log Analysis

## Important Concepts Covered in Class 3

1. `cat` – Displays file contents.
2. `less` – Views files with forward and backward navigation.
3. `more` – Views files one screen at a time.
4. `head` – Displays the beginning of a file.
5. `tail` – Displays the end of a file.
6. `tail -f` – Monitors new log entries continuously.
7. `journalctl` – Views systemd journal logs.
8. `sort` – Sorts lines alphabetically or numerically.
9. `uniq` – Removes or identifies adjacent duplicate lines.
10. `uniq -c` – Counts duplicate entries.
11. `uniq -d` – Displays duplicate entries.
12. `wc -l` – Counts lines.
13. `wc -w` – Counts words.
14. `wc -c` – Counts bytes.
15. `wc -m` – Counts characters.
16. `wc -L` – Displays the longest line length.
17. `grep` – Searches for matching text.
18. `grep -i` – Searches without case sensitivity.
19. `grep -n` – Displays matching line numbers.
20. `grep -c` – Counts matching lines.
21. `grep -v` – Displays non-matching lines.
22. `grep -r` – Searches recursively inside directories.
23. `grep -E` – Uses extended regular expressions.
24. `nl` – Displays line numbers.
25. `tac` – Displays file contents in reverse line order.
26. `sed` – Searches, replaces, inserts, prints and deletes text.
27. `sed -n` – Suppresses default output and prints selected lines.
28. `sed -i` – Modifies files directly.
29. `>` – Redirects output and overwrites a file.
30. `>>` – Appends output to a file.
31. `|` – Passes one command's output to another command.


**Environment:** Ubuntu Linux on AWS EC2

## 1. Create Directories and Sample Files

```bash
mkdir devops
# Purpose: Creates a directory named devops.
# Output:
# No output if successful.

cd devops
# Purpose: Moves into the devops directory.

vim app.log
# Purpose: Creates or opens app.log using the Vim editor.
# Output:
# Opens the Vim editor.

# Press i to enter Insert mode.
# Enter the following content:

INFO Application started successfully
INFO User admin logged in
INFO Server is running
WARNING High memory usage detected
ERROR Database connection failed
INFO User harathi logged in
ERROR Unable to connect to database
WARNING Disk usage is high
INFO Application restarted
INFO User kiran logged in
ERROR Authentication failed
INFO Request processed successfully

# Press Esc, type :wq! and press Enter to save and exit.

vim name.txt
# Purpose: Creates or opens name.txt using Vim.

# Press i and enter the following content:

Harathi
Kiran
Monika
Ravi
Suresh
Harathi
Priya
Kiran
Mouni
Jaswanthi
Sravani
Srujana
Remesh
Harathi

# Press Esc, type :wq! and press Enter.

vim users.txt
# Purpose: Creates or opens users.txt using Vim.

# Press i and enter the following content:

admin
harathi
kiran
monika
ravi

# Press Esc, type :wq! and press Enter.

ls
# Purpose: Lists files and directories.
# Output:
# app.log  name.txt  users.txt

mv app.log devops/
# Purpose: Attempts to move app.log into devops.
# Output:
# mv: cannot stat 'app.log': No such file or directory
# Note: This fails because app.log was created inside devops.
# If you are already inside devops, app.log is already in the correct location.

ls
# Purpose: Lists files and directories.

mv name.txt devops/
# Purpose: Attempts to move name.txt into devops.
# Output:
# mv: cannot stat 'name.txt': No such file or directory
# Note: This fails if name.txt was also created inside devops.

ls
# Purpose: Lists files and directories.

cd devops
# Purpose: Attempts to enter devops.
# Note: Do not run this if you are already inside devops.
# From inside devops, use cd .. to return to the parent directory first.
```

## 2. View Files Using less, more and cat

```bash
less app.log
# Purpose: Opens app.log using the less command.
# Allows you to scroll forward and backward through the file.
# Navigation:
# Space  - Next page
# b      - Previous page
# /ERROR - Search for ERROR
# q      - Quit

more app.log
# Purpose: Displays file contents one screen at a time.
# Navigation:
# Space - Next page
# Enter - Next line
# q     - Quit

less app.log
# Purpose: Opens app.log again using less.

# Create a sample log file containing 100 additional lines.
for i in {1..100}; do echo "This is my log line number $i"; done >> app.log
# Purpose: Generates 100 lines and appends them to app.log.
# The >> operator preserves existing content.
# Output:
# No output if successful.

cat app.log
# Purpose: Displays the complete contents of app.log.
# Output:
# Displays the original 12 log entries followed by 100 generated lines.

less app.log
# Purpose: Views the log file page by page.

at app.log
# Purpose: Attempts to use the at command to schedule a task.
# Output:
# at: invalid time specification
# Note: at is used to schedule commands for a future time, not to view files.
# Use cat app.log or less app.log to view a file.

cat app.log
# Purpose: Displays the complete contents of app.log.

cat /etc/passwd
# Purpose: Displays the Linux user account information file.
# Output:
# root:x:0:0:root:/root:/bin/bash
# daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
# bin:x:2:2:bin:/bin:/usr/sbin/nologin
# ... additional user entries

head /etc/passwd
# Purpose: Displays the first 10 lines of /etc/passwd by default.

tail /etc/passwd
# Purpose: Displays the last 10 lines of /etc/passwd by default.

clear
# Purpose: Clears the terminal screen.
```

## 3. Understand head and tail Commands

```bash
head app.log
# Purpose: Displays the first 10 lines of app.log.
# Output:
# INFO Application started successfully
# INFO User admin logged in
# INFO Server is running
# WARNING High memory usage detected
# ERROR Database connection failed
# INFO User harathi logged in
# ERROR Unable to connect to database
# WARNING Disk usage is high
# INFO Application restarted
# INFO User kiran logged in

tail app.log
# Purpose: Displays the last 10 lines of app.log.
# Output:
# Displays the last 10 generated log lines.

tail -n 40 app.log
# Purpose: Displays the last 40 lines of app.log.

head -n 20 app.log
# Purpose: Displays the first 20 lines of app.log.

tail -n 20 app.log
# Purpose: Displays the last 20 lines of app.log.

ls
# Purpose: Lists files and directories.

head -n 2 app.log name.txt
# Purpose: Displays the first 2 lines of each file.
# Output:
# ==> app.log <==
# INFO Application started successfully
# INFO User admin logged in
#
# ==> name.txt <==
# Harathi
# Kiran

head -n 9 app.log name.txt
# Purpose: Displays the first 9 lines of each file.

cat app.log | head -n 20
# Purpose: Sends the contents of app.log to head through a pipe.
# Displays only the first 20 lines.
# Note: This can also be written as head -n 20 app.log.

tail -n app.log
# Purpose: Attempts to display the last n lines.
# Output:
# tail: invalid number of lines: 'app.log'
# Note: The correct syntax is tail -n 20 app.log.

tail -n 20 app.log
# Purpose: Displays the last 20 lines of app.log.

tail -c 20 app.log
# Purpose: Displays the last 20 bytes of app.log.
# Note: -c specifies bytes, not lines.

tail -f 20 app.log
# Purpose: Attempts to follow a file using an incorrect option arrangement.
# Output:
# tail: cannot open '20' for reading: No such file or directory
# Note: Use tail -f -n 20 app.log.

tail -f -n 20 app.log
# Purpose: Displays the last 20 lines and continuously monitors new entries.
# Press Ctrl+C to stop monitoring.

head -f -n 20 app.log
# Purpose: Attempts to follow a file using head.
# Output:
# head: invalid option -- 'f'
# Note: head does not support the -f option.

sudo tail -f /var/log/syslog
# Purpose: Continuously monitors the system log file.
# sudo provides permission to read the protected log.
# Press Ctrl+C to stop monitoring.
# Note: The syslog file may not exist on every Ubuntu installation.

exit
# Purpose: Exits the current shell or user session.
```

## 4. Monitor System Logs Using journalctl

```bash
cd devops
# Purpose: Attempts to enter devops.
# Note: After exit, you may be in a different shell or directory.
# Check your location using pwd before running this command.

sudo journalctl -xe | tail -n 20
# Purpose: Displays recent system journal messages with additional details.
# The pipe sends the output to tail.
# Displays the last 20 lines.

sudo journalctl -xe | tail -n 30
# Purpose: Displays the last 30 lines of detailed system journal output.

sudo journalctl -xe | head -n 30
# Purpose: Displays the first 30 lines of the journal command output.

ls
# Purpose: Lists files and directories.

cat name.txt
# Purpose: Displays the contents of name.txt.
```

## 5. Sort and Remove Duplicate Entries

```bash
sort name.txt
# Purpose: Sorts the names alphabetically.
# Output:
# Harathi
# Harathi
# Harathi
# Jaswanthi
# Kiran
# Kiran
# Monika
# Mouni
# Priya
# Ravi
# Remesh
# Sravani
# Srujana
# Suresh

sort name.txt | uniq -c
# Purpose: Sorts the names and counts repeated entries.
# uniq -c displays each unique line with its count.
# Output:
# 3 Harathi
# 2 Kiran
# 1 Jaswanthi
# 1 Monika
# 1 Mouni
# 1 Priya
# 1 Ravi
# 1 Remesh
# 1 Sravani
# 1 Srujana
# 1 Suresh

sort name.txt | uniq -d
# Purpose: Displays only duplicate names.
# Output:
# Harathi
# Kiran

grep "^H" name.txt
# Purpose: Displays lines beginning with uppercase H.
# Output:
# Harathi
# Harathi
# Harathi

grep -i "a" name.txt
# Purpose: Displays lines containing the letter a, ignoring case.

sort -u name.txt > unique-name.xt
# Purpose: Sorts the names, removes duplicates and writes the result to unique-name.xt.
# The > operator creates or overwrites the destination file.
# Note: The filename here is unique-name.xt, not unique-name.txt.

cat unique.txt
# Purpose: Attempts to display unique.txt.
# Output:
# cat: unique.txt: No such file or directory
# Note: The command created unique-name.xt, not unique.txt.

cat unique-name.txt
# Purpose: Attempts to display unique-name.txt.
# Output:
# cat: unique-name.txt: No such file or directory
# Note: The created file is unique-name.xt.

ls
# Purpose: Lists the files and directories.

cat unique-name.xt
# Purpose: Displays the sorted names without duplicates.
# Output:
# Harathi
# Jaswanthi
# Kiran
# Monika
# Mouni
# Priya
# Ravi
# Remesh
# Sravani
# Srujana
# Suresh
```

## 6. Count Lines, Words, Characters and Bytes Using wc

```bash
wc -l name.txt
# Purpose: Counts the number of lines in name.txt.
# Output:
# 14 name.txt

wc -c name.txt
# Purpose: Counts the number of bytes in name.txt.

wc -w name.txt
# Purpose: Counts the total number of words in name.txt.

wc -m name.txt
# Purpose: Counts the number of characters in name.txt.

wc -L name.txt
# Purpose: Displays the length of the longest line in name.txt.

ls -l | wc -l
# Purpose: Counts the number of lines produced by ls -l.
# Note: This count normally includes the total summary line.
# It is not necessarily the exact number of files.

ls
# Purpose: Lists the contents of the current directory.

ls -l
# Purpose: Displays files and directories in long listing format.

ls -la
# Purpose: Displays all files, including hidden files, in long listing format.

cat app.log
# Purpose: Displays the complete log file.

grep "avoid" app.log | wc -l
# Purpose: Counts the number of lines containing the word avoid.
# Output:
# 0
# Note: The sample log does not contain this word.
```

## 7. Search Text Using grep

```bash
cat app.log
# Purpose: Displays the complete log file.

head -n 20 app.log
# Purpose: Displays the first 20 lines of app.log.

grep "admin" app.log | wc -l
# Purpose: Counts the number of lines containing admin.
# Output:
# 1

grep "admin" app.log
# Purpose: Displays lines containing the exact lowercase text admin.
# Output:
# INFO User admin logged in

grep -n "admin" app.log
# Purpose: Displays matching lines with their line numbers.
# Output:
# 2:INFO User admin logged in

grep -c "admin" app.log
# Purpose: Counts the number of matching lines.
# Output:
# 1

grep -n "admin" app.log
# Purpose: Displays matching lines with line numbers.

clear
# Purpose: Clears the terminal screen.

ls
# Purpose: Lists files and directories.

cat app.log
# Purpose: Displays the contents of app.log.

head app.log
# Purpose: Displays the first 10 lines of app.log.

ls
# Purpose: Lists the current directory contents.

cat name.txt
# Purpose: Displays the contents of name.txt.

head -n 4 name.txt
# Purpose: Displays the first 4 lines of name.txt.
# Output:
# Harathi
# Kiran
# Monika
# Ravi

head -n 20 name.txt
# Purpose: Displays the first 20 lines.
# Since the file contains only 14 lines, all lines are displayed.

cat app.log
# Purpose: Displays the log file.

head app.log
# Purpose: Displays the first 10 lines of the log file.

head -n 20 app.log
# Purpose: Displays the first 20 lines of the log file.

tail -n 15 app.log
# Purpose: Displays the last 15 lines of the log file.

tail -f app.log
# Purpose: Continuously monitors new log entries.
# Press Ctrl+C to stop monitoring.

ls
# Purpose: Lists the files and directories.
```

## 8. Display Line Numbers Using cat -n, nl and tac

```bash
cat name.txt
# Purpose: Displays the contents of name.txt.

cat -n name.txt
# Purpose: Displays the contents with line numbers.
# Output:
#      1  Harathi
#      2  Kiran
#      3  Monika
#      4  Ravi
#      5  Suresh
#      6  Harathi
#      7  Priya
#      8  Kiran
#      9  Mouni
#     10  Jaswanthi
#     11  Sravani
#     12  Srujana
#     13  Remesh
#     14  Harathi

nl name.txt
# Purpose: Displays file contents with line numbers.
# Note: By default, nl numbers non-empty lines.

cat student.txt
# Purpose: Displays the contents of student.txt.
# Output:
# cat: student.txt: No such file or directory
# Note: This file must be created before it can be displayed.

cat name.txt
# Purpose: Displays the contents of name.txt.

tac name.txt
# Purpose: Displays the contents of name.txt in reverse line order.
# The last line is displayed first.

wc name.txt
# Purpose: Displays line, word and byte counts.
# Output format:
# lines words bytes filename

vim name.txt
# Purpose: Opens name.txt for editing.
# Press i to enter Insert mode.
# Make any required changes.
# Press Esc, type :wq! and press Enter to save and exit.

wc name.txt
# Purpose: Displays line, word and byte counts after editing.

wc -l name.txt
# Purpose: Counts the lines in name.txt.

wc -w name.txt
# Purpose: Counts the words in name.txt.

wc -c name.txt
# Purpose: Counts the bytes in name.txt.

cat -n name.txt
# Purpose: Displays the contents with line numbers.

nl name.txt
# Purpose: Displays the contents with line numbers.

nl app.log
# Purpose: Displays app.log with line numbers.

cat app.log
# Purpose: Displays the complete log file.

nl app.log
# Purpose: Displays the log file with line numbers.
```

## 9. Search Log Entries Using grep Options

```bash
grep "admin" app.log
# Purpose: Searches for lines containing admin.

grep -n "admin" app.log
# Purpose: Searches for admin and displays matching line numbers.

grep -n "^T" app.log
# Purpose: Searches for lines beginning with uppercase T.
# Output:
# Displays matching lines, if any.
# Note: The original log entries begin with INFO, WARNING or ERROR.

grep -n "^INFO" app.log
# Purpose: Displays lines beginning with INFO, including line numbers.

grep -n "ERROR" app.log
# Purpose: Displays error messages with line numbers.

wc -l app.log
# Purpose: Counts the total number of lines in app.log.

grep "ERROR" app.log
# Purpose: Displays all lines containing ERROR.

grep -n "ERROR" app.log
# Purpose: Displays ERROR entries with line numbers.

grep -i "error" app.log
# Purpose: Searches for error without considering uppercase or lowercase.

grep -v "error" app.log
# Purpose: Displays lines that do not contain the exact lowercase text error.
# Note: This is case-sensitive.

grep -v -n "error" app.log
# Purpose: Displays non-matching lines with line numbers.

grep -v -n -i "error" app.log
# Purpose: Displays lines that do not contain error, ignoring case.

ls
# Purpose: Lists files and directories.

clear
# Purpose: Clears the terminal screen.
```

## 10. Search Names Using grep

```bash
cat name.txt
# Purpose: Displays the names in name.txt.

grep -i "harathi" name.txt
# Purpose: Searches for harathi without considering uppercase or lowercase.

grep -i -n "harathi" name.txt
# Purpose: Searches for harathi and displays matching line numbers.

grep -i -n -v "harathi" name.txt
# Purpose: Displays lines that do not contain harathi, ignoring case.

grep -i -n -c "harathi" name.txt
# Purpose: Counts matching lines, ignoring case.
# Note: -c displays the count; -n does not display individual matching line numbers with this option.

ls
# Purpose: Lists the current directory contents.
```

## 11. Search System Log Files

```bash
ls /var/log
# Purpose: Lists available system log files and directories.

grep -r -i "error" /var/log
# Purpose: Recursively searches for error in files under /var/log.
# -r: Recursive search.
# -i: Ignore uppercase and lowercase differences.
# Note: Permission warnings may appear for protected log files.

cat /var/log/system
# Purpose: Attempts to display a file named system.
# Output:
# cat: /var/log/system: No such file or directory
# Note: The filename may not exist on Ubuntu.

cat /var/log/kern.log
# Purpose: Displays the kernel log file.
# Output:
# cat: /var/log/kern.log: No such file or directory
# Note: Some Ubuntu installations use journald and may not have kern.log.

grep -i -n "support" /var/log/kern.log
# Purpose: Searches for support in kern.log, ignoring case and showing line numbers.
# Output:
# grep: /var/log/kern.log: No such file or directory
# Note: Requires the file to exist.

nl /var/log/kern.log
# Purpose: Displays the kernel log with line numbers.

nl /var/log/kern.log
# Purpose: Displays the kernel log with line numbers again.

grep -i -n -c "port" /var/log/kern.log
# Purpose: Counts lines containing port, ignoring case.
# Output:
# grep: /var/log/kern.log: No such file or directory

ls /var/log/
# Purpose: Lists available log files.

grep -r -n -i "port" /var/log
# Purpose: Recursively searches for port in system logs, ignoring case and displaying line numbers.

grep -r -n -i "^port" /var/log
# Purpose: Searches for lines beginning with port, ignoring case.

grep -r -n -i "using" /var/log
# Purpose: Recursively searches system logs for using.

grep -r -n -i "port" /var/log
# Purpose: Searches recursively for port again.
```

## 12. Search for Text at the Beginning and End of Lines

```bash
ls
# Purpose: Lists files and directories.

cat name.txt
# Purpose: Displays the contents of name.txt.

grep "sh$" name.txt
# Purpose: Searches for lines ending with sh.
# $ represents the end of a line.
# Output:
# Displays names ending with sh, if any.

grep "^H" name.txt
# Purpose: Searches for lines beginning with uppercase H.

ls
# Purpose: Lists the current directory contents.

grep "sh$" name.txt unique-name.txt
# Purpose: Searches for lines ending with sh in both files.
# Output:
# Displays matching lines with filenames, if any.

grep "sh$" name.txt unique-name.xt
# Purpose: Searches for lines ending with sh in both files.

cd ..
# Purpose: Moves one directory level up.

grep "sh$" devops/
# Purpose: Attempts to search a directory without recursive search.
# Output:
# grep: devops/: Is a directory
# Note: Use grep -r to search inside a directory.

grep "sh$" devops
# Purpose: Attempts to search inside devops.
# Output:
# grep: devops: Is a directory

grep "sh$" /devops
# Purpose: Searches an absolute path named /devops.
# Output:
# grep: /devops: No such file or directory
# Note: /devops is different from /home/ubuntu/devops.

grep "sh$" /devops/
# Purpose: Attempts to search an absolute directory path.
# Output:
# grep: /devops/: No such file or directory

grep -r "sh$" /devops/
# Purpose: Attempts recursive search in /devops.
# Output:
# grep: /devops/: No such file or directory

grep -r "sh$" devops/
# Purpose: Recursively searches files inside devops for lines ending with sh.

grep -r "^S" devops/
# Purpose: Recursively searches for lines beginning with uppercase S.

grep -r -i "s" devops/
# Purpose: Recursively searches for the letter s, ignoring case.

grep -r -i "sh" devops/
# Purpose: Recursively searches for sh, ignoring case.

grep -r -i "sh|ur" devops/
# Purpose: Searches for the literal text sh|ur.
# Note: Without extended regular expressions, | is treated as a normal character.

grep -E "sh|ur" devops/
# Purpose: Uses extended regular expressions to search for sh OR ur.
# Note: This command searches a directory without -r and may report that it is a directory.

grep -E -r "sh|ur" devops/
# Purpose: Recursively searches for sh or ur inside devops.

grep -r "sh|ur" devops/
# Purpose: Recursively searches for the literal text sh|ur.

grep -r "sh" devops/
# Purpose: Recursively searches for sh.

grep -r "sh|thi" devops/
# Purpose: Searches for the literal text sh|thi.

grep -E -r "sh|thi" devops/
# Purpose: Recursively searches for sh OR thi.

grep -E -r -n "sh|thi" devops/
# Purpose: Recursively searches for sh or thi and displays line numbers.

grep -E -r -n "sh|thi" name.txt
# Purpose: Searches the file name.txt using extended regular expressions.
# Note: -r is unnecessary for a single file.

grep -E -r -n "sh|thi" devops/name.txt
# Purpose: Searches devops/name.txt for sh or thi with line numbers.

grep -r -n "sh|thi" devops/name.txt
# Purpose: Searches for the literal text sh|thi because -E is not used.

grep -E -n "sh|thi" devops/name.txt
# Purpose: Searches for sh OR thi in devops/name.txt and displays line numbers.
```

## 13. Copy Files and Filter File Names

```bash
cd devops
# Purpose: Moves into the devops directory.

ls
# Purpose: Lists files and directories.

cp name.txt n.txt
# Purpose: Creates a copy of name.txt named n.txt.
# Output:
# No output if successful.

ls
# Purpose: Lists the current directory contents.

ls | grep "\\.txt"
# Purpose: Displays filenames ending with .txt.
# The escaped dot represents a literal period.
# Output:
# n.txt
# name.txt
# Note: Actual output depends on the files present.

ls
# Purpose: Lists files and directories.

history
# Purpose: Displays previously executed shell commands.
```

## 14. Monitor Log Files in Real Time

```bash
tail -f app.log
# Purpose: Continuously displays new lines added to app.log.
# Press Ctrl+C to stop monitoring.

tail app.log
# Purpose: Displays the last 10 lines of app.log.

tail -f app.log
# Purpose: Continuously monitors new log entries.
# Press Ctrl+C to stop monitoring.

clear
# Purpose: Clears the terminal screen.

cat app.log
# Purpose: Displays the complete log file.

more app.log
# Purpose: Views the log file page by page.

less app.log
# Purpose: Views the log file with forward and backward navigation.

more app.log
# Purpose: Displays the log file one screen at a time.

less app.log
# Purpose: Opens the log file using less.

more app.log
# Purpose: Displays the log file one screen at a time.

less app.log
# Purpose: Opens the log file using less.

ls
# Purpose: Lists files and directories.

cat app.log | head -n 20
# Purpose: Displays the first 20 lines using a pipe.

head -n 20 app.log
# Purpose: Displays the first 20 lines directly.

head -n 5 app.log name.txt
# Purpose: Displays the first 5 lines of both files.

cd ..
# Purpose: Moves one directory level up.

head -n 5 devops/app.log
# Purpose: Displays the first 5 lines of app.log using a relative path.

head -n 5 devops/app.log devops/name.txt
# Purpose: Displays the first 5 lines of both files.

cat name.txt
# Purpose: Attempts to display name.txt in the current directory.
# Note: If name.txt is inside devops, use cat devops/name.txt.
```

## 15. Extract Specific Lines Using sed

```bash
cd devops
# Purpose: Moves into devops.

cat name.txt
# Purpose: Displays the contents of name.txt.

cat -n name.txt
# Purpose: Displays the names with line numbers.

sed -n '{5,9p}' name.txt
# Purpose: Attempts to print lines 5 through 9.
# Output:
# sed: -e expression #1, char 1: unknown command: '{'
# Note: The correct syntax is sed -n '5,9p' name.txt.

sed -n '4p;10p' name.txt
# Purpose: Displays only lines 4 and 10.

sed 's/kiran/jaswanthi' name.txt
# Purpose: Replaces the first occurrence of kiran with jaswanthi on each line.
# Note: The output is displayed only; the original file is not modified.

sed 's/kiran/jaswanthi/' name.txt
# Purpose: Replaces the first lowercase kiran on each line.
# The original file remains unchanged.

cat name.txt
# Purpose: Displays the original file contents.

sed -i 's/kiran/jaswanthi/' name.txt
# Purpose: Replaces the first lowercase kiran on each line and saves the changes directly.
# The -i option edits the file in place.
# Output:
# No output if successful.

cat name.txt
# Purpose: Displays the modified file.

sed 's/Kiran/jaswanthi/' name.txt
# Purpose: Replaces the first uppercase Kiran on each line for display only.
# The original file is not modified.

sed 's/Suresh/mouni/' name.txt
# Purpose: Replaces Suresh with mouni in the output only.

cat name.txt
# Purpose: Displays the original file.

sed -i 's/Suresh/mouni/g' name.txt
# Purpose: Replaces all occurrences of Suresh with mouni and saves the changes.
# The g flag means global replacement on each line.

cat name.txt
# Purpose: Displays the modified contents.

cat -n name.txt
# Purpose: Displays line numbers and contents.

sed -n '5,9p' name.txt
# Purpose: Displays only lines 5 through 9.

sed -n '3p;9p' name.txt
# Purpose: Displays only lines 3 and 9.

sed -n '3p;9p' name.xt
# Purpose: Attempts to display lines 3 and 9 from name.xt.
# Output:
# sed: can't read name.xt: No such file or directory
# Note: The correct filename is name.txt.

sed -n '3p;9p' name.txt
# Purpose: Displays lines 3 and 9 from name.txt.

sed 's/Priya/Arun/g' name.txt
# Purpose: Replaces Priya with Arun in the output only.

sed -i 's/Priya/Arun/g' name.txt
# Purpose: Replaces Priya with Arun and saves the changes.

cat name.txt
# Purpose: Displays the modified file.

nl name.txt
# Purpose: Displays the contents with line numbers.

sed '3d' name.txt
# Purpose: Deletes line 3 from the output only.
# The original file is not modified.

sed -i '3d' name.txt
# Purpose: Deletes line 3 permanently from name.txt.
# Output:
# No output if successful.

nl name.txt
# Purpose: Displays the updated file with line numbers.

wc -l name.txt
# Purpose: Counts the current number of lines.

sed -i '4d;6d;10p' name.txt
# Purpose: Deletes lines 4 and 6, then prints line 10.
# Important: Because -i is used, the edits are saved.
# The p command prints line 10, but does not delete it.

wc -l name.txt
# Purpose: Counts the number of lines after the previous operation.

sed -i '4d; 6d; 10p' name.txt
# Purpose: Deletes lines 4 and 6, then prints line 10.
# Note: Line numbers refer to the current text as sed processes it.
# The p command does not delete line 10.

wc -l name.txt
# Purpose: Counts the lines after the changes.

sed -i '4d; 6d; 10d' name.txt
# Purpose: Deletes lines 4, 6 and 10 as the stream is processed.
# Output:
# No output if successful.

wc -l name.txt
# Purpose: Counts the remaining lines.

sed -i '4d; s/Remesh/new/g' name.txt
# Purpose: Deletes line 4 and replaces Remesh with new in remaining lines.
# Output:
# No output if successful.

nl nmae.txt
# Purpose: Attempts to display nmae.txt with line numbers.
# Output:
# nl: nmae.txt: No such file or directory
# Note: This is a spelling mistake. The correct filename is name.txt.

nl name.txt
# Purpose: Displays the current contents with line numbers.

sed -i '4d;s/Remesh/new/g' name.txt
# Purpose: Deletes line 4 and replaces Remesh with new.
# Note: If Remesh was already replaced, the substitution makes no further change.

nl name.txt
# Purpose: Displays the modified file with line numbers.

sed -i '4d; s/Arun/new/g' name.txt
# Purpose: Deletes line 4 and replaces Arun with new in remaining lines.

nl name.txt
# Purpose: Displays the updated file with line numbers.

sed -i '1a\mixed test, s/sravani/mouni/g' name.txt
# Purpose: Adds the literal text mixed test, s/sravani/mouni/g after line 1.
# Note: The substitution text is not executed as a second sed command.
# Output:
# No output if successful.

nl name.txt
# Purpose: Displays the updated file with line numbers.

sed -i '5d' name.txt
# Purpose: Deletes line 5 permanently.

nl name.txt
# Purpose: Displays the updated file with line numbers.

ls
# Purpose: Lists files and directories.

cd devops
# Purpose: Attempts to enter devops.
# Note: If you are already inside devops, this command fails unless a nested devops directory exists.

ls
# Purpose: Lists files and directories.

nl name.txt
# Purpose: Displays name.txt with line numbers.

sed -i '2a\hello world' name.txt
# Purpose: Inserts hello world after line 2 and saves the file.

nl name.txt
# Purpose: Displays the updated file with line numbers.

sed -i '2d' name.txt
# Purpose: Deletes line 2 permanently.

nl name.txt
# Purpose: Displays the updated file with line numbers.

clear
# Purpose: Clears the terminal screen.

cat name.txt
# Purpose: Displays the current file contents.
```

## 16. Delete and Insert Lines Using sed

```bash
sed -i '/sravani/d; /srujana/a\mouni' name.txt
# Purpose:
# 1. Deletes lines containing sravani.
# 2. Adds mouni after every line containing srujana.
# Note: Matching is case-sensitive.

cat name.txt
# Purpose: Displays the modified file.

nl name.txt
# Purpose: Displays the file with line numbers.

nl name.txt
# Purpose: Displays the file with line numbers again.

nl app.log
# Purpose: Displays app.log with line numbers.
```

## 17. Replace Text at a Specific Line Number

```bash
sed -i '160s/my/your/' app.log
# Purpose: Replaces the first occurrence of my with your on line 160.
# The -i option saves the change directly.
# Note: This works only if line 160 exists and contains my.

nl app.log
# Purpose: Displays app.log with line numbers.

vim app.log
# Purpose: Opens app.log for editing.
# Press i to enter Insert mode.
# Make any required changes.
# Press Esc, type :wq! and press Enter.

nl app.log
# Purpose: Displays app.log with line numbers.

sed -i '160s/my/your/' app.log
# Purpose: Replaces my with your on line 160 and saves the change.

sed -n '160p' app.log
# Purpose: Displays only line 160.

grep -i -n 'your' app.log
# Purpose: Searches for your, ignoring case and displaying line numbers.

sed -i 's/my/your/g' app.log
# Purpose: Replaces every occurrence of my with your on every line.
# The g flag replaces all occurrences on each line.

grep -i -n 'your' app.log
# Purpose: Searches for your throughout the file and displays line numbers.

sed -n '160p' app.log
# Purpose: Displays line 160.

sed -i '158,160s/my/your/' app.log
# Purpose: Replaces the first occurrence of my with your on each line from 158 through 160.

sed -i '158,160s/your/my/' app.log
# Purpose: Replaces the first occurrence of your with my on lines 158 through 160.

sed '158p; 169p' app.log
# Purpose: Prints lines 158 and 169 in addition to the normal output.
# Note: Without -n, sed prints every line by default.
# Selected lines therefore appear twice.

sed '158p;169p' app.log
# Purpose: Prints the complete file and duplicates lines 158 and 169.

sed -n '158p;169p' app.log
# Purpose: Displays only lines 158 and 169.

sed -n '158p; 169p' app.log
# Purpose: Displays only lines 158 and 169.

sed -n '158p,169p' app.log
# Purpose: Attempts to print lines using an incorrect range expression.
# Note: Use sed -n '158,169p' app.log to display lines 158 through 169.

sed -n '158p;160p' app.log
# Purpose: Displays only lines 158 and 160.

sed -n '158p;148p' app.log
# Purpose: Displays only lines 158 and 148.

history
# Purpose: Displays the previously executed commands.
```

---


## Important sed and grep Symbols

| Symbol | Meaning | Example |
|---|---|---|
| `^` | Beginning of a line | `grep "^INFO" app.log` |
| `$` | End of a line | `grep "sh$" name.txt` |
| `.` | Any single character in a regular expression | `grep "a.c" file.txt` |
| `\|` | Literal pipe character in basic grep | `grep "sh\|ur" file.txt` |
| `\|` with `-E` | OR operator | `grep -E "sh\|ur" file.txt` |
| `s/old/new/` | Replaces first match on each line | `sed 's/Kiran/Mouni/' name.txt` |
| `g` | Replaces all matches on each line | `sed 's/Kiran/Mouni/g' name.txt` |
| `d` | Deletes selected lines | `sed '3d' name.txt` |
| `p` | Prints selected lines | `sed -n '3p' name.txt` |
| `a` | Appends text after a selected line | `sed '2a\hello' name.txt` |

## Important Always check

- Always check your current location using `pwd` before working with relative paths.
- `grep` is case-sensitive by default. Use `-i` to ignore case.
- `grep -r` is used when searching inside directories.
- `sort` should generally be used before `uniq` because `uniq` only detects adjacent duplicate lines.
- `>` overwrites existing file content, while `>>` appends content.
- `sed` without `-i` displays modified output without changing the original file.
- `sed -i` modifies the original file directly. Always verify the result before continuing.
- `tail -f` is useful for monitoring application logs and troubleshooting live applications.
- `journalctl` is useful for investigating system services and system-level errors.
- Before modifying an important log or configuration file, create a backup.

**Note:** In real DevOps environments, Linux administrators frequently use `grep`, `tail`, `less`, `journalctl`, `wc` and `sed` to investigate application failures, monitor services, identify errors and process log files.
