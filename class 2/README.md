# Class 2: Linux File and Directory Management – Practical Commands

#### File Creation, Moving, Copying, Editing, Viewing, Navigation and Deletion

## Important Concepts in Class 2

1. `mkdir` – Creates directories.
2. `mkdir -p` – Creates nested directories.
3. `touch` – Creates empty files or updates file timestamps.
4. `mv` – Moves or renames files and directories.
5. `cp` – Copies files.
6. `cp -r` – Copies directories recursively.
7. `cp -p` – Preserves file attributes when copying.
8. `cp -a` – Copies files and directories in archive mode.
9. `vim` – Creates and edits files using the Vim editor.
10. `cat` – Displays and combines file contents.
11. `cat -n` – Displays file contents with line numbers.
12. `echo` – Prints text or sends text into files.
13. `>` – Overwrites file contents.
14. `>>` – Appends content to a file.
15. `rm` – Removes files.
16. `rm -r` – Removes directories and their contents recursively.
17. `rmdir` – Removes empty directories.
18. `cd` – Changes the current working directory.
19. `pwd` – Displays the current working directory.
20. `ls -la` – Displays detailed information, including hidden files.

**Note:** Before running `rm -r` or `rm`, always verify the current directory and the target names using `pwd` and `ls`. These commands can permanently remove files and directories.

**Environment:** Ubuntu Linux on AWS EC2

## 1. Create, Move and Rename Files

```bash
mkdir devops
# Purpose: Creates a directory named devops.
# Output:
# No output if successful.

touch file.txt
# Purpose: Creates an empty file named file.txt in the current directory.
# Output:
# No output if successful.

mv file1.txt file1.py
# Purpose: Renames file1.txt to file1.py.
# Output:
# mv: cannot stat 'file1.txt': No such file or directory
# Note: This error occurs if file1.txt does not exist.

mv devops/file1.txt devops/file1.py
# Purpose: Renames file1.txt to file1.py inside the devops directory.
# Output:
# mv: cannot stat 'devops/file1.txt': No such file or directory
# Note: This error occurs if the source file does not exist.

cd devops
# Purpose: Moves into the devops directory.
# Output:
# No output if successful.

mv file1.txt file1.py
# Purpose: Renames file1.txt to file1.py inside the current directory.
# Output:
# mv: cannot stat 'file1.txt': No such file or directory
# Note: This error occurs if file1.txt does not exist.

ls
# Purpose: Lists files and directories in the current directory.
# Output:
# [Displays the available files and directories.]

ls -la
# Purpose: Displays all files, including hidden files, with detailed information.
# Output:
# total 8
# drwxr-xr-x 2 ubuntu ubuntu 4096 Dec 26 10:00 .
# drwxr-xr-x 4 ubuntu ubuntu 4096 Dec 26 10:00 ..

cd ..
# Purpose: Moves one level up to the parent directory.
# Output:
# No output if successful.

ls
# Purpose: Lists files and directories in the current directory.
# Output:
# devops  file.txt

mv file.txt file.py
# Purpose: Renames file.txt to file.py.
# Output:
# No output if successful.

mv file.py devops/file.txt
# Purpose: Moves file.py into devops and renames it to file.txt.
# Output:
# No output if successful.

ls -la
# Purpose: Displays detailed information about files and directories in the current directory.
# Output:
# [Displays the devops directory and other files.]

ls -la devops/
# Purpose: Displays detailed information about the contents of devops.
# Output:
# [Displays file.txt and other available contents.]

cd devops
# Purpose: Moves into the devops directory.
# Output:
# No output if successful.

ls
# Purpose: Lists the contents of devops.
# Output:
# file.txt

cd ..
# Purpose: Moves back to the parent directory.
# Output:
# No output if successful.
```

## 2. Create Nested Directories and Move Files

