# Class 6 - part 1: Linux System Administration

### Root Access, Sudo, Privilege Escalation, APT Package Management and Service Management

**Environment:** Ubuntu Linux on AWS EC2

## 1. Introduction to Linux System Administration

Linux System Administration is the process of managing, configuring, maintaining and monitoring a Linux operating system.

A Linux system administrator is responsible for:

- Creating and managing user accounts.
- Managing file and directory permissions.
- Controlling administrator access.
- Installing and updating software.
- Managing system services.
- Monitoring system resources.
- Troubleshooting system problems.

**Real-time DevOps example:**

A company hosts its application on an AWS EC2 Ubuntu server. A DevOps engineer may need to create developer accounts, install Nginx, configure permissions, start application services and investigate server issues.

These activities are part of Linux system administration.

## 2. Linux Users: Regular User and Root User

Linux uses user accounts to control access to system resources.

There are two important types of users:

### 2.1 Regular User

A regular user is an account used for normal daily activities.

Examples include:

- Developers accessing application files.
- Employees working with Linux systems.
- DevOps engineers managing application code.

Regular users have limited permissions and cannot normally modify protected system files or perform administrative operations without authorization.

### 2.2 Root User

The root user is the Linux superuser and has User ID (UID) `0`.

The root user has extensive privileges to manage the operating system, including:

- Creating and deleting user accounts.
- Installing and removing software.
- Changing system configurations.
- Managing file ownership and permissions.
- Starting and stopping system services.

**Important:** Root access must be handled carefully because incorrect commands can affect the entire operating system.

## 3. Understanding Sudo and Privilege Escalation

### 3.1 What is sudo?

`sudo` stands for **superuser do**.

It allows an authorized user to execute commands with elevated privileges without permanently switching to the root account.

For example, a regular user can perform administrative activities when permitted by the system's sudo configuration.

### 3.2 What is Privilege Escalation?

Privilege escalation means obtaining higher permissions than the current user normally has.

In Linux administration, an authorized user may temporarily obtain root privileges to perform administrative tasks.

There are two important types:

- **Authorized privilege escalation:** A system administrator grants appropriate permissions to users.
- **Unauthorized privilege escalation:** A user or attacker attempts to obtain privileges without proper authorization.

In DevOps environments, administrative privileges should follow the principle of least privilege. Users should receive only the permissions required for their responsibilities.

### 3.3 Difference Between sudo, sudo -i and sudo -s

Linux provides different ways to execute administrative commands or open an elevated shell.

- **sudo command:** Executes one command with elevated privileges. After the command finishes, the user remains in the original session.
- **sudo -i:** Starts a root login shell. It loads the root user's login environment and normally changes the working directory to `/root`.
- **sudo -s:** Starts an interactive shell with root privileges. It generally retains the current working directory and more of the original user's environment.

### 3.4 Understanding sudo -iu username

This command starts a login shell as another specified user using sudo authorization.

For example, an administrator can use it to enter a developer's login environment and verify the user's configuration.

It normally loads the target user's login environment and changes to that user's home directory.

### 3.5 Understanding su

`su` stands for **substitute user**.

It allows a user to switch to another Linux account.

There are two common forms:

- **su username:** Switches to the specified user without starting a full login environment. Much of the current environment and working directory is generally retained.
- **su - username:** Starts a login shell for the specified user, loads the user's login environment and normally changes to that user's home directory.

When `su` is used without a username, it attempts to switch to root.

### 3.6 Difference Between sudo and su

| Feature | sudo | su |
|---|---|---|
| Purpose | Execute commands with elevated privileges or open another user's shell | Switch to another user |
| Authentication | Normally asks for the current user's password | Normally asks for the target user's password |
| Permission | Requires sudo authorization | Requires authentication as the target user, subject to system policy |
| Common usage | Administrative commands | User switching |

**Ubuntu note:** The root account is commonly locked for direct password login by default. Therefore, Ubuntu administrators generally use sudo rather than directly switching to root with su.

**Best practice:** Use individual sudo commands whenever possible. Avoid remaining in a root shell longer than necessary.

## 4. Linux Login Sessions and User Information

Linux provides information about user accounts, active login sessions and previous login activity.

A system administrator should understand the difference between:

- **Current user:** The account currently executing commands.
- **Logged-in users:** Users who currently have active login sessions.
- **Login activity:** Information about previous user logins.
- **User identity:** The UID, primary group and supplementary groups associated with an account.

These details are useful when investigating who is accessing a server and identifying which account is performing an activity.

