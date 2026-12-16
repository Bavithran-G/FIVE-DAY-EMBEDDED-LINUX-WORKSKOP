# Day 02 – Practical Exercises

## A. Concept checks

1. **Why do directories require execute (`x`) permission?**  
   The execute bit on a directory provides search/traverse permission. Without it, a user cannot traverse the directory path or access entries through that directory, even if the user can read the directory listing.

2. What is the difference between read, write, and execute permissions on a regular file and on a directory?
3. Explain the difference between user, group, and others.
4. Convert `rwxr-xr--` into octal notation. **Answer:** `754`.
5. What does `umask` do? Does it grant or remove permissions?
6. What is the difference between APT and DPKG?
7. What information is stored in `/etc/passwd`, `/etc/shadow`, and `/etc/group`?
8. Differentiate `su`, `su -`, and `sudo`.
9. What are `/proc` and `/sys` used for?
10. Why might a Linux system be operated without a graphical interface?

## B. Permission practice

Run these commands in a practice directory:

```bash
mkdir day2-practice
cd day2-practice
touch notes.txt
mkdir project
ls -ld notes.txt project
chmod 640 notes.txt
chmod 750 project
ls -ld notes.txt project
```

Record the permission strings shown by `ls -l` and `ls -ld`. Explain the access each class receives.

## C. Umask practice

```bash
umask
umask 027
touch private-notes.txt
mkdir private-folder
ls -ld private-notes.txt private-folder
```

Explain why the new file and directory may have different final permissions even though the same umask is active. Restore the previous umask value if you changed it in a shell you intend to keep using.

## D. System exploration

```bash
dmesg | tail -n 20
ls /proc | head
ls /sys | head
df -h
systemctl get-default
```

For each command, write one sentence describing the information it provides.

## E. User and group practice

Use a disposable virtual machine and an account you are authorized to administer. Do not experiment with account creation or privilege changes on a shared/production machine.

```bash
whoami
id
groups
```

If permitted in the VM, create a test user, set its password, inspect its account record, and test switching to it with `su - testuser`. Remove the test account only after confirming that no required data is stored in its home directory.

## F. Terminal productivity

1. Start an Asciinema recording and capture a short set of harmless commands.
2. Replay the recording.
3. Start a named `tmux` session.
4. Open more than one pane/window and practice detaching and reattaching.

## Revision checklist

- [ ] Explain directory execute permission.
- [ ] Convert symbolic permissions to octal and back.
- [ ] Change permissions with `chmod`.
- [ ] Explain and inspect `umask`.
- [ ] Describe Asciinema and `tmux`.
- [ ] Explain the purpose of `dmesg`, `/proc`, and `/sys`.
- [ ] Differentiate APT and DPKG.
- [ ] Explain traditional runlevels and modern systemd targets.
- [ ] Identify the purpose of the main account files.
- [ ] Differentiate `adduser`, `useradd`, `su`, `su -`, and `sudo`.