```bash
cd devops
# Purpose: Moves into the devops directory.
# Output:
# No output if successful.

mkdir -p aws/ec2/sg
# Purpose: Creates nested directories aws, ec2 and sg.
# The -p option creates parent directories automatically.
# Output:
# No output if successful.

mv file.txt aws/ec2/sg/file.txt
# Purpose: Moves file.txt into aws/ec2/sg and keeps the same filename.
# Output:
# No output if successful.

ls -la aws/ec2/sg/
# Purpose: Lists the contents of the sg directory in detailed format.
# Output:
# file.txt

ls
# Purpose: Lists the contents of the current devops directory.
# Output:
# aws

touch file.js
# Purpose: Creates an empty JavaScript file named file.js.
# Output:
# No output if successful.

ls
# Purpose: Lists files and directories in the current directory.
# Output:
# aws  file.js

cd aws
# Purpose: Moves into the aws directory.
# Output:
# No output if successful.

cd ec2
# Purpose: Moves into the ec2 directory.
# Output:
# No output if successful.

cd sg
# Purpose: Moves into the sg directory.
# Output:
# No output if successful.

cd ec2
# Purpose: Attempts to move into an ec2 directory inside sg.
# Output:
# bash: cd: ec2: No such file or directory
# Note: There is no ec2 directory inside sg.

cd sg
# Purpose: Attempts to move into an sg directory inside the current directory.
# Output:
# bash: cd: sg: No such file or directory
# Note: You are already inside sg.

ls
# Purpose: Lists the contents of the current directory.
# Output:
# file.txt

cd ../../
# Purpose: Moves two directory levels up.
# From /home/ubuntu/devops/aws/ec2/sg, this moves to /home/ubuntu/devops/aws.

cd ..
# Purpose: Moves one directory level up.
# From /home/ubuntu/devops/aws, this moves to /home/ubuntu/devops.

ls
# Purpose: Lists the contents of the current directory.
# Output:
# aws  file.js

ls aws/ec2/sg/
# Purpose: Lists the contents of the sg directory using a relative path.
# Output:
# file.txt

cp file.js aws/
# Purpose: Copies file.js into the aws directory.
# Output:
# No output if successful.

ls aws/
# Purpose: Lists the contents of the aws directory.
# Output:
# ec2  file.js

ls
# Purpose: Lists the contents of the current directory.
# Output:
# aws  file.js

cp file.js file1.js
# Purpose: Creates a copy of file.js named file1.js in the current directory.
# Output:
# No output if successful.

ls
# Purpose: Lists the files and directories.
# Output:
# aws  file.js  file1.js
```

## 3. Edit and View Files Using Vim and cat

```bash
vim file.js
# Purpose: Opens file.js using the Vim text editor.
# Output:
# Opens the Vim editor.

# Press i to enter Insert mode.
# Enter the following content:

Hi this is my first java script file
for copy command purpose

# Press Esc to return to Normal mode.
# Type :wq! and press Enter to save and exit Vim.

cat file.js
# Purpose: Displays the contents of file.js.
# Output:
Hi this is my first java script file
for copy command purpose

cp file.js cpfile.js
# Purpose: Creates a copy of file.js named cpfile.js.
# Output:
# No output if successful.

ls
# Purpose: Lists files and directories.
# Output:
# [Displays file.js and cpfile.js.]

cat cpfile.js
# Purpose: Displays the contents of the copied file.
# Output:
Hi this is my first java script file
for copy command purpose

vim student.js
# Purpose: Creates or opens student.js using Vim.
# Output:
# Opens the Vim editor.

# Press i to enter Insert mode.
# Enter the following content:

Harathi
Kiran
Jaswanthi
Monika
Mouni
Ravi
Suresh
Anil

# Press Esc, type :wq! and press Enter to save and exit.

cat student.js
# Purpose: Displays the contents of student.js.
# Output:
Harathi
Kiran
Jaswanthi
Monika
Mouni
Ravi
Suresh
Anil

cp student.js backup-student.js
# Purpose: Creates a backup copy of student.js.
# Output:
# No output if successful.

ls
# Purpose: Lists the available files.
# Output:
# [Displays student.js and backup-student.js.]

cat backup-student.js
# Purpose: Displays the contents of the backup file.
# Output:
Harathi
Kiran
Jaswanthi
Monika
Mouni
Ravi
Suresh
Anil

vim student.js
# Purpose: Opens student.js to modify its contents.
# Output:
# Opens the Vim editor.

# Press i to enter Insert mode.
# Add the following line:

Mutyam

# Press Esc, type :wq! and press Enter to save and exit.

cat student.js
# Purpose: Displays the updated contents of student.js.
# Output:
Harathi
Kiran
Jaswanthi
Monika
Mouni
Ravi
Suresh
Anil
Mutyam

cat backup-student.js
# Purpose: Displays the contents of the backup file.
# Output:
Harathi
Kiran
Jaswanthi
Monika
Mouni
Ravi
Suresh
Anil

cat student.js
# Purpose: Displays the current contents of student.js.
# Output:
Harathi
Kiran
Jaswanthi
Monika
Mouni
Ravi
Suresh
Anil
Mutyam
```

