# 🛠️ Day 05 — Command Reference

Commands below are grouped by the topic in which they were discussed. Replace placeholders such as `PID`, `JOB_ID`, and device names with verified values.

## 1. Monitoring

| Command | Purpose |
|---|---|
| `watch ls -lh big.tar.xz` | Repeatedly refreshes a long, human-readable listing of the file |
| `date` | Displays the current system date and time |
| `time COMMAND` | Measures the execution time of a command |
| `iotop` | Monitors per-process disk I/O |
| `df -h` | Displays filesystem capacity in human-readable units |
| `free -h` | Displays memory and swap usage in human-readable units |
| `free -k` | Displays memory values in KiB |
| `free -m` | Displays memory values in MiB |
| `free -g` | Displays memory values in GiB |
| `vmstat` | Displays virtual-memory and system statistics |
| `sudo slabtop` | Displays kernel slab-cache usage |
| `iostat` | Displays CPU and device I/O statistics |
| `perf` | Starts the Linux performance-analysis tool |

**Note:** The raw notes include `free -kh` and `free-mh`. These are not documented as separate standard forms here. Use the explicit options shown above and check `man free` on the installed system.

## 2. Swap and Block Devices

```bash
lsblk
blkid
cat /etc/fstab
swapon --show
```

| Command | Purpose |
|---|---|
| `lsblk` | Lists block devices and partitions |
| `blkid` | Displays block-device identifiers and filesystem types |
| `cat /etc/fstab` | Displays filesystem mount configuration |
| `swapon --show` | Lists active swap areas |
| `mkswap SWAP_FILE` | Initializes a file or device as swap |
| `swapon SWAP_FILE` | Enables the specified swap area |
| `swapoff SWAP_FILE` | Disables the specified swap area |
| `sudo slabtop` | Inspects kernel slab memory usage |

### Swap-related commands captured in the workshop

```bash
sudo su
dd if=/dev/sda4 of=swap1.img bs=1G count=2
ls -l
file swap1.img
mkswap swap1.img
swapon swap1.img
lsblk
swapon --show
```

**Critical caution:** The `dd` command above reads from `/dev/sda4` and writes to `swap1.img`; it is not the usual way to create a swap file. It may read substantial data from a partition and produce a file containing a copy of partition data. Do not repeat it as a swap-file creation recipe. A correct swap-file procedure is distribution- and filesystem-dependent; consult the system documentation before creating one.

The raw notes also include:

```bash
sudo tune2fs -m 0 /dev/sda4
```

This changes the reserved-block percentage to zero on a supported ext filesystem. Verify the device and filesystem first. Do not copy this command blindly.

## 3. Backup and Disk Usage

Workshop source and destination:

```text
Source:      /home/linux/backup/
Destination: /backup/
```

```bash
rsync -av /home/linux/backup/ /backup/
du -hs *
```

- `rsync -av SOURCE/ DESTINATION/` synchronizes directory contents in archive mode and verbose output mode.
- `du -hs *` summarizes the size of each item matched in the current directory.

## 4. Environment Configuration

System-wide files:

```text
/etc/environment
/etc/profile
/etc/bashrc
```

User-specific files:

```text
/home/<username>/.bash_profile
/home/<username>/.bashrc
/home/<username>/.bash_logout
```

Use an appropriate editor and understand the shell startup behavior before modifying these files. Some distributions use `/etc/bash.bashrc` instead of `/etc/bashrc`.

## 5. One-Time and Recurring Jobs

Check the `atd` service:

```bash
systemctl status atd
```

Common `at` commands:

```bash
at TIME
atq
atrm JOB_ID
at -c JOB_ID
```

- `at TIME` starts an interactive job-submission session for the specified time.
- `atq` lists queued jobs.
- `atrm JOB_ID` removes a queued job.
- `at -c JOB_ID` prints the commands associated with a queued job.

Cron:

```bash
crontab -e
crontab -l
```

- `crontab -e` edits the current user's crontab.
- `crontab -l` lists the current user's crontab entries.

### Cron examples from the workshop

```cron
30 22 * * * /home/linux/bin/backup.sh
```
Runs daily at 10:30 PM.

```cron
0 0 * * 0 /home/linux/bin/backup.sh
```
Runs at midnight at the start of Sunday on common cron implementations. The raw note used `1` for the final field; verify the local cron convention before using it.

```cron
*/5 * * * * /home/linux/bin/backup.sh
```
Runs every five minutes.

```cron
0 6 1 * * /home/linux/bin/backup.sh
```
Runs at 6:00 AM on the first day of every month.

## 6. Tracing and Performance

```bash
strace ls
strace -p PID
strace -e trace=file ls
strace -e trace=network ls
```

| Command | Purpose |
|---|---|
| `strace COMMAND` | Traces system calls made by a command |
| `strace -p PID` | Attaches to a running process |
| `strace -e trace=file COMMAND` | Filters output to file-related system calls |
| `strace -e trace=network COMMAND` | Filters output to network-related system calls |
| `iostat` | Reports CPU and storage I/O statistics |
| `perf` | Supports performance profiling and analysis |

## 7. Networking

```bash
nmcli
nmtui
cat /etc/services | less
netstat
nmap -sT localhost
traceroute ps.bitsathy.ac.in
```

| Command | Purpose |
|---|---|
| `nmcli` | Interacts with NetworkManager from the command line |
| `nmtui` | Opens NetworkManager's text interface |
| `cat /etc/services \| less` | Views the services/port reference file page by page |
| `netstat` | Displays network statistics and connections |
| `nmap -sT localhost` | Performs a TCP connect scan against the local machine |
| `traceroute HOST` | Displays the route toward a destination |

The workshop notes mention:

```bash
systemctl start ssh
nmap -sT localhost
systemctl stop ssh xrdp
```

Service names can differ by distribution. On some systems, the SSH service is named `sshd` rather than `ssh`. Check the actual unit name before starting or stopping services.

Firewall commands captured:

```bash
iptables -L
iptables -F
```

- `iptables -L` lists rules.
- `iptables -F` flushes rules in the selected table's chains. This can remove firewall protections. Do not run it casually, especially over a remote connection.

Remote scan notation from the notes:

```bash
nmap -sT TARGET_IP
```

Use only against systems for which you have explicit authorization.

## 8. Kernel Building

Kernel building was listed in the raw notes, but no commands or sequence were recorded. No build commands are added here.
