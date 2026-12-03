# 01 – Project Overview

## Purpose
Build a self-managed home Network Attached Storage (NAS) system for household files and family media, while documenting the engineering work as a portfolio and learning journal.

## Objectives
- Turn a Raspberry Pi 5 (4 GB) into a home NAS host.
- Use OpenMediaVault (OMV) for storage and service administration.
- Connect a Seagate IronWolf 2 TB SATA HDD through the MAIWO dual-bay USB enclosure.
- Provide authenticated SMB access on the trusted home LAN.
- Establish independent backup and test restoration.
- Evaluate photo management and secure remote access as later enhancements.

## Scope
**Initial:** OS preparation, SSH, OMV, disk identification, filesystem setup, users, shared folders, SMB, Windows client validation.

**Future:** iPhone photo backup, Immich evaluation, SMART monitoring, independent backup drive, VPN remote access.

## Constraints
- Raspberry Pi 5 with 4 GB RAM.
- One 2 TB data HDD initially; no disk redundancy.
- MAIWO enclosure has selectable hardware modes; exact model/manual still to be verified.
- Do not assume the current OS release is compatible with a particular OMV major version; check official documentation before installation.

## Success criteria
1. OMV dashboard reachable on the LAN.
2. Correct IronWolf disk identified by model and capacity.
3. Data filesystem mounts after a controlled reboot.
4. Authenticated Windows client can create, read, rename, and delete a test file.
5. Disk health and free space can be checked.
6. Backup restoration is tested before important data relies on the NAS.

## Evidence
Capture actual photographs, screenshots, command output, and test results. Redact passwords, tokens, public IPs, serial numbers, and private family information.