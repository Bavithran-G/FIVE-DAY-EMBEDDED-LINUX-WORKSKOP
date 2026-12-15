# Day 01 — Practical Exercises and Installation

## A. GuruOS in Oracle VM VirtualBox

The participant described the following practical sequence:

1. Open Oracle VM VirtualBox.
2. Start the virtual machine configured with the GuruOS ISO.
3. The ISO boots into a live Linux environment displayed in a small virtual-machine window.
4. Adjust the virtual-machine display ratio/resolution.
5. Press `Ctrl + Alt + T` to launch the terminal.
6. Run the installer command recalled from the session:

   ```bash
   sudo calamares
   ```

7. Follow the graphical installation wizard.
8. Configure location and keyboard.
9. Configure disk partitions.
10. Continue through user configuration, summary and installation.

**Command spelling:** The participant initially wrote “calameras” and later corrected it to `calamares`. Calamares is a graphical Linux distribution installer. The command is documented according to the participant's corrected recollection.

## B. Partitioning observed in the photographs

### Photograph 1 — VirtualBox virtual disk

The installation summary shows manual partitioning on `/dev/sda` (VirtualBox hard disk). The displayed plan includes:

| Partition label | Size shown | Filesystem / role |
|---|---:|---|
| BIOSGRUB | 100 MiB | Unformatted |
| OS-BOOT | 2.00 GiB | ext4, mounted at `/boot` |
| OS-LINUXSWAP | 8.00 GiB | swap |
| OS-ROOT | 49.90 GiB | ext4, mounted at `/` |

The photograph's summary also shows a GPT partition table and bootloader installation targeting `/dev/sda`.

### Photograph 2 — EVM25/128GB storage device

The second photograph shows a storage device labelled `EVM25/128GB`, with 119.24 GiB displayed, identified as `/dev/sda`.

| Partition label | Size shown | Filesystem / role |
|---|---:|---|
| BIOSGRUB | 100 MiB | Unformatted |
| OS-BOOT | 2.00 GiB | ext4, mounted at `/boot` |
| OS-LINUXSWAP | 4.00 GiB | swap |
| OS-ROOT | 113.14 GiB | ext4, mounted at `/` |

These are two separate photographed configurations. They should not be combined into one partition table.

> Caution: Partitioning can erase data. These photographs document the workshop's virtual/demonstration setup. Do not reproduce a partition plan on a physical disk without confirming the target disk and backing up important data.

## C. Terminal practice topics

The afternoon hands-on session included commands and concepts related to:

- `help`, `man`, `info`, `pinfo`
- `whatis`, `which`, `whereis`, `$PATH`
- `echo {a..z}`
- `whoami`, `id`
- `/etc/passwd` and `/etc/shadow`
- `df -h`
- `sudo bash`
- `unmkinitramfs`
- `passwd`
- `journalctl`
- USB mounting and unmounting
- Linux executable directories and permissions

The participant's notes do not preserve every command argument, terminal output or exact exercise order. Those details are intentionally not invented.

## D. Assignment

- Practise the commands and concepts covered on Day 01.
- Prepare for the next session on Linux Filesystem Hierarchy Standards.
