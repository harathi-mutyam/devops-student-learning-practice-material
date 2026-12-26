# Class 1: Linux Practical Commands

### Directory Creation, File Management, Linux Navigation, Relative Paths and Nested Directories

**Environment:** Ubuntu Linux on AWS EC2

## 1. Directory Creation and Listing

```bash
mkdir mouni
# Purpose: Creates a directory named mouni.
# Output:
# No output if successful.

mkdir mouni
# Purpose: Attempts to create mouni again.
# Output:
mkdir: cannot create directory 'mouni': File exists

ls
# Purpose: Lists files and directories in the current location.
# Output:
mouni

ls -a
# Purpose: Displays all files, including hidden files.
# Output:
.  ..  .bashrc  .profile  mouni

cd.
# Purpose: Incorrect syntax for changing to the current directory.
# Output:
-bash: cd.: command not found

cd .
# Purpose: Remains in the current directory.
# Output:
# No output.

cd mouni
# Purpose: Moves into the mouni directory.
# Output:
# No output.

pwd
# Purpose: Displays the full path of the current working directory.
# Output:
/home/ubuntu/mouni
```

## 2. File Creation and Listing

```bash
touch file1.txt
# Purpose: Creates an empty file named file1.txt.
# Output:
# No output if successful.

ls
# Purpose: Lists files and directories.
# Output:
file1.txt

ls -a
# Purpose: Displays all files, including hidden files.
# Output:
.  ..  file1.txt

ls -la
# Purpose: Displays all files, including hidden files, in long listing format.
# Output:
drwxrwxr-x 2 ubuntu ubuntu 4096 Dec 26 10:00 .
drwxr-xr-x 4 ubuntu ubuntu 4096 Dec 26 09:55 ..
-rw-rw-r-- 1 ubuntu ubuntu    0 Dec 26 10:00 file1.txt

clear
# Purpose: Clears the terminal screen.
# Output:
# Terminal screen is cleared.

history
# Purpose: Displays previously executed terminal commands.
# Output:
1  mkdir mouni
2  ls
3  cd mouni
4  pwd
5  touch file1.txt

cd
# Purpose: Moves to the current user's home directory.
# Output:
# No output.

cd mouni
# Purpose: Moves into the mouni directory.
# Output:
# No output.

touch file1.py
# Purpose: Creates an empty Python file named file1.py.
# Output:
# No output.

ls
# Purpose: Lists files and directories.
# Output:
file1.py  file1.txt

ls -a
# Purpose: Displays all files, including hidden files.
# Output:
.  ..  file1.py  file1.txt

ls -la
# Purpose: Displays all files with detailed information.
# Output:
-rw-rw-r-- 1 ubuntu ubuntu 0 Dec 26 10:05 file1.py
-rw-rw-r-- 1 ubuntu ubuntu 0 Dec 26 10:00 file1.txt

touch file1.txt
# Purpose: Updates the timestamp of file1.txt if it already exists.
# Output:
# No output.

ls -la
# Purpose: Displays file permissions, ownership, size and timestamps.
# Output:
-rw-rw-r-- 1 ubuntu ubuntu 0 Dec 26 10:05 file1.py
-rw-rw-r-- 1 ubuntu ubuntu 0 Dec 26 10:10 file1.txt

history
# Purpose: Displays previously executed terminal commands.
# Output:
# Displays command history with command numbers.
```

## 3. Create Directories and Manage Files

