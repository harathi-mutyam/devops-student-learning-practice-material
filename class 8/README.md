# Linux Practical Notes -- Archives, Compression, Symbolic Links, Environment Variables and PATH

## 1. Moving Multiple Files into a Directory

### 1.1 Create a directory

```bash
mkdir student-app
# Purpose: Create a directory named student-app.
# Output: No output if successful.

touch file1.txt file2.txt file3.txt
# Purpose: Create three empty files in the current directory.
# Output: No output if successful.

ls
# Purpose: List the current directory contents.
# Output: Shows file1.txt, file2.txt, file3.txt and student-app.
```

### 1.2 Move several files into one directory

```bash
mv file1.txt file2.txt file3.txt student-app/
# Purpose: Move all three files into student-app.
# Output: No output if successful.

ls student-app/
# Purpose: Verify the files inside student-app.
# Output:
# file1.txt  file2.txt  file3.txt
```
---

## 2. Creating Files with touch

```bash
touch file4.txt file5.txt file6.txt
# Purpose: Create a 3 files
# Output: No output if successful.

ls
# Purpose: List files.
# Output: file4.txt appears once.
```


---

## 3. Creating a tar Archive

### 3.1 What is an archive?

An archive combines multiple files or directories into one file. The\
`tar` command is commonly used to package files for transfer, backup, or\
deployment.

A tar archive does not necessarily compress its contents. The basic\
`tar` command packages files while preserving their names and directory\
structure.

### 3.2 Create a tar archive

```bash
touch file5.txt file6.txt file7.txt
# Purpose: Create three empty files.

tar -cvf newbackup.tar file5.txt file4.txt file6.txt file7.txt
# Purpose: Create an uncompressed tar archive containing the listed files.
# -c: Create a new archive.
# -v: Verbose; display the files being processed.
# -f: Use the archive filename that follows.
# Output:
# file5.txt
# file4.txt
# file6.txt
# file7.txt

ls -lh newbackup.tar
# Purpose: Display the archive size in human-readable units.
```

**Remember the options**

&#x20; Option   Meaning

---

&#x20; `-c`     Create an archive\
`-x`     Extract an archive\
`-v`     Verbose output\
`-f`     Specify the archive file\
`-t`     List archive contents\
`-r`     Append files to an existing, uncompressed tar archive

### 3.3 Remove original files and extract the archive

```bash
rm file4.txt file5.txt file6.txt file7.txt
# Purpose: Delete the original files.
# Output: No output if successful.

tar -xvf newbackup.tar
# Purpose: Extract the archive into the current directory.
# -x: Extract.
# -v: Show extracted filenames.
# -f: Read from newbackup.tar.
# Output:
# file5.txt
# file4.txt
# file6.txt
# file7.txt

ls
# Purpose: Verify that the files have been restored.
```

**What did we demonstrate?**

The archive retained copies of the files. Deleting the original files\
did not delete the copies stored inside `newbackup.tar`. Extracting the\
archive recreated them.

### 3.4 Extract into a specific directory using -C

```bash
mkdir extracted
# Purpose: Create a destination directory.

tar -xvf newbackup.tar -C extracted/
# Purpose: Extract archive contents into extracted/.
# -C: Change to the specified directory before extraction.
# Output:
# file5.txt
# file4.txt
# file6.txt
# file7.txt

ls extracted/
# Purpose: Verify the extracted files.
```

**Important distinction**

```bash
tar -xvf newbackup.tar -C extracted/
```

`-C extracted/` selects the extraction destination.

Use `-C` when you want to choose the destination directory.

### 3.5 Create nested destination directories and extract

```bash
mkdir -p project/students/auth-serv
# Purpose: Create all missing parent directories in the path.

tar -xvf newbackup.tar -C project/students/auth-serv
# Purpose: Extract newbackup.tar into the auth-serv directory.
# Note: The destination directory must exist. The archive must be present at the specified path.

ls project/students/auth-serv/
# Purpose: Verify extracted contents.
```

```bash
ls project/students/auth-serv/student-app/
```

### 3.6 List archive contents without extracting

