# 05 – Implementation Journal

Record date, action, command, result, and evidence. Never commit passwords, tokens, or secrets.

## Current baseline
| Item | Reported state | Notes |
|---|---|---|
| Raspberry Pi | Pi 5, 4 GB | Owned |
| SSH | Available | Previously confirmed |
| OS | Raspberry Pi OS Bookworm | Previously reported; verify with `cat /etc/os-release` |
| NAS software | OpenMediaVault | Selected; installation not confirmed |
| Enclosure | MAIWO dual-bay, four modes per supplied listing | NORMAL intended |
| HDD | Seagate IronWolf 2 TB | Selected |

## Phase 0 – Verify
- [ ] `cat /etc/os-release`
- [ ] `cat /proc/device-tree/model`
- [ ] `hostnamectl`
- [ ] `hostname -I`
- [ ] Check OMV official OS compatibility.
- [ ] Verify physical enclosure label, power adapter, and switch orientation.
- [ ] Confirm whether HDD contains data to preserve.

## Phase 1 – OS
Record Imager version, OS release, install date, hostname, SSH test, update result, and reboot test.

## Phase 2 – OMV
Record documentation/version consulted, Debian release, installation method/source, date, dashboard test, and password-change confirmation. Do not run an installer until OS compatibility is verified.

## Phase 3 – Identify HDD
Run read-only inventory before partitioning or formatting:
```bash
lsblk -o NAME,SIZE,MODEL,SERIAL,TRAN,FSTYPE,MOUNTPOINTS
ls -l /dev/disk/by-id/
```
Record model, capacity, transport, and persistent ID. Redact serial numbers from public screenshots.

## Phase 4 – Storage
Use OMV to identify the correct disk, create filesystem, and mount it. Formatting is destructive. Verify model and capacity immediately before confirming.

## Phase 5 – SMB validation
- [ ] Hostname resolves.
- [ ] Authenticated share connection succeeds.
- [ ] Test file can be created, read, renamed, deleted.
- [ ] Unauthenticated access is denied.
- [ ] Share works after controlled reboot.

## Troubleshooting log
| Date | Symptom | Evidence/log | Root cause | Fix | Retest |
|---|---|---|---|---|---|
| YYYY-MM-DD | | | | | |

## Change log
| Date | Change |
|---|---|
| 2026-12-03 | Established portfolio documentation and architecture diagrams |