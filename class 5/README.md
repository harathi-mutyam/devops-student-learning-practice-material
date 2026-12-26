# Class 5 : Linux User, Group, Ownership and File Permission Management
### Subtitle: Linux Users, Groups, File Permissions, Ownership, Access Control, File Information (stat), File Searching (find) and Practical Administration


<img width="1536" height="1024" alt="Linux File Permissions Infographic" src="https://github.com/user-attachments/assets/8ff3a2b2-cbd4-4671-8253-96d02e964cf7" />
# Class 5 – Part 1: Linux Practical – User, Group, Ownership and Permission Management Commands

**Beginner to DevOps Level | Ubuntu EC2 Practical Lab**

## 1. Create Directories and Files

```bash
mkdir devops
# Purpose: Create a directory named devops in the current working directory.
# Output:
# No output if successful.

vim dev
# Purpose: Create or open a file named dev using the Vim editor.
# Output:
# Opens the Vim editor. Press i to insert text, Esc, then :wq to save and exit.

ls -l
# Purpose: Display files and directories with permissions, ownership, size and modification time.
# Output:
# drwxrwxr-x 2 ubuntu ubuntu 4096 Dec 26 10:00 devops
# -rw-rw-r-- 1 ubuntu ubuntu    0 Dec 26 10:01 dev

sudo mkdir soft
# Purpose: Create a directory named soft with administrator privileges.
# Output:
# No output if successful.

ls -l
# Purpose: List files and directories with detailed information.
# Output:
# drwxrwxr-x 2 ubuntu ubuntu 4096 Dec 26 10:00 devops
# -rw-rw-r-- 1 ubuntu ubuntu    0 Dec 26 10:01 dev
# drwxr-xr-x 2 root   root   4096 Dec 26 10:02 soft
```

## 2. Linux Group Management

```bash
sudo groupadd tester
# Purpose: Create a new Linux group named tester.
# Output:
# No output if successful.

ls -l
# Purpose: Display files and directories with detailed information.
# Output:
# Lists the current directory contents.

getent passwd tester
# Purpose: Search the user database for a user named tester.
# Output:
# No output because tester is a group, not a user.

getent passwd
# Purpose: Display all user entries known to the system.
# Output:
# root:x:0:0:root:/root:/bin/bash
# daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
# ubuntu:x:1000:1000:Ubuntu:/home/ubuntu:/bin/bash
# ... additional user entries ...

getent group
# Purpose: Display all group entries known to the system.
# Output:
# root:x:0:
# adm:x:4:syslog,ubuntu
# sudo:x:27:ubuntu
# tester:x:1001:

getent group root
# Purpose: Display information about the root group.
# Output:
# root:x:0:

groupdel --help
# Purpose: Display help information for the groupdel command.
# Output:
# Usage: groupdel [options] GROUP
# Options:
#   -f, --force
#   -h, --help
#   -R, --root CHROOT_DIR
#   -P, --prefix PREFIX
#   -Z, --selinux-user

groupdel --h
# Purpose: Test an invalid long help option for groupdel.
# Output:
# groupdel: unrecognized option '--h'
# Try 'groupdel --help' for more information.

groupdel -h
# Purpose: Test the short help option for groupdel.
# Output:
# Displays help information for groupdel on standard Ubuntu versions.

sudo groupdel tester
# Purpose: Delete the group named tester.
# Output:
# No output if successful.

getent tester
# Purpose: Test an invalid database lookup using getent.
# Output:
# Usage: getent database [key ...]

getent group tester
# Purpose: Check whether the tester group exists.
# Output:
# No output because the tester group has been deleted.

getent group
# Purpose: Display all available group entries.
# Output:
# Lists system groups. The tester group should no longer appear.

sudo groupadd manager
# Purpose: Create a new group named manager.
# Output:
# No output if successful.

getent group manager
# Purpose: Display information about the manager group.
# Output:
# manager:x:1001:

getent group
# Purpose: Display all available group entries.
# Output:
# Lists system groups, including manager.
```

## 3. Linux User Management

```bash
sudo useradd -m -s /bin/bash user1,user2
# Purpose: Demonstrate incorrect syntax for creating multiple users with useradd.
# Output:
# useradd: invalid user name 'user1,user2'

sudo useradd -m -s /bin/bash user1
# Purpose: Create user1 with a home directory and Bash login shell.
# Output:
# No output if successful.

getent user
# Purpose: Test an invalid database name with getent.
# Output:
# Usage: getent database [key ...]

getent user1
# Purpose: Test an invalid database name with getent.
# Output:
# Usage: getent database [key ...]

getent passwd
# Purpose: Display all user entries known to the system.
# Output:
# Lists system accounts and the newly created user1 account.
# Example:
# user1:x:1002:1002::/home/user1:/bin/bash

sudo useradd -m -s /bin/bash user2,user3
# Purpose: Demonstrate incorrect syntax for creating multiple users.
# Output:
# useradd: invalid user name 'user2,user3'

getent passwd
# Purpose: Display all user entries known to the system.
# Output:
# Lists system users and user1. user2 has not yet been created.

sudo useradd -m -s /bin/bash user2
# Purpose: Create user2 with a home directory and Bash login shell.
# Output:
# No output if successful.

getent passwd
# Purpose: Verify user account entries.
# Output:
# Example:
# user1:x:1002:1002::/home/user1:/bin/bash
# user2:x:1003:1003::/home/user2:/bin/bash

ls -l
# Purpose: Display files and directories with detailed information.
# Output:
# Lists the current directory contents.

ls /home
# Purpose: List user home directories.
# Output:
# ubuntu
# user1
# user2
```

## 4. Set Passwords and Assign Users to Groups

```bash
sudo passwd user1
# Purpose: Set or change the password for user1.
# Output:
# New password:
# Retype new password:
# passwd: password updated successfully

sudo passwd user2
# Purpose: Set or change the password for user2.
# Output:
# New password:
# Retype new password:
# passwd: password updated successfully

sudo usermod -aG tester user1
# Purpose: Add user1 to the supplementary group tester.
# Output:
# usermod: group 'tester' does not exist
# Note: The tester group was deleted earlier and has not yet been recreated.

sudo usermod -aG manager user1
# Purpose: Add user1 to the supplementary group manager.
# Output:
# No output if successful.

getent group
# Purpose: Display all group entries and their listed members.
# Output:
# manager:x:1001:user1

sudo usermod -aG manager user2
# Purpose: Add user2 to the supplementary group manager.
# Output:
# No output if successful.

getent group
# Purpose: Verify group entries and memberships.
# Output:
# manager:x:1001:user1,user2
```

## 5. Create the Tester Group and Additional Users

```bash
sudo groupadd tester
# Purpose: Create the tester group again because it was deleted earlier.
# Output:
# No output if successful.

sudo useradd -m -s /bin/bash jashu
# Purpose: Create jashu with a home directory and Bash login shell.
# Output:
# No output if successful.

sudo useradd -m -s /bin/bash mouni
# Purpose: Create mouni with a home directory and Bash login shell.
# Output:
# No output if successful.

sudo passwd jashu
# Purpose: Set or change the password for jashu.
# Output:
# New password:
# Retype new password:
# passwd: password updated successfully

sudo passwd mouni
# Purpose: Set or change the password for mouni.
# Output:
# New password:
# Retype new password:
# passwd: password updated successfully

sudo usermod -aG tester jashu,mouni
# Purpose: Demonstrate incorrect syntax for adding multiple users to a group.
# Output:
# usermod: user 'jashu,mouni' does not exist

sudo usermod -aG tester jashu
# Purpose: Add jashu to the supplementary group tester.
# Output:
# No output if successful.

sudo usermod -aG tester,manager mouni
# Purpose: Add mouni to both tester and manager supplementary groups.
# Output:
# No output if successful.

getent
# Purpose: Display usage information for getent because no database was specified.
# Output:
# Usage: getent database [key ...]

getent passwd
# Purpose: Display all user entries known to the system.
# Output:
# Lists system users and the newly created accounts.

getent group
# Purpose: Display all group entries known to the system.
# Output:
# tester:x:1002:jashu,mouni
# manager:x:1001:user1,user2,mouni
```