```bash
tar -tvf newbackup.tar
# Purpose: Display detailed information about archive members.
# -t: List contents.
# -v: Show details such as permissions, owner, size and date.
# -f: Specify the archive.
```

**For a concise listing:**

```bash
tar -tf newbackup.tar
# Purpose: Display only the names of archive members.
```

**When to use these commands**

- `tar -tf`: Quickly inspect what is inside.
- `tar -tvf`: Inspect names and metadata.
- `tar -xvf`: Extract the files.

### 3.7 Append a file to an existing tar archive

```bash
touch newfile.txt
# Purpose: Create a new empty file.

tar -rvf newbackup.tar newfile.txt
# Purpose: Append newfile.txt to the existing uncompressed tar archive.
# -r: Append.
# -v: Show the file being added.
# -f: Specify the archive.

tar -tvf newbackup.tar
# Purpose: Verify that newfile.txt is now listed in the archive.
```

**Important:** The `-r` option is for an existing, uncompressed tar\
archive. It is not the normal way to add a file to a `.tar.gz` archive.

---

## 4. Removing Files and Directories

```bash
rm --help
# Purpose: Display help for the rm command.

rm -rf newbackup.tar extracted/
# Purpose: Remove newbackup.tar and the extracted directory.
# -r: Remove directories and their contents recursively.
# -f: Force removal without interactive confirmation.
```

```bash
pwd
ls -l
```
---

## 5. Copying Directories with cp

### 5.1 Copy a directory

```bash
mkdir gzip_practice
# Purpose: Create a directory for compression practice.

cd gzip_practice/
# Purpose: Move into gzip_practice.

cp -r ../student-app .
# Purpose: Copy the student-app directory from the parent directory into the current directory.
# -r: Copy the directory and all its contents recursively.
# .: Use the current directory as the destination.
# Output: No output if successful.
```

Verify:

```bash
ls
ls -l
ls student-app/
```
---

## 6. File Compression with gzip

### 6.1 What is gzip?

`gzip` compresses individual files to reduce their storage size. By\
default, it creates a compressed file with the `.gz` extension and\
removes the original uncompressed file.

For example:

```text
file3.txt  ->  file3.txt.gz
```

### 6.2 Compress a file

```bash
gzip student-app/file3.txt
# Purpose: Compress file3.txt.
# Output: No output if successful.

ls student-app/
# Purpose: Verify the compressed file.
# Expected entry: file3.txt.gz

ls -lh student-app/file3.txt.gz
# Purpose: Display the compressed file size in human-readable format.
```

**Important:** By default, `gzip` replaces the original file with the\
compressed `.gz` file.

### 6.3 Decompress using gunzip

```bash
gunzip student-app/file3.txt.gz
# Purpose: Decompress file3.txt.gz and restore file3.txt.
# Output: No output if successful.

ls student-app/
# Purpose: Verify that file3.txt has been restored.
```

`gunzip` is a convenient command for decompressing gzip files.

### 6.4 Keep the original file with gzip -k

```bash
gzip -k student-app/file3.txt
# Purpose: Create file3.txt.gz while keeping file3.txt.
# -k: Keep the original input file.

ls student-app/
# Purpose: Verify that both file3.txt and file3.txt.gz exist.
```

To decompress while retaining the compressed file:

```bash
gzip -d -k student-app/file3.txt.gz
# Purpose: Decompress the .gz file but keep the compressed input.
# -d: Decompress.
# -k: Keep the input file.
```

**Difference between common commands**

&#x20; Command                    Result

---

&#x20; `gzip file.txt`            Creates `file.txt.gz`; removes original\
`gzip -k file.txt`         Creates `file.txt.gz`; keeps original\
`gunzip file.txt.gz`       Restores `file.txt`; removes compressed file\
`gzip -d file.txt.gz`      Same basic decompression behavior as gunzip\
`gzip -d -k file.txt.gz`   Restores original and keeps `.gz`

### 6.5 Compress and decompress another file

```bash
gzip student-app/file2.txt
# Purpose: Compress file2.txt into file2.txt.gz.

gunzip student-app/file2.txt.gz
# Purpose: Restore file2.txt from the compressed file.
```

```bash
gzip -d student-app/file2.txt.gz
```

