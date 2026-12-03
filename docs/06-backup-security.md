# 06 – Backup and Security Plan

## Backup strategy
The initial NAS has one 2 TB HDD. It is a single point of failure. Do not treat it as the only copy of family photos, videos, or documents.

1. Primary: Seagate IronWolf in the NAS.
2. Independent local backup: separate physical HDD, not another partition on the same disk.
3. Optional off-site copy: encrypted backup at a separate location or trusted cloud provider.
4. Restore test: periodically restore sample files and verify they open correctly.

RAID is not backup. Mirroring can improve availability after a disk failure but does not protect against deletion, corruption, malware, theft, or enclosure damage.

## Access control
- Create named user accounts; do not share the administrator account.
- Use strong, unique passwords.
- Disable guest access for private family shares.
- Grant only required permissions.
- Keep OMV administration separate from ordinary file-sharing accounts.
- Keep OS and packages updated.

## Network security
- Keep SMB and OMV administration on trusted home LAN.
- Do not forward SMB (TCP 445) to the public internet.
- Do not expose OMV administration directly to the internet.
- For remote access, evaluate a VPN such as Tailscale or WireGuard.
- Enable MFA where supported.

## Disk health and power
- Test SMART access; USB bridges may limit passthrough.
- Monitor disk temperature and free space.
- Consider a UPS.
- Shut down Pi and enclosure cleanly before disconnecting storage.
- Maintain adequate ventilation.

## Data handling
Before publishing screenshots/logs, redact passwords, tokens, public IP addresses, private file names, device serial numbers, and family information.