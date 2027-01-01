# Linux Fundamentals – Interview Questions and Answers

Day 01 – Infrastructure Engineering Preparation

## 1. What is Linux?

Linux is an open-source, Unix-like operating system kernel. Linux distributions such as Ubuntu combine the kernel with system utilities, libraries and applications to provide a complete operating system.

## 2. What is the difference between root and a regular user?

- Root is the superuser with UID 0 and extensive administrative privileges.
- A regular user has limited permissions.
- Regular users can execute administrative commands using `sudo` when authorized.

## 3. What is the difference between `useradd` and `usermod`?

- `useradd` creates a new user account.
- `usermod` modifies an existing user account.

Example:

```bash
sudo useradd -m -s /bin/bash devuser1
sudo usermod -s /bin/bash devuser1
```

## 4. Why do we use `usermod -aG` instead of `usermod -G`?

`-aG` appends the user to the specified supplementary group without removing existing supplementary group memberships.

Using `-G` alone replaces the supplementary group list with the groups specified in the command.

Example:

```bash
sudo usermod -aG appteam devuser1
```

## 5. What is the difference between `chown` and `chmod`?

- `chown` changes file or directory ownership.
- `chmod` changes file or directory permissions.

Example:

```bash
sudo chown ubuntu:appteam deployment.txt
chmod 640 deployment.txt
```

## 6. Explain Linux permissions 755, 644 and 770.

Linux permissions are represented by three numeric digits for owner, group and others.

| Value | Permission |
|---|---|
| 755 | Owner: rwx, Group: r-x, Others: r-x |
| 644 | Owner: rw-, Group: r--, Others: r-- |
| 770 | Owner: rwx, Group: rwx, Others: --- |

Numeric permission values:

- Read = 4
- Write = 2
- Execute = 1

## 7. What is a Linux process? What is a PID?

A process is an instance of a running program.

PID stands for Process ID. It is the identifier assigned to a process by the operating system.

Example:

```bash
sleep 300 &
pgrep -a sleep
```

## 8. What is the difference between `ps` and `top`?

- `ps` displays a snapshot of running processes.
- `top` continuously refreshes process and resource utilization information.

Examples:

```bash
ps aux
top
```

## 9. What is the difference between a process and a service?

A process is an executing instance of a program.

A service is a managed application or system component that provides functionality, often in the background.

A service can manage one or more processes.

## 10. What is the purpose of `systemctl`?

`systemctl` is used to manage systemd units, including services.

Common operations:

```bash
systemctl status ssh
sudo systemctl start ssh
sudo systemctl stop ssh
sudo systemctl restart ssh
sudo systemctl enable ssh
```

## 11. How would you troubleshoot a failed Linux service?

I follow a structured troubleshooting process:

**Step 1 – Check service status**

```bash
sudo systemctl status nginx
```

**Step 2 – Check service logs**

```bash
sudo journalctl -u nginx -n 50
```

**Step 3 – Validate configuration**

```bash
sudo nginx -t
```

**Step 4 – Check port availability**

```bash
sudo ss -tulnp
```

**Step 5 – Check system resources**

```bash
free -h
df -h
top
```

**Step 6 – Investigate dependencies and permissions**

```bash
sudo systemctl list-dependencies nginx
```

**Step 7 – Fix the root cause and validate**

```bash
sudo systemctl restart nginx
sudo systemctl status nginx
```

I also verify application-level functionality rather than relying only on the service showing an active status.

## 12. What is the difference between `>` and `>>`?

- `>` redirects output and overwrites the destination file.
- `>>` appends output to the existing file.

Example:

```bash
echo "First entry" > app.log
echo "Second entry" >> app.log
```

## 13. What is the difference between an absolute path and a relative path?

An absolute path starts from the root directory `/`.

Example:

```bash
/home/ubuntu/linux-lab/app.log
```

A relative path is interpreted from the current working directory.

Example:

```bash
linux-lab/app.log
```

## 14. What is the purpose of `grep`?

`grep` searches for matching text patterns in files or command output.

Example:

```bash
grep "ERROR" error.log
```

## 15. What is the purpose of `find`?

`find` searches for files and directories based on criteria such as name, type, size and modification time.

Example:

```bash
find . -name "*.log"
```

## 16. What is the difference between `df` and `du`?

- `df` displays filesystem-level disk space utilization.
- `du` displays disk space used by files and directories.

Examples:

```bash
df -h
du -sh /var/log
```

## 17. What is `umask`?

`umask` controls which permissions are removed from the default permissions when new files and directories are created.

Example:

```bash
umask
```

With a common Ubuntu umask of `0002`:

- New regular files typically receive `664`.
- New directories typically receive `775`.

This assumes the standard creation modes and no additional ACL restrictions.

## 18. What is the purpose of `sudo`?

`sudo` allows an authorized user to execute a command with elevated privileges, generally as root.

Example:

```bash
sudo apt update
```

## 19. What is the difference between `systemctl start` and `systemctl enable`?

- `start` starts the service immediately.
- `enable` configures the service to start automatically during system boot.

To perform both:

```bash
sudo systemctl enable --now nginx
```

## 20. What is the purpose of `journalctl`?

`journalctl` queries logs collected by the systemd journal.

Example:

```bash
sudo journalctl -u ssh -n 30
```

It is useful for diagnosing service failures and investigating system events.

---

## Interview Preparation Checklist

- [ ] Explain root versus regular users.
- [ ] Explain user creation and modification.
- [ ] Explain supplementary group management.
- [ ] Understand Linux permission calculations.
- [ ] Explain file ownership.
- [ ] Understand processes and PIDs.
- [ ] Explain process monitoring.
- [ ] Understand services and systemd.
- [ ] Troubleshoot a failed service.
- [ ] Explain Linux disk and memory troubleshooting.

## Key Interview Advice

Do not just memorize command definitions. Be prepared to explain:

1. Why you would use a command.
2. What its output tells you.
3. What you would investigate if it fails.
4. How you would validate the fix.

*Preparation focus: Linux system administration, production troubleshooting and Infrastructure Engineering.*

-------------------
Interview questions
--------------------
Q1. What is the difference between / and /home?  
/ is the root directory of the entire Linux filesystem. /home contains home directories belonging to regular users.

Q2. What is the purpose of /var/log?  
It stores system and application logs used for monitoring, troubleshooting and auditing.

Q3. What is the difference between absolute and relative paths?  
An absolute path starts from /, for example /home/ubuntu/linux-lab.  
A relative path is interpreted from the current working directory, for example linux-lab.

Q4. What is the difference between cp and mv?  
cp copies files or directories. mv moves or renames them.

Q5. What is the difference between > and >>?  
 '>' overwrites a file's existing content, while '>>' appends content to the end.

----------------------------------