```bash
mkdir linux
# Purpose: Creates a directory named linux.
# Output:
# No output if successful.

touch file2.js
# Purpose: Creates an empty JavaScript file named file2.js.
# Output:
# No output.

ls
# Purpose: Lists files and directories.
# Output:
file1.py  file1.txt  file2.js  linux

cd linux
# Purpose: Moves into the linux directory.
# Output:
# No output.

touch file2.js
# Purpose: Creates an empty JavaScript file inside the current directory.
# Output:
# No output.

ls -la
# Purpose: Displays all files with detailed information.
# Output:
drwxrwxr-x 2 ubuntu ubuntu 4096 Dec 26 10:15 .
drwxrwxr-x 4 ubuntu ubuntu 4096 Dec 26 10:15 ..
-rw-rw-r-- 1 ubuntu ubuntu    0 Dec 26 10:15 file2.js

cd ..
# Purpose: Moves one directory level up.
# Output:
# No output.

cd mouni
# Purpose: Moves into the mouni directory if it exists in the current location.
# Output:
# No output if successful.
# Otherwise:
-bash: cd: mouni: No such file or directory

cd ..
# Purpose: Moves to the parent directory.
# Output:
# No output.

cd linux
# Purpose: Moves into the linux directory.
# Output:
# No output.

cd mouni
# Purpose: Attempts to enter a mouni directory inside linux.
# Output:
-bash: cd: mouni: No such file or directory

touch file1.txt file2.js file3.py
# Purpose: Creates three empty files in the current directory.
# Output:
# No output.

ls
# Purpose: Lists files and directories.
# Output:
file1.txt  file2.js  file3.py

rm file1.txt
# Purpose: Deletes the file named file1.txt.
# Output:
# No output if successful.

ls
# Purpose: Displays the remaining files and directories.
# Output:
file2.js  file3.py

mv file2.js file.py
# Purpose: Renames file2.js to file.py.
# Output:
# No output if successful.

ls -la
# Purpose: Displays all files with detailed information.
# Output:
-rw-rw-r-- 1 ubuntu ubuntu 0 Dec 26 10:20 file.py
-rw-rw-r-- 1 ubuntu ubuntu 0 Dec 26 10:20 file3.py

mv file.py linux-p
# Purpose: Renames file.py to linux-p if linux-p is not an existing directory.
# Output:
# No output if successful.

la -ls
# Purpose: Attempts to execute a non-standard command.
# Output:
-bash: la: command not found

ls -ls
# Purpose: Displays file details along with allocated block sizes.
# Output:
total 0
0 -rw-rw-r-- 1 ubuntu ubuntu 0 Dec 26 10:20 linux-p
0 -rw-rw-r-- 1 ubuntu ubuntu 0 Dec 26 10:20 file3.py

mv file.py linux
# Purpose: Attempts to move file.py into the linux directory.
# Output:
mv: cannot stat 'file.py': No such file or directory
```

**Note:** The command `mv file.py linux-p` renames `file.py` to `linux-p`. Therefore, the original `file.py` no longer exists for the following `mv` command. To demonstrate moving the file into `linux`, perform that command before renaming it.

## 4. Create a DevOps Project Directory Structure

```bash
cd ..
# Purpose: Moves to the parent directory.
# Output:
# No output.

mkdir devops
# Purpose: Creates a directory named devops.
# Output:
# No output if successful.

cd devops
# Purpose: Moves into the devops directory.
# Output:
# No output.

mkdir aws java python
# Purpose: Creates three directories named aws, java and python.
# Output:
# No output if successful.

cd java
# Purpose: Moves into the java directory.
# Output:
# No output.

touch file1.js file2.js file3.js
# Purpose: Creates three empty JavaScript files inside java.
# Output:
# No output.

ls -la
# Purpose: Displays all files and directories with detailed information.
# Output:
-rw-rw-r-- 1 ubuntu ubuntu 0 Dec 26 10:30 file1.js
-rw-rw-r-- 1 ubuntu ubuntu 0 Dec 26 10:30 file2.js
-rw-rw-r-- 1 ubuntu ubuntu 0 Dec 26 10:30 file3.js

cd ../python
# Purpose: Moves to the parent directory and enters python.
# Output:
# No output.

ls -la ../java
# Purpose: Displays the contents of the sibling java directory.
# Output:
-rw-rw-r-- 1 ubuntu ubuntu 0 Dec 26 10:30 file1.js
-rw-rw-r-- 1 ubuntu ubuntu 0 Dec 26 10:30 file2.js
-rw-rw-r-- 1 ubuntu ubuntu 0 Dec 26 10:30 file3.js

touch ../file4.js
# Purpose: Creates file4.js in the parent devops directory.
# Output:
# No output.

ls -la
# Purpose: Displays all files and directories in the current python directory.
# Output:
.  ..

ls -la ../java
# Purpose: Displays the contents of the java directory inside the parent directory.
# Output:
file1.js  file2.js  file3.js

cd ..
# Purpose: Moves to the parent devops directory.
# Output:
# No output.

ls -la
# Purpose: Displays all files and directories with detailed information.
# Output:
drwxrwxr-x 2 ubuntu ubuntu 4096 Dec 26 10:30 aws
-rw-rw-r-- 1 ubuntu ubuntu    0 Dec 26 10:35 file4.js
drwxrwxr-x 2 ubuntu ubuntu 4096 Dec 26 10:30 java
drwxrwxr-x 2 ubuntu ubuntu 4096 Dec 26 10:30 python
```

## 5. Create Nested Directories

