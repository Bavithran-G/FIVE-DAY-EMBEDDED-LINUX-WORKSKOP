# Day 04 — Concepts

## 1. Efficient service management

Linux starts background processes to provide system and application services. Unnecessary services can consume CPU, memory, storage, and other resources. The instructor emphasized enabling only required services and starting services only when needed, where practical. Understand a service and its dependencies before stopping or disabling it.

A background service is commonly called a **daemon**. Examples include printing, networking, logging, and web-server services.

### CUPS

**CUPS** stands for **Common UNIX Printing System**. It provides printing services on Unix-like systems.

## 2. System V init and systemd

| System V init | systemd |
|---|---|
| Traditional init/service management system | Modern service and system manager |
| Uses runlevels | Uses targets |
| Common service command: `service` | Main management command: `systemctl` |
| Traditionally starts services through ordered scripts | Can start independent units in parallel while respecting dependencies |

System V init commonly follows a more sequential startup model. systemd can start independent services concurrently while observing declared dependencies and ordering requirements. This can make better use of modern hardware resources. Linux distributions have adopted different init systems over time; systemd became widely used in many modern distributions.

### System V runlevels and systemd targets

The workshop discussed this mapping. Exact mappings vary by distribution:

| System V runlevel | Common systemd target |
|---:|---|
| 0 | `poweroff.target` |
| 1 | `rescue.target` |
| 2 | `multi-user.target` (distribution-dependent) |
| 3 | `multi-user.target` |
| 4 | Usually unused/custom; no universal mapping |
| 5 | `graphical.target` |
| 6 | `reboot.target` |

Use `systemctl get-default` to inspect the default systemd target. A target is a collection/synchronization point for units, not exactly the same implementation as a traditional runlevel.

### System V runlevel directories

Directories such as `/etc/rc0.d/`, `/etc/rc1.d/`, and so on contain links used by the traditional System V startup mechanism. In their names, `S` indicates a start action and `K` indicates a kill/stop action.

### systemd unit files

systemd represents services and other managed resources as **units**. A service unit normally has a `.service` suffix.

- `/usr/lib/systemd/system/` or `/lib/systemd/system/`: vendor-provided unit files (distribution-dependent).
- `/etc/systemd/system/`: local administrator configuration, overrides, and enablement links.

A vendor unit may be stored elsewhere, while a symlink or override under `/etc/systemd/system/` controls local configuration and boot enablement. Do not assume every service's original unit file must physically be copied into `/etc`.

## 3. Emergency and rescue access

The instructor discussed recovery when the operating system does not boot normally: start into an emergency or rescue environment to diagnose and repair problems. systemd provides `rescue.target` and `emergency.target`, which have different levels of services and functionality.

## 4. Service management

`systemctl` is the main command-line tool for inspecting and managing systemd units. It can start, stop, restart, reload, enable, and disable services, and check whether they are active or enabled.

- `start` runs the service now.
- `enable` configures automatic startup during boot.
- `enable --now` does both.
- `reload` works only if the service supports reloading its configuration.

## 5. sudo authentication timeout

The workshop notes record a five-minute sudo credential timeout. The actual timeout is controlled by sudo configuration and can differ between systems. Inspect the system's sudoers configuration rather than assuming the value is always five minutes.

## 6. Shared project directory and ownership

A shared project directory can be created under `/opt` and assigned to a project group.

- `chown` changes user and/or group ownership.
- `chgrp` changes group ownership.
- `chmod` changes permission bits.
- `usermod -aG` adds a user to supplementary groups.

For a shared team directory, the setgid directory bit (`chmod g+s`) can make newly created files and subdirectories inherit the directory's group. ACLs can provide more specific access for named users and groups.

## 7. Access Control Lists (ACLs)

An ACL extends the traditional owner/group/others permission model and can grant permissions to additional named users or groups.

- `getfacl` displays ACL entries.
- `setfacl` modifies ACL entries.

Workshop example: `setfacl -m u:bavi:rw explorer.txt` grants user `bavi` read and write permissions on `explorer.txt`, subject to the ACL mask and filesystem support.

## 8. Hard links and symbolic links

| Hard link | Symbolic (soft) link |
|---|---|
| Created with `ln` | Created with `ln -s` |
| Refers to the same inode as the original | Stores a path to its target |
| Data remains accessible through another hard link if one filename is deleted | Can become dangling if its target is removed or moved |
| Normally cannot cross filesystem boundaries | Can point across filesystems and to directories |

`ls -il` displays inode numbers, helping demonstrate that hard links share an inode.

## 9. Libraries and kernel modules

The workshop introduced two kinds of Linux objects:

1. **Shared object libraries (`.so`)** — dynamically linked user-space libraries.
2. **Kernel modules (`.ko`)** — loadable components that extend kernel functionality, such as device drivers.

A `.dll` is the Windows term for a Dynamic Link Library; the closest common Linux concept is a shared object (`.so`).

Kernel modules are normally stored under `/lib/modules/<kernel-version>/`. Check the running kernel version using `uname -r`.

### NDISWrapper

NDISWrapper was introduced as an open-source Linux kernel component that historically allowed certain Windows NDIS network drivers to be used on Linux. It is a legacy compatibility approach, not a general recommendation for modern systems.

### Module metadata

`modules.alias` contains alias information used by module tools to match hardware/modalias identifiers to kernel modules. It is not a complete list of all driver information.

## 10. Kernel module management utilities

| Utility | Purpose |
|---|---|
| `lsmod` | Lists currently loaded kernel modules |
| `modinfo` | Displays information about a module |
| `modprobe` | Loads or removes modules while handling dependencies |
| `insmod` | Inserts a module file directly; does not automatically resolve dependencies |
| `rmmod` | Removes a loaded module |
| `depmod` | Generates module dependency and map information |

Use `modprobe` for normal module loading where possible because it handles dependencies. Removing a module that is in use can fail or disrupt hardware/services.

## 11. Hardware and kernel diagnostics

- `lspci` displays PCI devices.
- `lspci -n` displays numeric vendor/device identifiers.
- `dmesg` displays the kernel ring buffer, including hardware and driver messages.

## 12. Backup, archives, and compression

| Tool | Typical purpose |
|---|---|
| `tar` | Combines files/directories into an archive |
| `zip` / `unzip` | Creates and extracts ZIP archives |
| `gzip` / `gunzip` | Compresses/decompresses using gzip |
| `bzip2` / `bunzip2` | Compresses/decompresses using bzip2 |
| `xz` / `unxz` | Compresses/decompresses using xz |
| `rsync` | Efficiently synchronizes files and directories; often used for backups |

**Archive vs compression:** `tar` primarily packages files into one archive. Compression is a separate operation, though tar supports compressed archive options such as `-z` (gzip), `-j` (bzip2), and `-J` (xz).

## 13. Command safety

Commands such as `dd`, `rm`, `mv`, `chown`, `chmod`, `modprobe`, and `rmmod` can affect important data or system functionality. Confirm device names before using `dd`; preview `find` results before deleting; and do not disable services or unload modules without understanding their purpose. Back up important data before changing system files or kernel modules.
