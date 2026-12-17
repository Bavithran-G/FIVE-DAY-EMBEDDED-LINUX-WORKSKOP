# Day 03 – Linux Command Reference

This file consolidates the commands recorded during Day 03. Replace placeholders such as `<username>`, `<group_name>`, and `<device>` with actual values.

## 1. File viewing

```bash
cat /etc/passwd
head /etc/passwd
tail /etc/passwd
more /etc/passwd
less /etc/passwd
```

## 2. User management

```bash
# Create a user with comment, shell, home directory, and primary group
useradd -c student -s /bin/bash -m -d /home/student -g developers student

# Delete an account
userdel <username>

# Delete account and its home directory/mail spool
userdel -r <username>

# Set or change a user's password
passwd <username>

# Delete the password entry (security-sensitive)
passwd -d student

# Display password aging information
chage -l <username>
```

The `developers` group must exist before it is used as the primary group in the example.

## 3. Group management

```bash
groupadd admin
groupadd developers

# Rename a group
groupmod -n <new_group_name> <old_group_name>

# Delete a group (only when it is not in use as a primary group)
groupdel <group_name>
```

## 4. File types and links

```bash
ls -l

# Create a hard link
ln original.txt hardlink.txt

# Create a symbolic link
ln -s original.txt softlink.txt
```

## 5. Redirection

```bash
# Standard input
command < input.txt

# Standard output (overwrite)
command > output.txt

# Standard output (append)
command >> output.txt

# Standard error (overwrite)
command 2> error.txt

# Standard error (append)
command 2>> error.txt

# Workshop example
cat oldfile.txt > bavi.txt
```

## 6. Disk and filesystem inspection

```bash
df -h
df -i

du
du -h
du -hs

blkid
lsof

fdisk -l
fdisk -l /dev/sdb
```

`df -h` reports human-readable filesystem capacity and free space. `df -i` reports inode usage. `du -hs` summarizes the total size of the specified path; for example, `du -hs /home/student`.

## 7. Disk image creation and raw copying

### Safer example: create an empty 5 GiB image

```bash
dd if=/dev/zero of=5gbdisk.img bs=1M count=5120 status=progress
```

This creates a 5 GiB file filled with zeroes, assuming sufficient free space.

### Raw-note example: copy from a block device

```bash
dd if=/dev/sda4 of=5gbdisk.img bs=1G count=5
```

**WARNING:** This reads data from `/dev/sda4` into an image file. It is not the safe way to create a blank image. Check the source device and destination carefully; never reverse `if` and `of` accidentally.

## 8. Filesystem creation, checking, and mount operations

```bash
# Create an ext4 filesystem (DESTRUCTIVE to existing filesystem data)
mkfs.ext4 <device_or_image>

# Check/repair an ext4 filesystem; use suitable unmounted/maintenance conditions
fsck.ext4 <device_or_image>

# Create mount point
mkdir -p /mnt/vdisk

# Mount a disk image through a loop device
mount -o loop 5gbdisk.img /mnt/vdisk

# Unmount
umount /mnt/vdisk
```

The raw notes also recorded the generic forms `mkfs.*` and `fsck.*`; the exact filesystem-specific utility depends on the filesystem type.

## 9. Reserved blocks

```bash
# Inspect ext filesystem parameters
tune2fs -l /dev/loop0

# Set reserved-block percentage to zero
tune2fs -m 0 /dev/loop0
```

Use the correct filesystem device. Do not assume `/dev/loop0` is the intended target; verify the loop-device mapping first. Removing reserved blocks reduces the emergency reserve.

## 10. Boot and system information

```bash
uname
ls -l /sbin/init
```

`uname` displays system/kernel identity information. `uname -r` displays the kernel release.

## 11. Hardware inspection

```bash
lspci
lspci -v
lspci -vv | less

lsusb
lsmem

lshw
lshw | less

dmidecode
lsscsi
hwinfo

smartctl -a /dev/sda
```

Some commands may need to be installed or run with administrative privileges. For example, `sudo dmidecode` and `sudo smartctl -a /dev/sda`.

## 12. Process and job management

```bash
ps
ps auf
ps aux
ps -ef | less

jobs

vi hello.c
sleep 100

fg
bg
fg %2
bg %2

kill <PID>
killall <process_name>

top
htop
```

Use `Ctrl+Z` to suspend a foreground job in a shell that supports job control. `fg` and `bg` operate on shell jobs; `%2` means job number 2, not process ID 2.

## 13. Other command topics mentioned

APT and DPKG were listed in the notes as package-management topics, but the raw notes did not preserve exact commands from that part of the session. No specific commands are added here as if they were demonstrated.