Do not use `gzip -d student-app/file2.txt` unless that file is itself a\
gzip-compressed file.

---

## 7. Viewing Compressed Log Files

Log files are often compressed to save disk space. Linux provides\
commands to inspect gzip-compressed text without first creating a\
separate uncompressed copy.

### 7.1 Find log files

```bash
find -name "*.log"
# Purpose: Find files ending in .log under the current directory and its subdirectories.
```

### 7.2 Read a log file

```bash
cat ./devop/app.log
# Purpose: Display the contents of app.log.
```

### 7.3 Compress a log and keep the original

```bash
gzip -k ./devop/app.log
# Purpose: Create app.log.gz while retaining app.log.

ls -lh ./devop/
# Purpose: Verify both files and compare their sizes.
```

### 7.4 Read compressed log contents with zcat

```bash
zcat ./devop/app.log.gz
# Purpose: Display the decompressed contents in the terminal.
# Note: The .gz file remains compressed on disk.
```

### 7.5 Read compressed logs page by page with zless

```bash
zless ./devop/app.log.gz
# Purpose: Open compressed log contents in a pager.
# Use arrow keys or Page Up/Page Down to navigate.
# Press q to quit.
```

**DevOps use case:** Application and web-server logs may be rotated and\
compressed. `zcat` and `zless` let an administrator inspect older\
compressed logs without manually decompressing them first.

---

## 8. Creating a Compressed tar Archive (.tar.gz)

### 8.1 Difference between tar and gzip

- `tar` combines multiple files and directories into one archive.
- `gzip` compresses data.
- `.tar.gz` combines both operations: first archive, then\
  gzip-compress the archive.

### 8.2 Create a tar.gz archive

```bash
mkdir -p student-app/auth/
# Purpose: Create an auth directory inside student-app.

touch student-app/auth/new.txt
# Purpose: Create a sample file inside auth.

tar -czvf student-app.tar.gz student-app/
# Purpose: Create a gzip-compressed tar archive of student-app.
# -c: Create archive.
# -z: Compress the archive using gzip.
# -v: Display processed files.
# -f: Specify archive filename.
# Output: Lists the files and directories added to the archive.
```

### 8.3 Inspect archive size

```bash
ls -lh student-app.tar.gz
# Purpose: Display the archive size in human-readable units.
```

### 8.4 List compressed archive contents

```bash
tar -tzf student-app.tar.gz
# Purpose: List the names of files inside the compressed archive.
# -t: List.
# -z: Handle gzip compression.
# -f: Specify archive.

tar -tzvf student-app.tar.gz
# Purpose: List archive contents with detailed metadata.
# -v: Verbose listing.
```

### 8.5 Extract a tar.gz archive into a directory

```bash
mkdir extract-tar-gz
# Purpose: Create a destination directory.

tar -xzvf student-app.tar.gz -C extract-tar-gz/
# Purpose: Extract the gzip-compressed tar archive into extract-tar-gz.
# -x: Extract.
# -z: Decompress gzip data.
# -v: Show extracted entries.
# -f: Specify archive.
# -C: Choose destination directory.

ls extract-tar-gz/
# Purpose: Verify the extracted student-app directory.
```

**Common tar.gz options**

&#x20; Command option   Meaning

---

&#x20; `-czvf`          Create a gzip-compressed tar archive\
`-tzf`           List archive contents\
`-tzvf`          List contents with details\
`-xzvf`          Extract a gzip-compressed tar archive\
`-C directory`   Extract into a specified directory

---

## 9. Symbolic Links (Soft Links)

### 9.1 What is a symbolic link?

A symbolic link, also called a soft link, is a special file that points\
to another file or directory. It behaves like a shortcut or reference to\
the target path.

Example:

```text
devop/
└── file.txt

newlink.txt -> devop/file.txt
```

When you read `newlink.txt`, Linux follows the link and reads the target\
file.

### 9.2 Create a symbolic link

