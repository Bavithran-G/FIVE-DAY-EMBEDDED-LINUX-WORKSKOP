# Day 03 – Embedded Linux Workshop

**Date:** 17 December 2026  
**Status:** Completed  
**Focus:** User and group administration, file handling, disk storage management, Linux boot initialization, hardware inspection, and process management.

## Session overview

Day 03 began with Linux user and group administration: creating, deleting, and renaming accounts and groups, setting and removing passwords, and choosing appropriate privilege levels. The session then moved into file viewing, file types, input/output redirection, links, and automation.

The main practical highlight was disk storage management inside the virtual machine. A 5 GB disk-image file was created and used as a virtual disk; the session covered filesystem operations, mounting and unmounting, disk inspection, and the reserved-block space commonly configured on ext-family filesystems.

After lunch, the instructor shared professional experience in the Linux field and discussed Linux adoption and its value to organizations. The final part explored hardware-information commands and process/job management. The session also clarified why `/sbin/init` may resolve to `systemd` on modern Linux distributions.

## Topics covered

1. File viewing commands: `cat`, `head`, `tail`, `more`, `less`
2. User management: `useradd`, `userdel`, `passwd`, `chage`
3. Group management: `groupadd`, `groupmod`, `groupdel`
4. Privilege management: `sudo` and root access
5. Linux automation and the 100-user assignment
6. APT and DPKG (introduced as package-management topics)
7. Linux file types and `ls -l`
8. Standard input, output, and error redirection
9. Hard links and symbolic links
10. Disk inspection and disk-image operations: `df`, `dd`, `fdisk`
11. Filesystem creation and repair: `mkfs`, `fsck`
12. Mounting, loop devices, and unmounting
13. Reserved filesystem blocks and `tune2fs`
14. Disk usage and device identification: `du`, `lsof`, `blkid`
15. Linux boot initialization: `init` and `systemd`
16. Hardware inspection: PCI, USB, memory, storage, DMI/SMBIOS, SMART
17. Process and job management: `ps`, `jobs`, `fg`, `bg`, `kill`, `top`, `htop`

## Practical highlight: virtual disk image

The instructor demonstrated disk storage management in the workshop virtual machine. A 5 GB `.img` file was used as a virtual disk, formatted/mounted for access, and later unmounted. The session also introduced the reserved-block percentage on ext-family filesystems and how `tune2fs` can change it.

> **Safety principle from the session:** “Linux is a slave and you are the master. Think before you press Enter.” Always verify the target device before running disk, filesystem, or partition commands.

## Assignment

- Create 100 user accounts.
- Create the required groups.
- Configure passwords.
- Automate the user and group management process.

See [Practical-Exercises.md](Practical-Exercises.md) for a safe plan and verification checklist.

## Repository contents

- [Concepts.md](Concepts.md) – explanations and workshop theory
- [Commands.md](Commands.md) – consolidated command reference
- [Practical-Exercises.md](Practical-Exercises.md) – practical workflows, assignment, and safety checks
- [images/](images/) – reserved for workshop photographs/screenshots

## Notes on accuracy

Commands are normalized for spelling and common Linux syntax. The original `dd` example from the raw notes is retained but clearly marked as a potentially destructive device-copy example. A separate safe example is provided for creating an empty 5 GiB image. The exact distribution and filesystem configuration can affect command availability and defaults.
