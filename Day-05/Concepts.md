# 📘 Day 05 — Concepts

## 1. System and Resource Monitoring

Linux provides command-line tools to observe system activity and resource consumption.

- **`watch`** repeatedly runs a command at a fixed interval and refreshes its output. It is useful for observing changes without manually rerunning a command.
- **`date`** displays or sets the system date and time. The workshop notes also mention time measurement; the `time` utility measures how long a command takes to execute.
- **`iotop`** displays processes or threads performing disk I/O, helping identify heavy read/write activity.
- **`iostat`** reports CPU and input/output statistics for devices.
- **`df`** reports filesystem space usage.
- **`du`** estimates the disk space used by files and directories.

### Memory monitoring tools

- **`free`** displays used, free, and available memory, including swap.
- **`vmstat`** reports virtual-memory, process, CPU, and I/O statistics.
- **`slabtop`** displays kernel slab-cache information, helping inspect kernel memory allocation.
- **`swapon`** displays and enables swap devices or files.
- **`swapoff`** disables swap devices or files.

The workshop grouped `free`, `vmstat`, `slabtop`, `swapon`, and `swapoff` under memory management.

## 2. Swap Space

Swap is disk-backed space that Linux can use as an extension of physical memory. It can be configured using a swap partition or a swap file.

Important utilities:

- `mkswap` prepares a device or file for use as swap.
- `swapon` activates swap.
- `swapoff` deactivates swap.
- `swapon --show` lists active swap areas.
- `blkid` displays block-device attributes, including filesystem and UUID information.
- `lsblk` lists block devices and their relationships.

A swap file must be created with suitable permissions and prepared before activation. The exact creation procedure depends on the filesystem and distribution.

## 3. Filesystem Configuration

`/etc/fstab` contains filesystem mount configuration entries used during system startup and when filesystems are mounted.

`blkid` can help identify a partition's UUID and filesystem type. `lsblk` helps map disks, partitions, and mount points.

### Reserved filesystem blocks

The workshop notes include `tune2fs -m 0` to change the reserved-block percentage on an ext-family filesystem. This is a filesystem-specific administrative operation. The target device and filesystem must be verified first; changing reserved blocks can affect system reliability and should not be done casually.

## 4. Backup and Storage

### `rsync`

`rsync` synchronizes files and directories between locations. It can copy only changed data and preserve selected metadata.

The workshop example copied data from:

- **Source:** `/home/linux/backup/`
- **Destination:** `/backup/`

The trailing slash on the source means that the contents of the source directory are copied into the destination directory.

### Disk usage

`du -hs *` summarizes the disk usage of each item in the current directory in a human-readable format.

### NAS and SAN

- **NAS (Network Attached Storage):** File-level storage accessed over a network, commonly presented through shared filesystems.
- **SAN (Storage Area Network):** Block-level storage made available to servers over a dedicated storage network or fabric.

## 5. Environment Variables and Shell Startup Files

Environment variables store values that programs and shells can read, such as paths and configuration settings.

### System-wide configuration locations

- `/etc/environment` — system-wide environment assignments, commonly used for simple environment variables.
- `/etc/profile` — system-wide login-shell initialization.
- `/etc/bashrc` — Bash-specific system-wide configuration on distributions that provide this file. Some distributions use `/etc/bash.bashrc` instead.

### User-specific configuration locations

- `~/.bash_profile` — Bash login-shell configuration for a user.
- `~/.bashrc` — Bash interactive non-login shell configuration, commonly read when a terminal starts an interactive Bash session.
- `~/.bash_logout` — commands run when a Bash login shell exits.

**Important distinction:** A profile file is generally read by login shells, not simply once whenever the computer boots. `.bashrc` is generally read by interactive non-login Bash shells. Exact behavior depends on the shell and distribution.

## 6. Job Scheduling

Linux offers multiple ways to schedule commands.

| Tool | Purpose |
|---|---|
| `atd` / `at` | Schedule a one-time job for a specified time |
| `batch` | Queue a one-time job to run when system load permits |
| `cron` | Schedule recurring jobs |

### `at` job management

- `at` submits a one-time job.
- `atq` lists pending jobs.
- `atrm` removes a pending job.
- `at -c JOB_ID` displays the commands stored for a job.

The `atd` service must be available and running for queued `at` jobs to execute.

### Cron schedule format

A standard user crontab entry has five time/date fields followed by a command:

```text
* * * * * command
│ │ │ │ │
│ │ │ │ └── Day of week (0–7; Sunday is 0 or 7 on common cron implementations)
│ │ │ └──── Month (1–12)
│ │ └────── Day of month (1–31)
│ └──────── Hour (0–23)
└────────── Minute (0–59)
```

The workshop notes used `1–7` for the day-of-week field. Cron implementations differ; check the local `crontab(5)` manual for the accepted values.

## 7. Performance and System-Call Tracing

- **`perf`** is a performance-analysis tool for profiling CPU and other performance events.
- **`strace`** traces system calls and signals made by a process.
- `strace -e trace=file` filters the trace to file-related system calls.
- `strace -e trace=network` filters the trace to network-related system calls.
- `strace -p PID` attaches to an existing process, subject to permissions.

System calls are the interface through which user-space programs request services from the Linux kernel.

## 8. Networking

### Network configuration tools

- **`nmcli`** — NetworkManager command-line interface.
- **`nmtui`** — NetworkManager text-based user interface. The raw notes appear to say `NMPUI`; `nmtui` is the standard command name.

### Network reference information

`/etc/services` maps service names to commonly assigned port numbers and protocols. It is a reference database; it does not show which services are currently running.

### Network discovery and auditing

- **`netstat`** displays network connections, routing tables, and interface statistics. It is a legacy tool; `ss` is the modern alternative for many socket-inspection tasks.
- **`nmap`** is a network mapper used to discover hosts and inspect network services and ports.
- **`traceroute`** helps identify the network path packets take toward a destination.

Only scan systems and networks for which you have permission.

### SSH and service exposure

Starting or stopping the SSH service changes whether the machine accepts SSH connections. Port-scanning a host can help verify which services are reachable, but scans should be restricted to authorized systems.

### Firewall rules

`iptables -L` lists firewall rules. `iptables -F` flushes rules from the selected chains in the relevant table. Flushing firewall rules can remove protections and expose services; do not execute it on a connected or production machine without a deliberate recovery plan.

## 9. Kernel Building

Kernel building was mentioned as a final workshop topic. The raw notes do not contain the source acquisition, configuration, compilation, installation, or boot procedure, so this documentation records it as an introduction only.