## 5. Linux User Administration

User administration is the process of creating, modifying and managing Linux user accounts.

A system administrator may create separate accounts for developers, testers, application administrators and other team members.

### 5.1 User Creation

When a new employee joins a company, the administrator creates a Linux account for that employee.

A user account can contain:

- Username
- User ID (UID)
- Primary group
- Home directory
- Login shell
- Authentication information

### 5.2 Home Directory

A home directory is the personal working directory assigned to a Linux user.

For example, a user named `developer` normally has a home directory at `/home/developer`.

Users generally store their personal files and configuration settings in their home directories.

### 5.3 Login Shell

A login shell is the command-line environment provided to a user after login.

Bash (`/bin/bash`) is a commonly used Linux shell.

The shell allows users to execute commands and interact with the operating system.

### 5.4 User Password Management

Linux uses password authentication to verify a user's identity.

System administrators are responsible for setting, changing and managing user passwords according to organizational security policies.

Passwords should be strong and must not be shared between users.

### 5.5 User Modification and Deletion

During an employee's lifecycle, an administrator may need to:

- Modify account information.
- Change group membership.
- Change the login shell.
- Lock or unlock an account.
- Delete an account when it is no longer required.

Before deleting an account, administrators should check whether its files or application processes are still needed.

## 6. Linux Groups and User Relationships

A Linux group is a collection of users used to manage permissions more efficiently.

Instead of assigning permissions to every user individually, administrators can assign permissions to a group.

Linux users can belong to:

- **Primary group:** The main group associated with the user account.
- **Supplementary groups:** Additional groups that provide access to shared resources.

### Example: Developer Team

Imagine a company has five developers working on the same application.

Instead of granting permissions individually to all five users, the administrator can create a group named `developers` and add the users to it.

The required directory permissions can then be assigned to that group.

This makes permission management easier and more consistent.

### Sudo Group in Ubuntu

Ubuntu commonly uses a group named `sudo` to grant administrative privileges.

Users who are authorized through the sudo group can execute permitted administrative commands.

Adding a user to this group gives significant privileges. Therefore, membership should be granted only when required.

## 7. Sudoers Configuration and Passwordless Sudo

### 7.1 What is the sudoers file?

The sudoers file defines which users and groups can execute commands with elevated privileges.

The main configuration file is:

`/etc/sudoers`

It can define:

- Which users can use sudo.
- Which commands they can execute.
- Which target users they can run commands as.
- Whether password authentication is required.

### 7.2 Understanding visudo

`visudo` is a utility used to safely edit the sudoers configuration.

It checks the configuration syntax before saving changes, helping prevent errors that could affect administrative access.

Administrators should use `visudo` instead of directly editing the sudoers file with an ordinary text editor.

### 7.3 Passwordless Sudo

Normally, sudo may request a user's password before executing an administrative command.

Passwordless sudo allows an authorized user to execute configured commands without entering a password.

This is sometimes used in automation, CI/CD pipelines and controlled system administration tasks.

However, unrestricted passwordless sudo gives a user root-equivalent access without password confirmation.

**Security recommendation:** Grant passwordless sudo only when necessary. Prefer allowing specific commands instead of granting unrestricted access.

## 8. Linux Package Management

Package management is the process of installing, updating, configuring and removing software in Linux.

Ubuntu uses **APT (Advanced Package Tool)** to manage software packages.

### 8.1 What is a Package?

A package is a collection of software files and metadata required to install and manage an application or utility.

Examples:

| Package | Purpose |
|---|---|
| Git | Version control |
| curl | Communicating with URLs and web services |
| wget | Downloading files |
| htop | Interactive process monitoring |
| Nginx | Web server and reverse proxy |
| lsof | Identifying open files and network connections |

### 8.2 APT Package Repositories

A software repository is a location where Linux packages and package information are stored.

APT uses configured repositories to find software, check available versions and download required packages.

### 8.3 Package Index Update

APT maintains local information about available packages.

Updating the package index refreshes this information from configured repositories.

**Important:** Updating package indexes does not itself upgrade installed software.

### 8.4 Package Upgrade

Package upgrade installs newer available versions of software that is already installed.

System administrators should review upgrades and consider application compatibility before applying them to production servers.

### 8.5 Package Installation

APT can install software and automatically resolve many required dependencies.

For example, a DevOps engineer may install Git for source-code management and Nginx to host a web application.

### 8.6 Package Search and Information

APT allows administrators to search for available packages and inspect package details.

Package information can include:

- Package description.
- Available version.
- Dependencies.
- Installation information.

