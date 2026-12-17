# Day 03 – Concepts

## 1. Viewing file contents

Linux provides multiple tools for reading text files:

- `cat` prints file contents to standard output.
- `head` shows the first lines of a file.
- `tail` shows the last lines of a file.
- `more` presents content page by page.
- `less` provides interactive navigation through content.

Example target used in the workshop:

```bash
cat /etc/passwd
```

`/etc/passwd` stores account records such as login name, UID, primary GID, comment field, home directory, and login shell. Password hashes are not normally stored there; they are generally stored in the protected `/etc/shadow` file.

## 2. User management

A Linux user account represents an identity used for ownership, permissions, and authentication.

Typical administrative operations include:

- Creating a user with a login shell and home directory.
- Removing a user account.
- Removing the account together with its home directory and mail spool.
- Setting or changing a password.
- Inspecting password aging and expiry information.

The workshop demonstrated `useradd`, `userdel`, `passwd`, and `chage`.

### User creation options

| Option | Meaning |
|---|---|
| `-c` | Adds a comment/description field |
| `-s` | Selects the login shell |
| `-m` | Creates the home directory if needed |
| `-d` | Sets the home-directory path |
| `-g` | Sets the primary group |

The primary group supplied with `-g` must already exist on systems where `useradd` requires it.

### Password removal caution

`passwd -d username` deletes the user's password entry. It does **not** guarantee that every login method will permit passwordless access. PAM policy, account state, SSH configuration, and other authentication controls still apply. Removing a password can weaken account security.

## 3. Group management

Groups make it easier to apply shared permissions to multiple users.

- `groupadd` creates a group.
- `groupmod -n` changes a group's name.
- `groupdel` removes a group.

A group cannot normally be deleted while it is still the primary group of an existing user. Review group membership before deletion.

## 4. Privilege management

The workshop contrasted two approaches:

- `sudo` for an individual administrative command.
- A root shell for a sequence of administrative operations that genuinely requires continuous elevated access.

Use the least privilege necessary. Root access bypasses many normal permission protections, so a typo can have a much larger impact.

## 5. Automation

Automation is a major Unix/Linux principle. Repetitive administration can be scripted to reduce manual work and make operations consistent.

The workshop assignment applies this idea to creating 100 users, creating groups, configuring passwords, and automating the workflow. A safe automation process should validate input, check whether accounts/groups already exist, log actions, handle errors, and avoid storing plaintext passwords in scripts.

## 6. APT and DPKG

APT and DPKG were listed as package-management topics during the session.

- **APT** is a higher-level package-management interface commonly used on Debian-based distributions. It resolves dependencies using configured repositories.
- **DPKG** is the lower-level Debian package tool used to install, inspect, and remove `.deb` packages.

The raw notes did not preserve specific APT/DPKG commands or a package-installation practical, so no unrecorded command demonstration is attributed to the instructor here.

## 7. Linux file types

The first character in a long listing (`ls -l`) indicates the file type:

| Character | Type |
|---|---|
| `-` | Regular file |
| `d` | Directory |
| `l` | Symbolic link |
| `c` | Character device |
| `b` | Block device |
| `p` | Named pipe (FIFO) |
| `s` | Socket |

Character devices generally provide stream-like device access; block devices provide block-oriented storage access.

## 8. Standard streams and redirection

A process commonly uses three standard streams:

| Stream | File descriptor | Purpose |
|---|---:|---|
| Standard input | `0` | Input to a command |
| Standard output | `1` | Normal command output |
| Standard error | `2` | Error messages |

Common redirection operators:

- `<` redirects a file into standard input.
- `>` redirects standard output and overwrites the destination.
- `>>` appends standard output.
- `2>` redirects standard error.
- `2>>` appends standard error.

Example from the workshop:

```bash
cat oldfile.txt > bavi.txt
```

This writes the contents of `oldfile.txt` into `bavi.txt`, replacing its previous contents.

## 9. Hard links and symbolic links

### Symbolic (soft) link

A symbolic link is a separate filesystem object containing a path reference to another file or directory. It can cross filesystem boundaries. If its target is removed or moved, the link may become dangling.

### Hard link

A hard link is another directory entry for the same inode. It refers to the same underlying file data. Hard links generally cannot cross filesystem boundaries, and ordinary users cannot create hard links to directories.

## 10. Disk images and block devices

A disk image is a file that represents disk contents or a virtual disk. It can be connected to a loop device and treated like a block device for filesystem operations.

The session demonstrated a 5 GB `.img` file in the virtual machine, followed by filesystem and mount operations.

Important distinction:

- Creating an empty image file is different from copying a real block device.
- `dd` can perform raw copies. Reversing `if` and `of`, or selecting the wrong device, can overwrite important data.
- `fdisk -l` lists partition tables and disk information; it does not itself create a filesystem.

## 11. Filesystem creation and repair

- `mkfs` creates a filesystem on a target device or image.
- `fsck` checks and may repair a filesystem.

The target must be identified carefully. Filesystem creation normally destroys existing filesystem structures. Filesystem checks/repairs should be performed under the appropriate unmounted or maintenance conditions for that filesystem.

## 12. Mounting and unmounting

Mounting attaches a filesystem to a directory called a mount point. A loop mount lets a regular image file be presented as a block device.

The workshop used `/mnt/vdisk` as an example mount point:

```bash
mount -o loop 5gbdisk.img /mnt/vdisk
```

The filesystem is detached with `umount`. Unmount before running many filesystem maintenance operations or disconnecting removable storage.

Removable media are commonly mounted under `/media` by desktop environments.

## 13. Reserved blocks and `tune2fs`

Ext2/ext3/ext4 filesystems commonly reserve a percentage of blocks for privileged processes. A traditional default is 5%, although the configured value varies by filesystem and system.

The reservation can help privileged system services continue operating when ordinary users fill the filesystem. The workshop demonstrated inspecting/changing this setting with `tune2fs`.

Setting the reserved percentage to zero may provide more capacity to ordinary users but removes this safety margin. It should not be done casually, especially on a system/root filesystem.

`lost+found` is commonly created on ext-family filesystems. Filesystem recovery tools can place recovered objects there.

## 14. Disk usage and device identification

- `df` reports filesystem-level space and inode usage.
- `du` estimates space used by files and directories.
- `blkid` displays filesystem UUIDs and type information for block devices.
- `lsof` lists open files and the processes using them.

## 15. Linux boot initialization: init and systemd

The workshop question was: “Which is the first file that runs when the OS boots?”

The traditional answer discussed was `/sbin/init`. On many modern Linux distributions, `/sbin/init` is a symbolic link to `systemd`.

The simplified sequence is:

1. Firmware starts the bootloader.
2. The bootloader loads the Linux kernel and initramfs.
3. The kernel initializes hardware and core subsystems.
4. The kernel starts the first user-space process, conventionally PID 1.
5. On a systemd-based distribution, PID 1 is `systemd`; `/sbin/init` commonly points to it.

The name `init` remains common in documentation and compatibility conventions. It is important to distinguish the traditional init interface/name from the actual implementation used by a particular distribution.

## 16. Hardware inspection

The final command exploration included tools for inspecting:

- PCI devices (`lspci`)
- USB devices (`lsusb`)
- Memory ranges (`lsmem`)
- Overall hardware inventory (`lshw`, `hwinfo`)
- DMI/SMBIOS information (`dmidecode`)
- SCSI devices (`lsscsi`)
- Storage health information (`smartctl`)

`dmidecode` reads Desktop Management Interface / SMBIOS information supplied by firmware. `smartctl` reads SMART diagnostics from supported storage devices.

## 17. Process and job management

A process is a running program instance. The workshop used `ps` to inspect processes and `top`/`htop` for live monitoring.

Shell jobs are processes started and managed by the current shell. `jobs` lists these jobs; `fg` brings a job to the foreground; `bg` resumes a suspended job in the background.

- `kill PID` sends a signal to a process identified by PID; the default signal is usually SIGTERM.
- `killall name` sends a signal to processes matching a name.
- `top` is a common interactive process monitor.
- `htop` is an enhanced interactive process monitor when installed.

## 18. Linux adoption and the instructor's discussion

The instructor discussed the growth of Linux adoption, including examples involving China and government use in Kerala, India. The discussion highlighted reasons organizations may choose Linux:

- Open-source availability and transparency.
- Control over the operating system.
- Customization and flexibility.
- Reduced dependency on proprietary vendors.
- Cost considerations.
- Maintainability and the ability to adapt systems to local requirements.

These were workshop discussion themes; adoption reasons differ across organizations and deployments.

## 19. Industry experience

After lunch, the instructor shared experience from his work in the Linux field and introduced Digimat / Digimat AI, identifying himself as its founder.

Website shared during the session: http://digitmat.in/digitmat-ai

## 20. Safety mindset

The instructor's central practical message was:

> “Linux is a slave and you are the master. Think before you press Enter.”

A command executed with elevated privileges can cause serious damage if the target or options are wrong. Verify paths, device names, mount points, and command effects before executing administrative operations.
