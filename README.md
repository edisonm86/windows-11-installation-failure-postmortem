# Windows 11 installation failure: postmortem

After a power outage caused an improper shutdown, Windows 11 wouldn't boot past the logo, and every reinstall failed at the first restart. Replacing the NVMe drive fixed it.

**Hardware:** MSI MAG X570 Tomahawk WiFi, NVMe M.2 SSD

## What happened

Windows went to Startup Repair, which reported that it couldn't repair the PC and pointed to `E:\Windows\System32\Logfiles\Srt\SrtTrail.txt`.

<img width="1470" height="983" alt="Startup Repair error screen" src="https://github.com/user-attachments/assets/34813c5d-e15f-4ae0-9f60-89d87481a483" />

I tried three things first:

1. Safe Mode looped back to Startup Repair.
2. Reset this PC failed with an error about an improper shutdown during installation.
3. I started a clean install and converted the disk from MBR to GPT during setup.

When I removed the USB installer at the first restart, the PC showed:

> `Reboot and Select proper Boot device or Insert Boot Media`

<img width="1230" height="400" alt="Boot device error message" src="https://github.com/user-attachments/assets/48336fed-cc8c-451e-89c2-bbefb45b9797" />

## Narrowing it down

I first suspected a boot mode mismatch (UEFI vs. Legacy/CSM), so I checked the firmware side:

- Updated the BIOS to version `E7C84AMS.1I0` (3/20/2025)
- Confirmed the drive was seated properly and listed under NVMe devices
- Confirmed UEFI boot mode was on and CSM was off

The install still failed after the first restart. That left the drive itself.

## Fix

I swapped in a different NVMe drive and Windows 11 installed without errors. I then confirmed UEFI boot and set Windows Boot Manager as the first boot device.

Because the install worked once the drive was replaced, the old SSD is the most likely cause. I can't call it confirmed: I ran CrystalDiskInfo and `chkdsk /f /r` on it afterward but didn't record the results. The drive is now secondary storage.

## What I'd do differently

- Check drive health before reinstalling. A drive can show up in the BIOS and still be failing.
- Treat a BIOS update as a fix for detection problems only. It won't help a bad drive.
- Watch when the USB installer comes out, since the timing can cause its own boot errors.
- Save test results as I go, so the cause can be confirmed later.
- Keep a spare bootable USB ready for recovery and diagnostics.