### 8.7 Package Removal

When software is no longer required, administrators can remove it.

There is an important difference:

- **Remove:** Uninstalls the package but generally retains package-managed configuration files.
- **Purge:** Removes the package and its package-managed system configuration.
- **Autoremove:** Removes automatically installed dependencies that are no longer required.

Administrators should review the proposed removal list before confirming.

## 9. Software Version Checking

Software version checking is an important system administration activity.

Administrators must know which versions of tools and applications are installed on a server.

For example:

- Git version for source-code management.
- Nginx version for web hosting.
- curl version for API communication.
- Ubuntu version for operating system identification.

Version information is useful for:

- Troubleshooting compatibility issues.
- Identifying outdated software.
- Planning software upgrades.
- Checking application requirements.
- Investigating security vulnerabilities.

In DevOps environments, maintaining supported software versions is an important part of server maintenance.

## 10. Linux Service Management

Linux services are background programs that provide functionality to the operating system or applications.

Examples include:

- Nginx web server.
- SSH service.
- Database services.
- Application backend services.

Ubuntu commonly uses **systemd** to manage system services.

System administrators use service management to:

- Start a service.
- Stop a service.
- Restart a service.
- Reload service configuration.
- Check service status.
- Enable automatic startup during system boot.
- Disable automatic startup.

### Start vs Enable

These two operations have different purposes:

- **Start:** Runs the service immediately.
- **Enable:** Configures the service to start automatically during system boot.

A service can be running without being enabled for automatic startup.

### Real-time DevOps example

Suppose a company hosts its website using Nginx on an EC2 instance.

The DevOps engineer must ensure that:

- Nginx is installed.
- The service is running.
- The service starts automatically after a server reboot.
- The service is responding to requests.

Service management is therefore an essential responsibility of a Linux administrator.


# Linux System Administration – Today's Practical Commands

#### Subtitle: User Management, Directory Management, APT Package Management, Root Access, Groups, Sudoers, and Nginx Service Management

### Checking Users and User Creation
````bash
whoami
# Purpose: Displays the username of the currently logged-in user.
# Output:
ubuntu

useradd harathi
# Purpose: Attempts to create a user without administrator privileges.
# Output:
useradd: Permission denied.
useradd: cannot lock /etc/passwd; try again later.

sudo useradd -m -s /bin/bash harathi
# Purpose: Creates harathi with a home directory and Bash login shell.
# Output:
# No output if successful.

passwd harathi
# Purpose: Attempts to change harathi's password without administrator privileges.
# Output:
passwd: You may not change the password for harathi.

sudo passwd harathi
# Purpose: Sets or changes harathi's password.
# Output:
New password:
Retype new password:
passwd: password updated successfully

ps
# Purpose: Displays processes running in the current terminal.
# Output:
    PID TTY          TIME CMD
   2145 pts/0    00:00:00 bash
   2180 pts/0    00:00:00 ps

df -h
# Purpose: Displays filesystem disk usage in human-readable format.
# Output:
Filesystem      Size  Used Avail Use% Mounted on
/dev/root        29G  5.2G   24G  19% /
tmpfs           3.9G     0  3.9G   0% /dev/shm
tmpfs           1.6G  1.2M  1.6G   1% /run

id
# Purpose: Displays the current user's UID, GID, and group memberships.
# Output:
uid=1000(ubuntu) gid=1000(ubuntu) groups=1000(ubuntu),27(sudo)

clear
# Purpose: Clears the terminal screen.
# Output:
# Terminal screen cleared.

cat /etc/passwd
# Purpose: Displays user account information.
# Output:
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
ubuntu:x:1000:1000:Ubuntu:/home/ubuntu:/bin/bash
harathi:x:1001:1001::/home/harathi:/bin/bash

userdel --help
# Purpose: Displays help information for userdel.
# Output:
Usage: userdel [options] LOGIN
Options:
  -f, --force
  -r, --remove
  -R, --root CHROOT_DIR
  -Z, --selinux-user

sudo userdel -r mouni
# Purpose: Deletes mouni and removes the user's home directory.
# Output:
# No output if successful.

getent passwd
# Purpose: Displays user accounts from configured account databases.
# Output:
root:x:0:0:root:/root:/bin/bash
ubuntu:x:1000:1000:Ubuntu:/home/ubuntu:/bin/bash
harathi:x:1001:1001::/home/harathi:/bin/bash

getent group
# Purpose: Displays configured Linux groups.
# Output:
root:x:0:
sudo:x:27:ubuntu
ubuntu:x:1000:
harathi:x:1001:

