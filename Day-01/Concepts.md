# Day 01 — Concepts

## 1. Linux philosophy and UNIX principle

The resource person emphasized that Linux should not simply be used as if it were Windows. Linux offers flexibility and freedom, and users should learn to use it according to their requirements.

A principle associated with UNIX design is:

> Make each program do one job well.

Small tools can be combined to perform larger tasks.

**Historical note:** Ken Thompson was one of the principal creators of UNIX, working with Dennis Ritchie and others at Bell Labs.

## 2. GuruOS

GuruOS was introduced as a customized Linux distribution developed by the resource person.

The workshop announcement shared two ISO editions:

| Edition | Approximate ISO size |
|---|---:|
| General edition | 7.4 GB |
| ECE/EEE edition | 14+ GB |

ISO source shared: http://digimat.in/iso/gurulinux/

## 3. Linux help systems

| Tool | Purpose |
|---|---|
| `help` | Displays help for Bash built-in commands. |
| `man` | Opens manual pages for commands and system interfaces. |
| `info` | Opens GNU Info documentation, which can contain navigable hypertext-style sections. |
| `pinfo` | A text-mode browser for Info documentation. |

## 4. Command discovery

- `whatis` gives a short description of a command from the manual-page database.
- `which` locates a command by searching the directories in the current `PATH`.
- `whereis` searches standard locations for a command's binary, source and manual files.
- `$PATH` is the shell's colon-separated list of directories searched when a command is entered by name.

## 5. Executable directories

| Directory | General purpose |
|---|---|
| `/bin` | Essential user commands; on merged-`/usr` systems it may be a symlink to `/usr/bin`. |
| `/sbin` | Essential system administration commands; may be a symlink to `/usr/sbin`. |
| `/usr/bin` | Most user command binaries. |
| `/usr/sbin` | Additional system administration utilities. |
| `/usr/local/bin` | Locally installed user commands. |
| `/usr/local/sbin` | Locally installed system administration commands. |

The exact layout can vary by distribution. Modern Ubuntu commonly uses a merged-`/usr` layout.

## 6. User and account information

- `whoami` prints the effective username.
- `id` displays user ID (UID), group ID (GID) and group memberships.
- `/etc/passwd` stores account information such as username, UID, GID, home directory and login shell. It normally does not store the actual password hash.
- `/etc/shadow` stores password-hash and password-aging information and is restricted to privileged access on a typical system.
- `passwd` is used to change a user's password.

The command `sudo cat /etc/shadow` was included in the participant's notes as a classroom demonstration. It requires appropriate administrator privileges; do not share or publish real password hashes.

## 7. Filesystem Hierarchy Standard (FHS)

Linux presents one unified directory tree rooted at `/`. Different storage devices and filesystems are attached to this tree at mount points.

Examples introduced in the session:

- `/` — root of the directory tree.
- `/etc` — system configuration files.
- `/boot` — boot-related files, including kernels and initramfs images on many distributions.
- `/usr` — user-space applications and shareable data.
- `/bin`, `/sbin` — command directories, with details depending on the distribution's layout.

## 8. Disk usage

`df -h` displays filesystem disk-space usage in human-readable units.

## 9. Linux boot concepts

The session introduced the relationship between the bootloader, kernel and initial RAM filesystem.

A simplified modern Linux boot sequence is:

1. Firmware initializes the machine and selects a boot device.
2. The bootloader (commonly GRUB on Ubuntu systems) loads the Linux kernel and, when configured, the initramfs.
3. The kernel initializes core hardware and subsystems.
4. The kernel uses the initramfs as an early userspace environment to load required drivers and locate/mount the real root filesystem.
5. The system switches to the real root filesystem and starts the system's init process (commonly `systemd`).

**GRUB** stands for **GRand Unified Bootloader**.

A machine can have multiple kernel versions installed, with the bootloader allowing a suitable installed kernel to be selected.

### Initrd and initramfs

The classroom notes referred to an “initrd” or “RAM disk” and described it as a temporary or “fake” environment before the real operating system starts. A more precise explanation is that initramfs provides a temporary early userspace environment in memory. It is not itself a fake process.

The command recorded during class was:

```bash
sudo unmkinitramfs /boot/initrd.img-5.15.0-191-generic /home/linux
```

This extracts an initramfs image into the specified destination directory. The exact kernel-image filename is system-specific and may differ on another machine.

**Technical clarification:** An initramfs is commonly used by Ubuntu to support early boot tasks, but it is not universally true that every Linux system is unable to boot without a RAM disk. Boot requirements depend on how the kernel and root filesystem are configured.

## 10. `/etc` configuration directory

The session described `/etc` as the location for host-specific configuration files.

Examples noted:

| Path | Configuration area |
|---|---|
| `/etc/mysql` | MySQL configuration |
| `/etc/apache2` | Apache HTTP Server configuration |
| `/etc/apt` | APT package-manager configuration |

The classroom mnemonic “Editable Text Computation” was written in the participant's notes. It should be treated as a remembered mnemonic, not the established expansion of `/etc`. The name is historically associated with “et cetera”.

Also, `/etc` is not guaranteed to contain only text files, although text configuration files are common there.

## 11. USB mounting and unmounting

The session included mounting and unmounting a USB storage device. In Linux, a filesystem is made accessible by attaching it to a directory called a mount point.

Typical commands are `mount` and `umount`. The exact device and mount point used in class were not recorded.

## 12. System logs

`journalctl` is used to query and display logs collected by the systemd journal.

## 13. Permissions

The session introduced execute permissions and directory permissions.

For a directory, the execute (`x`) permission means the ability to traverse/search the directory. It does not mean “run a program stored in the directory”. Executing a program file depends on the file's execute permission and other execution conditions.
