# 20. Complete practical exercise for DevOps beginners

Perform this practice in your Linux lab environment. These commands
create only a temporary test process and do not require stopping any
production service.

## Practical Todays class
## Linux System Administration – Process Management, System Monitoring and Log Management
````bash
pwd
# Purpose: Display the absolute path of the current working directory.
# Output:
# /home/ubuntu

whoami
# Purpose: Display the username of the currently logged-in user.
# Output:
# ubuntu

clear
# Purpose: Clear the visible terminal screen.
# Output:
# Terminal screen becomes clear.
# Note: Does not delete command history or files.
````
#### Linux Process Management – ps Command
A process is an executing instance of a program. Every Linux process has a Process ID (PID).
````
ps
# Purpose: Display processes associated with the current terminal.
# Output:
#     PID TTY          TIME CMD
#     952 pts/0    00:00:00 bash
#    1573 pts/0    00:00:00 ps

ps -ef
# Purpose: Display all processes using full-format listing.
# Output:
# UID      PID  PPID  C STIME TTY      TIME CMD
# root       1     0  0 08:00 ?    00:00:01 /sbin/init
# ubuntu   952   900  0 08:20 pts/0 00:00:00 bash

ps -ef | head
# Purpose: Display the first 10 lines of the full process list.
# Output:
# Displays the header and first nine process entries.

ps -ef | tail
# Purpose: Display the last 10 lines of the full process list.
# Output:
# Displays the final process entries.

ps aux
# Purpose: Display all processes in BSD-style format, including CPU and memory usage.
# Output:
# USER PID %CPU %MEM VSZ RSS TTY STAT START TIME COMMAND
# ubuntu ...

ps aux | head
# Purpose: Display the first 10 lines of the process list.
# Output:
# Displays the header and first nine process entries.

ps | head
# Purpose: Display the first 10 lines of the current terminal's process list.
# Output:
#     PID TTY          TIME CMD
#     952 pts/0    00:00:00 bash
#    1573 pts/0    00:00:00 ps

ps aux | tail
# Purpose: Display the last 10 lines of the detailed process list.
# Output:
# Displays the final process entries.

ps aux | head && ps aux | tail
# Purpose: Display the beginning and end of the process list.
# Output:
# First displays the first 10 lines.
# Then displays the last 10 lines.
# Note: && executes the second command only if the first succeeds.

ps -ef | grep nginx
# Purpose: Search the full process list for Nginx processes.
# Output:
# root ... nginx: master process
# www-data ... nginx: worker process
# ubuntu ... grep --color=auto nginx
# Note: The grep command itself may appear in the results.

ps aux --sort=-%mem | head
# Purpose: Display processes sorted by memory usage, highest first.
# Output:
# Displays the processes consuming the most memory near the top.bash
````
**Understanding the important ps columns**
| Column     | Purpose                         |
|------------|---------------------------------|
| PID        | Process ID                      |
| PPID       | Parent Process ID               |
| UID / USER | Process owner                   |
| %CPU       | CPU utilization                 |
| %MEM       | Memory utilization              |
| VSZ        | Virtual memory size             |
| RSS        | Physical memory currently used  |
| STAT       | Process state                   |
| CMD        | Executed command                |

#### Display Processes in Tree Structure
````text
pstree

# Purpose: Display processes in a hierarchical tree structure.
# Output:
# systemd
#  ├─systemd-journal
#  ├─sshd
#  │  └─sshd
#  │     └─bash
#  └─cron
# Note: Actual process hierarchy varies.
````
**Practical understanding:**
- systemd is normally the first process (PID 1).
- Other processes can be started by parent processes.
- pstree helps administrators understand parent-child process relationships.

#### 4. Nginx Process and Service Management
Nginx is a web server commonly used to serve websites and act as a reverse proxy.
````bash
nginx --version
# Purpose: Display the installed Nginx version.
# Output:
# nginx version: nginx/1.24.0 (Ubuntu)

nginx -v
# Purpose: Display the Nginx version using the short option.
# Output:
# nginx version: nginx/1.24.0 (Ubuntu)