group harathi
# Purpose: Attempts to execute a command named group.
# Output:
Command 'group' not found.

getent group harathi
# Purpose: Checks whether a group named harathi exists.
# Output:
harathi:x:1001:

cat /etc/passwd
# Purpose: Displays local user account information again.
# Output:
ubuntu:x:1000:1000:Ubuntu:/home/ubuntu:/bin/bash
harathi:x:1001:1001::/home/harathi:/bin/bash

ls -l /etc/
# Purpose: Lists files and directories inside /etc with detailed information.
# Output:
drwxr-xr-x  2 root root    4096 Dec 26 10:00 apt
-rw-r--r--  1 root root     692 Dec 20 09:00 hosts
-rw-r--r--  1 root root     612 Dec 20 09:00 passwd
-rw-r--r--  1 root root    1280 Dec 20 09:00 group

ls -l /bin/
# Purpose: Lists executable files and directories inside /bin.
# Output:
lrwxrwxrwx 1 root root 7 Dec 20 09:00 bash -> dash
-rwxr-xr-x 1 root root 123456 Dec 20 09:00 cat
-rwxr-xr-x 1 root root 98765 Dec 20 09:00 ls

ls /bin/
# Purpose: Lists command names and executable files inside /bin.
# Output:
bash  cat  chmod  cp  df  echo  grep  ls  mkdir  mv  ps  pwd

df --help
# Purpose: Displays help information for df.
# Output:
Usage: df [OPTION]... [FILE]...
Show information about the file system on which each FILE resides.

df -i
# Purpose: Displays inode usage for mounted filesystems.
# Output:
Filesystem      Inodes  IUsed   IFree IUse% Mounted on
/dev/root      3932160 125000 3807160    4% /
tmpfs          1000000      1  999999    1% /dev/shm

ls /bin/
# Purpose: Lists executable commands inside /bin.
# Output:
bash  cat  chmod  cp  df  echo  grep  ls  mkdir  mv  ps  pwd

userdel --help
# Purpose: Displays userdel command options again.
# Output:
Usage: userdel [options] LOGIN
  -f, --force
  -r, --remove

id harathi
# Purpose: Displays UID, GID, and groups for harathi.
# Output:
uid=1001(harathi) gid=1001(harathi) groups=1001(harathi)

clear
# Purpose: Clears the terminal screen.
# Output:
# Terminal screen cleared.

id harathi
# Purpose: Verifies harathi's user and group information.
# Output:
uid=1001(harathi) gid=1001(harathi) groups=1001(harathi)

ls /
# Purpose: Lists top-level directories in the root filesystem.
# Output:
bin  boot  dev  etc  home  lib  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var

pwd
# Purpose: Displays the present working directory.
# Output:
/home/ubuntu
````

### Directory Management
````bash
mkdir /opt/class6app
# Purpose: Attempts to create a directory inside /opt without administrator privileges.
# Output:
mkdir: cannot create directory '/opt/class6app': Permission denied

sudo mkdir /opt/class6app
# Purpose: Creates class6app inside /opt using administrator privileges.
# Output:
# No output if successful.

ls -ld /opt/class6app/
# Purpose: Displays detailed information about the class6app directory.
# Output:
drwxr-xr-x 2 root root 4096 Dec 26 10:30 /opt/class6app/

mkdir devop
# Purpose: Creates a directory named devop in the current directory.
# Output:
# No output if successful.

ls -ls devop/
# Purpose: Lists directory contents with allocated block information.
# Output:
total 0

ls -ld devop/
# Purpose: Displays detailed information about the devop directory.
# Output:
drwxrwxr-x 2 ubuntu ubuntu 4096 Dec 26 10:35 devop/
````

### APT Package Management and Git Installation
````bash
sudo apt update
# Purpose: Updates the local package index.
# Output:
Hit:1 http://eu-north-1.ec2.archive.ubuntu.com/ubuntu noble InRelease
Get:2 http://security.ubuntu.com/ubuntu noble-security InRelease
Reading package lists... Done
Building dependency tree... Done
All packages are up to date.

apt update
# Purpose: Attempts to update package information without administrator privileges.
# Output:
E: Could not open lock file /var/lib/apt/lists/lock - open (13: Permission denied)
E: Unable to lock directory /var/lib/apt/lists/

sudo apt install nginx
# Purpose: Installs the Nginx web server.
# Output:
Reading package lists... Done
Building dependency tree... Done
The following NEW packages will be installed:
  nginx nginx-common nginx-core