## 6. Create Directories and Understand Absolute and Relative Paths

```bash
sudo mkdir hard
# Purpose: Create a directory named hard with administrator privileges.
# Output:
# No output if successful.

sudo mkdir /var/project
# Purpose: Create the project directory inside the system /var directory.
# Output:
# No output if successful.

ls -l
# Purpose: Display files and directories with detailed information.
# Output:
# Lists the current working directory contents.

ls var/
# Purpose: List the contents of a relative directory named var.
# Output:
# ls: cannot access 'var/': No such file or directory
# Note: This assumes there is no var directory inside the current working directory.

ls /var
# Purpose: List the contents of the absolute system /var directory.
# Output:
# backups  cache  lib  local  lock  log  mail  opt  run  spool  tmp

ls /var/
# Purpose: Display the contents of /var.
# Output:
# Lists the available directories and files under /var.

ls /var/project/
# Purpose: List the contents of /var/project.
# Output:
# No output because the directory is empty.

ls -l /var/project/
# Purpose: Display detailed information about the contents of /var/project.
# Output:
# total 0

ls -l /var/
# Purpose: Display detailed information about the /var directory and its contents.
# Output:
# Displays permissions, ownership, size and modification time for each entry.
```

## 7. Change Group Ownership and Directory Permissions

```bash
sudo chown :manager /var/project
# Purpose: Change only the group ownership of /var/project to manager.
# Output:
# No output if successful.

ls -l /var
# Purpose: Verify directory ownership and permissions.
# Output:
# drwxr-xr-x 2 root manager 4096 Dec 26 10:30 project

sudo chmod 744 /var/project
# Purpose: Set directory permissions to rwxr--r--.
# Output:
# No output if successful.

ls -l /var
# Purpose: Check directory permissions and ownership.
# Output:
# drwxr--r-- 2 root manager 4096 Dec 26 10:30 project

ls -ld
# Purpose: Display permissions and ownership of the current directory itself.
# Output:
# drwxr-xr-x 5 ubuntu ubuntu 4096 Dec 26 10:00 .

ls -ld /var/project
# Purpose: Display permissions and ownership of /var/project itself.
# Output:
# drwxr--r-- 2 root manager 4096 Dec 26 10:30 /var/project

sudo chmod 755 /var/project
# Purpose: Set directory permissions to rwxr-xr-x.
# Output:
# No output if successful.

ls -ld /var/project
# Purpose: Verify permissions and ownership of /var/project.
# Output:
# drwxr-xr-x 2 root manager 4096 Dec 26 10:30 /var/project
```

## 8. Rename a Group and Verify Group Ownership

```bash
sudo chown :managerr /var/project/ && ls -l
# Purpose: Attempt to change the group ownership to the nonexistent group managerr. The ls command executes only if chown succeeds.
# Output:
# chown: invalid group: ':managerr'

sudo groupmod -n manage manager
# Purpose: Rename the existing group manager to manage.
# Output:
# No output if successful.

getent group
# Purpose: Verify group entries after renaming manager.
# Output:
# manage:x:1001:user1,user2,mouni
# tester:x:1002:jashu,mouni

ls -l
# Purpose: Display files and directories with detailed information.
# Output:
# Lists the current directory contents.

ls -l /var/project/
# Purpose: Display detailed information about the contents of /var/project.
# Output:
# total 0

ls -ld /var/project/
# Purpose: Verify permissions and ownership of /var/project.
# Output:
# drwxr-xr-x 2 root manage 4096 Dec 26 10:30 /var/project
```

## 9. Rename a Linux User and Move the Home Directory

```bash
sudo usermod -l mon mouni
# Purpose: Rename the login name mouni to mon.
# Output:
# No output if successful.

getent passwd
# Purpose: Verify user account entries and the username change.
# Output:
# Lists system users. The account previously named mouni should now appear as mon.

getent group
# Purpose: Display all group entries.
# Output:
# Displays groups and their listed supplementary members.

sudo usermod -l mon mouni
# Purpose: Repeat the rename command to demonstrate that the old username no longer exists.
# Output:
# usermod: user 'mouni' does not exist

sudo usermod -d /home/mon -m mon
# Purpose: Change the home directory of mon to /home/mon and move the existing home directory contents.
# Output:
# No output if successful.
```

## Important Notes

1. `useradd` creates one user at a time. Use separate commands to create multiple users.
2. `groupadd` creates a group, while `groupdel` deletes a group.
3. `getent passwd` displays user account information. `getent group` displays group information.
4. `getent passwd username` checks a particular user. `getent group groupname` checks a particular group.
5. `usermod -aG group user` adds a user to a supplementary group without removing existing supplementary group memberships.
6. If a group is deleted, commands referring to that group will fail until it is created again.
7. `chown :group directory` changes only the group ownership, not the owner.
8. `chmod 744 directory` gives the owner full permissions and gives group and others read permission only. For a directory, read permission without execute permission does not allow normal traversal.
9. `chmod 755 directory` gives the owner full permissions and group and others read and execute permissions.
10. `groupmod -n newname oldname` renames an existing group.
11. `usermod -l newname oldname` changes a user's login name. It does not automatically rename the home directory.
12. `usermod -d /home/newname -m newname` changes the home directory and moves its contents.
13. After changing supplementary group membership, the user should start a new login session to obtain the updated group membership.
14. Avoid renaming the currently logged-in account during a live session. Perform user administration from a separate administrator account.

**Important directory permission concept**

| Permission | Meaning for a directory |
|---|---|
| `r` – Read | List directory contents |
| `w` – Write | Create, delete or rename entries, subject to execute permission |
| `x` – Execute | Enter the directory and access entries when other permissions allow |



# Class 5 – Part 2: Linux Practical – Create Users, Groups , add users to groups and delete users and more

**Beginner to DevOps Level | Ubuntu EC2 Practical Lab**

## 1. Directory Creation and Navigation

```bash
mkdir devops
# Purpose: Create a directory named devops.
# Output:
# No output if successful.

cd devops
# Purpose: Move into the devops directory.
# Output:
# No output if successful.

vim app.txt
# Purpose: Create or edit app.txt using the Vim editor.
# Output:
# Opens Vim. Press i to insert text, Esc, then :wq to save and exit.

cd ..
# Purpose: Move one directory level up.
# Output:
# No output if successful.

ls
# Purpose: List files and directories.
# Output:
# devops

mkdir aws terraform
# Purpose: Create two directories named aws and terraform.
# Output:
# No output if successful.

ls -l
# Purpose: Display files and directories with detailed information.
# Output:
# drwxrwxr-x 2 ubuntu ubuntu 4096 Dec 26 10:00 aws
# drwxrwxr-x 2 ubuntu ubuntu 4096 Dec 26 10:00 devops
# drwxrwxr-x 2 ubuntu ubuntu 4096 Dec 26 10:00 terraform

mkdir -p aws/ec2/sg
# Purpose: Create nested directories aws/ec2/sg. The -p option creates missing parent directories.
# Output:
# No output if successful.

cd devops/
# Purpose: Move into devops.
# Output:
# No output if successful.
# Note: This works if the current directory is the parent of devops.

cd -
# Purpose: Return to the previous working directory.
# Output:
# Displays the path of the previous directory.

cd ..
# Purpose: Move one directory level up.
# Output:
# No output if successful.

ls -l aws/
# Purpose: Display detailed contents of the aws directory.
# Output:
# drwxrwxr-x 3 ubuntu ubuntu 4096 Dec 26 10:05 ec2

ls -l aws/ec2/sg/
# Purpose: Display detailed contents of the sg directory.
# Output:
# total 0

cd aws/ec2/sg
# Purpose: Move into the sg directory.
# Output:
# No output if successful.

cd -
# Purpose: Return to the previous working directory.
# Output:
# Displays the previous directory path.

ls -l devops/
# Purpose: Display detailed contents of devops.
# Output:
# Lists app.txt and any other files or directories inside devops.

mkdir -p devops/jassu
# Purpose: Create a jassu directory inside devops.
# Output:
# No output if successful.

ls -l devops/
# Purpose: Verify the contents of devops.
# Output:
# Displays app.txt and the jassu directory.

clear
# Purpose: Clear the terminal screen.
# Output:
# Clears the visible terminal screen.

ls -l devops/
# Purpose: Display detailed contents of devops.
# Output:
# Displays the current contents of devops.
```

