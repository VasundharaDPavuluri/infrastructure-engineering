# Day 1 – Linux Fundamentals & Administration

## 1. Lab Environment
| Configuration | Details |
|---|---|
| Cloud Provider | AWS |
| Service | Amazon EC2 |
| Instance Name | deveops-lab-1 |
| Instance Type | t3.micro |
| Operating System | Ubuntu 24.04.5 LTS |
| Architecture | x86_64 |
| CPU | 2 vCPUs |
| Memory | Approximately 1 GB |
| Root Storage | 19 GiB |
| Access Method | EC2 Instance Connect |

## 2. System Validation
Commands executed:

- `whoami` – Verified logged-in user.
- `hostname` – Retrieved system hostname.
- `cat /etc/os-release` – Identified Ubuntu version.
- `uname -r` – Checked kernel version.
- `uname -m` – Identified CPU architecture.
- `free -h` – Inspected memory utilization.
- `df -h` – Inspected filesystem utilization.
- `uptime` – Checked system uptime and load.
- `lscpu` – Inspected CPU configuration.

## 3. Observations
- Successfully connected to Ubuntu through EC2 Instance Connect.
- Verified OS, architecture and CPU information.
- Inspected available memory and disk capacity.
- Confirmed the system was healthy and had low resource utilization.

## 4. Learning Outcome
Practiced initial Linux server inspection and
understood how to validate an AWS EC2 Linux environment.

## 5. Linux Filesystem Practical
### Commands Practiced
| Command | Purpose |
|---|---|
| pwd | Display current directory |
| ls | List files |
| ls -la / | Inspect root filesystem |
| ls -lh /var/log | Inspect system logs |
| cd | Change directory |
| mkdir | Create directory |
| touch | Create empty file |
| cp | Copy files |
| mv | Move or rename files |
| cat | Display file content |
| grep | Search text |
| find | Search files and directories |
| rm | Remove files |

### Practical Implementation
Created a working directory:

`/home/ubuntu/linux-lab`

Created and inspected files, navigated directories,
and explored system log locations.

### Learning Outcome
Understood Linux filesystem hierarchy, directory navigation,
basic file operations and log-file locations.