```bash
touch devop/file.txt
# Purpose: Create an empty target file.

vim devop/file.txt
# Purpose: Open the file in Vim and add sample text.
# Save and exit with Esc, :wq, Enter.

ln -s devop/file.txt newlink.txt
# Purpose: Create a symbolic link named newlink.txt.
# -s: Create a symbolic link.
# First argument: Target.
# Second argument: Link name.

ls -l
# Purpose: Display the link and its target.
# Example:
# newlink.txt -> devop/file.txt

cat newlink.txt
# Purpose: Read the target file through the symbolic link.
```

### 9.3 Create a scripts directory and move a script

```bash
mkdir -p devop/scripts
# Purpose: Create the scripts directory under devop.

vim deploy.sh
# Purpose: Create a deployment script and add sample content.

mv deploy.sh devop/scripts/
# Purpose: Move deploy.sh into devop/scripts/.

ls -l devop/scripts/
# Purpose: Verify that deploy.sh is present.

cat devop/scripts/deploy.sh
# Purpose: Display the script content.
```

### 9.4 Create a link using an absolute or relative path


```bash
ln -s devop/scripts/deploy.sh gzip_practice/deploy-link.sh
# Purpose: Create a symbolic link at gzip_practice/deploy-link.sh.
# Note: The target path is interpreted relative to the directory containing the link.
```

```bash
ln -s ../devop/scripts/deploy.sh gzip_practice/deploy-link.sh
```

Inspect and read it:

```bash
ls -l gzip_practice/
# Purpose: Show the symbolic link and its target.

cat gzip_practice/deploy-link.sh
# Purpose: Read the target file through the link.
```

### 9.5 Writing through a symbolic link

```bash
echo "Deployment completed" >> gzip_practice/deploy-link.sh
# Purpose: Append text to the target file through the symbolic link.

cat devop/scripts/deploy.sh
# Purpose: Verify that the target file contains the appended text.
```

**Important concept:** A symbolic link normally redirects file access to\
its target. Therefore, writing through the link changes the target file,\
not an independent copy.

### 9.6 Remove a symbolic link

```bash
rm gzip_practice/deploy-link.sh
# Purpose: Remove the symbolic link itself.
# Note: The target file remains unchanged.
```

Create it again with a relative target:

```bash
ln -s ../devop/scripts/deploy.sh gzip_practice/deploy-link.sh
```

### 9.7 What happens when the target is deleted?

```bash
rm devop/scripts/deploy.sh
# Purpose: Delete the target file.

cat gzip_practice/deploy-link.sh
# Purpose: Attempt to read through the symbolic link.
# Expected result:
# cat: gzip_practice/deploy-link.sh: No such file or directory

ls -l gzip_practice/
# Purpose: Inspect the link.
# The link remains, but its target is missing.
```

This is called a **broken symbolic link** or **dangling symlink**.

Remove the broken link:

```bash
rm gzip_practice/deploy-link.sh
```

**Key distinction**

&#x20; Operation                    Effect

---

&#x20; `rm linkname`                Removes the link\
`rm target`                  Removes the target; link becomes broken\
Write through a valid link   Modifies the target\
`ln -s target linkname`      Creates a symbolic link

---

## 10. Environment Variables

### 10.1 What is an environment variable?

An environment variable is a named value available to a process. Linux\
applications and shell commands use environment variables to obtain\
configuration such as usernames, home directories, executable search\
paths, and application settings.

Examples include:

- `HOME`: Current user's home directory.
- `USER`: Current username.
- `PWD`: Current working directory.
- `PATH`: Directories searched by the shell for commands.

### 10.2 Display environment variables

```bash
env
# Purpose: Display environment variables available to the current process.

echo "$USER"
# Purpose: Display the current username.

printenv USER
# Purpose: Display the USER environment variable.

echo "$HOME"
# Purpose: Display the user's home directory.

printenv HOME
# Purpose: Display HOME using printenv.

pwd
# Purpose: Display the current working directory.

echo "$PWD"
# Purpose: Display the PWD shell/environment variable.

printenv HoME
# Purpose: Attempt to display a variable named HoME.
# Output: No output because environment variable names are case-sensitive.

printenv HOME
# Purpose: Display HOME correctly.
```

**Important:** `HOME` and `HoME` are different names. Linux variable\
names are case-sensitive.

### 10.3 Create a normal shell variable