## 2. Explore the Linux Filesystem

```bash
cd /
# Purpose: Move to the root directory of Linux.
# Output:
# No output if successful.

pwd
# Purpose: Display the current working directory.
# Output:
# /

whoami
# Purpose: Display the current logged-in username.
# Output:
# ubuntu

ls
# Purpose: List files and directories in the root directory.
# Output:
# bin  boot  dev  etc  home  lib  lib64  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var

ls home/ubuntu/
# Purpose: List the contents of the ubuntu home directory using a relative path from /.
# Output:
# Displays the files and directories under /home/ubuntu.

ls lib
# Purpose: List the contents of the lib directory under /.
# Output:
# Displays system library directories and files.

cd home/ubuntu/
# Purpose: Move into the ubuntu home directory using a relative path from /.
# Output:
# No output if successful.

ls
# Purpose: List files and directories in the ubuntu home directory.
# Output:
# Displays the contents of /home/ubuntu.

cd /
# Purpose: Return to the root directory.
# Output:
# No output if successful.

ls sbin
# Purpose: List system administration commands under /sbin.
# Output:
# Displays available system administration commands.

ls tmp/
# Purpose: List the contents of the temporary directory.
# Output:
# Displays temporary files and directories, if any.

ls mnt/
# Purpose: List the contents of the mount directory.
# Output:
# May display nothing if no filesystems are mounted there.

ls
# Purpose: List root directory contents.
# Output:
# bin  boot  dev  etc  home  lib  lib64  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var

ls var/
# Purpose: List the contents of the /var directory.
# Output:
# Displays directories such as log, cache, lib, and tmp.

ls var/log/
# Purpose: List system log files under /var/log.
# Output:
# Displays available log files and directories.

ls opt/
# Purpose: List the contents of the /opt directory.
# Output:
# May display nothing if no optional software is installed there.

cd home/ubuntu/
# Purpose: Move into the ubuntu home directory using a relative path from /.
# Output:
# No output if successful.

ls
# Purpose: List files and directories in the ubuntu home directory.
# Output:
# Displays the contents of /home/ubuntu.

cd devops
# Purpose: Move into the devops directory.
# Output:
# No output if /home/ubuntu/devops exists.

ls -l
# Purpose: Display detailed directory contents.
# Output:
# Displays files and directories inside devops.

whoami
# Purpose: Display the current logged-in username.
# Output:
# ubuntu

pwd
# Purpose: Display the current working directory.
# Output:
# /home/ubuntu/devops

id
# Purpose: Display the current user's UID, primary GID and supplementary groups.
# Output:
# uid=1000(ubuntu) gid=1000(ubuntu) groups=1000(ubuntu),27(sudo)
```

## 3. File Operations and Shell Scripting

```bash
cat app.txt
# Purpose: Display the contents of app.txt.
# Output:
# Displays the text previously saved in app.txt.
# If the file is empty, no output appears.

echo "testing write condtion" >> app.txt
# Purpose: Append the specified text to app.txt without deleting existing content.
# Output:
# No output if successful.

cat app.txt
# Purpose: Display the updated contents of app.txt.
# Output:
# testing write condtion

vim hello.sh
# Purpose: Create or edit a shell script named hello.sh.
# Output:
# Opens the Vim editor.

# Enter the following script content:
#!/bin/bash
echo "hello testing execute contion"
mkdir testsh
cd testsh
touch shfile.txt
echo "script completed"

# Purpose: The script prints messages, creates a directory, moves into it and creates a file.
# Save and exit Vim using :wq.

./hello.sh
# Purpose: Attempt to execute hello.sh directly.
# Output:
# bash: ./hello.sh: Permission denied
# Note: A newly created script normally does not have execute permission.

ls -l
# Purpose: Display detailed file permissions.
# Output:
# -rw-rw-r-- 1 ubuntu ubuntu 100 Dec 26 10:20 hello.sh

chmod +x hello.sh
# Purpose: Add execute permission to hello.sh for the owner, group and others.
# Output:
# No output if successful.

ls -l
# Purpose: Verify file permissions.
# Output:
# -rwxrwxr-x 1 ubuntu ubuntu 100 Dec 26 10:20 hello.sh

./hello.sh
# Purpose: Execute hello.sh directly using its interpreter declaration.
# Output:
# hello testing execute contion
# script completed

bash hello.sh
# Purpose: Execute hello.sh through the Bash interpreter without requiring the execute permission.
# Output:
# hello testing execute contion
# mkdir: cannot create directory 'testsh': File exists
# script completed

./hello.sh
# Purpose: Execute the shell script directly again.
# Output:
# hello testing execute contion
# mkdir: cannot create directory 'testsh': File exists
# script completed

vim hello.sh
# Purpose: Edit the shell script using Vim.
# Output:
# Opens the Vim editor.

./hello.sh
# Purpose: Execute the updated shell script.
# Output:
# Displays the messages and any errors caused by existing directories or files.

clear
# Purpose: Clear the terminal screen.
# Output:
# Clears the visible terminal screen.

vim hello.sh
# Purpose: Open hello.sh in Vim for further editing.
# Output:
# Opens the Vim editor.

ls -l
# Purpose: Display detailed file permissions.
# Output:
# Displays the permissions and ownership of hello.sh and other entries.

./hello.sh
# Purpose: Execute hello.sh directly.
# Output:
# Displays the script's output. Existing directories may cause mkdir errors.

ls
# Purpose: List files and directories.
# Output:
# app.txt  hello.sh  jassu  testsh

ls testsh/
# Purpose: List the contents of testsh.
# Output:
# shfile.txt

cat hello.sh
# Purpose: Display the contents of hello.sh.
# Output:
# #!/bin/bash
# echo "hello testing execute contion"
# mkdir testsh
# cd testsh
# touch shfile.txt
# echo "script completed"

vim testsh/test.sh
# Purpose: Create or edit test.sh inside the testsh directory.
# Output:
# Opens Vim. Enter a shell script and save it using :wq.

cd testsh
# Purpose: Move into the testsh directory.
# Output:
# No output if successful.

ls
# Purpose: List files and directories.
# Output:
# shfile.txt  test.sh

ls -l
# Purpose: Display detailed file information and permissions.
# Output:
# Displays the owner, group, permissions, size and timestamp of each entry.

chmod +x test.sh
# Purpose: Add execute permission to test.sh for everyone.
# Output:
# No output if successful.

ls -l
# Purpose: Verify the execute permission.
# Output:
# Displays test.sh with execute permission, for example:
# -rwxrwxr-x 1 ubuntu ubuntu 60 Dec 26 10:30 test.sh

./test.sh
# Purpose: Execute test.sh directly.
# Output:
# Displays the output written inside test.sh.

vim test.sh
# Purpose: Edit test.sh using Vim.
# Output:
# Opens the Vim editor.

./test.sh
# Purpose: Execute the updated test.sh.
# Output:
# Displays the updated script output.
```

## 4. Linux Command Help

```bash
ls --help
# Purpose: Display help information for the ls command.
# Output:
# Displays ls usage, options and examples.

mkdir --help
# Purpose: Display help information for the mkdir command.
# Output:
# Displays mkdir usage and available options.

rm --help
# Purpose: Display help information for the rm command.
# Output:
# Displays rm usage and available options.

sed --help
# Purpose: Display help information for the sed command.
# Output:
# Displays sed usage and available options.

grep --help
# Purpose: Display help information for the grep command.
# Output:
# Displays grep usage and available options.

nl --help
# Purpose: Display help information for the nl command.
# Output:
# Displays nl usage and available options.
```

