# Embedded Linux Workshop 2026

Personal technical notes, command references, concepts, and practical documentation from the **Five-Day Workshop on Embedded Linux (14–18 December 2026)**, organized by the Embedded Technology Special Laboratory, Department of Electronics and Communication Engineering, in association with the Linux Community.

**Resource Person:** Mr. S. Baskar, CEO, LinuXpert Systems, Chennai.

## Daily Documentation

### Day 01 — Linux Fundamentals & GuruOS Installation
Introduction to Linux, GuruOS installation using Oracle VirtualBox, Linux directory structure, help commands, environment variables, filesystem hierarchy, kernel, GRUB, and basic system administration.

[View Day 01 Documentation](Day-01/README.md)

### Day 02 — Permissions, Users & System Administration
Topics covered:
- Linux file and directory permissions.
- User, group, and others permission models.
- Symbolic and numeric permission representation.
- Changing permissions using `chmod`.
- Default permissions and `umask`.
- Terminal recording using Asciinema and Kazam.
- Terminal multiplexing using `tmux`.
- Linux Filesystem Hierarchy Standard (FHS).
- APT and DPKG package management.
- Virtual terminals, runlevels, and headless Linux.
- User and group administration.
- `/etc/passwd`, `/etc/shadow`, and `/etc/group`.

[View Day 02 Documentation](Day-02/README.md)

### Day 03 — User Management, File Operations & Disk Administration
Topics covered:
- User and group creation, modification, and deletion.
- Password management and password expiry using `passwd` and `chage`.
- File viewing commands: `cat`, `head`, `tail`, `more`, and `less`.
- Linux file types and redirection.
- Hard links and symbolic links.
- Disk usage and storage inspection.
- Disk image creation and mounting.
- Filesystem creation and checking using `mkfs` and `fsck`.
- Reserved filesystem blocks and `tune2fs`.
- Hardware information commands.
- Process and job management using `ps`, `top`, `htop`, `jobs`, `fg`, and `bg`.
- Linux boot process, PID 1, `init`, and `systemd`.
- Introduction to Linux automation and administrative scripting.

[View Day 03 Documentation](Day-03/README.md)

## Repository Structure

```text
Embedded-Linux-Workshop-2026/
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
└── Day-03/
    ├── README.md
    ├── Concepts.md
    ├── Commands.md
    ├── Practical-Exercises.md
    └── images/
```

## Purpose of This Repository

This repository serves as a structured technical record of the workshop, documenting:

- Linux fundamentals and system administration.
- Important commands with practical examples.
- Filesystem and storage management.
- User, group, and permission management.
- Process management and automation.
- Hands-on exercises and workshop learnings.

**Documentation will be updated progressively as the remaining workshop sessions are completed.**

---

*Maintained as a personal learning and technical reference repository.*