```bash
APP_NAME=practice
# Purpose: Create a shell variable in the current shell.

echo "$APP_NAME"
# Purpose: Display its value.
# Output:
# practice
```

A normal shell variable is available in the shell where it was created.\
It is not automatically included in the environment passed to child\
processes.

### 10.4 Export an environment variable

```bash
export APP_NEW=test
# Purpose: Export APP_NEW into the shell environment.

printenv APP_NEW
# Purpose: Display the exported variable.
# Output:
# test
```

**Difference between assignment and export**

```bash
APP_NAME=practice
# Shell variable.

export APP_NEW=test
# Environment variable exported to child processes.
```

`export` does not make a variable available in every independently\
opened terminal. It makes it available to child processes started by the\
exporting shell.

### 10.5 Make variables available in new interactive Bash sessions

To initialize variables automatically in new interactive Bash sessions,\
add them to the correct configuration file:

```bash
vim ~/.bashrc
```

Add:

```bash
# User-defined environment variables
export APP_NAME=practice
export PERM_VAR=mouni
export APP_PORT=8080
```

Save and exit, then load the configuration in the current shell:

```bash
source ~/.bashrc
# Purpose: Read and execute the Bash configuration file in the current shell.

printenv APP_NAME
printenv PERM_VAR
printenv APP_PORT
# Purpose: Verify the exported environment variables.
# Expected output:
# practice
# mouni
# 8080
```


---



### 10.6 Verify persistence after reconnecting

```bash
exit
# Purpose: Exit the current SSH shell.

# Reconnect from the local computer:
ssh -i Downloads/linuxkey.pem ubuntu@YOUR_EC2_PUBLIC_IP

printenv APP_NAME
printenv PERM_VAR
printenv APP_PORT
# Purpose: Verify that the new interactive Bash session loaded ~/.bashrc.
```

Expected values, if the entries were saved correctly:

```text
practice
mouni
8080
```

**Note:** `.bashrc` is normally read by interactive non-login Bash\
shells. Ubuntu's standard `~/.profile` normally loads `.bashrc` for\
interactive login sessions. If the variables do not appear after SSH\
login, check the login startup configuration and confirm that the\
correct file was edited.

---

## 11. Shell History and Useful Navigation

```bash
cd /tmp
# Purpose: Move to the temporary directory.

cd ..
# Purpose: Move one directory level up.

cd /home/ubuntu
# Purpose: Move to the ubuntu home directory using an absolute path.
```

---

## 12. PATH Environment Variable

### 12.1 What is PATH?

`PATH` is an environment variable containing a colon-separated list of\
directories. When you enter a command such as `hello.sh`, the shell\
searches the directories in `PATH` to locate an executable file with\
that name.

Display PATH:

```bash
echo "$PATH"
# Purpose: Display the directories searched by the shell.
# Output example:
# /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

Each directory is separated by a colon (`:`).

### 12.2 Create a scripts directory

```bash
mkdir -p ~/scripts
# Purpose: Create a scripts directory under the user's home directory.
```

### 12.3 Create a shell script using a heredoc

```bash
cat > ~/scripts/hello.sh <<'EOF'
#!/bin/bash
echo "Hello from DevOps scripts"
EOF
```

Inspect the script:

```bash
cat ~/scripts/hello.sh
# Purpose: Display the script contents.
```

Expected output:

```text
#!/bin/bash
echo "Hello from DevOps scripts"
```

### 12.4 Give the script execute permission

```bash
chmod +x ~/scripts/hello.sh
# Purpose: Add execute permission to the script.

ls -l ~/scripts/hello.sh
# Purpose: Verify the executable permission.
```

### 12.5 Add the scripts directory to PATH temporarily

```bash
export PATH="$HOME/scripts:$PATH"
# Purpose: Add ~/scripts to the beginning of PATH for this shell and its child processes.
```

**Why place it at the beginning?**

The colon separates directories. Putting `$HOME/scripts` first means the\
shell searches that directory before the existing PATH directories.

### 12.6 Run the script from another directory

```bash
cd /tmp
# Purpose: Move away from the scripts directory.

