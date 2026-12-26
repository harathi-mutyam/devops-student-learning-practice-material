# Class 5 : Linux User, Group, Ownership and File Permission Management
### Subtitle: Linux Users, Groups, File Permissions, Ownership, Access Control, File Information (stat), File Searching (find) and Practical Administration


<img width="1536" height="1024" alt="Linux File Permissions Infographic" src="https://github.com/user-attachments/assets/8ff3a2b2-cbd4-4671-8253-96d02e964cf7" />
# Class 5 – Part 1: Linux Practical – User, Group, Ownership and Permission Management

## 1. Create Directories and Files

```bash
mkdir devops
# Purpose: Create a directory named devops in the current working directory.
# Output:
# No output if successful.

vim dev
# Purpose: Create or open a file named dev using the Vim editor.
# Output:
# Opens the Vim editor. Save and exit using :wq.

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
# Purpose: Verify the directories and files.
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
# Purpose: Display detailed file and directory information.
# Output:
# Displays the current directory contents. Group information is not shown by this command.

getent passwd tester
# Purpose: Search the user database for a user named tester.
# Output:
# No output because tester is a group, not a user.

getent passwd
# Purpose: Display user account entries from the system user database.
# Output:
# root:x:0:0:root:/root:/bin/bash
# daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
# ubuntu:x:1000:1000:Ubuntu:/home/ubuntu:/bin/bash
# ... additional system and user accounts ...

getent group
# Purpose: Display group entries known to the system.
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
# Purpose: Test an invalid long option for groupdel.
# Output:
# groupdel: unrecognized option '--h'
# Try 'groupdel --help' for more information.

groupdel -h
# Purpose: Test the short help option for groupdel.
# Output:
# Displays the groupdel help information on standard Ubuntu versions.

sudo groupdel tester
# Purpose: Delete the group named tester.
# Output:
# No output if successful.

getent tester
# Purpose: Test an invalid database lookup using getent.
# Output:
# Usage: getent database [key ...]

getent group tester
# Purpose: Check whether the tester group still exists.
# Output:
# No output because the tester group has been deleted.

getent group
# Purpose: Display all available group entries.
# Output:
# Lists the system groups. The tester group should no longer appear.

sudo groupadd manager
# Purpose: Create a new group named manager.
# Output:
# No output if successful.

getent group manager
# Purpose: Display the manager group entry.
# Output:
# manager:x:1001:

getent group
# Purpose: Display all available groups.
# Output:
# Lists the system groups, including manager.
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
# Purpose: Display all user account entries.
# Output:
# Lists system users and the newly created user1 account.
# Example:
# user1:x:1001:1001::/home/user1:/bin/bash

sudo useradd -m -s /bin/bash user2,user3
# Purpose: Demonstrate incorrect syntax for creating multiple users.
# Output:
# useradd: invalid user name 'user2,user3'

getent passwd
# Purpose: Verify existing user accounts.
# Output:
# Lists system users and user1. user2 has not yet been created.

sudo useradd -m -s /bin/bash user2
# Purpose: Create user2 with a home directory and Bash login shell.
# Output:
# No output if successful.

getent passwd
# Purpose: Verify that user2 has been created.
# Output:
# Example:
# user1:x:1001:1001::/home/user1:/bin/bash
# user2:x:1002:1002::/home/user2:/bin/bash

ls -l
# Purpose: Display detailed information about files and directories.
# Output:
# Lists the current directory contents.

ls /home
# Purpose: List the home directories of users.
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
# No output if successful.
# Note: The tester group was deleted earlier. This command fails until that group is recreated.

sudo usermod -aG manager user1
# Purpose: Add user1 to the supplementary group manager.
# Output:
# No output if successful.

getent group
# Purpose: Display group entries and their listed members.
# Output:
# manager:x:1001:user1

sudo usermod -aG manager user2
# Purpose: Add user2 to the supplementary group manager.
# Output:
# No output if successful.

getent group
# Purpose: Verify group entries and supplementary group memberships.
# Output:
# manager:x:1001:user1,user2
```

## 5. Recreate Groups and Create Additional Users

