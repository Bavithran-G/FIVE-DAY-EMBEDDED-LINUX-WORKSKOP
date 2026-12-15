# Day 01 — Linux Command Reference

This page consolidates commands recorded in the participant's Day 01 notes. Sample commands are provided for learning; unless specifically stated, they are not claimed to be the exact commands or outputs observed during the workshop.

## Help and documentation

```bash
help
man ls
info coreutils
pinfo ls
```

- `help`: Bash built-in command help.
- `man`: manual page viewer.
- `info`: GNU Info documentation viewer.
- `pinfo`: text-mode Info browser (may need to be installed).

## Command discovery and PATH

```bash
whatis ls
which ls
whereis ls
echo "$PATH"
```

`$PATH` contains directories searched by the shell when resolving executable command names.

## Shell expansion and output

```bash
echo {a..z}
echo "Linux workshop"
```

`{a..z}` is Bash brace expansion and produces the letters from `a` through `z`.

## User and identity information

```bash
whoami
id
cat /etc/passwd
sudo cat /etc/shadow
```

The notes recorded this pipeline:

```bash
cat /etc/passwd | wc
```

`wc` without options reports line, word and byte counts. A more direct equivalent for counting those values from a file is:

```bash
wc /etc/passwd
```

For a count of comma-separated fields in one line, a possible example is:

```bash
printf '%s\n' 'one,two,three,four' | awk -F',' '{print NF}'
```

This example is included as a reference only; the exact command demonstrated in class was not remembered.

## Privileged shell

```bash
sudo bash
```

Starts a Bash shell with elevated privileges when permitted. Use administrative shells carefully; prefer running only the required command with `sudo` when possible.

## Disk usage

```bash
df -h
```

Displays filesystem space usage in human-readable units.

## Initramfs extraction

```bash
sudo unmkinitramfs /boot/initrd.img-5.15.0-191-generic /home/linux
```

The image filename is version-specific. Check the actual file in `/boot` before using this command on another machine.

## Password management and system logs

```bash
passwd
journalctl
```

- `passwd`: change a user's password.
- `journalctl`: inspect systemd journal logs.

## USB storage

```bash
lsblk
lsblk -f
findmnt
mount
umount /mount/point
```

The last four commands are useful reference commands for identifying block devices, filesystems and mount points. The exact USB device and mount point used in the workshop were not captured in the notes. Never guess a device path; identify it first.

## Command mentioned but not fully remembered

The participant remembered a demonstration involving counting comma-separated items in a large command or text. The exact classroom command is unknown. The `awk -F',' '{print NF}'` example above is a general way to count comma-separated fields in a line, not a confirmed transcription of the instructor's command.