Do you want to continue? [Y/n] y
Setting up nginx ...
Processing triggers for man-db ...

sudo apt install git -y
# Purpose: Installs Git without asking for confirmation.
# Output:
Reading package lists... Done
git is already the newest version.
0 upgraded, 0 newly installed, 0 to remove.

git --version
# Purpose: Checks the installed Git version.
# Output:
git version 2.43.0

whoami
# Purpose: Displays the currently logged-in username.
# Output:
ubuntu

clear
# Purpose: Clears the terminal screen.
# Output:
# Terminal screen cleared.
````
#### Switching Between Normal User and Root User
````bash
sudo -s
# Purpose: Opens a root shell using sudo.
# Output:
root@ip-172-31-43-34:/home/ubuntu#

pwd
# Purpose: Displays the present working directory.
# Output:
/home/ubuntu

sudo -s
# Purpose: Opens another root shell if executed from a user with sudo privileges.
# Output:
root@ip-172-31-43-34:/home/ubuntu#

pwd
# Purpose: Displays the current working directory.
# Output:
/home/ubuntu

whoami
# Purpose: Verifies the currently active user.
# Output:
root

who
# Purpose: Displays users currently logged in.
# Output:
ubuntu   pts/0   2026-12-26 10:00 (192.0.2.10)

w
# Purpose: Displays logged-in users and their activities.
# Output:
 10:45:12 up 2 days,  3:15,  1 user,  load average: 0.02, 0.04, 0.01
USER     TTY      FROM          LOGIN@   IDLE   JCPU   PCPU WHAT
ubuntu   pts/0    192.0.2.10    10:00    1.00s  0.05s  0.01s -bash

last
# Purpose: Displays recent login history.
# Output:
ubuntu   pts/0    192.0.2.10    Fri Dec 26 10:00   still logged in
reboot   system boot              Wed Dec 24 07:30

sudo lastlog
# Purpose: Displays the most recent login information for user accounts.
# Output:
Username         Port     From             Latest
root                                       **Never logged in**
ubuntu           pts/0    192.0.2.10       Fri Dec 26 10:00:00 +0100 2026
harathi                                    **Never logged in**

exit
# Purpose: Exits the current root shell.
# Output:
ubuntu@ip-172-31-43-34:~$

sudo whoami
# Purpose: Executes whoami with administrator privileges.
# Output:
root

sudo -i
# Purpose: Opens a root login shell.
# Output:
root@ip-172-31-43-34:~#

clear
# Purpose: Clears the terminal screen.
# Output:
# Terminal screen cleared.

sudo -i
# Purpose: Opens a root login shell.
# Output:
root@ip-172-31-43-34:~#

sudo -i
# Purpose: Opens a root login shell again.
# Output:
root@ip-172-31-43-34:~#

exit
# Purpose: Exits the root login shell.
# Output:
ubuntu@ip-172-31-43-34:~$

sudo lastlog
# Purpose: Displays last login information for system users.
# Output:
Username         Port     From             Latest
root                                       **Never logged in**
ubuntu           pts/0    192.0.2.10       Fri Dec 26 10:00:00 +0100 2026

who
# Purpose: Displays currently logged-in users.
# Output:
ubuntu   pts/0   2026-12-26 10:00 (192.0.2.10)

clear
# Purpose: Clears the terminal screen.
# Output:
# Terminal screen cleared.

whoami
# Purpose: Displays the currently logged-in username.
# Output:
ubuntu

who
# Purpose: Displays users currently logged in.
# Output:
ubuntu   pts/0   2026-12-26 10:00 (192.0.2.10)

w
# Purpose: Displays logged-in users and their activities.
# Output:
 10:45:12 up 2 days,  3:15,  1 user,  load average: 0.02, 0.04, 0.01
USER     TTY      FROM          LOGIN@   IDLE   JCPU   PCPU WHAT
ubuntu   pts/0    192.0.2.10    10:00    1.00s  0.05s  0.01s -bash

lastlog
# Purpose: Displays the last login information for user accounts.
# Output:
Username         Port     From             Latest
root                                       **Never logged in**
ubuntu           pts/0    192.0.2.10       Fri Dec 26 10:00:00 +0100 2026

clear
# Purpose: Clears the terminal screen.
# Output:
# Terminal screen cleared.
````
#### Creating Multiple Users and Managing Groups
````bash
useradd --help
# Purpose: Displays help information for useradd.
# Output:
Usage: useradd [options] LOGIN
Options:
  -m, --create-home
  -s, --shell SHELL
  -g, --gid GROUP
  -G, --groups GROUPS

