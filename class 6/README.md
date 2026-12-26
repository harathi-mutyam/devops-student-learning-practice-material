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
# Example content:
# jassu ALL=(ALL:ALL) ALL

sudo chmod 0400 /etc/sudoers.d/jassu
# Purpose: Sets read-only permissions for the owner.
# Output:
# No output if successful.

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