```bash
sudo groupadd tester
# Purpose: Recreate the tester group.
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
# Purpose: Display getent usage information because no database was specified.
# Output:
# Usage: getent database [key ...]

getent passwd
# Purpose: Display all user account entries.
# Output:
# Lists system accounts and the newly created users.

getent group
# Purpose: Display all group entries and their listed members.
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
# Purpose: Display detailed information about the current directory.
# Output:
# Lists files and directories in the current working directory.

ls var/
# Purpose: List the contents of a relative directory named var.
# Output:
# ls: cannot access 'var/': No such file or directory
# Note: This assumes the current directory does not contain a var directory.

ls /var
# Purpose: List the contents of the absolute system directory /var.
# Output:
# backups  cache  lib  local  lock  log  mail  opt  run  spool  tmp

ls /var/
# Purpose: Display the contents of the /var directory.
# Output:
# Lists directories and files under /var.

ls /var/project/
# Purpose: List the contents of /var/project.
# Output:
# No output because the directory is empty.

ls -l /var/project/
# Purpose: Display detailed information about the contents of /var/project.
# Output:
# total 0

ls -l /var/
# Purpose: Display detailed information about the /var directory.
# Output:
# Displays permissions, ownership, size and timestamps for entries under /var.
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
# Purpose: Verify the updated directory permissions and ownership.
# Output:
# drwxr-xr-x 2 root manager 4096 Dec 26 10:30 /var/project
```

## 8. Rename a Group and Verify Group Ownership

```bash
sudo chown :managerr /var/project/ && ls -l
# Purpose: Attempt to change the group ownership to the nonexistent group managerr. The listing runs only if chown succeeds.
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
# Purpose: Display detailed information about the current directory.
# Output:
# Lists the current directory contents.

ls -l /var/project/
# Purpose: Display detailed information about /var/project contents.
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
# Purpose: Verify user account entries after renaming mouni.
# Output:
# Lists user accounts. The account previously named mouni should now appear as mon.

getent group
# Purpose: Display group entries and their listed members.
# Output:
# Group membership entries may still show the old name in supplementary group lists until the group database reflects the updated membership.

sudo usermod -l mon mouni
# Purpose: Repeat the rename command to demonstrate that the old username no longer exists.
# Output:
# usermod: user 'mouni' does not exist

sudo usermod -d /home/mon -m mon
# Purpose: Change mon's home directory to /home/mon and move the existing home directory contents.
# Output:
# No output if successful.
```

## Important Notes

1. `useradd` creates one user at a time. To create multiple users, execute separate `useradd` commands.
2. `groupadd` creates a group, while `groupdel` deletes a group.
3. `getent passwd` displays user account information. `getent group` displays group information.
4. `getent passwd username` checks a particular user. `getent group groupname` checks a particular group.
5. `usermod -aG group user` adds a user to a supplementary group without removing existing supplementary group memberships.
6. If a group is deleted, commands that refer to that group will fail until it is created again.
7. `chown :group directory` changes only the group ownership. It does not change the owner.
8. `chmod 744 directory` gives the owner full permissions and gives group and others read permission only. For directories, read permission without execute permission does not allow normal traversal.
9. `chmod 755 directory` gives the owner full permissions and group and others read and execute permissions.
10. `groupmod -n newname oldname` renames an existing group.
11. `usermod -l newname oldname` changes a user's login name. It does not automatically rename the home directory.
12. `usermod -d /home/newname -m newname` changes the home directory and moves its contents.
13. After changing a user's group membership, the user should start a new login session to obtain the updated supplementary groups.
14. Avoid changing the username or home directory of the currently logged-in account during a live session. Perform such administration from another administrator account.

**Important directory permission concept:**

| Permission | Meaning for a directory |
|---|---|
| `r` – Read | List directory contents |
| `w` – Write | Create, delete or rename entries, subject to execute permission |
| `x` – Execute | Enter the directory and access entries when other permissions allow |

**Note:** All terminal outputs are sample outputs. User IDs, group IDs, timestamps, directory contents and permissions may differ on your Ubuntu EC2 instance.
