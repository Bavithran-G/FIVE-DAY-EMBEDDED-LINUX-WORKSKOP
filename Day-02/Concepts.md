# Day 02 – Concepts

## 1. Linux file and directory permissions

Linux permissions control who can access a file or directory. Permissions are evaluated for three classes:

- **User (u):** the file or directory owner.
- **Group (g):** users who belong to the file's group.
- **Others (o):** everyone else.

There are three basic permission bits:

| Permission | Symbol | On a regular file | On a directory |
|---|---|---|---|
| Read | `r` | Read file contents | List directory entries/names |
| Write | `w` | Modify file contents | Create, delete, or rename entries (subject to other checks) |
| Execute | `x` | Execute the file as a program/script, if otherwise valid | Traverse/search the directory and access an item when its name is known and other permissions allow it |

### Why does a directory need execute permission?

A directory's execute bit means **search/traverse permission**. It allows a process to enter or pass through the directory and resolve names inside it. Without execute permission, a user may be unable to `cd` into the directory or access files through that path, even if the user has read permission to list its names.

A useful distinction:

- `r` on a directory: list its entries.
- `x` on a directory: traverse/search it.
- `w` on a directory: change its entries, normally in combination with `x`.

## 2. Symbolic and numeric permissions

Permissions can be represented using letters (`rwx`) or octal digits.

| Permission | Numeric value |
|---|---:|
| Read (`r`) | 4 |
| Write (`w`) | 2 |
| Execute (`x`) | 1 |
| No permission (`-`) | 0 |

Add the values for each class. For example, `rwxr-xr--` becomes `754`:

- Owner: `rwx` = 4 + 2 + 1 = 7
- Group: `r-x` = 4 + 0 + 1 = 5
- Others: `r--` = 4 + 0 + 0 = 4

A common permission display is `-rwxr-xr--` for a regular file. The first character identifies the file type; the remaining nine characters represent user, group, and others permissions.

## 3. Changing permissions with `chmod`

`chmod` changes a file or directory's permission bits. It supports numeric and symbolic forms. Examples are in [Commands](Commands.md).

## 4. Default permissions and `umask`

When a process creates a file or directory, the system starts from a base creation mode and removes permission bits specified by the process's `umask`.

Typical base modes are:

- Regular files: `666` (read/write for all classes; execute is not enabled by default).
- Directories: `777` (read/write/execute for all classes).

For example, a commonly used `umask` of `022` results in:

- New regular file: `644` (`rw-r--r--`)
- New directory: `755` (`rwxr-xr-x`)

The exact result depends on the requested creation mode and the active umask. A umask removes permissions; it does not directly grant them.

## 5. File management and terminal productivity

The session included file-management workflows and tools for recording or managing terminal work:

- **Asciinema:** records terminal sessions as replayable terminal activity. It is useful for documenting command-line demonstrations.
- **tmux:** a terminal multiplexer. It allows multiple terminal panes/windows and persistent terminal sessions within one terminal interface.

## 6. Kernel messages – `dmesg`

`dmesg` displays messages from the kernel's ring buffer. These messages can help inspect hardware detection, drivers, device initialization, and other kernel events. Access to some messages may be restricted depending on system configuration.

## 7. Filesystem hierarchy

Linux organizes files under a single directory tree rooted at `/`. Important locations discussed include:

| Path | Purpose |
|---|---|
| `/` | Root of the filesystem tree |
| `/bin` | Essential user commands (often merged into `/usr/bin` on modern distributions) |
| `/sbin` | System-administration commands (often merged into `/usr/sbin`) |
| `/etc` | System-wide configuration files |
| `/home` | Regular users' home directories |
| `/root` | Home directory of the root account |
| `/usr` | User-space applications, libraries, and shared data |
| `/var` | Variable data such as logs, caches, and spool files |
| `/tmp` | Temporary files |
| `/dev` | Device nodes |
| `/proc` | Process and kernel information exposed through a virtual filesystem |
| `/sys` | Device, driver, and kernel object information exposed through sysfs |

The exact contents and layout can vary by distribution. `/proc` and `/sys` are virtual interfaces provided by the running kernel; they are not ordinary collections of files stored like normal documents.

## 8. APT and DPKG

Debian-based Linux distributions commonly use two related package-management layers:

- **DPKG:** lower-level tool that installs, removes, and reports on local `.deb` packages. It does not resolve dependencies from repositories by itself.
- **APT:** higher-level package manager that works with repositories and handles dependency resolution while using DPKG to perform package operations.

## 9. Runlevels and non-graphical operation

Traditional SysV init systems use runlevels to represent system operating states. Common meanings are:

| Runlevel | Traditional meaning |
|---:|---|
| 0 | Halt / power off |
| 1 | Single-user or maintenance mode |
| 2 | Multi-user mode (distribution-dependent) |
| 3 | Multi-user text mode with networking (traditional convention) |
| 4 | Unused or locally defined (traditional convention) |
| 5 | Multi-user graphical mode (traditional convention) |
| 6 | Reboot |

Modern distributions using systemd generally use **targets** rather than classic runlevels. Compatibility mappings may exist, but exact behavior is distribution- and configuration-dependent. A system can operate without a graphical desktop by using a text-based target/console.

## 10. Users, groups, and privilege

Linux uses users and groups to control ownership and access. A user can belong to a primary group and additional supplementary groups. The session introduced the PUG (Permission–User–Group) relationship as a way to think about access control.

Important account files:

- `/etc/passwd`: account records such as username, UID, GID, home directory, and login shell. Password hashes are not normally stored here.
- `/etc/shadow`: protected password-hash and password-aging information.
- `/etc/group`: group definitions and membership lists.

### `adduser` and `useradd`

Both commands are used to create user accounts, but their behavior differs by distribution:

- `useradd` is the lower-level account-creation utility. Options are commonly required to specify the home directory, shell, and other defaults.
- `adduser` is often a friendlier interactive front end on Debian/Ubuntu-based systems. On other distributions it may be absent or behave differently.

### `su`, `sudo`, and `su -`

- `su`: switches to another user; without a username it normally attempts to switch to root. It generally starts a shell with much of the caller's environment retained.
- `su -`: starts a login shell for the target user and loads that user's login environment.
- `sudo`: runs an allowed command with another user's privileges (root by default), according to the system's sudo policy.

Use elevated privileges only when needed. Do not share passwords or run commands blindly with `sudo`.