## 4. Create, Edit and Copy Multiple Files

```bash
touch jaswanthi.js
# Purpose: Creates an empty file named jaswanthi.js.
# Output:
# No output if successful.

ls
# Purpose: Lists files and directories.
# Output:
# [Displays jaswanthi.js and other files.]

vim mouni.js
# Purpose: Creates or opens mouni.js using Vim.
# Output:
# Opens the Vim editor.

# Enter Insert mode by pressing i.
# Enter the following content:

created a mouni file

# Press Esc, type :wq! and press Enter to save and exit.

cat jaswanthi.js
# Purpose: Displays the contents of jaswanthi.js.
# Output:
# No output because the file is empty.

cat mouni.js
# Purpose: Displays the contents of mouni.js.
# Output:
created a mouni file

cp mouni.js bu-mouni.js
# Purpose: Creates a backup copy of mouni.js.
# Output:
# No output if successful.

ls
# Purpose: Lists the available files.
# Output:
# [Displays mouni.js and bu-mouni.js.]

cat mouni.js
# Purpose: Displays the original file contents.
# Output:
created a mouni file

cat bu-mouni.js
# Purpose: Displays the backup file contents.
# Output:
created a mouni file

vim mouni.js
# Purpose: Opens mouni.js to modify its contents.
# Output:
# Opens the Vim editor.

# Make the required changes and save using Esc followed by :wq!.

cat mouni.js
# Purpose: Displays the updated original file.
# Output:
# [Displays the updated contents.]

cat bu-mouni.js
# Purpose: Displays the backup file contents.
# Output:
created a mouni file

cp mouni.js bu-mouni.js
# Purpose: Updates bu-mouni.js with the latest contents of mouni.js.
# Output:
# No output if successful.

cat bu-mouni.js
# Purpose: Verifies the updated backup file.
# Output:
# [Displays the latest contents of mouni.js.]

cp mouni.js jaswanthi.js aws/
# Purpose: Attempts to copy multiple source files into aws.
# Output:
# cp: -r not specified; omitting directory 'aws/'
# Note: The command treats aws/ as a destination directory, but jaswanthi.js and aws/ are both supplied as sources. Use the corrected command below to copy both files into aws.

cp mouni.js jaswanthi.js aws/
# Purpose: Copies both files into the aws directory.
# Output:
# No output if successful.

ls
# Purpose: Lists the contents of the current directory.
# Output:
# [Displays files and directories.]

ls aws/
# Purpose: Lists the contents of aws.
# Output:
# [Displays the copied files and ec2 directory.]
```

## 5. Copy Directories Recursively

```bash
cp -r devops /aws/ec2/
# Purpose: Copies the devops directory recursively into /aws/ec2/.
# Output:
# cp: cannot create directory '/aws/ec2/': No such file or directory
# Note: This absolute destination must exist, and the user must have permission to write there.

cd ..
# Purpose: Moves one directory level up.

cp -r devops devops/aws/
# Purpose: Attempts to copy devops into its own subdirectory.
# Output:
# cp: cannot copy a directory, 'devops', into itself, 'devops/aws/devops'
# Note: A directory cannot be copied into a subdirectory of itself.

cp -r devops backup/
# Purpose: Copies the devops directory and its contents into backup.
# Output:
# cp: cannot create directory 'backup/': No such file or directory
# Note: Create backup first if it does not exist.

ls
# Purpose: Lists files and directories.
# Output:
# [Displays available files and directories.]

mkdir backup
# Purpose: Creates a directory named backup if it does not already exist.
# Output:
# No output if successful.

cp -r devops backup/
# Purpose: Copies the complete devops directory into backup.
# Output:
# No output if successful.

ls
# Purpose: Lists the contents of the current directory.
# Output:
# [Displays backup and devops.]

cd backup
# Purpose: Moves into the backup directory.
# Output:
# No output if successful.

ls
# Purpose: Lists the contents of backup.
# Output:
# devops

cp -rf aws ../awsbackup/
# Purpose: Attempts to copy aws recursively and forcefully into awsbackup.
# The -r option copies directories recursively.
# The -f option overwrites destination files without prompting.
# Output:
# cp: cannot stat 'aws': No such file or directory
# Note: The aws directory is inside backup/devops, not directly inside backup.
```