sudo systemctl status nginx
# Purpose: Check whether the Nginx service is running, stopped or failed.
# Output:
# Active: active (running)
# Note: The service may also show inactive or failed.

sudo systemctl start nginx
# Purpose: Start the Nginx service.
# Output:
# No output if the command succeeds.
# Verify using: sudo systemctl status nginx

ps -ef | grep nginx
# Purpose: Identify Nginx master and worker processes.
# Output:
# root ... nginx: master process
# www-data ... nginx: worker process

pgrep -a nginx
# Purpose: Find Nginx process IDs and display their command lines.
# Output:
# 1700 nginx: master process /usr/sbin/nginx
# 1701 nginx: worker process
````

#### 5. Real-Time Process Monitoring – top and htop
````bash
top
# Purpose: Display real-time process and system resource information.
# Output:
# Displays CPU usage, memory usage, load average and running processes.
# Navigation:
# q - Quit
# P - Sort by CPU usage
# M - Sort by memory usage
# k - Send a signal to a process

sudo apt update
# Purpose: Refresh package information from configured repositories.
# Output:
# Reading package lists... Done
# Building dependency tree... Done

sudo apt install htop -y
# Purpose: Install the interactive htop process monitoring utility.
# Output:
# Setting up htop ...

htop
# Purpose: Display an interactive and user-friendly process monitoring interface.
# Output:
# Displays CPU, memory, swap and process information.
# Navigation:
# F3 - Search
# F4 - Filter
# F5 - Tree view
# F6 - Sort
# F9 - Send a signal to a selected process
# F10 - Quit
````

**Difference between top and htop**

| top                                 | htop                                        |
|-------------------------------------|---------------------------------------------|
| Traditional process monitoring tool | Interactive process monitoring tool         |
| Text-based interface                | More user-friendly interface                |
| Usually preinstalled                | May need installation                       |
| Supports process monitoring         | Supports searching, filtering and tree view |

#### 6. Linux Signals and Process Termination – kill
A signal is a notification sent to a process to request an action, such as termination or reloading.

````
kill -l
# Purpose: Display available Linux signals.
# Output:
# 1) SIGHUP
# 2) SIGINT
# 9) SIGKILL
# 15) SIGTERM
# Note: Signal numbering and presentation can vary.

kill -15 1574
# Purpose: Send SIGTERM to process ID 1574.
# Output:
# No output if the signal was successfully sent.
# Note: The process may exit gracefully.

kill -15 2500
# Purpose: Send SIGTERM to process ID 2500.
# Output:
# No output if the process exists and permission is available.
# Otherwise:
# kill: (2500): No such process

kill 15 1575
# Purpose: Incorrect attempt to send signal 15 to PID 1575.
# Explanation:
# Without the minus sign, 15 and 1575 are interpreted as process IDs.
# Correct command:
# kill -15 1575

killall nginx
# Purpose: Send SIGTERM by default to processes matching the name nginx.
# Output:
# No output if matching processes were successfully signalled.
# Note: This can stop Nginx. Prefer systemctl for service management.bash
````

**Important Linux signals**

| Signal | Name    | Purpose                                        |
|--------|---------|------------------------------------------------|
| 1      | SIGHUP  | Hangup; often used to request a service reload |
| 2      | SIGINT  | Interrupt a process                            |
| 9      | SIGKILL | Forcefully terminate a process                 |
| 15     | SIGTERM | Request graceful process termination           |
| 18     | SIGCONT | Continue a stopped process                     |
| 19     | SIGSTOP | Stop a process                                 |

**Important:** Prefer **kill -15 PID** before **kill -9 PID**. SIGTERM gives the application an opportunity to close files and release resources. SIGKILL does not allow the process to perform cleanup.

#### 7. Foreground and Background Process Management

Linux allows users to execute processes in the foreground or background.

**Important concepts**
- **&** – Starts a command in the background.
- **jobs** – Lists jobs associated with the current shell.
- **Ctrl + Z** – Suspends a foreground job.
- **bg** – Resumes a stopped job in the background.
- **fg** – Brings a job to the foreground.
- **nohup** – Allows a command to ignore the hangup signal.

