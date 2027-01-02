# Day 01 – Linux Fundamentals

## 1. Objective

Learn Linux fundamentals and practise essential Linux commands on an Ubuntu EC2 instance hosted on AWS.

Topics covered:
- Linux environment validation
- Linux directory structure
- Filesystem navigation
- File and directory operations
- Searching and reading files 
- Linux file permissions
- Basic troubleshooting

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Cloud Provider | AWS |
| Compute | Amazon EC2 |
| Operating System | Ubuntu Server 24.04.5 LTS |
| Instance Type | t3.micro |
| Architecture | x86_64 |
| CPU | 2 vCPUs |
| Memory | Approximately 909 MiB |
| Root Filesystem | 19 GB |
| Login User | ubuntu |
| Shell | Bash |

## 3. Linux Environment Validation

### Check current user

```bash
whoami
```

Purpose: Displays the currently logged-in user.

Output:
```text
ubuntu
```

### Check hostname

```bash
hostname
```

Purpose: Displays the system hostname.

### Check current directory

```bash
pwd
```

Purpose: Displays the present working directory.

Output:
```text
/home/ubuntu
```

### Check operating system

```bash
cat /etc/os-release
```

Purpose: Displays operating system details, including version and distribution.

Environment:
```text
Ubuntu 24.04.5 LTS
VERSION_CODENAME=noble
```

### Check CPU architecture

```bash
uname -m
```

Output:
```text
x86_64
```

### Check CPU cores

```bash
nproc
```

Output:
```text
2
```

### Check memory usage

```bash
free -h
```

Purpose: Displays total, used, free and available memory, including swap.

### Check disk usage

```bash
df -h
```

Purpose: Displays filesystem capacity and available disk space.

Observation:
- Root filesystem: approximately 19 GB.
- Used space: approximately 2 GB.
- Available space: approximately 17 GB.

## 4. Linux Directory Structure

Command used:

```bash
ls -la /
```

Important Linux directories:

| Directory | Description |
|---|---|
| `/` | Root directory |
| `/home` | Home directories of regular users |
| `/root` | Root user's home directory |
| `/etc` | System configuration files |
| `/var` | Variable data, logs and application data |
| `/var/log` | System and application logs |
| `/tmp` | Temporary files |
| `/usr` | User applications and utilities |
| `/opt` | Optional third-party software |
| `/boot` | Bootloader and kernel-related files |
| `/dev` | Device files |
| `/proc` | Process and kernel information |
| `/sys` | Kernel and device information |
| `/mnt` | Mount points |
| `/srv` | Service-related data |

**Important:** Linux follows a hierarchical filesystem structure, starting from the root directory `/`.

## 5. Filesystem Navigation Commands

| Command | Purpose |
|---|---|
| `pwd` | Display current directory |
| `ls` | List files and directories |
| `ls -l` | Display detailed file information |
| `ls -a` | Display hidden files |
| `ls -la` | Display all files with details |
| `ls -lh` | Display file sizes in human-readable format |
| `cd /path` | Navigate to a directory |
| `cd ..` | Move one directory up |
| `cd -` | Return to previous directory |
| `cd ~` | Navigate to the current user's home directory |

### Practical execution

```bash
pwd
ls
ls -l
ls -la
cd /var/log
pwd
ls -lh
cd /home/ubuntu
cd ..
pwd
cd -
```

## 6. Understanding Linux Logs

Navigated to the log directory:

```bash
cd /var/log
ls -lh
```

Important log files observed:

| Log file | Purpose |
|---|---|
| `syslog` | General system activity |
| `auth.log` | Authentication and authorization events |
| `kern.log` | Kernel-related messages |
| `cloud-init.log` | Cloud instance initialization logs |
| `cloud-init-output.log` | Output from cloud-init execution |
| `dmesg` | Kernel ring buffer messages |
| `dpkg.log` | Package management activity |

**Practical relevance:** These logs help administrators investigate login failures, system errors, boot issues and application-related problems.

## 7. File and Directory Operations

Created a dedicated practice directory:

```bash
cd /home/ubuntu
mkdir -p linux-lab
cd linux-lab
```

### Create files

```bash
touch app.log error.log config.txt
```

Purpose: Creates empty files if they do not already exist.

### Write content to files

```bash
echo "Application started successfully" > app.log
echo "ERROR: Database connection failed" > error.log
echo "Application configuration" > config.txt
```

