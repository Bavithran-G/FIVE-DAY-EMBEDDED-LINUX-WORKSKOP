# Day 04 — Practical Exercises

Run system-administration tasks inside a virtual machine or disposable test environment.

## Exercise 1 — Inspect processes and services

```bash
ps -ef | less
systemctl list-units --type=service
systemctl list-unit-files --type=service
systemctl get-default
```

Observe the difference between currently loaded/running service units and installed unit files.

## Exercise 2 — Manage a service

On a system where Apache is installed:

```bash
sudo systemctl status apache2
sudo systemctl start apache2
systemctl is-active apache2
sudo systemctl restart apache2
sudo systemctl stop apache2
```

If Apache is not installed, use another available service unit. Do not install or stop essential services just to complete the exercise.

## Exercise 3 — Enable or disable a service

```bash
sudo systemctl enable apache2
systemctl is-enabled apache2
sudo systemctl disable apache2
```

Understand that enabling controls automatic startup, while starting controls the current session.

## Exercise 4 — Inspect system logs

```bash
journalctl -b
journalctl -u apache2
journalctl -xe
```

Identify service startup, shutdown, and error messages.

## Exercise 5 — Create a shared project directory

```bash
sudo groupadd projectteam
sudo mkdir -p /opt/project
sudo chown root:projectteam /opt/project
sudo chmod 2770 /opt/project
sudo usermod -aG projectteam <username>
```

Log out and back in as the selected user, then test whether the user can create files in `/opt/project`.

## Exercise 6 — Practice ACLs

```bash
touch explorer.txt
sudo setfacl -m u:<username>:rw explorer.txt
getfacl explorer.txt
sudo setfacl -x u:<username> explorer.txt
```

Verify the named user's ACL entry and remove it after testing.

## Exercise 7 — Compare hard and symbolic links

```bash
echo "Linux workshop" > original.txt
ln original.txt hardlink.txt
ln -s original.txt softlink.txt
ls -il original.txt hardlink.txt softlink.txt
```

Compare inode numbers. Then remove the original filename and observe the difference between the hard link and symbolic link. Use only these test files.

## Exercise 8 — Inspect kernel and hardware information

```bash
uname -r
lspci
lspci -n
sudo dmesg | less
lsmod | less
modinfo <module_name>
```

Do not unload or remove a hardware driver on a working system merely for experimentation.

## Exercise 9 — Create and inspect an archive

```bash
mkdir backup-practice
touch backup-practice/notes{1..9}
tar -cvf backup.tar backup-practice
tar -tvf backup.tar
mkdir extracted
tar -xvf backup.tar -C extracted
tar -czvf backup.tar.gz backup-practice
```

## Exercise 10 — Synchronize a backup

```bash
mkdir -p backup-copy
rsync -av backup-practice/ backup-copy/
```

Compare the source and destination contents.

## Safety checklist

- Use a VM or test directory for practice.
- Inspect a service before stopping or disabling it.
- Do not unload modules required by the running system.
- Never experiment with `dd` against a real disk or partition.
- Preview `find` results before using `rm`.
- Check archive contents before extracting archives from untrusted sources.
- Verify `rsync` source and destination paths before running.
