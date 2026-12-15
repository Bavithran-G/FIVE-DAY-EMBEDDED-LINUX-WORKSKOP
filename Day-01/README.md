# Day 01 — Linux Fundamentals & GuruOS Installation

**Workshop:** Five-Day Workshop on Embedded Linux  
**Date:** 14 December 2026 (Monday)  
**Morning venue:** Computer Lab 43  
**Afternoon venue:** CyberSecurity Lab  
**Resource person:** Mr. S. Baskar, CEO, LinuXpert Systems, Chennai  
**Practical environment:** GuruOS live ISO running in Oracle VM VirtualBox

## Day overview

The first day introduced the Linux philosophy and command-line environment, followed by a practical demonstration of booting a customized Linux distribution and installing it in a virtual machine. The afternoon session focused on Linux commands, users and groups, filesystem hierarchy, boot concepts, configuration files, storage and system administration.

## Session timeline

### Morning — Computer Lab 43

1. Introduction by the resource person.
2. Discussion about Linux freedom, flexibility and using Linux according to one's needs rather than treating it exactly like Windows.
3. Introduction to **GuruOS**, a customized Linux distribution developed by the resource person.
4. Introduction to the two ISO editions shared before the workshop:
   - General edition: approximately 7.4 GB.
   - ECE/EEE edition: approximately 14 GB.
5. Live demonstration of launching the GuruOS ISO in Oracle VM VirtualBox.
6. Display adjustment and opening the terminal using `Ctrl + Alt + T`.
7. Launching the graphical installer using the command recalled from the session: `sudo calamares`.
8. Installation walkthrough covering location, keyboard, manual partitioning, user setup, summary and installation.

**ISO source shared for the workshop:** http://digimat.in/iso/gurulinux/

> The workshop announcement also instructed participants to download the ISO and install `virt-manager` with QEMU/KVM. In the practical session described in these notes, the virtual machine was launched using Oracle VM VirtualBox. These are different virtualization applications; this documentation records the tool used in the demonstrated session.

### Afternoon — CyberSecurity Lab

The resource person explained Linux fundamentals and participants executed commands in a Linux terminal in a virtualized environment. Topics recorded include:

- Linux help systems and command discovery.
- Shell commands and `$PATH`.
- Linux executable directories.
- UNIX philosophy.
- User and account information.
- Filesystem Hierarchy Standard (FHS).
- Disk usage.
- Linux boot sequence, GRUB and initramfs.
- `/etc` configuration directory.
- Password management and account files.
- USB mounting and unmounting.
- System logs using `journalctl`.
- Directory and execute permissions.

## Main learning outcomes

By the end of Day 01, the session introduced participants to the Linux command-line environment, basic system information commands, account-related files, filesystem layout, storage concepts, boot components and the process of installing a Linux distribution inside a virtual machine.

## Supporting practical notes

- [Concepts and explanations](Concepts.md)
- [Command reference](Commands.md)
- [Installation and practical exercises](Practical-Exercises.md)

## Photographic evidence

### GuruOS installation summary

![GuruOS installer summary and partition plan](screenshots/01-guruos-installation-summary.webp)

### Manual partitioning screen

![GuruOS manual partitioning screen](screenshots/02-guruos-manual-partitioning.webp)