Note:
- `>` creates or overwrites file content.
- `>>` appends content to an existing file.

### Read file contents

```bash
cat app.log
cat error.log
cat config.txt
```

### Copy a file

```bash
cp app.log app-backup.log
```

Purpose: Creates a copy of `app.log`.

### Rename a file

```bash
mv config.txt application-config.txt
```

Purpose: Renames or moves a file.

### Search for a specific word

```bash
grep "ERROR" error.log
```

Output:
```text
ERROR: Database connection failed
```

Purpose: Searches for matching text in a file.

### Find files by extension

```bash
find . -name "*.log"
```

Purpose: Searches for files ending in `.log` from the current directory and its subdirectories.

### Remove a file

```bash
rm app-backup.log
```

Purpose: Deletes the specified file.

**Warning:** `rm` normally deletes files without moving them to a recycle bin. Verify the target before executing.

## 8. Linux File Permissions

Checked file permissions:

```bash
ls -l
```

Example:

```text
-rw-rw-r-- 1 ubuntu ubuntu 33 app.log
```

Permission structure:

```text
- rw- rw- r--
  |   |   |
  |   |   └── Others
  |   └────── Group
  └────────── Owner
```

Permission values:

| Permission | Numeric value | Meaning |
|---|---:|---|
| Read (`r`) | 4 | Read file contents |
| Write (`w`) | 2 | Modify file contents |
| Execute (`x`) | 1 | Execute a file or access a directory |

### Change file permissions

Executed:

```bash
chmod 640 app.log
```

Verified:

```bash
ls -l app.log
```

Output:

```text
-rw-r-----
```

Explanation:

| Category | Permission | Value |
|---|---|---:|
| Owner | Read + Write | 6 |
| Group | Read | 4 |
| Others | No permission | 0 |

Therefore, `640` means owner can read and write, group can read, and others have no access.

## 9. Important Command Reference

| Command | Usage |
|---|---|
| `whoami` | Check logged-in user |
| `hostname` | Check hostname |
| `uname -a` | Display kernel and system information |
| `pwd` | Check current location |
| `ls -la` | List all files and permissions |
| `mkdir -p` | Create directories, including parent directories |
| `touch` | Create empty files |
| `cat` | Read file content |
| `cp` | Copy files |
| `mv` | Move or rename files |
| `rm` | Remove files |
| `grep` | Search text |
| `find` | Search for files and directories |
| `chmod` | Change permissions |
| `df -h` | Check filesystem disk usage |
| `free -h` | Check memory usage |
| `nproc` | Check available processing units |

## 10. Interview Revision Questions

**Q1. What is Linux?**

Linux is an open-source operating system kernel. Distributions such as Ubuntu package the Linux kernel with system utilities, libraries and applications.

**Q2. What is the root directory in Linux?**

`/` is the root directory. All other directories and files exist within its filesystem hierarchy.

**Q3. What is the difference between `/home` and `/root`?**

`/home` contains home directories of regular users. `/root` is the home directory of the root administrator.

**Q4. What is the purpose of `/etc`?**

It stores system-wide configuration files.

**Q5. What is the purpose of `/var/log`?**

It stores system and application logs used for monitoring and troubleshooting.

**Q6. What is the difference between `>` and `>>`?**

`>` overwrites file content, whereas `>>` appends content.

**Q7. What is the difference between `cp` and `mv`?**

`cp` copies files. `mv` moves or renames files.

**Q8. What does `chmod 755` mean?**

Owner has read, write and execute permissions. Group and others have read and execute permissions.

**Q9. What does `chmod 644` mean?**

Owner has read and write permissions. Group and others have read-only permissions.

**Q10. What is the difference between `grep` and `find`?**

`grep` searches for text inside files. `find` searches for files and directories based on criteria.

## 12. Hands-on Lab Summary

Completed practical activities:

- [x] Connected to Ubuntu EC2 instance.
- [x] Validated Linux user and hostname.
- [x] Checked OS version and architecture.
- [x] Checked CPU and memory.
- [x] Checked disk usage.
- [x] Explored Linux directory structure.
- [x] Navigated directories.
- [x] Explored `/var/log`.
- [x] Created a practice directory.
- [x] Created and edited files.
- [x] Read file contents.
- [x] Copied and renamed files.
- [x] Searched file contents using `grep`.
- [x] Located files using `find`.
- [x] Removed a test file.
- [x] Changed file permissions using `chmod`.

