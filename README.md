# Nurafiq-NAS-Home-Setup-Personal-Capestone-Project

Creating a NAS mini project for the Nurafiq-Ika house.

## Planned hardware

- Raspberry Pi with 4 GB RAM, a suitable power supply, and wired Ethernet.
- Seagate IronWolf or Exos 2 TB 3.5-inch SATA hard drive.
- MAIWO dual-bay SATA-to-USB enclosure with its own power supply.
- A microSD card for the operating system.

Check the exact Pi, drive, and enclosure specifications before buying: verify
USB 3 support, 3.5-inch drive compatibility, power requirements, and the
enclosure's supported disk modes. Active cooling is recommended for the Pi.
One 2 TB drive provides about 1.82 TiB before filesystem overhead.

## Single-drive setup

These steps use Raspberry Pi OS Lite and Samba for file sharing. They assume a
new, empty HDD and a local home network. Commands run on the Pi unless noted.

### 1. Install Raspberry Pi OS

1. Use Raspberry Pi Imager on another computer to install Raspberry Pi OS Lite
   on the microSD card. Choose a version compatible with your Pi model.
2. In the Imager settings, set a hostname, username, and password. Enable SSH
   if you want to administer the Pi remotely.
3. Boot the Pi, connect it to the router using Ethernet, and sign in locally or
   through SSH.
4. Update the system:

   ```sh
   sudo apt update
   sudo apt full-upgrade
   sudo reboot
   ```

### 2. Connect and identify the HDD

1. With the enclosure powered off, install the HDD. Set the enclosure to a
   single-disk or independent-disk mode according to its manual. RAID mode
   changes may erase existing data; do not experiment with modes after storing
   files.
2. Connect the enclosure's power supply and USB cable, then turn it on.
3. List the disks and persistent device names:

   ```sh
   lsblk -o NAME,SIZE,MODEL,SERIAL,TRAN,FSTYPE,MOUNTPOINTS
   ls -l /dev/disk/by-id/
   ```

   Identify the 2 TB USB HDD and its matching whole-disk path in
   `/dev/disk/by-id/`. Do not select the microSD card or an existing partition.
   If the enclosure does not provide enough information to identify the disk
   confidently, stop and check its documentation before continuing.

### 3. Format and mount the HDD

**Warning: Partitioning and formatting erase data. Continue only after verifying
the target is the empty HDD, not the Pi's system disk or another storage device.**

1. Replace the placeholder below with the verified whole-disk path. Run
   `sudo fdisk "$DISK"`, create a new GPT partition table with `g`, create one
   partition using `n` and the default sizes, and write the changes with `w`.
   Quit without writing with `q` if anything looks wrong.

   ```sh
   DISK=/dev/disk/by-id/REPLACE_WITH_VERIFIED_DISK_ID
   sudo fdisk "$DISK"
   ```

2. Run `lsblk -f` and `ls -l /dev/disk/by-id/` again. Identify the **new
   partition**, typically the disk's by-id name ending in `-part1`. Replace
   the placeholder with its exact path, then create an ext4 filesystem:

   ```sh
   PARTITION=/dev/disk/by-id/REPLACE_WITH_VERIFIED_PARTITION_ID
   sudo mkfs.ext4 -L nas-data "$PARTITION"
   sudo blkid "$PARTITION"
   ```

3. Copy the filesystem's `UUID` value from `blkid`. Create the mount point and
   edit the mount configuration:

   ```sh
   sudo mkdir -p /srv/nas
   sudo nano /etc/fstab
   ```

   Add this line, replacing the placeholder with the UUID:

   ```fstab
   UUID=REPLACE_WITH_UUID  /srv/nas  ext4  defaults,nofail,x-systemd.device-timeout=10  0  2
   ```

4. Mount and verify the filesystem. Check that `findmnt` shows the HDD mounted
   at `/srv/nas` before proceeding; otherwise fix the configuration first.

   ```sh
   sudo systemctl daemon-reload
   sudo mount -a
   findmnt -M /srv/nas
   ```

5. Give your logged-in user ownership of the new filesystem's root:

   ```sh
   sudo chown "$USER:$(id -gn)" /srv/nas
   sudo chmod 770 /srv/nas
   ```

### 4. Set up a private Samba share

1. Install Samba and set a Samba password for your existing Linux user:

   ```sh
   sudo apt install samba
   sudo smbpasswd -a "$USER"
   ```

2. Edit the configuration with `sudo nano /etc/samba/smb.conf`. Add this section
   at the end, replacing `REPLACE_WITH_LINUX_USERNAME` with your Pi username
   (run `whoami` to check it):

   ```ini
   [nas]
   path = /srv/nas
   browseable = yes
   read only = no
   guest ok = no
   valid users = REPLACE_WITH_LINUX_USERNAME
   root preexec = /usr/bin/mountpoint -q /srv/nas
   root preexec close = yes
   ```

3. Check the configuration and restart Samba:

   ```sh
   testparm
   sudo systemctl restart smbd
   ```

4. From another device on the same network, open `\\<pi-ip-address>\nas` on
   Windows or `smb://<pi-ip-address>/nas` on macOS/Linux. Find the Pi's IP
   address with `hostname -I`. Sign in with the Linux username and the Samba
   password, then test creating and reading a file.

The `root preexec` check refuses new share connections if `/srv/nas` is not a
mount point. After a reboot or disk problem, also check `findmnt -M /srv/nas`
before writing and confirm that the correct HDD is mounted.

## RAID, backups, and maintenance

- A single HDD has no redundancy. If you add a second disk and choose the
  enclosure's RAID 1 mode, both disks are mirrored and usable capacity is
  approximately that of one disk. Follow the exact enclosure manual for
  compatible disks, setup, failure alerts, and rebuilds. Configuring or
  changing RAID modes can destroy existing data.
- RAID is not a backup. Keep separate backups of important files, preferably
  including an off-site copy, and periodically test that files can be restored.
- Check disk health regularly. `smartmontools` can read SMART data only if the
  enclosure's USB bridge and chosen mode pass it through; consult the enclosure
  documentation. Monitor free space with `df -h /srv/nas`.
- Keep the Pi updated, use strong passwords, and shut it down cleanly before
  disconnecting storage. A UPS can reduce disruption from power failures.
- Keep Samba on the trusted local network. For remote access, use a VPN rather
  than exposing Samba directly to the internet.