## 5. Directory Permissions – chmod

```bash
cd ..
# Purpose: Move one directory level up, from testsh to devops.
# Output:
# No output if successful.

ls
# Purpose: List files and directories.
# Output:
# Displays the contents of devops.

ls jassu/
# Purpose: List contents of the jassu directory.
# Output:
# May display nothing if the directory is empty.

mkdir harathi
# Purpose: Create a directory named harathi.
# Output:
# No output if successful.

touch harathi/test.txt
# Purpose: Create an empty test.txt file inside harathi.
# Output:
# No output if successful.

ls harathi
# Purpose: List the contents of harathi.
# Output:
# test.txt

ls -l harathi/
# Purpose: Display detailed contents of harathi.
# Output:
# -rw-rw-r-- 1 ubuntu ubuntu 0 Dec 26 10:40 test.txt

chmod 700 harathi
# Purpose: Give the directory owner full permissions and remove all permissions from group and others.
# Output:
# No output if successful.

ls -l
# Purpose: Display detailed file and directory permissions.
# Output:
# Displays the current directory entries and their permissions.

ls -ld harathi
# Purpose: Display permissions and ownership of the harathi directory itself.
# Output:
# drwx------ 2 ubuntu ubuntu 4096 Dec 26 10:40 harathi

chmod 600 harathi/
# Purpose: Set permissions to read and write for the owner only.
# Output:
# No output if successful.
# Important: This removes execute permission from the directory. Normal directory traversal will no longer work.

ls -ld harathi/
# Purpose: Verify the permissions of harathi.
# Output:
# drw------- 2 ubuntu ubuntu 4096 Dec 26 10:40 harathi

ls -l
# Purpose: Display detailed directory contents.
# Output:
# Displays current directory entries.

ls -l harathi/
# Purpose: Attempt to list the contents of harathi.
# Output:
# ls: cannot open directory 'harathi/': Permission denied

touch harathi/hard.txt
# Purpose: Attempt to create hard.txt inside harathi.
# Output:
# touch: cannot touch 'harathi/hard.txt': Permission denied

cd harathi
# Purpose: Attempt to enter the harathi directory.
# Output:
# bash: cd: harathi: Permission denied

chmod 764 harathi/
# Purpose: Attempt to set directory permissions to 764 using a path relative to the current directory.
# Output:
# chmod: cannot access 'harathi/': No such file or directory
# Note: This command is being run after the failed cd attempt, so the current directory is still the parent of harathi only if the previous commands were executed from that parent. If you are still there, it can succeed; if you are in another location, the path must be adjusted.

ls
# Purpose: List files and directories.
# Output:
# Displays entries in the current directory.

cd harathi/
# Purpose: Attempt to enter harathi.
# Output:
# No output if execute permission has been restored; otherwise permission denied.

ls -l
# Purpose: Display detailed contents of the current directory.
# Output:
# Displays files and directories if the current directory is accessible.

touch hard.txt
# Purpose: Create an empty hard.txt file in the current directory.
# Output:
# No output if successful.

ls -l
# Purpose: Display detailed file information.
# Output:
# Displays hard.txt and other entries.

cd ..
# Purpose: Move one directory level up.
# Output:
# No output if successful.

ls -l harathi/
# Purpose: Display detailed contents of harathi.
# Output:
# Displays file permissions and ownership if the directory can be accessed.

ls -l
# Purpose: Display detailed directory contents.
# Output:
# Lists the current directory entries.

cd ..
# Purpose: Move one directory level up.
# Output:
# No output if successful.

ls -lR devops/
# Purpose: Recursively list devops contents with detailed information.
# Output:
# Displays files and directories under devops, including their permissions and ownership.
```

## 6. File Permissions – Symbolic chmod

```bash
id
# Purpose: Display user and group identity information.
# Output:
# uid=1000(ubuntu) gid=1000(ubuntu) groups=1000(ubuntu),27(sudo)

whoami
# Purpose: Display the current username.
# Output:
# ubuntu

cd devops/harathi/
# Purpose: Move into harathi inside devops.
# Output:
# No output if the path exists relative to the current directory.
# Note: This command requires you to be in the parent directory of devops.

ls
# Purpose: List files and directories.
# Output:
# Displays the contents of harathi.

cd ..
# Purpose: Move one directory level up.
# Output:
# No output if successful.

ls -l
# Purpose: Display detailed directory contents.
# Output:
# Displays the current directory entries.

ls -l app.txt
# Purpose: Display detailed information about app.txt.
# Output:
# -rw-rw-r-- 1 ubuntu ubuntu 25 Dec 26 10:20 app.txt

chmod u+x app.txt
# Purpose: Add execute permission for the file owner.
# Output:
# No output if successful.

ls -l
# Purpose: Verify file permissions.
# Output:
# Displays app.txt with execute permission for the owner.

chmod u-w app.txt
# Purpose: Remove write permission from the file owner.
# Output:
# No output if successful.

ls -l
# Purpose: Verify file permissions.
# Output:
# Displays app.txt without owner write permission.

chmod a+w app.txt
# Purpose: Add write permission for owner, group and others.
# Output:
# No output if successful.

ls -l
# Purpose: Verify file permissions.
# Output:
# Displays app.txt with write permission for all three classes.

chmod g-w app.txt
# Purpose: Remove write permission from the group.
# Output:
# No output if successful.

ls -l
# Purpose: Verify file permissions.
# Output:
# Displays app.txt without group write permission.

chmod o-w app.txt
# Purpose: Remove write permission from others.
# Output:
# No output if successful.

ls -l
# Purpose: Verify file permissions.
# Output:
# Displays app.txt without write permission for others.

chmod a-x hello.sh
# Purpose: Remove execute permission from everyone.
# Output:
# No output if successful.

ls -l
# Purpose: Display updated permissions.
# Output:
# Displays hello.sh without execute permission.

./hello.sh
# Purpose: Attempt to execute hello.sh after removing execute permission.
# Output:
# bash: ./hello.sh: Permission denied

chmod a+x hello.sh
# Purpose: Add execute permission to hello.sh for everyone.
# Output:
# No output if successful.

chmod g=rwx app.txt
# Purpose: Set group permissions to read, write and execute.
# Output:
# No output if successful.

ls -l
# Purpose: Verify file permissions.
# Output:
# Displays app.txt with rwx group permissions.

chmod u=rw,g=r,o= app.txt
# Purpose: Set owner to read/write, group to read, and others to no permissions.
# Output:
# No output if successful.

ls -l
# Purpose: Verify file permissions.
# Output:
# -rw-r----- 1 ubuntu ubuntu 25 Dec 26 10:20 app.txt

chmod a+x app.txt
# Purpose: Add execute permission for everyone.
# Output:
# No output if successful.

ls -l
# Purpose: Verify file permissions.
# Output:
# Displays execute permission for owner, group and others.

chmod a-xwr app.txt
# Purpose: Remove execute, write and read permissions from everyone.
# Output:
# No output if successful.

ls -l
# Purpose: Verify file permissions.
# Output:
# ---------- 1 ubuntu ubuntu 25 Dec 26 10:20 app.txt

chmod u=rwx,g=rw,o=r app.txt
# Purpose: Set owner to full permissions, group to read/write and others to read.
# Output:
# No output if successful.

ls -l
# Purpose: Verify file permissions.
# Output:
# -rwxrw-r-- 1 ubuntu ubuntu 25 Dec 26 10:20 app.txt

chmod 765 app.txt
# Purpose: Set owner to rwx, group to rw and others to rx.
# Output:
# No output if successful.

ls -l
# Purpose: Verify file permissions.
# Output:
# -rwxrw-r-x 1 ubuntu ubuntu 25 Dec 26 10:20 app.txt

chmod 765 app.txt && ls -l
# Purpose: Change permissions to 765 and display file details only if chmod succeeds.
# Output:
# -rwxrw-r-x 1 ubuntu ubuntu 25 Dec 26 10:20 app.txt

chmod 644 app.txt
# Purpose: Set owner to read/write and group and others to read only.
# Output:
# No output if successful.

chmod 644 app.txt && ls -l
# Purpose: Set permissions to 644 and verify them if successful.
# Output:
# -rw-r--r-- 1 ubuntu ubuntu 25 Dec 26 10:20 app.txt

chmod 765 app.txt && ls -l
# Purpose: Set permissions to 765 and display file details if successful.
# Output:
# -rwxrw-r-x 1 ubuntu ubuntu 25 Dec 26 10:20 app.txt
```