hello.sh
# Purpose: Execute the script by command name using PATH.
# Expected output:
# Hello from DevOps scripts
```

This demonstrates that the script can be executed by name without typing\
its full path, because `~/scripts` is included in PATH.

**Important:** The `export PATH=...` command above is temporary. It\
affects the current shell and child processes. It will not automatically\
remain after a new SSH login unless the PATH update is added to a\
startup configuration file.

### 12.7 Make the PATH update persistent

Edit the correct Bash configuration file:

```bash
vim ~/.bashrc
```

Add:

```bash
# Add personal scripts directory to PATH
export PATH="$HOME/scripts:$PATH"
```

Save and reload:

```bash
source ~/.bashrc
```

Verify:

```bash
echo "$PATH"
command -v hello.sh
```

Expected `command -v` output:

```text
/home/ubuntu/scripts/hello.sh
```

Now a new interactive Bash session should also load this PATH update\
through `~/.bashrc`.

---

## 13. Quick Command Reference

---

&#x20; Command                                   Purpose

---

&#x20; `tar -cvf backup.tar files...`            Create an uncompressed tar archive

&#x20; `tar -xvf backup.tar`                     Extract a tar archive

&#x20; `tar -xvf backup.tar -C directory/`       Extract into a selected directory

&#x20; `tar -tf backup.tar`                      List archive member names

&#x20; `tar -tvf backup.tar`                     List archive members with details

&#x20; `tar -rvf backup.tar file`                Append to an uncompressed tar\
archive

&#x20; `gzip file.txt`                           Compress a file

&#x20; `gzip -k file.txt`                        Compress and keep original

&#x20; `gunzip file.txt.gz`                      Decompress a gzip file

&#x20; `zcat file.txt.gz`                        Display compressed text

&#x20; `zless file.txt.gz`                       Browse compressed text page by page

&#x20; `tar -czvf backup.tar.gz directory/`      Create a gzip-compressed tar\
archive

&#x20; `tar -tzf backup.tar.gz`                  List compressed archive contents

&#x20; `tar -xzvf backup.tar.gz -C directory/`   Extract compressed archive

&#x20; `ln -s target link`                       Create a symbolic link

&#x20; `readlink link`                           Display a symbolic link's stored\
target

&#x20; `env`                                     Display environment variables

&#x20; `printenv NAME`                           Display a named environment\
variable

&#x20; `export NAME=value`                       Export a variable to child\
processes

&#x20; `source ~/.bashrc`                        Reload Bash configuration in the\
current shell

&#x20; `echo "$PATH"`                            Display PATH

&#x20; `command -v command_name`                 Show the command found through\
shell lookup


---

## 14. Practical Exercises

Try these exercises on your Ubuntu EC2 instance.

### Exercise 1 -- Archive practice

1. Create a directory named `devops-backup`.
2. Create three files inside it.
3. Create `devops-backup.tar`.
4. Delete the original directory.
5. Extract the archive into a directory named `restore`.
6. Verify the restored files.

### Exercise 2 -- gzip practice

1. Create a file named `application.log`.
2. Add a few lines of text.
3. Compress it using `gzip -k`.
4. Display the compressed file using `zcat`.
5. Browse it using `zless`.
6. Decompress it while keeping the `.gz` file.

### Exercise 3 -- Symbolic link practice

1. Create `project/scripts/deploy.sh`.
2. Create a symbolic link named `deploy-link.sh` in another directory.
3. Read the script through the link.
4. Append a line through the link.
5. Verify the original target changed.
6. Delete the target and inspect the broken link.

### Exercise 4 -- Environment variable practice

1. Create a normal variable named `APP_ENV`.
2. Check it with `echo`.
3. Check it with `printenv` before exporting.
4. Export it and check again.
5. Open a separate SSH session and observe the difference.
6. Add it to `~/.bashrc`.
7. Reconnect and verify it.

### Exercise 5 -- PATH practice

1. Create `~/scripts`.
2. Create an executable script named `system-info.sh`.
3. Add `~/scripts` to PATH temporarily.
4. Change to `/tmp`.
5. Run the script by name.
6. Add the PATH update to `~/.bashrc`.
7. Reconnect and verify it with `command -v system-info.sh`.

---

