# 🧪 Day 05 — Practical Exercises

These exercises are based on the topics and commands present in the workshop notes. They are intended for a controlled Linux lab environment.

## Exercise 1 — Observe a File Continuously

1. Create or identify a file named `big.tar.xz`.
2. Run:

   ```bash
   watch ls -lh big.tar.xz
   ```

3. Observe how the output refreshes.
4. Stop the watch using `Ctrl + C`.

## Exercise 2 — Inspect Disk and Memory Usage

Run:

```bash
df -h
free -h
free -k
free -m
free -g
vmstat
```

Observe the difference in displayed units and identify the memory and swap information.

## Exercise 3 — Inspect Kernel Memory and I/O

Run:

```bash
sudo slabtop
iotop
iostat
```

Observe the information reported by each tool. Some tools may need to be installed separately and may require elevated privileges.

## Exercise 4 — Inspect Storage Configuration

Run:

```bash
lsblk
blkid
cat /etc/fstab
swapon --show
```

Identify disks, partitions, filesystem identifiers, configured mount entries, and active swap areas.

**Do not modify `/etc/fstab`, create swap on a disk partition, or run the recorded `dd` command as part of this exercise.** The raw workshop command is retained in `Commands.md` for historical accuracy, with a warning.

## Exercise 5 — Synchronize a Backup Directory

In a lab environment, prepare source and destination directories and test:

```bash
rsync -av /home/linux/backup/ /backup/
du -hs *
```

Check that the expected files are present in the destination. Confirm the source and destination paths before running the command.

## Exercise 6 — Explore Shell Configuration Files

Inspect the following files:

```text
/etc/environment
/etc/profile
/etc/bashrc
~/.bash_profile
~/.bashrc
~/.bash_logout
```

Identify which are system-wide and which are user-specific. Do not overwrite existing configuration.

## Exercise 7 — Explore One-Time Job Scheduling

Check the service:

```bash
systemctl status atd
```

Explore the command help and job-listing tools:

```bash
at --help
atq
```

If the lab instructor permits, schedule a harmless one-time command with `at`, inspect the queue, and remove the job with `atrm JOB_ID` before it runs.

## Exercise 8 — Read Cron Schedules

Open the crontab editor:

```bash
crontab -e
```

Review the examples in `Commands.md`. Identify the minute, hour, day-of-month, month, and day-of-week fields. Do not install a recurring job unless its timing and command are understood.

## Exercise 9 — Trace System Calls

Run:

```bash
strace ls
strace -e trace=file ls
```

Compare the output. If permitted in the lab, attach to a known test process using:

```bash
strace -p PID
```

Stop tracing with `Ctrl + C`.

## Exercise 10 — Inspect Network Information

Run:

```bash
nmcli
nmtui
cat /etc/services | less
netstat
```

Explore the available network configuration and service-reference information.

## Exercise 11 — Authorized Local Network Scan

On the local machine:

```bash
nmap -sT localhost
```

Observe the reported TCP ports. Do not scan remote machines or networks without permission.

## Exercise 12 — Trace a Network Route

Run:

```bash
traceroute ps.bitsathy.ac.in
```

Observe the hops reported toward the destination. Results may vary depending on network configuration and filtering.

## Exercise 13 — Inspect Firewall Rules Safely

List the current rules:

```bash
iptables -L
```

Do not run `iptables -F` on a live system as a routine exercise. Flushing firewall rules can remove active security protections.

## Final Reflection

After completing the exercises, review:

- Which commands report disk usage and which report memory usage?
- What is the role of swap?
- How does `rsync` help with backups?
- How do `at`, `batch`, and `cron` differ?
- What information can `strace` reveal?
- How do `nmcli` and `nmtui` differ?
- Why should network scans and firewall changes be performed carefully?
