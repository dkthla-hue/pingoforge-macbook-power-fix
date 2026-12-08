# PingoForge – The Ghost MacBook 👻🐧

## Fix: MacBook Air automatically boots when connecting MagSafe on Linux

**Technical Case #001 – December 8, 2026**

Developed and tested by Thomas Lauridsen – PingoForge.

### The problem

After installing elementary OS on a legacy MacBook Air, I discovered that connecting the MagSafe charger would automatically power on the computer, even after a complete shutdown and with the lid closed.

### Tested hardware

- MacBook Air 11-inch
- Model: MacBookAir6,1
- Intel Core i7-4650U
- 8 GB RAM
- Intel 8 Series LPC Controller [8086:9c43]
- Apple EFI: 478.0.0.0.0
- Operating system: elementary OS
- Linux kernel: 7.0.0-44-generic

### Troubleshooting

The following checks were performed:

- Confirmed a complete system shutdown.
- Tested with the lid open and closed.
- Tested two different MagSafe chargers.
- Attempted an SMC reset.
- Checked ACPI wake sources.
- Checked RTC wake alarms.
- Inspected EFI variables and PCI power management registers.

The issue persisted until the chipset power management register was modified.

### The solution

The original value of PCI register 0xA4 was 0x08.

Setting bit 0 changed the value to 0x09 and prevented the unwanted automatic startup.

A systemd oneshot service was subsequently created to apply the setting automatically during Linux startup.

### Test results

- Connecting MagSafe with the lid closed: PASS
- Connecting MagSafe with the lid open: PASS
- Disconnecting and reconnecting MagSafe: PASS
- Manual startup: PASS
- Automatic service execution after reboot: PASS

No EFI firmware modifications or operating system reinstallation were required.

### Compatibility and safety

This workaround has been tested on one MacBookAir6,1 with Intel LPC controller 8086:9c43.

It modifies a hardware register and must not be blindly applied to other MacBook models or chipsets.

The exact underlying firmware behavior remains unconfirmed. This is a tested workaround, not an official Apple fix.

### About PingoForge

Independent Software Engineering

Linux | Security | Intelligence

Giving legacy Apple hardware a second life with Linux.

The ghost has been exorcised. 👻
