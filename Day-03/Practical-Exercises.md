# Day 03 – Practical Exercises and Assignment

## Practical 1: Inspect account information

```bash
cat /etc/passwd
head /etc/passwd
tail /etc/passwd
less /etc/passwd
```

Observe the account records and compare the output of the different file-viewing tools.

## Practical 2: Create and manage a user

First ensure the primary group exists:

```bash
sudo groupadd developers
sudo useradd -c student -s /bin/bash -m -d /home/student -g developers student
sudo passwd student
```

Verify the account:

```bash
id student
getent passwd student
```

Remove the test account only when it is no longer needed:

```bash
sudo userdel -r student
```

## Practical 3: Group administration

```bash
sudo groupadd admin
sudo groupadd developers
getent group developers

# Rename a test group
sudo groupmod -n dev_team developers

# Delete only after confirming no user depends on it as primary group
sudo groupdel admin
```

Do not delete a group that is still assigned as a user's primary group.

## Practical 4: Redirection and file viewing

```bash
printf "Embedded Linux Workshop\n" > oldfile.txt
cat oldfile.txt > bavi.txt
head bavi.txt
tail bavi.txt
less bavi.txt
```

Observe that `>` replaces an existing destination file. Use `>>` when appending is intended.

## Practical 5: Create and inspect links

```bash
printf "Linux links practical\n" > original.txt
ln original.txt hardlink.txt
ln -s original.txt softlink.txt
ls -li original.txt hardlink.txt softlink.txt
```

Compare inode numbers for the original and hard link. The symbolic link has its own inode and points to the target path.

## Practical 6: Create and mount a 5 GiB image

> Perform this only in a disposable workshop VM with enough free disk space. The image consumes approximately 5 GiB.

Create an empty image:

```bash
dd if=/dev/zero of=5gbdisk.img bs=1M count=5120 status=progress
```

Create an ext4 filesystem inside the image:

```bash
mkfs.ext4 5gbdisk.img
```

Create a mount point and mount the image:

```bash
sudo mkdir -p /mnt/vdisk
sudo mount -o loop 5gbdisk.img /mnt/vdisk
df -h
```

Inspect the mounted filesystem:

```bash
ls -la /mnt/vdisk
df -h /mnt/vdisk
```

Unmount it:

```bash
sudo umount /mnt/vdisk
```

The original workshop notes recorded that the image was used as a virtual hard disk and mounted/unmounted. The above sequence is a reproducible safe example of a filesystem image mounted through a loop device; exact steps in the instructor's live demonstration may have differed.

## Practical 7: Inspect reserved blocks

For an ext-family filesystem associated with a loop device:

```bash
sudo tune2fs -l /dev/loop0
```

To change the reserved-block percentage:

```bash
sudo tune2fs -m 0 /dev/loop0
```

**Do not run this blindly.** Confirm which image is attached to which loop device first, and understand the consequences of removing the reserve. A 5% reserve is common on ext-family filesystems but is not universal.

## Practical 8: Inspect hardware and processes

```bash
lspci
lsusb
lsmem
lshw | less
lsscsi
ps aux
ps -ef | less
top
```

If available, inspect more hardware details:

```bash
sudo dmidecode
sudo smartctl -a /dev/sda
```

## Practical 9: Foreground and background jobs

Start a long-running command:

```bash
sleep 100
```

Press `Ctrl+Z` to suspend it. Then inspect and manage the job:

```bash
jobs
bg %1
jobs
fg %1
```

Terminate the foreground command with `Ctrl+C`, or use `kill` with the correct process ID when appropriate.

## Assignment: Automate user and group management for 100 users

### Requirements from the instructor

1. Create 100 user accounts.
2. Create groups.
3. Configure passwords.
4. Automate the user and group management process.

### Suggested implementation plan

1. Decide a consistent username pattern (for example, `student001` through `student100`).
2. Define the required groups before creating users.
3. Prepare a reviewed input list of usernames and group assignments.
4. Write a script that checks for existing users and groups before creating them.
5. Create users with the intended home directory and shell.
6. Assign each user to the correct primary and/or supplementary groups.
7. Configure passwords through a secure method approved by the administrator; do not hard-code plaintext passwords in a shared script or repository.
8. Log successful operations and failures.
9. Verify the result using `id`, `getent passwd`, and `getent group`.
10. Test the script on a small number of disposable accounts before running it for all 100 users.

### Verification examples

```bash
getent passwd student001
id student001
getent group developers
```

Count matching accounts only after choosing a naming pattern:

```bash
getent passwd | grep -E '^student[0-9]{3}:'
```

### Safety and cleanup

Use a disposable VM or test environment. Do not bulk-create or delete accounts on a production system without authorization. Keep a record of the accounts created so they can be reviewed and cleaned up safely.

## Safety checklist

Before any storage command:

- [ ] Confirm the target disk or loop device with `lsblk`, `blkid`, and/or `fdisk -l`.
- [ ] Confirm the image/device path is correct.
- [ ] Back up important data.
- [ ] Understand whether the command overwrites, formats, repairs, or changes filesystem metadata.
- [ ] Unmount filesystems when required.
- [ ] Never copy a command involving `/dev/sdX` without verifying the actual device.

Commands requiring particular care include `dd`, `fdisk`, `mkfs`, `fsck`, `tune2fs`, `mount`, and `umount`.
