# 🐧 Embedded Linux Workshop — 2026

> **Linux is Slave and You are the Master.**

A five-day hands-on journey into the Linux operating system, system administration, storage management, process control, networking, and kernel fundamentals.

<p align="center">

  **14 December 2026 – 18 December 2026**

  **Five Days · Practical Learning · Command-Line Exploration**

</p>

---

## 🎓 Workshop Information

| Detail | Information |
|---|---|
| Workshop | Five-Day Workshop on Embedded Linux |
| Duration | 14–18 December 2026 |
| Resource Person | Mr. S. Baskar |
| Designation | CEO, LinuXpert Systems, Chennai |
| Organizers | Embedded Technology Special Laboratory / ECE with Linux Community |
| Venue | Computer Lab 43 |
| Operating System | GuruOS Linux |
| Virtualization | Oracle VM VirtualBox |

---

## 🌟 About the Workshop

This repository documents my learning journey throughout a five-day Embedded Linux workshop.

The workshop started with understanding the Linux environment and installing a Linux distribution using a virtual machine. Gradually, we explored filesystem management, permissions, users, processes, storage, system services, memory management, job scheduling, and networking.

Rather than simply memorizing commands, the focus was on understanding how Linux works internally and how administrators interact with the operating system.

This repository preserves the concepts, commands, practical exercises, and photographs from each day.

---

## 📚 Workshop Journey

### 🌅 Day 01 — Linux Fundamentals & Installation

**Focus:** Getting started with Linux.

- Introduction to Linux and its philosophy.
- Installing GuruOS using Oracle VM VirtualBox.
- Booting Linux using an ISO image.
- Exploring the Linux terminal.
- Linux help systems: `help`, `man`, `info`, `pinfo`.
- Command discovery: `whatis`, `which`, `whereis`.
- Understanding the `$PATH` environment variable.
- Filesystem Hierarchy Standard (FHS).
- Linux user information through `/etc/passwd`.
- Disk-space inspection using `df -h`.
- Introduction to GRUB, kernel, and initrd.
- USB mounting and unmounting.
- System logs using `journalctl`.

**Key takeaway:** Understanding the Linux environment and becoming comfortable with the command line.

📂 [Explore Day 01](Day-01/)

---

### 🔐 Day 02 — Permissions, Users & Linux Internals

**Focus:** Understanding access control and the Linux filesystem.

- File and directory permissions.
- User, group, and others.
- Read, write, and execute permissions.
- Symbolic and numeric permission representations.
- Changing permissions using `chmod`.
- Understanding default permissions.
- `umask` and permission inheritance.
- File and directory management.
- Asciinema for terminal recording.
- Tmux for terminal multiplexing.
- Filesystem hierarchy exploration.
- Understanding `/proc` and `/sys`.
- Hardware information through `/proc/cpuinfo`.
- Kernel module information using `modinfo`.
- Package management using APT and DPKG.
- TTY switching and runlevels.
- User and group administration.
- Understanding `/etc/passwd`, `/etc/shadow`, and `/etc/group`.
- Commands such as `adduser`, `useradd`, `usermod`, `su`, and `sudo`.

**Key takeaway:** Understanding Linux access control, user administration, and the relationship between the filesystem and kernel.

📂 [Explore Day 02](Day-02/)

---

### 💻 Day 03 — Storage, Processes & System Administration

**Focus:** Exploring how Linux manages files, storage, hardware, and processes.

- File viewing using `cat`, `head`, `tail`, `more`, and `less`.
- User, group, and password management.
- Root privileges and administrative access.
- File types and input/output redirection.
- Hard links and symbolic links.
- Disk and filesystem management.
- Disk images and partitioning.
- Filesystem creation and checking.
- Mounting and unmounting filesystems.
- Storage inspection using `df`, `du`, `blkid`, and `lsof`.
- Understanding `dd`, `fdisk`, `mkfs`, `fsck`, and `tune2fs`.
- Introduction to init and systemd.
- Hardware inspection using `lspci`, `lsusb`, `lshw`, `lsmem`, `lsscsi`, `dmidecode`, `hwinfo`, and `smartctl`.
- Process management using `ps`, `top`, and `htop`.
- Foreground and background jobs.
- Process control using `jobs`, `fg`, `bg`, `kill`, and `killall`.
- Introduction to `sleep` and process execution.

**Key takeaway:** Understanding how Linux interacts with storage devices, hardware components, filesystems, and running processes.

📂 [Explore Day 03](Day-03/)

---

### ⚙️ Day 04 — Systemd, Services & Kernel Modules

**Focus:** Understanding system services and deeper Linux administration.

- CUPS (Common Unix Printing System).
- Process optimization by enabling only required services.
- Understanding daemons and background processes.
- Evolution from traditional init to systemd.
- Sequential versus parallel service initialization.
- SystemV and systemd service management.
- Understanding runlevels and systemd targets.
- Exploring `systemctl` and `service`.
- Checking the default system target.
- Managing services using:
  - `start`
  - `stop`
  - `restart`
  - `reload`
  - `enable`
  - `disable`
  - `status`
  - `is-active`