Note: nohup does not automatically make a process a fully managed service. For production applications, use systemd or another process manager.

##### 7.1 Foreground Process
````bash
sleep 500
# Purpose: Start a process that waits for 500 seconds.
# Output:
# No output while running.
# Note: The terminal remains occupied until the process finishes or is interrupted.
````
open another gitbash terminal
````bash
ps -ef

copy the  processid

kill -15 paste the processid here
````
open old occupied gitbash terminal and observe you will see terminated

````bash
sleep 600
# Purpose: Start a sleep process that waits for 600 seconds.
# Output:
# No output while running.
````
**or press ctrl  + z to stop it**

````bash
sleep 500
# Purpose: Start another foreground process that waits for 500 seconds.
# Output:
# No output while running.
````
##### 7.2 Background Process with & symbol we will achieve this

````bash
sleep 100 &
# Purpose: Start sleep for 100 seconds in the background.
# Output:
# [1] 2200
# Note: Job number and PID are examples.

sleep 100 &
# Purpose: Start another sleep process in the background.
# Output:
# [2] 2201

jobs
# Purpose: Display background and stopped jobs in the current shell.
# Output:
# [1]- Running sleep 100 &
# [2]+ Running sleep 100 &

sleep 200
# Purpose: Start a sleep process in the foreground for 200 seconds.
# Output:
# No output. The terminal remains occupied.
# Note: Press Ctrl + Z to suspend it.

jobs
# Purpose: Display jobs running or stopped in the current shell.
# Output:
# [1]- Running sleep 100 &
# [2]+ Stopped sleep 200

sleep 100 &
# Purpose: Start another sleep process in the background.
# Output:
# [3] 2202

jobs
# Purpose: Display all current shell jobs.
# Output:
# [1] Running sleep 100 &
# [2] Stopped sleep 200
# [3] Running sleep 100 &

sleep 100 &
# Purpose: Start an additional background process.
# Output:
# [4] 2203

````

##### 7.3 Resume a Stopped Process in the Background
````bash
bg
# Purpose: Resume the most recently stopped job in the background.
# Output:
# [2]+ sleep 200 &