## 13. Key Takeaways

1. Linux filesystem navigation is fundamental to server administration.
2. System logs are essential for production troubleshooting.
3. File operations and text-search commands are frequently used in daily operations.
4. Linux permissions control access to files and directories.
5. Commands should be executed carefully, especially destructive operations such as `rm`.

---

# Day 01 – Linux Fundamentals

## Overview

This module covers Linux fundamentals and essential system administration skills required for Infrastructure Engineering and DevOps roles.

The hands-on exercises were performed on an Ubuntu 24.04 LTS EC2 instance hosted on AWS.

## Learning Objectives

- Understand Linux architecture and the command-line environment.
- Navigate the Linux filesystem.
- Work with files and directories.
- Explore Linux system logs.
- Understand users, groups and permissions.
- Learn process and service management.
- Practise essential Linux troubleshooting commands.

## Lab Environment

| Component | Details |
|---|---|
| Cloud Provider | AWS |
| Compute | Amazon EC2 |
| Operating System | Ubuntu Server 24.04 LTS |
| Instance Type | t3.micro |
| Architecture | x86_64 |
| CPU | 2 vCPU |
| Memory | Approximately 909 MiB |
| Root Filesystem | 20 GiB gp3 |
| Default User | ubuntu |
| Shell | Bash |

*Note: Instance resource availability can vary depending on system usage.*

## Topics Covered

### 1. Linux Environment Validation

- Identify the current user.
- Check hostname and working directory.
- Identify the operating system and architecture.
- Check CPU and memory information.
- Inspect filesystem utilization.

### 2. Linux Filesystem Navigation

- Understand the Linux root directory (`/`).
- Explore directories such as `/etc`, `/var`, `/home` and `/tmp`.
- Navigate using `cd`, `pwd` and `ls`.
- Understand hidden files and directory listings.

### 3. File and Directory Management

- Create files and directories.
- Read file contents.
- Copy, move and delete files.
- Search for files using `find`.
- Search file contents using `grep`.

### 4. Linux Logs

Explored the `/var/log` directory and identified common system log files:

- `auth.log` – Authentication-related events.
- `syslog` – General system activity.
- `kern.log` – Kernel-related messages.
- `cloud-init.log` – Cloud-init execution details.
- `cloud-init-output.log` – Cloud-init command output.
- `dpkg.log` – Package management activity.

### 5. Linux Permissions

Learned the basics of:

- Read (`r`), write (`w`) and execute (`x`) permissions.
- Owner, group and others.
- Numeric permissions such as `640`, `644`, `755` and `770`.
- `chmod` and `chown`.

### 6. User and Group Management

Studied commands for:

- Creating users.
- Creating groups.
- Adding users to supplementary groups.
- Checking user and group information.

### 7. Process and Service Management

Studied:

- Process identification using PID.
- Process monitoring using `ps` and `top`.
- Process management using `pgrep` and `kill`.
- Service management using `systemctl`.
- Service troubleshooting using `journalctl`.

## Hands-on Practice

The following activities were performed:

- Connected to an Ubuntu EC2 instance.
- Validated the Linux environment.
- Explored the root filesystem and `/var/log`.
- Created a `linux-lab` directory.
- Created and populated sample log and configuration files.
- Copied and renamed files.
- Searched file contents using `grep`.
- Located files using `find`.
- Changed file permissions using `chmod`.
- Verified file permissions using `ls -l`.

## Key Commands

| Area | Commands |
|---|---|
| System information | `whoami`, `hostname`, `uname`, `nproc` |
| Filesystem | `pwd`, `df`, `du`, `ls` |
| Navigation | `cd`, `ls -la` |
| File operations | `touch`, `cat`, `cp`, `mv`, `rm` |
| Search | `grep`, `find` |
| Permissions | `chmod`, `chown`, `umask` |
| User management | `useradd`, `usermod`, `id`, `groups` |
| Process management | `ps`, `top`, `pgrep`, `kill` |
| Service management | `systemctl`, `journalctl` |

## Repository Contents

- [Commands.md](./Commands.md) – Linux commands, syntax and examples.
- [interview-QnA.md](./interview-QnA.md) – Linux administration interview questions and answers.

## Key Takeaways

Linux fundamentals are essential for managing infrastructure and troubleshooting production environments.

This module established a foundation in filesystem navigation, file management, permissions, users, processes, services and Linux system monitoring.

-----------------