## 7. Create Linux Users and Manage Home Directories

```bash
whoami
# Purpose: Display the current username.
# Output:
# ubuntu

sudo useradd devoloper
# Purpose: Create a user named devoloper without automatically creating a home directory.
# Output:
# No output if successful.

sudo passwd devoloper
# Purpose: Set or change the password for devoloper.
# Output:
# New password:
# Retype new password:
# passwd: password updated successfully

cd /
# Purpose: Move to the root directory.
# Output:
# No output if successful.

ls home/
# Purpose: List user home directories.
# Output:
# ubuntu
# Note: devoloper's home directory is not automatically created because -m was not used.

cd devops
# Purpose: Attempt to move into devops relative to the root directory.
# Output:
# bash: cd: devops: No such file or directory

cd home/ubuntu
# Purpose: Move into /home/ubuntu using a relative path from /.
# Output:
# No output if successful.

cd devops
# Purpose: Move into /home/ubuntu/devops.
# Output:
# No output if the directory exists.

sudo chmod 700 /home/devoloper
# Purpose: Attempt to set owner-only permissions on /home/devoloper.
# Output:
# chmod: cannot access '/home/devoloper': No such file or directory
# Note: The home directory was not created by the earlier useradd command.

sudo mkdir -p /home/devloper
# Purpose: Create the directory /home/devloper.
# Output:
# No output if successful.

chown --help
# Purpose: Display help information for the chown command.
# Output:
# Displays chown usage and available options.

sudo chown devloper:devloper /home/devloper
# Purpose: Attempt to change ownership of /home/devloper to user and group devloper.
# Output:
# chown: invalid group: 'devloper:devloper'
# Note: useradd normally creates a same-named primary group on Ubuntu when USERGROUPS_ENAB is enabled, but verify with getent group devloper before assuming it exists.

sudo useradd -m -s /bin/bash devloper
# Purpose: Attempt to create devloper with a home directory and Bash login shell.
# Output:
# useradd: user 'devloper' already exists
# Note: The account was already created earlier.

sudo useradd -m -s /bin/bash tester
# Purpose: Create tester with a home directory and Bash login shell.
# Output:
# No output if successful.

sudo passwd tester
# Purpose: Set or change the tester user's password.
# Output:
# New password:
# Retype new password:
# passwd: password updated successfully

id tester
# Purpose: Display tester's UID, GID and group memberships.
# Output:
# uid=1003(tester) gid=1003(tester) groups=1003(tester)

ls -ld /home/tester
# Purpose: Display permissions and ownership of the tester home directory.
# Output:
# drwxr-x--- 2 tester tester 4096 Dec 26 11:00 /home/tester

clear
# Purpose: Clear the terminal screen.
# Output:
# Clears the visible terminal screen.

sudo useradd -m -s /bin/bash manager
# Purpose: Create manager with a home directory and Bash login shell.
# Output:
# No output if successful.

id manager
# Purpose: Display manager's UID, GID and group memberships.
# Output:
# uid=1004(manager) gid=1004(manager) groups=1004(manager)

sudo passwd manager
# Purpose: Set or change the manager user's password.
# Output:
# New password:
# Retype new password:
# passwd: password updated successfully

ls -ld /home/
# Purpose: Display permissions and ownership of the /home directory itself.
# Output:
# drwxr-xr-x 5 root root 4096 Dec 26 11:00 /home/

id tester
# Purpose: Display tester's user and group information.
# Output:
# uid=1003(tester) gid=1003(tester) groups=1003(tester)

ls -l
# Purpose: Display detailed directory contents.
# Output:
# Lists files and directories in the current location.
```

## 8. Change File Ownership Using chown

```bash
sudo chown tester app.txt
# Purpose: Change the owner of app.txt to tester while keeping its existing group.
# Output:
# No output if successful.

ls -l
# Purpose: Verify file ownership.
# Output:
# -rwxrw-r-x 1 tester ubuntu 25 Dec 26 10:20 app.txt

sudo chown tester:tester app.txt
# Purpose: Change both the owner and group of app.txt to tester.
# Output:
# No output if successful.

ls -l
# Purpose: Verify file ownership and group.
# Output:
# -rwxrw-r-x 1 tester tester 25 Dec 26 10:20 app.txt

sudo chown tester:manager app.txt
# Purpose: Change the owner to tester and group to manager.
# Output:
# No output if successful.

ls -l
# Purpose: Verify file ownership and group.
# Output:
# -rwxrw-r-x 1 tester manager 25 Dec 26 10:20 app.txt

chown :tester app.txt
# Purpose: Attempt to change the group ownership to tester without sudo.
# Output:
# chown: changing group of 'app.txt': Operation not permitted
# Note: A regular user cannot normally change a file's group to another group.

sudo chown :tester app.txt
# Purpose: Change only the group ownership of app.txt to tester.
# Output:
# No output if successful.

ls -l
# Purpose: Verify group ownership.
# Output:
# Displays app.txt with tester as its group.

ls harathi/
# Purpose: List the contents of harathi.
# Output:
# Displays files such as test.txt and hard.txt, if they were successfully created.

sudo chown -R manager:manager harathi/
# Purpose: Recursively change ownership of harathi and its contents to manager.
# Output:
# No output if successful.

ls -l harathi/
# Purpose: Verify ownership of harathi contents.
# Output:
# Displays manager as owner and group for the directory contents.

cd harathi
# Purpose: Move into the harathi directory.
# Output:
# No output if the directory is accessible.

sudo chown -R ubuntu:ubuntu harathi/
# Purpose: Attempt to recursively change ownership of a nested harathi directory.
# Output:
# chown: cannot access 'harathi/': No such file or directory
# Note: This command assumes a harathi directory exists inside the current harathi directory.

ls -l harathi
# Purpose: Attempt to display contents of a nested harathi directory.
# Output:
# ls: cannot access 'harathi': No such file or directory

cd harathi
# Purpose: Attempt to enter a nested harathi directory.
# Output:
# bash: cd: harathi: No such file or directory

sudo chown -R manager:manager harathi/
# Purpose: Attempt to recursively change ownership of a nested harathi directory.
# Output:
# chown: cannot access 'harathi/': No such file or directory

sudo chown -R manager:manager app.txt hello.sh
# Purpose: Change ownership of app.txt and hello.sh to manager.
# Output:
# No output if both files exist and the command succeeds.

ls
# Purpose: List files and directories.
# Output:
# Displays the current directory contents.

sudo chown -R tester:tester app.txt hello.sh
# Purpose: Change the owner and group of app.txt and hello.sh to tester.
# Output:
# No output if successful.

sudo chown -R tester:tester .
# Purpose: Recursively change ownership of the current directory and all its contents to tester.
# Output:
# No output if successful.

ls -l
# Purpose: Verify ownership and permissions.
# Output:
# Displays tester as the owner and group for the affected entries.
```

## 9. Directory Permissions and Recursive Ownership