- Listing available unit files.
- Understanding systemd units and symbolic links.
- System logs using `journalctl`.
- Emergency shell and recovery concepts.
- File ownership using `chown` and `chgrp`.
- Access Control Lists using `getfacl` and `setfacl`.
- Group administration and permissions.
- Hard links and symbolic links.
- Understanding shared libraries (`.so`) and kernel modules (`.ko`).
- Library inspection using `ldd`.
- Kernel version using `uname -r`.
- Module management using `lsmod`, `modinfo`, `modprobe`, `insmod`, `rmmod`, and `depmod`.
- Kernel messages using `dmesg`.
- Backup and compression using `tar`, `zip`, `gzip`, `bzip2`, `xz`, and `rsync`.

**Key takeaway:** Understanding how Linux boots, manages background services, loads kernel modules, and maintains system resources.

📂 [Explore Day 04](Day-04/)

---

### 🌐 Day 05 — System Monitoring, Scheduling & Networking

**Focus:** Monitoring and managing a Linux system.

**System Monitoring**
- Continuous monitoring using `watch`.
- Disk usage using `df` and `du`.
- Memory monitoring using `free`.
- Virtual memory statistics using `vmstat`.
- Kernel memory inspection using `slabtop`.
- Disk I/O monitoring using `iotop` and `iostat`.
- Performance analysis using `perf`.

**Memory & Storage Management**
- Understanding swap space.
- Swap management using `swapon` and `swapoff`.
- Swap initialization using `mkswap`.
- Block-device inspection using `lsblk` and `blkid`.
- Filesystem configuration through `/etc/fstab`.
- Reserved filesystem blocks using `tune2fs`.
- Backup synchronization using `rsync`.
- NAS versus SAN storage architectures.

**Environment Configuration**
- System-wide environment configuration.
- `/etc/environment`, `/etc/profile`, and `/etc/bashrc`.
- User-specific shell configuration.
- `.bash_profile`, `.bashrc`, and `.bash_logout`.

**Job Scheduling**
- One-time scheduling using `at`.
- Load-based scheduling using `batch`.
- Recurring scheduling using `cron`.
- Managing jobs using `atq`, `atrm`, and `at -c`.
- Crontab management using `crontab -e` and `crontab -l`.
- Understanding cron scheduling syntax.

**System Tracing**
- System-call tracing using `strace`.
- Process tracing using `strace -p`.
- File and network system-call filtering.

**Networking**
- NetworkManager CLI using `nmcli`.
- Text-based network configuration using `nmtui`.
- Exploring `/etc/services`.
- Network statistics using `netstat`.
- Network discovery using `nmap`.
- TCP connect scanning.
- Route tracing using `traceroute`.
- SSH and XRDP service management.
- Firewall inspection using `iptables`.

**Final Topic:** Introduction to Linux kernel building.

**Key takeaway:** Learning to monitor, maintain, schedule, troubleshoot, and inspect a Linux system.

📂 [Explore Day 05](Day-05/)

---

## 🗂️ Repository Structure

```text
Embedded-Linux-Workshop/
│
├── README.md
│
├── Day-01/
│   ├── README.md
│   ├── Concepts.md
│   ├── Commands.md
│   ├── Practical-Exercises.md
│   └── images/
│
├── Day-02/
│   ├── README.md
│   ├── Concepts.md
│   ├── Commands.md
│   ├── Practical-Exercises.md
│   └── images/
│
├── Day-03/
│   ├── README.md
│   ├── Concepts.md
│   ├── Commands.md
│   ├── Practical-Exercises.md
│   └── images/
│
├── Day-04/
│   ├── README.md
│   ├── Concepts.md
│   ├── Commands.md
│   ├── Practical-Exercises.md
│   └── images/
│
└── Day-05/
    ├── README.md
    ├── Concepts.md
    ├── Commands.md
    ├── Practical-Exercises.md
    └── images/
```

---

## 🧠 Major Learning Outcomes

Throughout these five days, I explored:

- Linux fundamentals and filesystem architecture.
- File permissions, users, groups, and access control.
- Disk partitioning, filesystems, and storage management.
- Process management and system monitoring.
- Systemd, services, daemons, and kernel modules.
- Memory management and swap space.
- Backup, compression, and synchronization.
- Shell environment configuration.
- One-time and recurring job scheduling.
- System-call tracing and performance analysis.
- Network configuration, discovery, and auditing.
- Introduction to kernel building.

---

## 💡 A Few Lessons That Stayed With Me

1. **Think before you press Enter.** Every command has a purpose and potentially a consequence.
2. Linux gives users powerful control over the operating system.
3. Understanding a command is more valuable than blindly memorizing it.
4. Efficient systems run only the processes and services they actually need.
5. The terminal is not just an interface; it is a powerful way to understand and control the system.

---

## 🙏 Acknowledgement

My sincere thanks to **Mr. S. Baskar**, CEO of LinuXpert Systems, Chennai, for sharing his knowledge and practical experience throughout this five-day workshop.

Thanks to the Embedded Technology Special Laboratory, ECE department, and Linux Community for organizing this learning experience.

---

## 🚀 Final Words

Five days. Countless commands. A completely different perspective on operating systems.

What started with installing a Linux distribution gradually evolved into exploring its internal mechanisms, managing its resources, controlling its services, and understanding how different components work together.

This repository is my technical documentation of that journey.

**Linux is Slave and You are the Master. 🐧**

---

*Documented with curiosity. Built through practical learning.*

**— Embedded Linux Workshop 2026**
