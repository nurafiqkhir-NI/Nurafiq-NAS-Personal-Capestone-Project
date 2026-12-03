# 04 – System Architecture

## NAS versus DAS
**DAS (Direct Attached Storage)** connects directly to a host computer, commonly through USB or SATA. The host manages the disk.

**NAS (Network Attached Storage)** provides storage services over a network to authorised clients.

In this project, the MAIWO enclosure is the direct-attached USB/SATA storage interface. The Raspberry Pi runs OpenMediaVault and SMB services, making the combined system a NAS.

![Planned Raspberry Pi NAS architecture](images/nas-architecture.svg)

## Data path
1. Windows or mobile client connects to the home router.
2. Raspberry Pi 5 connects to the router using Ethernet.
3. OpenMediaVault manages the storage and SMB shares.
4. MAIWO enclosure connects to Pi through USB 3.0.
5. Seagate IronWolf HDD stores the data.

## Software layers
| Layer | Component | Responsibility |
|---|---|---|
| Host | Raspberry Pi 5 | Runs NAS OS |
| OS | Raspberry Pi OS Lite / supported Debian base | Linux foundation |
| NAS management | OpenMediaVault | Disk, filesystem, users, shares |
| Filesystem | EXT4 (planned) | Data storage |
| File protocol | SMB/CIFS (planned) | Network file sharing |
| Media app | Immich (future evaluation) | Photo/video library |
| Remote access | VPN such as Tailscale (future evaluation) | Secure remote connectivity |

## Security boundary
Initial acceptance is LAN-only. Do not expose SMB (TCP 445) or OMV administration directly to the public internet. Evaluate VPN-based remote access later.