```bash
chmod a+rwx harathi/
# Purpose: Add read, write and execute permissions for everyone on harathi.
# Output:
# No output if successful when the current user owns the directory or has suitable privileges.
# Otherwise:
# chmod: changing permissions of 'harathi/': Operation not permitted

cd ..
# Purpose: Move one directory level up.
# Output:
# No output if successful.

chmod a+rwx harathi/
# Purpose: Attempt to add full permissions for everyone on harathi from the parent directory.
# Output:
# No output if successful.
# Otherwise, an operation-not-permitted error may appear.

sudo chmod a+rwx harathi/
# Purpose: Give everyone full read, write and execute permissions on harathi.
# Output:
# No output if successful.

ls -l
# Purpose: Display detailed directory contents.
# Output:
# Lists files and directories in the current directory.

ls -l harathi/
# Purpose: Verify permissions and ownership of harathi contents.
# Output:
# Displays the directory contents and their permissions.
```

## 10. Create Another User and Change Ownership

```bash
sudo useradd -m -s /bin/bash jassu
# Purpose: Create jassu with a home directory and Bash login shell.
# Output:
# No output if successful.

sudo passwd jassu
# Purpose: Set or change the jassu user's password.
# Output:
# New password:
# Retype new password:
# passwd: password updated successfully

id
# Purpose: Display the current user's UID and group information.
# Output:
# Displays the identity of the currently logged-in user.

sudo chown jassu:tester app.txt
# Purpose: Change the owner of app.txt to jassu and its group to tester.
# Output:
# No output if successful.

ls
# Purpose: List files and directories.
# Output:
# Displays the current directory contents.

ls -la
# Purpose: List all files, including hidden files, with detailed information.
# Output:
# Displays file permissions, owners, groups, sizes and timestamps, including hidden entries.

sudo chown :manager app.txt
# Purpose: Change only the group ownership of app.txt to manager.
# Output:
# No output if successful.

ls -la
# Purpose: Verify ownership and permissions, including hidden files.
# Output:
# Displays app.txt with jassu as owner and manager as group.

sudo chown -R jassu:jassu harathi/
# Purpose: Recursively change ownership of harathi and its contents to jassu.
# Output:
# No output if successful.

ls -l harathi/
# Purpose: Verify ownership and permissions of harathi.
# Output:
# Displays jassu as owner and group for the affected contents.

ls -l
# Purpose: Display detailed directory contents.
# Output:
# Displays current directory entries.

ls harathi/
# Purpose: List contents of harathi.
# Output:
# Displays files and directories inside harathi.

cd harathi
# Purpose: Move into the harathi directory.
# Output:
# No output if successful.

mkdir mutyam
# Purpose: Create a directory named mutyam inside harathi.
# Output:
# No output if successful.

cd ..
# Purpose: Move one directory level up.
# Output:
# No output if successful.

ls -l
# Purpose: Display detailed directory contents.
# Output:
# Displays the harathi directory and other entries.

ls -ld
# Purpose: Display details of the current directory itself.
# Output:
# drwxr-xr-x ... .

ls -ld harathi/
# Purpose: Display permissions and ownership of harathi itself.
# Output:
# drwxr-xr-x ... jassu jassu ... harathi

ls -lR harathi/
# Purpose: Recursively display harathi contents with detailed information.
# Output:
# Displays harathi, mutyam and their contents recursively.

touch harathi/mutyam/mutyam.txt
# Purpose: Create an empty mutyam.txt file inside harathi/mutyam.
# Output:
# No output if successful.

ls -l
# Purpose: Display detailed directory contents.
# Output:
# Lists entries in the current directory.

touch harathi/h.txt
# Purpose: Create an empty h.txt file inside harathi.
# Output:
# No output if successful.

ls -l
# Purpose: Display detailed directory contents.
# Output:
# Lists entries in the current directory.

mkdir -p harathi/mutyam/ana/
# Purpose: Create the nested ana directory inside harathi/mutyam.
# Output:
# No output if successful.

ls -la
# Purpose: List all files, including hidden files, with detailed information.
# Output:
# Displays all entries and their permissions.

ls -l
# Purpose: Display detailed directory contents.
# Output:
# Displays the current directory entries.

mkdir -p harathi/mutyam/test
# Purpose: Create a test directory inside harathi/mutyam.
# Output:
# No output if successful.
```

## 11. Navigate Using cd, cd -, cd ~ and Absolute Paths

```bash
cd -
# Purpose: Return to the previous working directory.
# Output:
# Displays the previous directory path.

cd ~
# Purpose: Move to the current user's home directory.
# Output:
# No output if successful.

pwd
# Purpose: Display the current working directory.
# Output:
# /home/ubuntu

cd /
# Purpose: Move to the root directory.
# Output:
# No output if successful.

pwd
# Purpose: Display the current working directory.
# Output:
# /

cd -
# Purpose: Return to the previous working directory.
# Output:
# Displays the previous directory path.

cd devops/harathi/mutyam/ana/
# Purpose: Move into ana using a relative path from the current directory.
# Output:
# No output if the path exists relative to the current directory.
# Note: This path works when the current directory is /home/ubuntu.

cd -
# Purpose: Return to the previous working directory.
# Output:
# Displays the previous directory path.

cd devops
# Purpose: Attempt to move into devops relative to the current location.
# Output:
# bash: cd: devops: No such file or directory
# Note: This may fail if the current directory is already inside devops or is not its parent.

cd -
# Purpose: Return to the previous working directory.
# Output:
# Displays the previous directory path.
```

## 12. Directory Creation and Help Commands

```bash
mkdir --help
# Purpose: Display help information for mkdir.
# Output:
# Displays usage and available options.

ls --help
# Purpose: Display help information for ls.
# Output:
# Displays usage and available options.

grep --help
# Purpose: Display help information for grep.
# Output:
# Displays usage and available options.

cd devops
# Purpose: Attempt to move into devops relative to the current location.
# Output:
# No output if the current directory is the parent of devops.
# Otherwise, a No such file or directory error may appear.

mkdir -p harathi/test
# Purpose: Create a test directory inside harathi. The -p option creates missing parent directories.
# Output:
# No output if successful.

ls -l
# Purpose: Display detailed directory contents.
# Output:
# Displays current directory entries.

ls -l harathi/
# Purpose: Display detailed contents of harathi.
# Output:
# Displays files and directories inside harathi.

mkdir -p harathi/mutyam/test1
# Purpose: Create test1 inside harathi/mutyam.
# Output:
# No output if successful.

ls -l
# Purpose: Display detailed directory contents.
# Output:
# Displays current directory entries.

mkdir -p harathi/mutyam/test4
# Purpose: Create test4 inside harathi/mutyam.
# Output:
# No output if successful.

ls -l
# Purpose: Display detailed directory contents.
# Output:
# Displays current directory entries.

mkdir -p harathi/test5
# Purpose: Create test5 inside harathi.
# Output:
# No output if successful.

ls -l
# Purpose: Display detailed directory contents.
# Output:
# Displays current directory entries.

tee --help
# Purpose: Display help information for the tee command.
# Output:
# Displays usage and available options.

ls -lR harathi/
# Purpose: Recursively list harathi contents with detailed information.
# Output:
# Displays all files and directories under harathi.
```

## 13. Create Nested Directories for mouni

