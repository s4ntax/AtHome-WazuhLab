# 01. Proxmox installer only sees the HDD, not the NVMe

## Symptom
The Proxmox installer's "Target harddisk" list showed only a 1TB SATA hard drive. The 512GB NVMe, which holds the OS I meant to replace, was missing.

## Diagnosis
1. Booted into UEFI and checked System Information. The M.2 drive was listed there, so the hardware and slot were fine and the problem was how the OS saw it.
2. Checked storage settings. Dell business machines often ship with **SATA Operation = RAID On** (Intel RST/VMD), because the Windows image includes the driver for it.
3. A fallback check, if the BIOS setting had not fixed it: boot the installer's debug shell and run `lsblk` and `lspci | grep -i -E "nvme|raid|volume"`. A "RAID bus controller" or "Volume Management Device" entry means the mode is still on.

## Root cause
With the controller in RAID/RST mode, the NVMe sits behind Intel's volume management layer. Linux installers do not see it without the vendor driver, so only the plain SATA disk is visible.

## Fix
Settings > System Configuration > **SATA Operation: RAID On to AHCI**. Accepted Dell's warning that Windows may no longer boot, which was expected since Windows was being replaced.

## Verification
Rebooted the installer. `/dev/nvme0n1` appeared in the target disk dropdown.

## Lessons
- Check the firmware's view of the hardware before assuming a hardware fault.
- Record the original setting. Restoring the Windows image from backup later would need RAID On again.
- I deliberately did **not** install onto the HDD as a workaround, since it would have been slow and destructive.
