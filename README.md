# Cronus Kernel

Cronus (formerly known as DIOS) is an x86_64 operating system kernel written in [D language](https://dlang.org) with some small parts in [NASM](https://www.nasm.us/) assembly. It is tested on a real hardware and emulators like VirtualBox and QEMU.

Cronus is a monolithic kernel with all device drivers built in. It is primarily designed for modern computers and does not support legacy hardware.

Unlike many experimental OSes, Cronus implements a distinct architecture that doesn't replicate Unix.

To compile and run the kernel, you'll need an environment which is hosted [here](https://github.com/DSystemDev/cronus-desktop).

## Features

- DIOS + Limine are compatible with both UEFI and BIOS (but the current build workflow supports only UEFI)
- UEFI GOP (or VESA) framebuffer
- SSE2, AVX
- IDT, GDT
- Bitmap page-frame allocator
- Low-latency HPET-based timer with legacy PIT fallback. Configurable system tick frequency (250 Hz by default)
- Minimal ACPI table reader
- I/O APIC, Local APIC
- CMOS date-time
- PCI enumeration
- Block device interface
- FAT32 (read-write) and exFAT (read-only)
- AHCI driver
- xHCI driver. USB keyboard and mouse; mass storage devices; USB hot-plug support; USB hubs support
- PS/2 keyboard and mouse
- A shell with built-in kernel commands; shell scripts
- Multi-tasking userspace; multithreading; system calls; process privilege management
- I/O channels
- Inter-process communication based on message passing
- Virtual filesystem; multiple mount points; any detected volume can be mounted as the filesystem root
- RAM filesystem image loaded from a TAR archive (`rootfs.tar`) provided by the bootloader
- SATA disk partitioning and FAT32 formatting
- Built-in VBoxVGA driver with dynamic screen resizing - no need to install VirtualBox Guest Additions
- Ethernet interface; Realtek RTL8168 and Intel e1000 drivers
- IPv4, DHCP, ICMP, UDP, TCP, DNS
- Client-server based audio stack; Intel High Definition Audio and AC'97 drivers.