```bash
mkdir mouni
# Purpose: Create a directory named mouni.
# Output:
# No output if successful.

ls
# Purpose: List files and directories.
# Output:
# Displays the current directory contents.

ls -l
# Purpose: Display detailed directory contents.
# Output:
# Displays permissions, owners, groups and timestamps.

mkdir -p mouni/srav
# Purpose: Create srav inside mouni.
# Output:
# No output if successful.

ls -l
# Purpose: Display detailed directory contents.
# Output:
# Displays the mouni directory.

ls -lR mouni/
# Purpose: Recursively list mouni contents with details.
# Output:
# mouni:
# total 4
# drwxrwxr-x 2 ubuntu ubuntu 4096 Dec 26 11:30 srav

mkdir -p mouni/test
# Purpose: Create test inside mouni.
# Output:
# No output if successful.

ls -l
# Purpose: Display detailed directory contents.
# Output:
# Displays the current directory entries.

mkdir -p mouni/jassu
# Purpose: Create jassu inside mouni.
# Output:
# No output if successful.

ls -l
# Purpose: Display detailed directory contents.
# Output:
# Displays the current directory entries.

mkdir -p mouni/srav/test
# Purpose: Create test inside mouni/srav.
# Output:
# No output if successful.

ls -l
# Purpose: Display detailed directory contents.
# Output:
# Displays the current directory entries.

ls -lR mouni/
# Purpose: Recursively list mouni contents with details.
# Output:
# Displays mouni and all nested directories.

mkdir -p mouni/test2
# Purpose: Create test2 inside mouni.
# Output:
# No output if successful.

ls -lR mouni/
# Purpose: Recursively list mouni contents with details.
# Output:
# Displays test, test2, jassu and srav/test.

ls -l
# Purpose: Display detailed directory contents.
# Output:
# Displays current directory entries.

mkdir -p testsh/sh testsh/PD testsh/mn testsh/sa
# Purpose: Create four directories named sh, PD, mn and sa inside testsh.
# Output:
# No output if successful.

ls -l
# Purpose: Display detailed directory contents.
# Output:
# Displays the current directory entries.
```

## 14. Create a final Directory and Practise Numeric Permissions

```bash
cd ..
# Purpose: Move one directory level up.
# Output:
# No output if successful.

mkdir final
# Purpose: Create a directory named final.
# Output:
# No output if successful.

cd final
# Purpose: Move into the final directory.
# Output:
# No output if successful.

touch app.txt
# Purpose: Create an empty app.txt file.
# Output:
# No output if successful.

ls -l
# Purpose: Display detailed directory contents.
# Output:
# -rw-rw-r-- 1 ubuntu ubuntu 0 Dec 26 11:40 app.txt

chmod u+x app.txt
# Purpose: Add execute permission for the owner.
# Output:
# No output if successful.

ls -l
# Purpose: Verify file permissions.
# Output:
# Displays app.txt with owner execute permission.

chmod u-x,g-w,o-r app.txt
# Purpose: Remove owner execute, group write and others read permissions.
# Output:
# No output if successful.

ls -l
# Purpose: Verify file permissions.
# Output:
# Displays the updated permissions.

chmod a=rwx app.txt
# Purpose: Give everyone read, write and execute permissions.
# Output:
# No output if successful.

ls -l
# Purpose: Verify file permissions.
# Output:
# -rwxrwxrwx 1 ubuntu ubuntu 0 Dec 26 11:40 app.txt

chmod 740 app.txt
# Purpose: Set owner to rwx, group to read and others to no permissions.
# Output:
# No output if successful.

ls -l
# Purpose: Verify file permissions.
# Output:
# -rwxr----- 1 ubuntu ubuntu 0 Dec 26 11:40 app.txt

mkdir dev
# Purpose: Create a directory named dev.
# Output:
# No output if successful.

ls
# Purpose: List files and directories.
# Output:
# app.txt  dev

ls -l
# Purpose: Display detailed directory contents.
# Output:
# Displays app.txt and dev with their permissions.

mkdir -p dev/ab dev/pa
# Purpose: Create ab and pa directories inside dev.
# Output:
# No output if successful.

ls -l
# Purpose: Display detailed directory contents.
# Output:
# Displays app.txt and dev.

mkdir -p dev/ab/jh
# Purpose: Create jh inside dev/ab.
# Output:
# No output if successful.

ls -l
# Purpose: Display detailed directory contents.
# Output:
# Displays app.txt and dev.
```

## 15. User, Group and Ownership Commands

```bash
sudo useradd -m -s /bin/bash
# Purpose: Demonstrate an incomplete useradd command without a username.
# Output:
# useradd: invalid user name ''

sudo passwd
# Purpose: Demonstrate passwd without specifying a username.
# Output:
# Prompts to change the current user's password, if permitted.

id
# Purpose: Display the current user's UID and group information.
# Output:
# Displays the current user's identity.

sudo chown : app.txt
# Purpose: Demonstrate an incomplete chown command without a group name.
# Output:
# chown: missing operand after ':'

ls -l
# Purpose: Verify file ownership and permissions.
# Output:
# Displays app.txt and its current owner and group.

sudo chown :tester app.txt
# Purpose: Change the group ownership of app.txt to tester.
# Output:
# No output if successful.

ls -l
# Purpose: Verify file ownership and permissions.
# Output:
# Displays tester as the group of app.txt.

ls -l dev/
# Purpose: Display detailed contents of dev.
# Output:
# Displays ab and pa directories.

sudo chown -R tester:manager dev/
# Purpose: Recursively change ownership of dev and its contents to tester:manager.
# Output:
# No output if successful.

ls -l
# Purpose: Display detailed directory contents.
# Output:
# Displays the current directory entries.

ls -l dev/
# Purpose: Verify ownership and permissions of dev.
# Output:
# Displays tester as owner and manager as group for its contents.

sudo groupadd tester
# Purpose: Attempt to create a group named tester.
# Output:
# groupadd: group 'tester' already exists
# Note: This fails if tester was created earlier.

sudo groupadd harathi
# Purpose: Create a group named harathi.
# Output:
# No output if successful.

getent group harathi
# Purpose: Display the harathi group entry from the system group database.
# Output:
# harathi:x:1005:

sudo touch harathi.txt
# Purpose: Create an empty harathi.txt file using administrator privileges.
# Output:
# No output if successful.

ls -l
# Purpose: Display detailed directory contents.
# Output:
# -rw-r--r-- 1 root root 0 Dec 26 11:50 harathi.txt

touch harathi.txt
# Purpose: Update the timestamp of harathi.txt if it exists, or create it if it does not.
# Output:
# No output if successful.
# Note: The existing file remains owned by root because touch does not change ownership.

touch harathi1.txt
# Purpose: Create an empty harathi1.txt file as the current user.
# Output:
# No output if successful.

ls -l
# Purpose: Display detailed directory contents.
# Output:
# Displays harathi.txt and harathi1.txt.

sudo chgrp harathi harathi.txt
# Purpose: Change the group ownership of harathi.txt to harathi.
# Output:
# No output if successful.

ls -l
# Purpose: Verify file ownership and group.
# Output:
# Displays harathi as the group of harathi.txt.

clear
# Purpose: Clear the terminal screen.
# Output:
# Clears the visible terminal screen.

sudo chgrp harathi harathi1.txt
# Purpose: Change the group ownership of harathi1.txt to harathi.
# Output:
# No output if successful.

ls -l
# Purpose: Verify file ownership and group.
# Output:
# Displays harathi as the group of harathi1.txt.

sudo chown :tester harathi.txt
# Purpose: Change the group ownership of harathi.txt to tester.
# Output:
# No output if successful.

ls -l
# Purpose: Verify file ownership and group.
# Output:
# Displays tester as the group of harathi.txt.

sudo chgrp -R tester dev/
# Purpose: Recursively change the group ownership of dev and its contents to tester.
# Output:
# No output if successful.

ls -l
# Purpose: Display detailed directory contents.
# Output:
# Displays the current directory entries.

sudo chown harathi:tester harathi.txt
# Purpose: Change the owner to harathi and group to tester.
# Output:
# No output if successful only if a user named harathi exists.
# Otherwise:
# chown: invalid user: 'harathi'

sudo chown tester:harathi harathi.txt
# Purpose: Change the owner to tester and group to harathi.
# Output:
# No output if successful.
```

## 16. Create Users and Verify Account Information

