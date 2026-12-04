# 06 – Backup and Security Plan

## 1. Why do I need a backup?

Your NAS hard drive is the main place where files are stored. If that one drive fails, the files may be lost. A backup is another independent copy that can be used to recover your data.

![Three-copy backup concept](images/backup-3-2-1.svg)

A useful target is the **3-2-1 approach**:
- Keep three copies of important data.
- Use at least two different types of storage or media.
- Keep one copy off-site (away from your home).

For this first build, start by planning a separate physical backup HDD. An additional partition on the same HDD is not an independent backup.

## 2. RAID is not a backup

RAID can help keep a storage array available after certain disk failures, depending on the RAID level. It does not protect against accidental deletion, ransomware, file corruption, theft, fire or enclosure failure. A deletion may be copied to every mirror.

## 3. Restore testing

A backup is useful only if it can be restored. Periodically copy a sample file back from the backup and check that it opens correctly. Record the date, file tested and result.

## 4. Access control

- Create named user accounts; do not share the administrator account.
- Use strong, unique passwords.
- Disable guest access for private family shares.
- Grant only required permissions.
- Keep OMV administration separate from ordinary file-sharing accounts.
- Keep OS and packages updated.

## 5. Network security

- Keep SMB and OMV administration on the trusted home LAN.
- Do not forward SMB (TCP 445) to the public internet.
- Do not expose OMV administration directly to the internet.
- For remote access, evaluate a VPN such as Tailscale or WireGuard.
- Enable MFA where supported.

## 6. Disk health and power

- Test SMART access; USB bridges may limit passthrough.
- Monitor disk temperature and free space.
- Consider a UPS.
- Shut down Pi and enclosure cleanly before disconnecting storage.
- Maintain adequate ventilation.

## 7. Public evidence and privacy

Before publishing screenshots/logs, redact passwords, tokens, public IP addresses, private file names, device serial numbers and family information.
