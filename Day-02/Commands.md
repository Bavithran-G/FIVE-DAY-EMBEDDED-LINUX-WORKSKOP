# Day 02 – Command Reference

The examples below are standard Linux usage examples for the topics covered. They are intended for practice; exact options and output may differ across distributions.

## Permissions

```bash
# Display permissions, owner, and group
ls -l

# Display permissions in a human-readable recursive listing
ls -l directory_name

# Set owner=rwx, group=r-x, others=r--
chmod 754 file.txt

# Add execute/search permission for the owner
chmod u+x script.sh

# Remove write permission for others
chmod o-w file.txt

# Set permissions recursively (use carefully)
chmod -R 755 directory_name
```

## Inspect and change umask

```bash
# Display the current umask
umask

# Display the umask in symbolic form
umask -S

# Set umask for the current shell session
umask 022

# Check the resulting permissions of newly created objects
touch sample-file
mkdir sample-directory
ls -ld sample-file sample-directory
```

## File and directory management

```bash
pwd                     # print the current working directory
ls -la                  # list all entries, including hidden entries
cd /path/to/directory   # change directory
mkdir new_directory     # create a directory
touch new_file.txt      # create an empty file if it does not exist
cp source.txt copy.txt  # copy a file
mv old.txt new.txt      # move or rename a file
rm file.txt             # remove a file
rmdir empty_directory   # remove an empty directory
```

Be especially careful with recursive or force options such as `rm -r` and `rm -rf`.

## Terminal tools

```bash
# Start an Asciinema recording (if installed)
asciinema rec

# Finish the recording using the tool's exit/stop instruction
# Replay a local recording
asciinema play recording.cast

# Start a named tmux session
tmux new -s workshop

# List tmux sessions
tmux ls

# Reattach to a session
tmux attach -t workshop

# Detach from the current tmux session
# Press: Ctrl-b, then d
```

Asciinema versions and hosting workflows may differ. A recording file is commonly saved with the `.cast` extension.

## Kernel and system information

```bash
# Display kernel ring-buffer messages
dmesg

# Display recent kernel messages in human-readable time format (where supported)
dmesg -T

# Display filesystem disk usage
df -h

# Inspect process information exposed by procfs
ls /proc

# Inspect device/kernel information exposed by sysfs
ls /sys
```

## Package management (Debian/Ubuntu family)

```bash
# Refresh repository package indexes
sudo apt update

# Upgrade installed packages
sudo apt upgrade

# Install a package
sudo apt install package_name

# Remove a package
sudo apt remove package_name

# Show package details/status
apt show package_name
dpkg -l

# Install a local Debian package (dependencies may need separate handling)
sudo dpkg -i package_file.deb

# Ask APT to resolve/fix unmet dependencies after a dpkg operation
sudo apt --fix-broken install
```

## Users and groups

```bash
# Display the current user
whoami

# Display user and group IDs
id

# Display the current user's groups
groups

# View account and group records
cat /etc/passwd
cat /etc/group

# View protected shadow entries (normally requires elevated access)
sudo less /etc/shadow

# Create a user interactively on Debian/Ubuntu systems
sudo adduser newuser

# Create a user with a home directory using useradd
sudo useradd -m newuser

# Set or change the user's password
sudo passwd newuser

# Add an existing user to a supplementary group
sudo usermod -aG groupname newuser

# Switch user
su username

# Start a login shell as another user
su - username

# Run one administrative command
sudo command
```

**Important:** `usermod -aG` includes `-a` to append the group. Omitting `-a` while using `-G` can replace the supplementary group list. Account-management commands should be used carefully, especially on shared or production systems.

## Runlevel / systemd target inspection

```bash
# Show the default systemd target
systemctl get-default

# List available targets
systemctl list-units --type=target

# Switch to a text-based multi-user target (systemd)
sudo systemctl isolate multi-user.target

# Switch to a graphical target (if installed/configured)
sudo systemctl isolate graphical.target
```

Changing the active target can close graphical sessions. Use only on a system where you understand the impact. Traditional `init` runlevel commands may not apply to modern systemd systems.
