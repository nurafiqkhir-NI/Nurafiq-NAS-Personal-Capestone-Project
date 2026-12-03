# 04 – System Architecture

## 1. Big picture

In simple terms, this project turns a small Raspberry Pi computer into a shared file server. The hard drive stores the files; the Raspberry Pi makes those files available to authorised devices on the home network.

![Planned Raspberry Pi NAS architecture](images/nas-architecture.svg)

## 2. Physical connections

![Physical connection diagram](images/physical-connections.svg)

- The Seagate HDD is a SATA hard drive.
- The MAIWO enclosure holds the drive and provides a USB connection to the Pi.
- The Raspberry Pi 5 runs the NAS software.
- Ethernet connects the Pi to the home router.
- The enclosure and Pi use separate, correctly rated power supplies.

This is a conceptual connection diagram. Check the labels on the actual devices and adapters before powering them.

## 3. What happens when a user opens a file?

![File sharing flow](images/file-sharing-flow.svg)

1. A laptop or phone requests a shared folder.
2. The router carries the request across the home network.
3. The Raspberry Pi receives the request.
4. SMB handles file sharing and OMV is used to configure shares and permissions.
5. The Pi reads or writes data on the HDD and returns the result.

## 4. NAS versus DAS

![NAS versus DAS comparison](images/nas-vs-das.svg)

**DAS (Direct Attached Storage)** is storage connected directly to a computer, such as a USB external drive.

**NAS (Network Attached Storage)** is storage shared with authorised devices over a network.

The MAIWO enclosure alone is a direct-attached storage interface. The Raspberry Pi running file-sharing services turns the combined system into a NAS.

## 5. Software layers

| Layer | Component | Responsibility in plain language |
|---|---|---|
| Host | Raspberry Pi 5 | The small computer running the system |
| OS | Raspberry Pi OS Lite / supported Debian base | The operating system |
| NAS management | OpenMediaVault | Control panel for disks, users and shares |
| Filesystem | EXT4 (planned) | Organises files on the disk |
| File protocol | SMB/CIFS (planned) | Lets other devices access shared folders |
| Media app | Immich (future evaluation) | Optional photo/video library |
| Remote access | VPN such as Tailscale (future evaluation) | Optional secure remote connection |

## 6. Security boundary

Initial acceptance is LAN-only. Do not expose SMB (TCP 445) or OMV administration directly to the public internet. Evaluate VPN-based remote access later.

## 7. Current status

This architecture is the intended design, not proof that every service is installed. Refer to the implementation journal for verified results.
