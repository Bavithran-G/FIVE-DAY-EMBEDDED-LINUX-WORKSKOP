# 🐧 Day 05 — Embedded Linux Workshop

**Date:** 18 December 2026  
**Workshop:** Five-Day Embedded Linux Workshop (14–18 December 2026)  
**Resource Person:** Mr. S. Baskar, CEO, LinuXpert Systems, Chennai  
**Venue:** Computer Lab 43

## Overview

Day 05 focused on practical Linux system administration, covering resource monitoring, memory and swap management, backup and storage, environment variables, job scheduling, system-call tracing, networking utilities, network auditing, and an introduction to kernel building.

## Topics Covered

1. System and resource monitoring
2. Memory management and swap space
3. Filesystem configuration and storage
4. Backup and synchronization with `rsync`
5. System-wide and user-specific environment configuration
6. Job scheduling with `at`, `batch`, and `cron`
7. Performance and system-call tracing
8. Network configuration, discovery, and auditing
9. Introduction to kernel building

## Documentation

| File | Contents |
|---|---|
| [Concepts.md](Concepts.md) | Explanations of the concepts covered |
| [Commands.md](Commands.md) | Command reference, syntax, and cautions |
| [Practical-Exercises.md](Practical-Exercises.md) | Workshop-aligned practice activities |
| [images/](images/README.md) | Space for original workshop photographs |

## Important Notes

- Commands are documented for learning and reference. Review device names, paths, privileges, and service names before executing them.
- Disk-writing commands such as `dd`, filesystem tuning commands such as `tune2fs`, firewall commands such as `iptables -F`, and service-management commands can affect a working system. Do not run them without understanding the target and the consequences.
- The notes record the commands as captured during the workshop. Where a command appears incomplete or possibly mistyped, the likely standard form is identified explicitly.
- Kernel building was listed in the raw notes, but no detailed procedure was captured. No additional steps have been invented.

## Learning Outcome

By the end of Day 05, the workshop had introduced tools and techniques for observing Linux resource usage, managing swap, maintaining backups, scheduling recurring or one-time tasks, tracing system activity, and inspecting network services.

---

**End of Day 05**  
*Embedded Linux Workshop · 14–18 December 2026*