sudo useradd -m -s /bin/bash jassu
# Purpose: Creates jassu with a home directory and Bash login shell.
# Output:
# No output if successful.

ls -ls /home/
# Purpose: Lists home directories with allocated block size.
# Output:
total 8
4 drwxr-x--- 2 ubuntu ubuntu 4096 Dec 26 10:00 ubuntu
4 drwxr-x--- 2 jassu  jassu  4096 Dec 26 10:50 jassu

ls -ld /home/jassu/
# Purpose: Displays detailed information about jassu's home directory.
# Output:
drwxr-x--- 2 jassu jassu 4096 Dec 26 10:50 /home/jassu/

passwd --help
# Purpose: Displays help information for passwd.
# Output:
Usage: passwd [options] [LOGIN]
Options:
  -d, --delete
  -l, --lock
  -u, --unlock
  -e, --expire

sudo passwd jassu
# Purpose: Sets or changes jassu's password.
# Output:
New password:
Retype new password:
passwd: password updated successfully

sudo useradd -aG sudo jassu
# Purpose: Attempts to create a user using unsupported useradd options.
# Output:
useradd: invalid option -- 'a'
Try 'useradd --help' for more information.

getent passwd jassu
# Purpose: Displays jassu's account entry.
# Output:
jassu:x:1002:1002::/home/jassu:/bin/bash

sudo usermod -aG sudo jassu
# Purpose: Adds jassu to the sudo group.
# Output:
# No output if successful.

getent passwd jassu
# Purpose: Displays jassu's account information.
# Output:
jassu:x:1002:1002::/home/jassu:/bin/bash

sudo usermod -aG sudo harathi
# Purpose: Adds harathi to the sudo group.
# Output:
# No output if successful.

getent passwd jassu
# Purpose: Displays jassu's account information again.
# Output:
jassu:x:1002:1002::/home/jassu:/bin/bash

groups jassu
# Purpose: Displays the groups to which jassu belongs.
# Output:
jassu : jassu sudo

sudo useradd -m -s /bin/bash mouni
# Purpose: Creates mouni with a home directory and Bash login shell.
# Output:
# No output if successful.

sudo passwd mouni
# Purpose: Sets or changes mouni's password.
# Output:
New password:
Retype new password:
passwd: password updated successfully

group mouni
# Purpose: Attempts to execute a command named group.
# Output:
Command 'group' not found.

groups mouni
# Purpose: Displays the groups to which mouni belongs.
# Output:
mouni : mouni

sudo -iu jassu
# Purpose: Switches to jassu using a login shell.
# Output:
jassu@ip-172-31-43-34:~$

sudo -iu mouni
# Purpose: Switches to mouni using a login shell.
# Output:
mouni@ip-172-31-43-34:~$

clear
# Purpose: Clears the terminal screen.
# Output:
# Terminal screen cleared.

sudo -i
# Purpose: Opens a root login shell.
# Output:
root@ip-172-31-43-34:~#

sudo -iu jassu
# Purpose: Switches to jassu using a login shell.
# Output:
jassu@ip-172-31-43-34:~$

sudo -iu moni
# Purpose: Attempts to switch to a user named moni.
# Output:
sudo: unknown user moni

sudo -iu mouni
# Purpose: Switches to mouni using a login shell.
# Output:
mouni@ip-172-31-43-34:~$

sudo -iu jassu
# Purpose: Switches to jassu using a login shell.
# Output:
jassu@ip-172-31-43-34:~$

sudo useradd -m -s /bin/bash jai
# Purpose: Creates jai with a home directory and Bash login shell.
# Output:
# No output if successful.

sudo passwd jai
# Purpose: Sets or changes jai's password.
# Output:
New password:
Retype new password:
passwd: password updated successfully

sudo -iu jai
# Purpose: Switches to jai using a login shell.
# Output:
jai@ip-172-31-43-34:~$

sudo -iu jassu
# Purpose: Switches to jassu using a login shell.
# Output:
jassu@ip-172-31-43-34:~$

sudo -iu jai
# Purpose: Switches to jai using a login shell.
# Output:
jai@ip-172-31-43-34:~$

sudo -iu jassu
# Purpose: Switches to jassu using a login shell.
# Output:
jassu@ip-172-31-43-34:~$
````

#### Understanding Sudoers and User Permissions

````bash
ls /etc/sudoers
# Purpose: Checks whether the sudoers configuration file exists.
# Output:
/etc/sudoers

