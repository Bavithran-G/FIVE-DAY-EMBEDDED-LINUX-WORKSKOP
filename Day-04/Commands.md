# Day 04 — Command Reference

Replace placeholders such as `<service>` and `<username>` with real values. Commands marked administrator may require `sudo` or a root shell.

## 1. Process and service inspection

```bash
ps -ef | less
systemctl
systemctl list-units
systemctl list-unit-files
systemctl get-default
```

`list-units` lists units currently known/loaded; `list-unit-files` lists installed unit files and their enablement state.

## 2. Service management

```bash
sudo systemctl status apache2
sudo systemctl start apache2
sudo systemctl stop apache2
sudo systemctl restart apache2
sudo systemctl reload apache2
sudo systemctl enable apache2
sudo systemctl disable apache2
sudo systemctl enable --now apache2
systemctl is-active apache2
systemctl is-enabled apache2
```

`reload` works only if the service supports it. The raw notes included “is-running” and “is-acting”; the standard systemd queries are `is-active` and `is-enabled`.

For older System V-style service management on systems that support it:

```bash
sudo service apache2 status
sudo service apache2 start
sudo service apache2 stop
sudo service apache2 restart
```

## 3. Logs

```bash
journalctl
journalctl -b
journalctl -u apache2
journalctl -xe
journalctl -f
```

`-b` shows the current boot; `-u` filters by unit; `-xe` shows recent messages with explanatory context; `-f` follows new entries. The raw note `journalctlq` appears to be a transcription error; `journalctl` is the command.

## 4. System V runlevel directories

```bash
ls -l /etc/rc0.d/
ls -l /etc/rc1.d/
ls -l /etc/rc2.d/
ls -l /etc/rc3.d/
ls -l /etc/rc4.d/
ls -l /etc/rc5.d/
```

`S` and `K` prefixes in traditional runlevel link names indicate start and stop actions.

## 5. Shared directory, ownership, and permissions

```bash
sudo mkdir -p /opt/project
sudo groupadd projectteam
sudo chown root:projectteam /opt/project
sudo chmod 2770 /opt/project
sudo usermod -aG projectteam <username>
```

`2770` gives owner and group full access, denies access to others, and sets the setgid bit on the directory. Users may need to log out and back in for supplementary group membership to take effect.

```bash
sudo chown new_owner:new_group file_or_directory
sudo chgrp new_group file_or_directory
chmod 750 directory_name
chmod 640 file_name
```

## 6. ACL

```bash
getfacl explorer.txt
setfacl -m u:bavi:rw explorer.txt
getfacl /opt/project
setfacl -m g:projectteam:rwx /opt/project
setfacl -x u:bavi explorer.txt
setfacl -d -m g:projectteam:rwx /opt/project
```

The final command sets a default ACL for new items created inside the directory.

## 7. File creation and links

```bash
touch file{1..11}
ln original.txt hardlink.txt
ln -s original.txt softlink.txt
ls -il
diff file1 file2
diff -y file1 file2
```

`diff -y` displays a side-by-side comparison.

## 8. Libraries and kernel version

```bash
cd /lib32
which ls
which systemd
ldd /usr/bin/systemd
uname -r
cd /lib/modules
```

`which` locates a command using `PATH`. `ldd` displays shared-library dependencies for a dynamically linked executable; use it only on trusted executables. `/lib32` may not exist on every distribution or architecture.

Inspect the kernel image:

```bash
cd /boot
strings vmlinuz
```

`strings` extracts printable text sequences. `cat vmlinuz` is not a meaningful way to inspect a kernel image because it is binary data.

## 9. Kernel modules

```bash
cd /lib/modules/$(uname -r)
find . -name "*.ko"
find . -name "*.ko" | wc -l
lsmod | less
modinfo <module_name>
sudo modprobe <module_name>
sudo modprobe -r <module_name>
sudo insmod /path/to/module.ko
sudo rmmod <module_name>
sudo depmod -a
lspci
lspci -n
sudo dmesg | less
```

`insmod` and `rmmod` are lower-level operations. Prefer `modprobe` for routine module management.

Workshop example:

```bash
sudo depmod -a 5.15.0-191-generic
```

Use the version actually installed on the machine; do not copy this example version blindly.

## 10. Disk usage and backup directory

```bash
du -hs *
mkdir -p backup
```

The raw note `du -hs * cd` appears to combine separate commands. `du -hs *` summarizes the size of each item in the current directory.

## 11. Find files by size

The workshop recorded:

```bash
find . -size 0 -exec rm -f {} \\\;
```

**Danger:** This deletes matching zero-byte entries under the current directory. Preview before deleting:

```bash
find . -size 0 -print
```

Only after checking the results should deletion be considered.

## 12. Create test files and copy files

```bash
touch notes{1..9}
```

The workshop recorded a loop to create copies of a PDF:

```bash
for i in {2..100}; do
    cp document1.pdf "document$i.pdf"
done
```

The raw note piped the loop to `xsel --clipboard`; that is not necessary for copying files and has been omitted from the clean example.

## 13. tar archives

```bash
tar -cvf documents.tar file1 file2
tar -cvf big.tar bigfile1.img bigfile2.img
tar -tvf documents.tar
tar -xvf documents.tar
```

Options: `c` create, `v` verbose, `f` archive filename, `t` list, `x` extract. The raw note `tar -cvf documents.tar` was incomplete because it did not specify input files.

Compressed tar archives:

```bash
tar -czvf documents.tar.gz directory/
tar -cjvf documents.tar.bz2 directory/
tar -cJvf documents.tar.xz directory/
```

## 14. ZIP and compression tools

```bash
zip -r big.zip directory/
unzip big.zip
gzip file
gunzip file.gz
bzip2 file
bunzip2 file.bz2
xz file
unxz file.xz
```

The raw note `zip big.zip tar.zip` would place `tar.zip` inside `big.zip`; use `zip -r big.zip directory/` when archiving a directory.

## 15. rsync

```bash
rsync -av source/ destination/
rsync -av source/ username@host:/path/to/backup/
```

Check source and destination paths carefully. A trailing slash changes how directory contents are copied.
