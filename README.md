# QEmu patches for older technologies

- **0001-hw-scsi-add-legacy-CD-DA-and-SCSI-2-support-for-scsi** - adds command definitions and transfer length handling for legacy SCSI-2 CD-DA audio commands in scsi-generic so pre-MMC-5 guest drivers can control audio playback on passed-through optical drives.
- **0001-trap-hidden-PCI-config-space-on-older-ATI-pcie-cards** - detects ATI cards with a 64KB BAR register and traps the hidden PCI mirror, redirecting it to QEmu's virtual space, and configures BAR4 appropriately.

Usage:
- Clone the QEmu repository, and clone this patch repository.
- Use either: \
`patch -d </path.to/qemu source> -p1 < </path.to/qemu-cdda-patch>` \
or \
`git apply --check </path.to/patch>` \
`git apply </path.to/patch>` \
while inside QEmu source directory.

This patch was drafted for `QEMU emulator version 11.1.92 (v11.2.0-rc2-97-g1c2833104b)`

_Disclaimer: These patches have not been extensively tested; use at your own risk. I accept no responsibility, but-- it works on my machine._ \
_AI Disclaimer: Googles' Gemini (AI search) was used to cross-reference op codes and draft logic. While Co-Pilot was interrogated during debugging._
