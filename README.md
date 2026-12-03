# Personal Home NAS Capstone Project

A practical, documented build of a private family storage server using a **Raspberry Pi 5**, **OpenMediaVault**, a **MAIWO dual-bay USB 3.0 SATA docking station**, and a **Seagate IronWolf 2 TB HDD**.

The project combines two goals:

1. **Working system:** build and operate a reliable home NAS for shared files and family photo/video storage.
2. **Engineering portfolio:** document the architecture, decisions, installation, validation, troubleshooting, and lessons learned as the system develops.

> **Project status:** Planning and hardware selection documented. Installation and validation steps are not yet marked complete. This repository distinguishes planned configuration from tested results.

## System at a glance

![Planned Raspberry Pi NAS architecture](docs/images/nas-architecture.svg)

### Hardware

| Component | Selected configuration | Role | Status |
|---|---|---|---|
| Single-board computer | Raspberry Pi 5, 4 GB RAM | NAS host | Owned |
| Primary storage | Seagate IronWolf, 2 TB, 3.5-inch SATA HDD | Main data disk | Selected |
| HDD enclosure | MAIWO dual-bay USB 3.0 SATA docking station (listing identifies four RAID modes) | USB-to-SATA enclosure | Selected |
| Boot storage | microSD card | Raspberry Pi OS | Owned / verify capacity and health |
| Network | Ethernet to home router | Local network access | Planned |
| NAS management | OpenMediaVault | Storage and service management | Planned |

**Important:** The MAIWO product listing supplied for this project describes RAID 0, RAID 1, LARGE (spanned/JBOD-style), and NORMAL (independent disks). The initial one-disk setup will use **NORMAL mode (both switches OFF)**, subject to confirming the physical switch orientation and enclosure behaviour against its manual. Do not change RAID modes with data on the disks.

## Target software

- Raspberry Pi OS Lite 64-bit on the Pi's microSD card.
- OpenMediaVault (OMV) for NAS administration.
- EXT4 filesystem for the data disk, managed through OMV.
- SMB/CIFS for Windows and other local-network file sharing.
- Immich is a possible later phase for photo/video management.
- Tailscale or another VPN is a possible later phase for secure remote access.

Software versions must be checked against the official installation documentation at the time of installation. The intended path is a supported Debian release for the selected OMV major version; do not run an installation script until OS compatibility has been verified.

## Documentation

| Document | Description |
|---|---|
| [Project overview](docs/01-project-overview.md) | Goals, scope, constraints, and success criteria |
| [Hardware inventory](docs/02-hardware-inventory.md) | Selected components and verification checklist |
| [MAIWO K3527 enclosure](docs/03-maiwo-k3527.md) | Enclosure modes, switch settings, and cautions |
| [Architecture and data flow](docs/04-architecture.md) | NAS/DAS distinction and connection design |
| [Implementation journal](docs/05-implementation-journal.md) | Step-by-step build record and test evidence |
| [Backup and security plan](docs/06-backup-security.md) | Backup, access control, and remote-access principles |

## Build phases

- [ ] Phase 0 – Verify hardware model, power, cables, and current OS
- [ ] Phase 1 – Prepare Raspberry Pi OS Lite and SSH
- [ ] Phase 2 – Install and verify OpenMediaVault
- [ ] Phase 3 – Identify the IronWolf disk safely
- [ ] Phase 4 – Create and mount the data filesystem through OMV
- [ ] Phase 5 – Configure users, shared folders, and SMB
- [ ] Phase 6 – Test Windows and iPhone access
- [ ] Phase 7 – Configure independent backup
- [ ] Phase 8 – Evaluate Immich and secure remote access

A phase is only marked complete after the actual configuration and test result have been recorded.

## Repository structure

```text
.
├── README.md
└── docs/
    ├── images/
    │   ├── nas-architecture.svg
    │   └── maiwo-raid-modes.svg
    ├── 01-project-overview.md
    ├── 02-hardware-inventory.md
    ├── 03-maiwo-k3527.md
    ├── 04-architecture.md
    ├── 05-implementation-journal.md
    └── 06-backup-security.md
```

## Safety principles

- Never assume a Linux disk name such as `/dev/sda` refers to the data HDD. Identify the disk by model, capacity, serial number, and persistent ID before any destructive operation.
- Formatting, partitioning, and changing enclosure RAID modes can destroy data.
- RAID is not a backup. Maintain a separate copy of important data.
- Do not expose SMB or the OMV administration interface directly to the public internet.
- Record actual test results; do not document planned features as if they are already working.

## Official references

- [Raspberry Pi documentation](https://www.raspberrypi.com/documentation/)
- [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
- [OpenMediaVault documentation](https://docs.openmediavault.org/)
- [OpenMediaVault installation script](https://github.com/OpenMediaVault-Plugin-Developers/installScript)
- [GitHub Markdown image documentation](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#images)

## Project approach

This is a learning and personal-use project. Hardware details and results will be updated as components are inspected and tested. Screenshots, photographs, command output, and benchmark results should be added to the repository as evidence during each implementation phase.