```bash
mkdir -p aws/ec2/sg
# Purpose: Creates nested directories aws, ec2 and sg, including missing parent directories.
# Output:
# No output if successful.

ls -la
# Purpose: Displays all files and directories with detailed information.
# Output:
drwxrwxr-x 3 ubuntu ubuntu 4096 Dec 26 10:40 aws

ls -la aws
# Purpose: Displays all files and directories inside aws.
# Output:
drwxrwxr-x 3 ubuntu ubuntu 4096 Dec 26 10:40 .
drwxrwxr-x 5 ubuntu ubuntu 4096 Dec 26 10:40 ..
drwxrwxr-x 3 ubuntu ubuntu 4096 Dec 26 10:40 ec2

ls -la aws/
# Purpose: Displays the contents of aws. The trailing slash is optional.
# Output:
ec2

ls -la aws/ec2
# Purpose: Displays all files and directories inside aws/ec2.
# Output:
drwxrwxr-x 3 ubuntu ubuntu 4096 Dec 26 10:40 .
drwxrwxr-x 3 ubuntu ubuntu 4096 Dec 26 10:40 ..
drwxrwxr-x 2 ubuntu ubuntu 4096 Dec 26 10:40 sg

cd sg
# Purpose: Attempts to enter sg from the current directory.
# Output:
-bash: cd: sg: No such file or directory
```

**Note:** The `cd sg` command succeeds when the current directory is `aws/ec2`. If you are in `devops`, use `cd aws/ec2/sg`.

## 6. Create Files Using Relative Paths

```bash
touch aws/ec2/sg/file1.sg
# Purpose: Creates file1.sg inside aws/ec2/sg relative to the current directory.
# Output:
# No output if successful.

ls -la
# Purpose: Displays all files and directories in the current location.
# Output:
drwxrwxr-x 3 ubuntu ubuntu 4096 Dec 26 10:40 aws

ls -la aws/ec2/sg
# Purpose: Displays the contents of the nested sg directory.
# Output:
-rw-rw-r-- 1 ubuntu ubuntu 0 Dec 26 10:45 file1.sg

cd linux
# Purpose: Attempts to enter a directory named linux in the current location.
# Output:
-bash: cd: linux: No such file or directory

cd java
# Purpose: Attempts to enter a directory named java in the current location.
# Output:
-bash: cd: java: No such file or directory

touch ../aws/ec2/sg/file2.aws
# Purpose: Creates file2.aws inside aws/ec2/sg using a relative path from the parent directory.
# Output:
# No output if the path exists.

ls -la ../sg
# Purpose: Attempts to display a directory named sg inside the parent directory.
# Output:
ls: cannot access '../sg': No such file or directory

ls -la ../aws/ec2/sg
# Purpose: Displays the contents of aws/ec2/sg relative to the parent directory.
# Output:
-rw-rw-r-- 1 ubuntu ubuntu 0 Dec 26 10:45 file1.sg
-rw-rw-r-- 1 ubuntu ubuntu 0 Dec 26 10:50 file2.aws
```

## 7. Navigate Nested AWS Directories

```bash
cd ..
# Purpose: Moves one directory level up.
# Output:
# No output.

ls
# Purpose: Lists files and directories.
# Output:
aws  java  python  file4.js

cd aws
# Purpose: Moves into the aws directory.
# Output:
# No output.

ls
# Purpose: Lists the contents of aws.
# Output:
ec2

cd ec2
# Purpose: Moves into the ec2 directory.
# Output:
# No output.

ls
# Purpose: Lists the contents of ec2.
# Output:
sg

cd sg
# Purpose: Moves into the sg directory.
# Output:
# No output.

ls
# Purpose: Lists the contents of sg.
# Output:
file1.sg  file2.aws

touch file3.sg
# Purpose: Creates an empty file named file3.sg inside sg.
# Output:
# No output.

ls
# Purpose: Displays files and directories in the current location.
# Output:
file1.sg  file2.aws  file3.sg

cd devops
# Purpose: Attempts to enter a devops directory inside sg.
# Output:
-bash: cd: devops: No such file or directory

cd ../../../
# Purpose: Moves three directory levels up from sg to the parent of aws.
# Output:
# No output.

cd ..
# Purpose: Moves one more directory level up.
# Output:
# No output.

history
# Purpose: Displays previously executed terminal commands.
# Output:
# Displays previously executed commands with command numbers.
```
## Important Command Options – Quick Revision

| Command | Purpose |
|---|---|
| `mkdir` | Create directories |
| `mkdir -p` | Create nested directories |
| `ls` | List files and directories |
| `ls -a` | Show hidden files |
| `ls -l` | Show detailed file information |
| `ls -la` | Show all files with details |
| `ls -ls` | Show file sizes in blocks and detailed information |
| `cd` | Change directory |
| `cd ..` | Move to parent directory |
| `cd ~` | Move to home directory |
| `pwd` | Show current directory |
| `touch` | Create empty files |
| `rm` | Delete files |
| `mv` | Move or rename files |
| `cat` | Display file contents |
| `clear` | Clear terminal screen |
| `history` | Display command history |
