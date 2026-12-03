# Personal Home NAS Capstone Project
# NAS-Home-Setup-Nurafiq-Capestone-Project

A beginner-friendly, documented build of a home file server using a **Raspberry Pi 5**, **OpenMediaVault**, a **MAIWO dual-bay USB 3.0 SATA enclosure**, and a **Seagate IronWolf 2 TB HDD**.

This repository is intended as a practical reference for people learning how to build a small home NAS. It explains the design in plain language, includes conceptual diagrams, and records what is planned versus what has actually been tested.

> **Project status:** Planning and hardware selection documented. Installation and validation are not yet marked complete. Treat uncompleted steps as a learning plan, not a proven installation recipe.

## Start here if you are new to NAS

A **NAS (Network Attached Storage)** is a small computer that shares files with authorised devices over your home network. Think of it as a shared storage cabinet that your laptop and phone can access without plugging the hard drive into each device.

Read the [Beginner's Guide](docs/07-beginners-guide.md) first for simple explanations of NAS, DAS, RAID, SMB, filesystems and backups.

## How the system fits together

![Planned Raspberry Pi NAS architecture](docs/images/nas-architecture.svg)

### Physical connections

![Physical connections between HDD, enclosure, Pi and router](docs/images/physical-connections.svg)

The HDD sits inside the MAIWO enclosure. The enclosure connects to the Pi over USB. The Pi connects to the home router over Ethernet. The Pi and enclosure require their own appropriate power supplies.

### How file sharing works

![How a client accesses files on the NAS](docs/images/file-sharing-flow.svg)

A laptop or phone requests a shared folder through the router. The Raspberry Pi checks access permissions and reads or writes the data on the HDD.

## Hardware

| Component | Selected configuration | Role | Status |
|---|---|---|---|
| Single-board computer | Raspberry Pi 5, 4 GB RAM | NAS host | Owned |
| Primary storage | Seagate IronWolf, 2 TB, 3.5-inch SATA HDD | Main data disk | Selected |
| HDD enclosure | MAIWO dual-bay USB 3.0 SATA docking station | USB-to-SATA enclosure | Selected; exact SKU to verify |
| Boot storage | microSD card | Raspberry Pi OS | Owned / verify capacity and health |
| Network | Ethernet to home router | Local network access | Planned |
| NAS management | OpenMediaVault | Storage and service management | Planned |

## Target software

- Raspberry Pi OS Lite 64-bit on the Pi's microSD card.
- OpenMediaVault (OMV) for NAS administration.
- EXT4 filesystem for the data disk, managed through OMV.
- SMB/CIFS for Windows and other local-network file sharing.
- Immich is a possible later phase for photo/video management.
- Tailscale or another VPN is a possible later phase for secure remote access.

Software versions must be checked against official installation documentation at the time of installation. Verify OS and OMV compatibility before running any installation script.

## RAID and data safety

The MAIWO product listing supplied for this project describes RAID 0, RAID 1, LARGE and NORMAL modes. The initial one-disk setup is planned for NORMAL mode, subject to confirming the switch labels and exact enclosure manual.

![Conceptual backup strategy](docs/images/backup-3-2-1.svg)

**RAID is not a backup.** A separate backup copy is still needed to protect against accidental deletion, malware, theft or enclosure failure. Do not change RAID modes with data on the disks.

## Documentation

| Document | Description |
|---|---|
| [Beginner's guide](docs/07-beginners-guide.md) | Plain-language explanations and visual walkthrough |
| [Project overview](docs/01-project-overview.md) | Goals, scope, constraints, success criteria |
| [Hardware inventory](docs/02-hardware-inventory.md) | Selected components and verification checklist |
| [MAIWO enclosure](docs/03-maiwo-k3527.md) | Enclosure modes, switch settings, cautions |
| [Architecture and data flow](docs/04-architecture.md) | NAS/DAS distinction and connection design |
| [Implementation journal](docs/05-implementation-journal.md) | Step-by-step build record and test evidence |
| [Backup and security](docs/06-backup-security.md) | Backup, access control and remote-access principles |

## Build phases

- [ ] Phase 0 – Verify hardware model, power, cables and current OS
- [ ] Phase 1 – Prepare Raspberry Pi OS Lite and SSH
- [ ] Phase 2 – Install and verify OpenMediaVault
- [ ] Phase 3 – Identify the IronWolf disk safely
- [ ] Phase 4 – Create and mount the data filesystem through OMV
- [ ] Phase 5 – Configure users, shared folders and SMB
- [ ] Phase 6 – Test Windows and iPhone access
- [ ] Phase 7 – Configure independent backup
- [ ] Phase 8 – Evaluate Immich and secure remote access

A phase is only marked complete after the actual configuration and test result have been recorded.

## Safety principles

- Identify disks by model, capacity, serial number and persistent ID; never assume a device name such as /dev/sda is the data HDD.
- Formatting, partitioning and changing enclosure RAID modes can destroy data.
- RAID is not a backup. Maintain a separate copy of important data.
- Do not expose SMB or the OMV administration interface directly to the public internet.
- Redact passwords, tokens, public IPs, serial numbers and private family information from public evidence.
- Diagrams in this repository are conceptual illustrations, not photographs of the actual hardware.

## Official references

- [Raspberry Pi documentation](https://www.raspberrypi.com/documentation/)
- [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
- [OpenMediaVault documentation](https://docs.openmediavault.org/)
- [OpenMediaVault installation script](https://github.com/OpenMediaVault-Plugin-Developers/installScript)
- [GitHub Markdown image documentation](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#images)

## Contributing a build report

If you use this guide, record your exact Pi model, enclosure SKU, HDD model, OS release and OMV version. Hardware revisions and software compatibility can differ. Share corrections or improvements through an issue or pull request, and never publish passwords, serial numbers or private files.