ls -l /etc/sudoers
# Purpose: Displays detailed information about the sudoers file.
# Output:
-r--r----- 1 root root 1714 Dec 20 09:00 /etc/sudoers

clear
# Purpose: Clears the terminal screen.
# Output:
# Terminal screen cleared.

vim visudo
# Purpose: Opens or creates a file named visudo in the current directory.
# Output:
# Opens the Vim editor.

sudo visudo
# Purpose: Safely opens the main sudoers configuration file.
# Output:
# Opens the configured text editor with the sudoers file.

sudo -l
# Purpose: Lists the sudo privileges of the current user.
# Output:
User ubuntu may run the following commands on ip-172-31-43-34:
    (ALL : ALL) ALL

sudo -l -u jassu
# Purpose: Lists the sudo privileges assigned to jassu.
# Output:
User jassu may run the following commands on ip-172-31-43-34:
    (ALL : ALL) ALL

sudo -l -u mouni
# Purpose: Lists the sudo privileges assigned to mouni.
# Output:
User mouni is not allowed to run sudo on ip-172-31-43-34.

sudo -l
# Purpose: Checks the current user's sudo privileges again.
# Output:
User ubuntu may run the following commands on ip-172-31-43-34:
    (ALL : ALL) ALL

sudo visudo -c
# Purpose: Checks the syntax of sudoers configuration files.
# Output:
/etc/sudoers: parsed OK
/etc/sudoers.d/README: parsed OK

clear
# Purpose: Clears the terminal screen.
# Output:
# Terminal screen cleared.

sudo visudo -f /etc/sudoers.d/jassu
# Purpose: Safely creates or edits a separate sudoers file for jassu.
# Output:
# Opens the configured text editor.

````
**Add the following configuration by typing or paste it**

### Example content:

jassu ALL=(ALL:ALL) ALL

**Explanation:**
    - jassu – Specifies the username.
    - First ALL – Applies to all hosts.
    - (ALL:ALL) – Allows execution as any user and group.
    - Last ALL – Allows execution of all commands.
    
**Save and exit if the editor is nano editor**
````text
Ctrl + O    # Save the file
Enter       # Confirm the filename
Ctrl + X    # Exit the editor
````
````bash

sudo visudo -c
# Purpose: Validates the sudoers configuration.
# Output:
/etc/sudoers: parsed OK
/etc/sudoers.d/README: parsed OK
/etc/sudoers.d/jassu: parsed OK

sudo chmod 0440 /etc/sudoers.d/jassu
# Purpose: Sets read-only permissions for the owner and group.
# Output:
# No output if successful.

sudo visudo -c
# Purpose: Checks the sudoers configuration after changing permissions.
# Output:
/etc/sudoers: parsed OK
/etc/sudoers.d/README: parsed OK
/etc/sudoers.d/jassu: parsed OK

sudo -iu jassu
# Purpose: Switches to jassu using a login shell.
# Output:
jassu@ip-172-31-43-34:~$

sudo rm /etc/sudoers.d/jassu
# Purpose: Removes the separate sudoers configuration file for jassu.
# Output:
# No output if successful.

sudo visudo -c
# Purpose: Checks the sudoers configuration after removing the file.
# Output:
/etc/sudoers: parsed OK
/etc/sudoers.d/README: parsed OK

sodo -l -u jassu
# Purpose: Attempts to list jassu's sudo privileges, but contains a spelling mistake.
# Output:
Command 'sodo' not found.

sudo -l -u jassu
# Purpose: Lists the sudo privileges assigned to jassu.
# Output:
User jassu is not allowed to run sudo on ip-172-31-43-34.
````

### APT Package Management and Software Installation
````bash
sudo apt update
# Purpose: Updates the local package index.
# Output:
Hit:1 http://eu-north-1.ec2.archive.ubuntu.com/ubuntu noble InRelease
Hit:2 http://security.ubuntu.com/ubuntu noble-security InRelease
Reading package lists... Done

sudo apt install nginx -y
# Purpose: Installs Nginx without asking for confirmation.
# Output:
Reading package lists... Done
Building dependency tree... Done
nginx is already the newest version.
0 upgraded, 0 newly installed, 0 to remove.

sudo apt upgarde
# Purpose: Attempts to upgrade packages using a misspelled command.
# Output:
E: Invalid operation upgarde

sudo apt upgrade
# Purpose: Upgrades installed packages.
# Output:
Reading package lists... Done
Building dependency tree... Done
Calculating upgrade... Done
0 upgraded, 0 newly installed, 0 to remove.

