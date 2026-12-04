# 02 – Hardware Inventory

| Component | Selected configuration | Role | Status |
|---|---|---|---|
| SBC | Raspberry Pi 5, 4 GB RAM | NAS host | Owned |
| Primary HDD | Seagate IronWolf, 2 TB, 3.5-inch SATA | Data storage | Selected |
| Enclosure | MAIWO dual-bay USB 3.0 SATA docking station | USB-to-SATA bridge | Listing reviewed; exact SKU to verify |
| Power | MAIWO listing states 12 V / 4 A adapter | HDD enclosure power | Verify physical adapter label |
| Boot | microSD card | OS storage | Capacity/health to verify |
| Network | Ethernet to home router | LAN | Planned |

## Connection and power
- Use the enclosure's own correctly rated 12 V adapter.
- Connect enclosure to a USB 3 port on the Pi.
- Use an appropriate Raspberry Pi 5 USB-C power supply.
- Provide ventilation; the listing describes a built-in fan.
- Prefer Ethernet during initial setup.

## Pre-power checklist
- [ ] HDD seated securely in Bay 1.
- [ ] Enclosure switched off while inserting the disk.
- [ ] NORMAL mode selected only after checking physical switch labels.
- [ ] Do not press RAID mode/transfer button during normal operation.
- [ ] Power adapter matches enclosure label.
- [ ] Record HDD model and capacity from Linux inventory.

## Evidence to add
Add genuine photos of the actual hardware under `docs/images/`. Do not present generated diagrams as photographs of the actual devices.