bg
# Purpose: Resume the current or most recently stopped job in the background.
# Output:
# [2]+ sleep 200 &
# Note: If no stopped job is available, the shell reports an error.
````
##### 7.4 Bring a Background Process to the Foreground
`````bash

fg

# Purpose: Bring the current or most recently selected job to the foreground.
# Output:
# sleep 200

fg %1

# Purpose: Bring job number 1 to the foreground.
# Output:
# sleep 100

fg

# Purpose: Bring the current or most recently selected job to the foreground.
# Output:
# Displays the command associated with the selected job.
``````

##### 7.5 Check Background Jobs
````bash
jobs

# Purpose: Display current shell jobs and their status.
# Output:
# [1] Running sleep 100 &
# [2] Running sleep 200 &
# Note: Completed jobs may be displayed as Done until the shell reports them.
````


##### 7.6 Run a Process After Terminal Disconnection – nohup
````bash

nohup sleep 300 &
# Purpose: Run sleep in the background so it can continue after terminal disconnection.
# Output:
# [1] 2300
# nohup: ignoring input and appending output to 'nohup.out'
# Note: PID and job number are examples.

cat nohup.out
# Purpose: Display the output captured in nohup.out.
# Output:
# May display nothing if the process produced no output.
````
#### 8. Memory Monitoring – free

````bash
free
# Purpose: Display RAM and swap memory usage.
# Output:
#               total    used    free  shared buff/cache available
# Mem:        ...
# Swap:       ...

free -h
# Purpose: Display memory usage in human-readable units.
# Output:
#               total    used    free  shared buff/cache available
# Mem:          3.8Gi   1.2Gi   1.0Gi   ...    ...       ...
# Swap:            0B      0B      0B

free -m
# Purpose: Display memory usage in megabytes.
# Output:
#               total    used    free  shared buff/cache available
# Mem:          3920    1200    1000   ...
# Swap:            0       0       0
````

**Important columns**
- total – Total physical memory.
- used – Memory currently used.
- free – Completely unused memory.
- buff/cache – Memory used for buffers and cache.
- available – Estimated memory available for new applications without swapping.

#### 9. Disk Usage Monitoring – df and du

#### 9.1 Check Filesystem Space – df

````bash
df -h
# Purpose: Display mounted filesystem usage in human-readable format.
# Output:
# Filesystem      Size  Used Avail Use% Mounted on
# /dev/root        29G  5.2G   24G  18% /

df -h /var
# Purpose: Check the disk space of the filesystem containing /var.
# Output:
# Displays filesystem usage for /var.

df -i
# Purpose: Display inode usage.
# Output:
# Filesystem      Inodes  IUsed  IFree IUse% Mounted on
# /dev/root      4000000 250000 3750000    7% /
````

**What is an inode?**

An inode stores file metadata, including ownership, permissions and pointers to the file's data blocks. A filesystem can run out of inodes even when disk space is still available.

#### 9.2 Check Directory and File Sizes – du

````bash
du
# Purpose: Display disk usage of files and directories in the current directory.
# Output:
# Displays sizes in kilobytes.

du -sh .
# Purpose: Display the total size of the current directory in human-readable format.
# Output:
# 120M    .

du -sh /var
# Purpose: Display the total disk usage of /var.
# Output:
# 1.2G    /var

du -sh /var/
# Purpose: Display the total disk usage of /var.
# Output:
# 1.2G    /var/
# Note: The trailing slash does not change the intended result.

du -sh /var/log
# Purpose: Display the total size of the /var/log directory.
# Output:
# 250M    /var/log

du -h --max-depth=1 .
# Purpose: Display the size of the current directory and its immediate subdirectories.
# Output:
# 20M     ./devops
# 10M     ./aws
# 120M    .

du -h --max-depth=1 . | sort -hr
# Purpose: Display immediate directory sizes sorted from largest to smallest.
# Output:
# 120M    .
# 60M     ./devops
# 30M     ./aws

du -a
# Purpose: Display disk usage of all files and directories recursively.
# Output:
# Displays individual file and directory sizes.

du -h
# Purpose: Display recursive directory usage in human-readable format.
# Output:
# Displays directory sizes in KB, MB and GB.

sudo du -h --max-depth=1 /var | sort -hr
# Purpose: Identify which immediate subdirectories consume the most disk space under /var.
# Output:
# 2.5G    /var
# 1.2G    /var/lib
# 800M    /var/log
# 300M    /var/cache

sudo du -sh /var/log
# Purpose: Check the total disk usage of system logs.
# Output:
# 800M    /var/log
````

### Important Difference

| Command                    | Purpose                               |
|----------------------------|---------------------------------------|
| `df -h`                    | Checks filesystem capacity            |
| `du -sh directory`         | Checks the total size of a directory  |
| `du -h --max-depth=1`       | Checks immediate subdirectory sizes   |
| `df -i`                    | Checks inode availability              |

### 10. System Performance Monitoring – uptime, vmstat and iostat

#### 10.1 uptime

````bash

uptime

# Purpose: Display system running time, logged-in users and load averages.
# Output:
# 10:30:00 up 2 days, 3:15, 2 users, load average: 0.10, 0.15, 0.12
````

**Load average:**
- First value: Average system load over the last 1 minute.
- Second value: Average system load over the last 5 minutes.
- Third value: Average system load over the last 15 minutes.
Load average should be interpreted relative to the number of CPU cores. It is not the same as CPU utilization percentage.

#### 10.2 vmstat
````bash
vmstat
# Purpose: Display virtual memory, CPU, process and system statistics.
# Output:
# procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
# r  b   swpd   free  buff cache  si so   bi bo   in cs us sy id wa st
# ...

vmstat 2
# Purpose: Display system performance statistics every 2 seconds.
# Output:
# Displays a new statistics row every 2 seconds.
# Press Ctrl + C to stop.

vmstat 2 5
# Purpose: Display performance statistics every 2 seconds for 5 reports.
# Output:
# Displays 5 reports and exits.
````

#### 10.3 Install sysstat
````bash
sudo apt update
# Purpose: Refresh package information before installing software.
# Output:
# Reading package lists... Done

sudo apt install sysstat -y
# Purpose: Install the sysstat package containing system performance monitoring tools.
# Output:
# Setting up sysstat ...
````

#### 10.4 iostat

````bash
iostat

# Purpose: Display CPU and input/output statistics for storage devices.
# Output:
# avg-cpu:  %user %nice %system %iowait %steal %idle
# Device:   tps   kB_read/s kB_wrtn/s ...
# Note: Output depends on available devices and collected statistics.
````

### 11. Log File Monitoring – tail and journalctl

System administrators monitor log files to investigate application errors and service failures.

#### 11.1 List Files and Navigate to the Working Directory
````bash
ls
# Purpose: List files and directories in the current directory.
# Output:
# app.log  aws  devop  scripts

cd devop/
# Purpose: Move into the devop directory.
# Output:
# No output if successful.
# Note: The directory must exist relative to the current directory.

ls
# Purpose: List files in the current directory.
# Output:
# app.log  scripts
````

#### 11.2 Open and Read an Application Log
````bash
vim app.log
# Purpose: Create or edit an application log file using Vim.
# Output:
# Opens the file in the Vim editor.
# Note: Press i to enter insert mode, Esc to return to normal mode,
# :wq to save and quit.

tail -n 4 app.log
# Purpose: Display the last 4 lines of app.log.
# Output:
# INFO: Application started
# INFO: Database connected
# INFO: User login successful
# ERROR: Connection timeout

tail -n 5 app.log
# Purpose: Display the last 5 lines of app.log.
# Output:
# INFO: Application started
# INFO: Database connected
# INFO: User login successful
# WARNING: High memory usage
# ERROR: Connection timeout
````
### 11.3 Monitor System Logs Continuously

````bash
sudo tail -f /var/log/syslog
# Purpose: Continuously monitor new system log entries.
# Output:
# Displays new log entries as they are written.
# Press Ctrl + C to stop.

sudo journalctl -f
# Purpose: Continuously monitor systemd journal logs.
# Output:
# Displays new system log entries in real time.
# Press Ctrl + C to stop.

sudo journalctl -u nginx -f
# Purpose: Continuously monitor logs generated by the Nginx service.
# Output:
# Displays Nginx service log entries.
# Press Ctrl + C to stop.
````
## Important Difference

| Command | Purpose |
|---|---|
| `tail -f /var/log/syslog` | Follows the syslog file |
| `journalctl -f` | Follows systemd journal logs |
| `journalctl -u nginx -f` | Follows Nginx service logs |

### 12. Inspecting Specific Processes

#### 12.1 Display Process Information

    
````bash
ps -p 2180 -o pid,ppid,%cpu,%mem,stat,cmd

# Purpose: Display selected details for process ID 2180.
# Output:
# PID  PPID %CPU %MEM STAT CMD
# 2180 ...  0.0  0.1 S    sleep 500
# Note: The PID must exist.
````
#### 12.2 ps Help
````bash
ps --help
# Purpose: Display help information for the ps command.
# Output:
# Usage:
# ps [options]
# Try 'ps --help all' or 'ps --help simple'
````
#### 12.3 Sort Processes by Memory Usage
````bash
ps aux --sort=-%mem | head
# Purpose: Display processes sorted by memory usage in descending order.
# Output:
# Displays the highest memory-consuming processes near the top.

````
**This sorts in ascending order. Use --sort=-%mem to display the highest memory-consuming processes first.**
### 13. Inspect and Terminate a Background Process


````bash
sleep 500 &
# Purpose: Start a sleep process in the background for 500 seconds.
# Output:
# [1] 2251
# Note: PID and job number are examples.

ps -p 2251 -o pid,ppid,stat,%cpu,%cmd
# Purpose: Display selected process details for PID 2251.
# Output:
# PID  PPID STAT %CPU CMD
# 2251 ...  S    0.0  sleep 500

````

````bash
ps -p 2251 -o pid,ppid,stat,%cpu,%cmd

# Purpose: Select PID 2251 and display the requested columns.
# Output:
# PID  PPID STAT %CPU CMD
# 2251 ...  S    0.0  sleep 500

````
### 13.1 Terminate the Process
````bash
kill -15 2251

# Purpose: Send SIGTERM to process ID 2251.
# Output:
# No output if the signal was successfully sent.
# Note: The process may exit gracefully.

jobs

# Purpose: Check background jobs in the current shell.
# Output:
# [1]+ Done sleep 500
# Note: A completed job may be displayed until the shell reports its status.
````
### Practical DevOps Troubleshooting Scenario

#### Scenario: An Nginx web server hosted on an Ubuntu EC2 instance is not responding. As a Linux administrator, investigate the service, process, memory, disk and logs before taking corrective action.

##### Step 1: Check Nginx service status
````bash
sudo systemctl status nginx

# Purpose: Check whether Nginx is running.
# Output:
# Active: active (running)
# Or:
# Active: inactive (dead)
# Or:
# Active: failed
````
##### Step 2: Check Nginx processes
````bash
ps -ef | grep nginx

# Purpose: Identify Nginx master and worker processes.
# Output:
# root ... nginx: master process
# www-data ... nginx: worker process

````
##### Step 3: Check HTTP connectivity
````bash
curl -I http://localhost

# Purpose: Verify whether the local web server responds to HTTP requests.
# Output:
# HTTP/1.1 200 OK
````
##### Step 4: Check memory
````bash
free -h

# Purpose: Check available RAM and swap.
# Output:
# Displays total, used and available memory.
````
##### Step 5: Check disk space

````bash
df -h
# Purpose: Check whether the server filesystem has sufficient free space.
# Output:
# Displays filesystem usage.

````
##### Step 6: Check inode usage
````bash
df -i
# Purpose: Check whether the filesystem has available inodes.
# Output:
# Displays total, used and available inodes.

````
##### Step 7: Check Nginx logs
````bash
sudo journalctl -u nginx -n 20
# Purpose: Display the latest 20 Nginx service log entries.
# Output:
# Displays recent Nginx events and errors.
````
##### Step 8: Restart Nginx if required
````bash
sudo systemctl restart nginx
# Purpose: Restart the Nginx service.
# Output:
# No output if successful.
````
##### Step 9: Verify the service again

````bash
sudo systemctl status nginx
# Purpose: Confirm whether Nginx is running.
# Output:
# Active: active (running)
````
## Process management Commands

| Command                  | Purpose                                |
|--------------------------|----------------------------------------|
| `ps`                     | Display current terminal processes     |
| `ps -ef`                 | Display all processes                  |
| `ps aux`                 | Display detailed process information   |
| `pstree`                 | Display process hierarchy              |
| `pgrep -a nginx`         | Find Nginx processes                   |
| `top`                    | Real-time process monitoring           |
| `htop`                   | Interactive process monitoring         |
| `kill -15 PID`           | Request graceful process termination   |
| `kill -9 PID`            | Forcefully terminate a process         |
| `killall nginx`          | Send a signal to Nginx processes       |
| `sleep 100`              | Run a command in the foreground        |
| `sleep 100 &`            | Run a command in the background        |
| `jobs`                   | Display jobs in the current shell      |
| `bg`                     | Resume a stopped job in the background |
| `fg`                     | Bring a job to the foreground          |
| `nohup`                  | Ignore terminal hangup                 |
| `free -h`                | Display RAM usage                      |
| `df -h`                  | Display filesystem disk usage          |
| `df -i`                  | Display inode usage                    |
| `du -sh`                 | Display total directory size           |
| `uptime`                 | Display system uptime and load average |
| `vmstat`                 | Display system performance statistics |
| `iostat`                 | Display CPU and disk I/O statistics    |
| `tail -f`                | Follow log file updates                |
| `journalctl -f`          | Follow systemd journal logs            |
| `journalctl -u nginx -f` | Follow Nginx service logs              |