sudo apt install curl -y
# Purpose: Installs curl.
# Output:
Setting up curl ...
Processing triggers for man-db ...

curl --version
# Purpose: Displays curl version and supported protocols.
# Output:
curl 8.5.0 (x86_64-pc-linux-gnu) libcurl/8.5.0
Protocols: dict file ftp ftps http https
Features: AsynchDNS HSTS HTTPS-proxy IPv6 SSL

git --version
# Purpose: Checks the installed Git version.
# Output:
git version 2.43.0

git -v
# Purpose: Displays the Git version.
# Output:
git version 2.43.0

curl -v
# Purpose: Runs curl in verbose mode without providing a URL.
# Output:
curl: try 'curl --help' or 'curl --manual' for more information

curl --version
# Purpose: Checks the curl version again.
# Output:
curl 8.5.0 (x86_64-pc-linux-gnu) libcurl/8.5.0

sudo apt install htop -y
# Purpose: Installs the htop process monitoring tool.
# Output:
Setting up htop ...

htop --version
# Purpose: Checks the htop version.
# Output:
htop 3.3.0

nginx --version
# Purpose: Attempts to check Nginx version using --version.
# Output:
nginx version: nginx/1.24.0 (Ubuntu)

nginx -v
# Purpose: Checks the installed Nginx version.
# Output:
nginx version: nginx/1.24.0 (Ubuntu)

sudo apt install git curl wget htop nginx lsof -y
# Purpose: Installs Git, curl, wget, htop, Nginx, and lsof together.
# Output:
git is already the newest version.
curl is already the newest version.
Setting up wget ...
Setting up htop ...
Setting up nginx ...
Setting up lsof ...

apt search nginx
# Purpose: Searches for Nginx packages.
# Output:
Sorting...
Full Text Search...
nginx/noble-updates 1.24.0-2ubuntu7 amd64
  small, powerful, scalable web/proxy server

apt show nginx
# Purpose: Displays detailed information about the Nginx package.
# Output:
Package: nginx
Version: 1.24.0-2ubuntu7
Architecture: amd64
Depends: nginx-common, nginx-core
Description: small, powerful, scalable web/proxy server

dpkg -l nginx
# Purpose: Checks the installation status of Nginx.
# Output:
Desired=Unknown/Install/Remove/Purge/Hold
||/ Name    Version              Architecture Description
ii  nginx   1.24.0-2ubuntu7       amd64        small, powerful web server

sudo apt remove nginx
# Purpose: Removes Nginx but generally keeps its configuration files.
# Output:
The following packages will be REMOVED:
  nginx
Do you want to continue? [Y/n] y
Removing nginx ...

nginx -v
# Purpose: Checks whether the Nginx executable is still available.
# Output:
nginx version: nginx/1.24.0 (Ubuntu)
# Note: The executable may remain because nginx-core can still be installed.

sudo apt remove curl -y
# Purpose: Removes curl without asking for confirmation.
# Output:
Removing curl ...

curl --version
# Purpose: Checks whether curl remains installed.
# Output:
Command 'curl' not found.

sudo apt install nginx curl -y
# Purpose: Installs Nginx and curl together.
# Output:
Setting up nginx ...
Setting up curl ...
Processing triggers for man-db ...
````
### Nginx Service Management
````bash
sudo systemctl status nginx
# Purpose: Checks the current status of the Nginx service.
# Output:
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled)
     Active: active (running)
       Docs: man:nginx(8)

sudo systemctl stop nginx
# Purpose: Stops the Nginx web server service.
# Output:
# No output if successful.

sudo systemctl status nginx
# Purpose: Verifies whether the Nginx service has stopped.
# Output:
○ nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled)
     Active: inactive (dead)

sudo systemctl staŕt nginx
# Purpose: Attempts to start Nginx using an incorrectly accented character.
# Output:
Unknown command verb staŕt.

sudo systemctl start nginx
# Purpose: Starts the Nginx web server service.
# Output:
# No output if successful.

sudo systemctl status nginx
# Purpose: Checks whether the Nginx service is running.
# Output:
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled)
     Active: active (running)
       Docs: man:nginx(8)

curl -I http://localhost
# Purpose: Sends an HTTP HEAD request to the local Nginx server.
# Output:
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Date: Sat, 26 Dec 2026 10:45:00 GMT
Content-Type: text/html
Content-Length: 615
Last-Modified: Thu, 24 Dec 2026 08:00:00 GMT
Connection: keep-alive
ETag: "676a1234-267"
Accept-Ranges: bytes
````