```bash
getent passwd
# Purpose: Display all user account entries.
# Output:
# Lists system users and locally created users.

sudo useradd -m -s /bin/bash pushyami
# Purpose: Create pushyami with a home directory and Bash login shell.
# Output:
# No output if successful.

sudo passwd pushyami
# Purpose: Set or change the pushyami user's password.
# Output:
# New password:
# Retype new password:
# passwd: password updated successfully

id
# Purpose: Display the current user's UID and group information.
# Output:
# Displays the identity of the currently logged-in user.

getent passwd
# Purpose: Display all user account entries.
# Output:
# Lists all available user entries.

getent passwd jassu
# Purpose: Display the passwd entry for jassu.
# Output:
# jassu:x:1005:1005::/home/jassu:/bin/bash

getent passwd tester
# Purpose: Display the passwd entry for tester.
# Output:
# tester:x:1003:1003::/home/tester:/bin/bash

getent group
# Purpose: Display all group entries.
# Output:
# Lists system and user-created groups.

getent passwd
# Purpose: Display all user account entries.
# Output:
# Lists all users known to the system.

getent group
# Purpose: Display all group entries.
# Output:
# Lists all groups known to the system.

getent passwd
# Purpose: Display all user account entries.
# Output:
# Lists all users known to the system.
```

## 17. Verify Files, Ownership and Metadata

```bash
ls devops/
# Purpose: List contents of devops relative to the current directory.
# Output:
# Displays the contents if a devops directory exists at this location.
# Otherwise:
# ls: cannot access 'devops/': No such file or directory

cd ..
# Purpose: Move one directory level up.
# Output:
# No output if successful.

ls devops/
# Purpose: List contents of devops.
# Output:
# Displays the contents if devops exists relative to the current directory.

cat devops/hello.sh
# Purpose: Display the contents of hello.sh inside devops.
# Output:
# Displays the shell script if the file exists.
# Otherwise:
# cat: devops/hello.sh: No such file or directory

stat final/app.txt
# Purpose: Display detailed metadata about final/app.txt.
# Output:
# File: final/app.txt
# Size: 0
# Access: (0740/-rwxr-----)
# Uid: (1000/ubuntu)
# Gid: (1000/ubuntu)
# Displays inode, device, access time, modification time and change time.

ls -l final/app.txt
# Purpose: Display permissions, owner, group, size and timestamp of final/app.txt.
# Output:
# -rwxr----- 1 ubuntu ubuntu 0 Dec 26 11:40 final/app.txt

ls -l devops/
# Purpose: Display detailed contents of devops.
# Output:
# Displays directory contents if the path exists.

ls -l devops/hello.sh
# Purpose: Display detailed information about hello.sh.
# Output:
# Displays permissions and ownership if the file exists.

stat devops/hello.sh
# Purpose: Display detailed metadata about hello.sh.
# Output:
# Displays file size, permissions, ownership, inode and timestamps if the file exists.

ls
# Purpose: List files and directories.
# Output:
# Displays the current directory contents.

find final/ -type f -name "*.txt"
# Purpose: Find regular files ending in .txt inside final.
# Output:
# final/app.txt

cat app.txt
# Purpose: Display the contents of app.txt in the current directory.
# Output:
# Displays the contents if app.txt exists.
# Otherwise:
# cat: app.txt: No such file or directory

cat final/app.txt
# Purpose: Display the contents of final/app.txt.
# Output:
# Displays the file contents. No output if the file is empty.

cat devops/app.txt
# Purpose: Display the contents of app.txt inside devops.
# Output:
# Displays the file contents if it exists.
# Otherwise:
# cat: devops/app.txt: No such file or directory

ls -l final
# Purpose: Display detailed contents of final.
# Output:
# -rwxr----- 1 ubuntu ubuntu 0 Dec 26 11:40 app.txt

sudo chown ubuntu:ubuntu final/app.txt
# Purpose: Change the owner and group of final/app.txt to ubuntu.
# Output:
# No output if successful.

getent passwd
# Purpose: Display all user account entries.
# Output:
# Lists all available user entries.

sudo chown ubuntu:ubuntu devops/app.txt
# Purpose: Change the owner and group of devops/app.txt to ubuntu.
# Output:
# No output if successful.
# If the file does not exist:
# chown: cannot access 'devops/app.txt': No such file or directory

sudo chown ubuntu:ubuntu final/app.txt
# Purpose: Set the owner and group of final/app.txt to ubuntu.
# Output:
# No output if successful.

ls -l final/
# Purpose: Verify permissions and ownership of final contents.
# Output:
# Displays app.txt with ubuntu as owner and group.

cat final/app.txt
# Purpose: Display the contents of final/app.txt.
# Output:
# Displays file contents. No output if the file is empty.

vim final/app.txt
# Purpose: Open final/app.txt in Vim for editing.
# Output:
# Opens Vim. Save and exit using :wq.

cat final/app.txt
# Purpose: Display the updated contents of final/app.txt.
# Output:
# Displays the text saved in the file.

pwd
# Purpose: Display the current working directory.
# Output:
# Displays the absolute path of the current directory.

ls
# Purpose: List files and directories.
# Output:
# Displays the current directory contents.

find / -type f -name "*.txt"
# Purpose: Search the entire filesystem for regular files ending in .txt.
# Output:
# Displays matching file paths.
# find: permission denied messages may appear for protected directories.
# Use sudo find / -type f -name "*.txt" to search with administrator privileges.

find devops/ -type f -name "*.txt"
# Purpose: Find all regular .txt files inside devops and its subdirectories.
# Output:
# Displays matching .txt file paths if devops exists.

ls
# Purpose: List files and directories.
# Output:
# Displays the current directory contents.

ls -l
# Purpose: Display detailed directory contents.
# Output:
# Displays permissions, ownership, size and timestamps.

stat devops/
# Purpose: Display metadata about the devops directory.
# Output:
# File: devops/
# Size: 4096
# Access: (0775/drwxrwxr-x)
# Uid: (1000/ubuntu)
# Gid: (1000/ubuntu)
# Displays inode, device and timestamps.
```

## Important Notes

### 1. Shell Script Execution

- `bash hello.sh` executes a script using the Bash interpreter. Execute permission on the script itself is not required.
- `./hello.sh` executes the script directly and requires execute permission.
- `chmod +x hello.sh` adds execute permission.
- `#!/bin/bash` is called the shebang. It specifies the interpreter used when the script is executed directly.
- A script that repeatedly runs `mkdir testsh` may report `File exists` on later executions unless it uses `mkdir -p testsh`.

### 2. Directory Permissions

| Permission | Meaning for a directory |
|---|---|
| `r` – Read | List directory contents |
| `w` – Write | Create, delete or rename entries, subject to execute permission |
| `x` – Execute | Enter the directory and access entries when other permissions allow |

- `chmod 700 directory` gives the owner full access and removes group and others' permissions.
- `chmod 600 directory` removes execute permission. It is generally unsuitable for directories because normal traversal is not possible.
- `chmod 755 directory` allows the owner full access and gives group and others read and execute access.
- `chmod 777 directory` gives everyone full permissions. Avoid using it on production systems.

### 3. Numeric Permission Values

| Number | Permission | Meaning |
|---|---|---|
| 0 | `---` | No permissions |
| 1 | `--x` | Execute only |
| 2 | `-w-` | Write only |
| 3 | `-wx` | Write and execute |
| 4 | `r--` | Read only |
| 5 | `r-x` | Read and execute |
| 6 | `rw-` | Read and write |
| 7 | `rwx` | Read, write and execute |

Examples:

- `chmod 644 file.txt` – Owner read/write; group and others read only.
- `chmod 755 directory` – Owner full permissions; group and others read/execute.
- `chmod 700 directory` – Only the owner has access.
- `chmod 740 file.txt` – Owner full permissions, group read only, others no permissions.

### 4. Ownership Commands

- `chown user file` – Change the owner.
- `chown user:group file` – Change both owner and group.
- `chown :group file` – Change only the group.
- `chown -R user:group directory` – Change ownership recursively.
- `chgrp group file` – Change only the group ownership.
- `chgrp -R group directory` – Change group ownership recursively.

### 5. User and Group Commands

- `useradd -m username` – Create a user with a home directory.
- `useradd -m -s /bin/bash username` – Create a user with a home directory and Bash login shell.
- `passwd username` – Set or change a user's password.
- `id username` – Display UID, GID and group memberships.
- `getent passwd username` – Check a user account entry.
- `getent group groupname` – Check a group entry.