## 6. Copy Files from Nested Directories

```bash
cd ..
# Purpose: Moves from backup to the parent directory.

ls
# Purpose: Lists the available files and directories.

ls awsbackup/
# Purpose: Lists the contents of awsbackup.
# Output:
# ls: cannot access 'awsbackup/': No such file or directory
# Note: This directory must be created before it can be listed.

cd backup
# Purpose: Moves into backup.

ls
# Purpose: Lists the contents of backup.
# Output:
# devops

cd devops
# Purpose: Moves into the copied devops directory.

cd aws
# Purpose: Moves into the aws directory.

cd ec2
# Purpose: Moves into the ec2 directory.

ls
# Purpose: Lists the contents of ec2.
# Output:
# sg

vim harathi.js
# Purpose: Creates or opens harathi.js using Vim.
# Output:
# Opens the Vim editor.

# Press i to enter Insert mode.
# Enter the required content.
# Press Esc, type :wq! and press Enter to save and exit.

cd ..
# Purpose: Moves one directory level up, from ec2 to aws.

cp ec2/harathi.js ../../
# Purpose: Copies harathi.js from ec2 into the parent of the devops directory.
# Output:
# No output if successful.

cd ..
# Purpose: Moves from aws to devops.

ls
# Purpose: Lists the contents of devops.
# Output:
# [Displays available files and directories.]

cp backup/aws/ec2/harathi.js devops/
# Purpose: Attempts to copy harathi.js from backup/aws/ec2 into devops.
# Output:
# cp: cannot stat 'backup/aws/ec2/harathi.js': No such file or directory
# Note: The actual source path depends on where the backup directory was created.

ls devops/
# Purpose: Lists the contents of devops.
# Output:
# [Displays available files and directories.]

ls -la devops/
# Purpose: Displays detailed information, including hidden files, inside devops.

ls -la backup/aws/ec2/
# Purpose: Attempts to list the backup/aws/ec2 directory.
# Output:
# ls: cannot access 'backup/aws/ec2/': No such file or directory
# Note: Use the correct path based on the actual directory structure.
```

## 7. Copy Files and Preserve Their Attributes

```bash
cp -p backup/aws/ec2/harathi.js devops/aws/
# Purpose: Copies harathi.js while preserving its original permissions, ownership where permitted, and timestamps.
# The -p option preserves file attributes.
# Output:
# cp: cannot stat 'backup/aws/ec2/harathi.js': No such file or directory
# Note: The source path must exist.

ls -la devops/aws/
# Purpose: Displays detailed information about the contents of devops/aws.

ls
# Purpose: Lists files and directories in the current location.

cp harathi.js b-h.js
# Purpose: Creates a copy of harathi.js named b-h.js.
# Output:
# No output if successful.

ls
# Purpose: Lists files and directories.

cp b-h.js harathi.js devops/
# Purpose: Copies both b-h.js and harathi.js into devops.
# Output:
# No output if successful, provided both source files and the destination exist.

ls devops/
# Purpose: Lists the contents of devops.
```

## 8. Copy Directories Using cp -r

```bash
cp -r aws newbback/
# Purpose: Copies the aws directory recursively into newbback.
# If newbback does not exist, it is created as the destination directory.
# Output:
# No output if successful.

cp -r aws/ newbback/
# Purpose: Copies the aws directory recursively into newbback.
# Output:
# No output if successful.

ls
# Purpose: Lists the files and directories.

cp -r awsbackup newbackup/
# Purpose: Copies awsbackup recursively into newbackup.
# Output:
# cp: cannot stat 'awsbackup': No such file or directory
# Note: The source directory must exist.

ls
# Purpose: Lists files and directories.

ls -la awsbackup/
# Purpose: Displays detailed information about awsbackup.
# Output:
# ls: cannot access 'awsbackup/': No such file or directory
# Note: The directory must exist.

ls
# Purpose: Lists the current directory contents.

ls -la newbackup/
# Purpose: Displays detailed information about newbackup.
# Output:
# ls: cannot access 'newbackup/': No such file or directory
# Note: The previous copy command could not create it because its source was missing.
```

