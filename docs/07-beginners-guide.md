# 07 – Beginner's Guide: Understanding Your Home NAS

This guide explains the project without assuming previous networking or Linux experience.

## 1. What is a NAS?

NAS means **Network Attached Storage**. Think of it as a small computer at home that keeps files in one place and lets approved devices access them through your home network.

Instead of plugging an external hard drive into every laptop, you connect to the NAS and use a shared folder.

![NAS compared with directly attached storage](images/nas-vs-das.svg)

**In this project:** the Raspberry Pi 5 is the small computer. The MAIWO enclosure connects the hard drive to the Pi. OpenMediaVault helps manage storage and shared folders.

## 2. What does each part do?

| Part | In everyday language |
|---|---|
| Raspberry Pi 5 | The small computer that stays on and runs the NAS services |
| Seagate IronWolf HDD | The large storage cabinet where files are kept |
| MAIWO enclosure | The holder and adapter that connects the SATA hard drive to USB |
| Router | The traffic controller for devices on your home network |
| OpenMediaVault (OMV) | The control panel used to manage disks, users and shared folders |
| SMB | A common way for computers to open folders shared over a network |
| EXT4 | A format Linux uses to organise files on a disk |

## 3. How do I connect the hardware?

![Physical NAS connections](images/physical-connections.svg)

The hard drive fits into the MAIWO enclosure. A USB cable connects the enclosure to the Raspberry Pi. The Pi connects to the router using Ethernet. Each device must use its own correct power supply.

**Important:** the diagram is conceptual. Check the labels on your actual power adapters and enclosure before connecting power.

## 4. How does a file reach my laptop?

![File sharing flow](images/file-sharing-flow.svg)

For example, when you open a shared folder from Windows:
1. Your laptop asks the home network for the shared folder.
2. The router passes the request to the Raspberry Pi.
3. SMB checks the connection and permissions.
4. The Pi reads the requested data from the hard drive.
5. The file is sent back to your laptop.

The NAS does not need a monitor, keyboard or mouse after setup. It can be managed over the network.

## 5. NAS versus DAS

**DAS** means Direct Attached Storage. An external USB hard drive connected directly to one computer is a common example.

**NAS** means Network Attached Storage. A NAS shares files with multiple authorised devices through a network.

The MAIWO enclosure by itself is not the NAS. It is the storage connection. The Raspberry Pi and its file-sharing software make the complete system act as a NAS.

## 6. What is RAID? Do I need it?

RAID is a way to combine multiple disks. Different modes behave differently. RAID is not a substitute for a separate backup.

- **RAID 0:** combines disk performance/capacity by splitting data across drives; one drive failure can lose the array.
- **RAID 1:** mirrors data across drives; normally requires at least two drives.
- **LARGE:** joins disk capacities into one larger logical space; it does not provide redundancy.
- **NORMAL:** treats each disk independently.

The MAIWO mode names and switch positions in this repository are based on the product listing supplied during planning. Confirm the exact model and physical switch orientation from the actual unit/manual before use. Never change modes with data on the disks.

## 7. How should I protect my files?

![Three-copy backup concept](images/backup-3-2-1.svg)

A simple rule is to keep three copies of important data, on at least two types of storage, with one copy away from home. You can start with the NAS plus a separate backup HDD, then consider an encrypted off-site copy.

A backup is not proven until you have restored a file and checked that it opens.

## 8. Beginner glossary

- **LAN:** your local home network.
- **Ethernet:** a wired network connection, often more stable than Wi-Fi.
- **USB 3.0:** a USB connection standard used to transfer data between the enclosure and Pi.
- **SATA:** the connection standard used by many internal hard drives.
- **Filesystem:** the method used to organise files and folders on a disk.
- **Mount:** make a disk or filesystem available for use by the operating system.
- **SSH:** a way to control the Pi remotely using a command-line terminal.
- **SMB share:** a folder made available to other devices over the network.
- **SMART:** drive health information reported by a supported hard drive.
- **VPN:** an encrypted connection that can provide safer remote access to a private network.

## 9. Safe learning order

1. Identify the exact hardware and power requirements.
2. Install and update the operating system.
3. Verify network and SSH access.
4. Check that the Pi detects the correct hard drive.
5. Install a compatible OMV version.
6. Create a filesystem only after confirming the correct disk and backing up any existing data.
7. Create a named user and a test shared folder.
8. Test access from a client device.
9. Set up an independent backup and test a restore.

**Destructive-operation warning:** partitioning, formatting, and changing enclosure RAID modes can erase data. Read each confirmation screen carefully and verify the disk model, capacity and identifier before proceeding.

## 10. Project status and contribution

This guide describes the intended design. It does not mean every phase has been installed or tested. See the [implementation journal](05-implementation-journal.md) for the current status. If you reproduce this build, record your exact hardware model, software versions, commands and test results. Your enclosure or OS version may differ from this project.
