# Day 04 — Services, Systemd, Permissions, Kernel Modules & Backup

Day 04 documentation from the Five-Day Embedded Linux Workshop (14–18 December 2026).

## Session overview

The session covered Linux service management and startup systems, shared project-directory permissions, ACLs, links, libraries, kernel modules, and backup/archive utilities.

## Documentation

- [Concepts](Concepts.md)
- [Command Reference](Commands.md)
- [Practical Exercises](Practical-Exercises.md)

## Main topics

1. Efficiently managing background services and daemons.
2. System V init and systemd; runlevels and targets.
3. Managing services with `systemctl` and inspecting logs with `journalctl`.
4. Ownership, group permissions, and Access Control Lists (ACLs).
5. Hard links and symbolic links.
6. Shared libraries (`.so`) and kernel modules (`.ko`).
7. Kernel module inspection and management.
8. Archiving, compression, synchronization, and backup.

> **Accuracy note:** These notes preserve the workshop topics while correcting obvious command spelling and adding safety notes where commands can affect the operating system or data. Unclear transcriptions are identified rather than guessed.

## Repository structure

```text
Day-04/
├── README.md
├── Concepts.md
├── Commands.md
├── Practical-Exercises.md
└── images/
    └── README.md
```
