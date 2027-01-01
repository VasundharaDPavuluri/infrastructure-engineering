# Linux Commands – Day 01

A practical reference of Linux commands used and studied during the Linux Fundamentals module.

## 1. System Information

| Command | Purpose |
|---|---|
| `whoami` | Displays the current user. |
| `id` | Displays user ID, group ID and group memberships. |
| `hostname` | Displays the system hostname. |
| `pwd` | Displays the current working directory. |
| `uname -a` | Displays kernel and system information. |
| `uname -m` | Displays system architecture. |
| `cat /etc/os-release` | Displays OS details. |
| `nproc` | Displays available CPU processing units. |
| `free -h` | Displays memory utilization. |
| `df -h` | Displays filesystem disk utilization. |

### Examples

```bash
whoami
hostname
pwd
uname -m
nproc
free -h
df -h
cat /etc/os-release
```

## 2. Directory Navigation

| Command | Purpose |
|---|---|
| `ls` | Lists files and directories. |
| `ls -l` | Displays detailed file information. |
| `ls -la` | Includes hidden files. |
| `ls -lh` | Displays human-readable file sizes. |
| `cd /var/log` | Changes to `/var/log`. |
| `cd ..` | Moves to the parent directory. |
| `cd ~` | Moves to the user's home directory. |
| `cd -` | Returns to the previous directory. |
| `pwd` | Displays the current directory. |

### Examples

```bash
ls /
ls -la
cd /var/log
pwd
cd ..
cd ~
cd -
```

## 3. File and Directory Operations

### Create directories

```bash
mkdir linux-lab
mkdir -p linux-lab
```

`-p` creates parent directories when needed and does not fail if the target directory already exists.

### Create files

```bash
touch app.log
touch error.log
touch config.txt
```

### Write content into files

```bash
echo "Application started successfully" > app.log

echo "ERROR: Database connection failed" > error.log

echo "Application configuration" > config.txt
```

`>` redirects output to a file, replacing its previous contents.

Use `>>` to append instead:

```bash
echo "New log entry" >> app.log
```

### Read files

```bash
cat app.log
cat error.log
cat config.txt
```

### Copy files

```bash
cp app.log app-backup.log
```

### Move or rename files

```bash
mv config.txt application-config.txt
```

### Delete files

```bash
rm app-backup.log
```

### Search file contents

```bash
grep "ERROR" error.log
```

### Find files

```bash
find . -name "*.log"
```

This searches the current directory and its subdirectories for files with the `.log` extension.

## 4. Linux Log Exploration

```bash
ls -lah /var/log
```

Common log files:

| File | Purpose |
|---|---|
| `/var/log/auth.log` | Authentication and authorization events. |
| `/var/log/syslog` | General system logs. |
| `/var/log/kern.log` | Kernel messages. |
| `/var/log/cloud-init.log` | Cloud-init activity. |
| `/var/log/cloud-init-output.log` | Cloud-init output. |
| `/var/log/dpkg.log` | Package management logs. |

Read a log:

```bash
sudo less /var/log/syslog
```

Display the latest entries:

```bash
sudo tail -n 20 /var/log/syslog
```

Follow a log continuously:

```bash
sudo tail -f /var/log/syslog
```

## 5. File Permissions

Linux permissions use three categories:

- Owner
- Group
- Others

Permission values:

| Permission | Numeric value |
|---|---:|
| Read (`r`) | 4 |
| Write (`w`) | 2 |
| Execute (`x`) | 1 |

### Change permissions

```bash
chmod 640 app.log
chmod 644 config.txt
chmod 755 script.sh
chmod 770 team-share
```

### Understand permission values

| Permission | Owner | Group | Others |
|---|---|---|---|
| `640` | rw- | r-- | --- |
| `644` | rw- | r-- | r-- |
| `755` | rwx | r-x | r-x |
| `770` | rwx | rwx | --- |

### Check permissions

```bash
ls -l app.log
```

## 6. User Management

### Create a user

```bash
sudo useradd -m -s /bin/bash devuser1
```

- `-m`: Creates the user's home directory.
- `-s`: Specifies the login shell.

### Verify user details

```bash
id devuser1
```

### Create a group

```bash
sudo groupadd appteam
```

### Add a user to a supplementary group

```bash
sudo usermod -aG appteam devuser1
```

### Verify group membership

```bash
groups devuser1
getent group appteam
```

**Important:** Use `usermod -aG` to append a supplementary group without replacing existing supplementary group memberships.

## 7. Ownership Management

```bash
sudo chown ubuntu:appteam deployment.txt
```

Changes the file owner to `ubuntu` and its group to `appteam`.

Verify:

```bash
ls -l deployment.txt
```

## 8. Default Permissions – umask

```bash
umask
```

Displays the default permission mask for newly created files and directories.

A common Ubuntu default is `0002`.

## 9. Process Management

### List processes

```bash
ps aux
```

### Monitor processes interactively

```bash
top
```

Press `q` to exit.

### Find a process

```bash
sleep 300 &
pgrep -a sleep
```

### Terminate a process

```bash
pkill -x sleep
```

Or use its PID:

```bash
kill <PID>
```

Use a normal termination signal first. Reserve `kill -9` for cases where a process does not respond to normal termination.

## 10. Service Management

Ubuntu uses systemd to manage system services.

### Check service status

```bash
systemctl status ssh
```

### Start or stop a service

```bash
sudo systemctl start ssh
sudo systemctl stop ssh
```

### Restart a service

```bash
sudo systemctl restart ssh
```

### Enable or disable automatic startup

```bash
sudo systemctl enable ssh
sudo systemctl disable ssh
```

### View service logs

```bash
sudo journalctl -u ssh -n 30
```

Follow logs:

```bash
sudo journalctl -u ssh -f
```

**Lab safety:** Do not stop or restart the SSH service on a remote EC2 instance while relying on that same SSH connection unless you have confirmed an alternate access method.

## 11. Disk and Resource Troubleshooting

```bash
df -h
free -h
top
ps aux
```

These commands help investigate disk utilization, memory pressure, CPU consumption and running processes.

## 12. Important Linux Concepts

| Concept | Explanation |
|---|---|
| Root directory `/` | Top-level directory in Linux. |
| Home directory `~` | Current user's home directory. |
| Absolute path | Path starting from `/`. |
| Relative path | Path relative to the current directory. |
| PID | Process ID. |
| Shell | Command interpreter. |
| Service | Managed background application or component. |
| `sudo` | Executes a command with elevated privileges, subject to policy. |
| `systemd` | System and service manager used by Ubuntu. |

---