## 9. Copy Files and Directories with Timestamps

```bash
mkdir timestamp/
# Purpose: Creates a directory named timestamp.
# Output:
# No output if successful.

ls
# Purpose: Lists the current directory contents.

ls -la
# Purpose: Displays detailed information about all files and directories.

cp -p b-h.js timestamp/
# Purpose: Copies b-h.js into timestamp and preserves its file attributes, including modification time.
# Output:
# No output if successful.

ls timestamp/
# Purpose: Lists the contents of timestamp.
# Output:
# b-h.js

ls -la timestamp/
# Purpose: Displays detailed information about files inside timestamp.

mkdir -p timestamp/test
# Purpose: Creates the nested directory test inside timestamp.
# The -p option creates parent directories if required.
# Output:
# No output if successful.

cp b-h.js timestamp/test/
# Purpose: Copies b-h.js into timestamp/test.
# Output:
# No output if successful.

ls -la timestamp/test/
# Purpose: Displays detailed information about the copied file.

cp -a timestamp/ devops/
# Purpose: Copies the timestamp directory recursively into devops while preserving file attributes.
# The -a option means archive mode.
# Output:
# No output if successful.

ls -la timestamp/
# Purpose: Displays detailed information about timestamp.

ls -la devops/
# Purpose: Verifies that timestamp was copied into devops.
```

## 10. Create and Navigate Through Directories

```bash
vim test.js
# Purpose: Creates or opens test.js using Vim.
# Output:
# Opens the Vim editor.

# Press i and enter the required content.
# Press Esc, type :wq! and press Enter to save and exit.

cat test.js
# Purpose: Displays the contents of test.js.

cd devops
# Purpose: Moves into devops.

cd aws
# Purpose: Moves into aws.

cd ec2
# Purpose: Moves into ec2.

cd ~
# Purpose: Moves directly to the current user's home directory.
# Example:
# /home/ubuntu

cd devops
# Purpose: Moves into devops from the home directory.

cd ec2
# Purpose: Attempts to enter ec2 directly inside devops.
# Output:
# bash: cd: ec2: No such file or directory
# Note: ec2 is inside aws, not directly inside devops.

cd aws
# Purpose: Moves into aws.

cd ec2
# Purpose: Moves into ec2.

cd ../../../
# Purpose: Moves three directory levels up.
# From /home/ubuntu/devops/aws/ec2, this moves to /home/ubuntu.

cd ~
# Purpose: Moves to the current user's home directory.

cd devops
# Purpose: Moves into devops.

cd aws
# Purpose: Moves into aws.

cd ..
# Purpose: Moves one directory level up, returning to devops.

cd /
# Purpose: Moves to the root directory of Linux.

pwd
# Purpose: Displays the absolute path of the current working directory.
# Output:
/

cd home
# Purpose: Moves into the home directory from the root directory.

cd ubuntu
# Purpose: Moves into the ubuntu user's home directory.

pwd
# Purpose: Displays the current working directory.
# Output:
/home/ubuntu
```

## 11. Remove Empty Directories, Files and Directories

```bash
clear
# Purpose: Clears the terminal screen.
# Output:
# Terminal screen is cleared.

ls
# Purpose: Lists files and directories in the current location.

mkdir test2
# Purpose: Creates an empty directory named test2.
# Output:
# No output if successful.

rmdir test2
# Purpose: Removes the empty directory test2.
# Output:
# No output if successful.

mkdir test2
# Purpose: Creates test2 again.
# Output:
# No output if successful.

ls
# Purpose: Lists the current directory contents.

rmdir test2
# Purpose: Removes the empty test2 directory.
# Output:
# No output if successful.

ls
# Purpose: Verifies that test2 has been removed.

rm -r awsbackup
# Purpose: Removes awsbackup and all its contents recursively.
# The -r option means recursive removal.
# Output:
# No output if successful.

ls
# Purpose: Lists the current directory contents.

rm -r newbackup/ backup/
# Purpose: Removes both newbackup and backup directories recursively.
# Output:
# No output if successful, provided both directories exist.

ls
# Purpose: Verifies that the directories have been removed.

rm -r b-h.js timestamp/
# Purpose: Removes b-h.js and the timestamp directory recursively.
# Output:
# No output if successful.

rm -r timestamp/
# Purpose: Attempts to remove timestamp again.
# Output:
# rm: cannot remove 'timestamp/': No such file or directory
# Note: It was already removed by the previous command.

ls
# Purpose: Lists the current directory contents.

rm harathi.js test.js
# Purpose: Removes the files harathi.js and test.js.
# Output:
# No output if successful, provided both files exist.

ls
# Purpose: Verifies the remaining files and directories.

clear
# Purpose: Clears the terminal screen.

ls
# Purpose: Lists the current directory contents.

cd devops
# Purpose: Moves into the devops directory.

ls
# Purpose: Lists the contents of devops.
```

## 12. View and Create File Content Using cat and echo

```bash
cat harathi.js
# Purpose: Displays the contents of harathi.js.
# Output:
# [Displays the contents if the file exists.]

touch catdemo.js
# Purpose: Creates an empty file named catdemo.js.
# Output:
# No output if successful.

cat touch.js
# Purpose: Displays the contents of touch.js.
# Output:
# cat: touch.js: No such file or directory
# Note: This error occurs if touch.js does not exist.

cat catdemo.js
# Purpose: Displays the contents of catdemo.js.
# Output:
# No output because the file is empty.

echo "welcome to cat commands" > catdemo.js
# Purpose: Writes text into catdemo.js.
# The > operator creates the file if necessary and overwrites existing content.
# Output:
# No output if successful.

cat catdemo.js
# Purpose: Displays the contents of catdemo.js.
# Output:
welcome to cat commands

echo "Learning Linux" >> catdemo.js
# Purpose: Appends text to the end of catdemo.js.
# The >> operator adds content without removing existing content.
# Output:
# No output if successful.

cat catdemo.js
# Purpose: Displays the complete contents of catdemo.js.
# Output:
welcome to cat commands
Learning Linux

echo "Learning Linux" > catdemo.js
# Purpose: Overwrites the existing contents with Learning Linux.
# Output:
# No output if successful.

cat catdemo.js
# Purpose: Displays the updated contents.
# Output:
Learning Linux

echo "Learning Devops" >> catdemo.js
# Purpose: Appends Learning Devops to the file.
# Output:
# No output if successful.

cat catdemo.js
# Purpose: Displays the file contents.
# Output:
Learning Linux
Learning Devops

echo "Learning aws" > catdemo.js
# Purpose: Replaces all existing contents with Learning aws.
# Output:
# No output if successful.

cat catdemo.js
# Purpose: Displays the latest contents.
# Output:
Learning aws
```

## 13. Copy, Append and Combine File Contents

```bash
ls
# Purpose: Lists the files and directories in the current directory.

rm b-h.js backup-student.js bu-mouni.js cattdemo.js cpfile.js file.js file1.js harathi.js jaswanthi.js mouni.js student.js
# Purpose: Removes the listed files from the current directory.
# Output:
# rm: cannot remove 'cattdemo.js': No such file or directory
# Note: The command removes existing files. An error is shown for any missing filename.

ls
# Purpose: Verifies which files remain.

cp catdemo.js b.js
# Purpose: Creates a copy of catdemo.js named b.js.
# Output:
# No output if successful.

ls
# Purpose: Lists the available files.
# Output:
# b.js  catdemo.js

cat b.js catdemo.js
# Purpose: Displays the contents of both files one after another.
# Output:
Learning aws
Learning aws

echo "Welcome to devops class" >> b.js
# Purpose: Appends Welcome to devops class to b.js.
# Output:
# No output if successful.

cat b.js catdemo.js
# Purpose: Displays the contents of b.js followed by catdemo.js.
# Output:
Learning aws
Welcome to devops class
Learning aws

cat b.js catdemo.js > combine.txt
# Purpose: Combines the contents of b.js and catdemo.js into combine.txt.
# The > operator creates or overwrites combine.txt.
# Output:
# No output if successful.

ls
# Purpose: Lists the files and directories.
# Output:
# b.js  catdemo.js  combine.txt

cat combine.txt
# Purpose: Displays the combined contents of combine.txt.
# Output:
Learning aws
Welcome to devops class
Learning aws
Learning aws

cat -n combine.txt
# Purpose: Displays the contents of combine.txt with line numbers.
# Output:
     1  Learning aws
     2  Welcome to devops class
     3  Learning aws
     4  Learning aws
```


