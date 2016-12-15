### Specifications

* [UEFI Specifications](http://www.uefi.org/specifications) on uefi.org

* [Preboot Execution Environment (PXE) Specification](http://www.intel.com/design/archives/wfm/downloads/pxespec.htm) Version 2.1. September 20, 1999.

* [RFC 951. Bootstrap Protocol (BOOTP)](http://www.ietf.org/rfc/rfc951.txt)
* [RFC 1497. BOOTP Vendor Information Extensions](http://www.ietf.org/rfc/rfc1497.txt) (Obsoletes: 1395, 1084, 1048)
* [RFC 1534. Interoperation Between DHCP and BOOTP](https://www.ietf.org/rfc/rfc1534.txt)
* [RFC 1542. Clarifications and Extensions for the Bootstrap Protocol](https://www.ietf.org/rfc/rfc1542.txt) (Obsoletes: 1532)
* [RFC 2131. Dynamic Host Configuration Protocol](https://www.ietf.org/rfc/rfc2131.txt) (Obsoletes: 1541)
* [RFC 2132. DHCP Options and BOOTP Vendor Extensions](https://www.ietf.org/rfc/rfc2132.txt) (Obsoletes: 1533)
* [RFC 4578. DHCP PXE Options](https://www.ietf.org/rfc/rfc4578.txt)

* [RFC 1350. TFTP Revision 2](https://www.ietf.org/rfc/rfc1350.txt) (Obsoletes: 783)
* [RFC 2347. TFTP Option Extension](https://www.ietf.org/rfc/rfc2347.txt) (Obsoletes: 1782)
* [RFC 2348. TFTP Blocksize Option](https://www.ietf.org/rfc/rfc2348.txt) (Obsoletes: 1783)
* [RFC 2349. TFTP Timeout Interval and Transfer Size Options](https://www.ietf.org/rfc/rfc2349.txt) (Obsoletes: 1784)
* [RFC 2090. TFTP Multicast Option](https://www.ietf.org/rfc/rfc2090.txt)
* [RFC 7440. TFTP Windowsize Option](https://www.ietf.org/rfc/rfc7440.txt)

### Open source projects

* [Tianocore](https://github.com/tianocore) - Intel’s implementation of UEFI. EDK II is a modern, feature-rich, cross-platform firmware development environment for the UEFI and PI specifications.

* [gnu-efi](https://sourceforge.net/projects/gnu-efi/) - Develop EFI applications for ARM-64, ARM-32, x86_64, IA-64 (IPF), and IA-32 (x86) platforms using the GNU toolchain and the EFI development environment.

* [uefi-simple](https://github.com/pbatard/uefi-simple) - A simple UEFI "Hello World!" style application that can be compiled on Windows or Linux, using Visual Studio 2015 (including CodeGen2/Clang support), MinGW or gcc; be compiled for x86_32, x86_64, ARM or AARCH64 targets; be tested on the fly, through a QEMU+OVMF UEFI virtual machine. More instructions [here](http://pete.akeo.ie/2015/01/easily-create-uefi-applications-using.html).

* [EFI-example](https://github.com/tqh/efi-example) - Self-contained minimal example of building an EFI application (under 64 bit Linux atm) without external build dependencies. Plus instructions for running EFI apps in QEMU.

* [gPXE](http://etherboot.org/)

The gPXE project (formerly known as Etherboot) provides an open-source PXE stack that works with a number of cards, and which can be loaded from a CD-ROM, USB key, or floppy if desired.

* [PXE chainloading](http://www.etherboot.org/wiki/pxechaining)

Some cards has a PXE stack which works just barely well enough to load a single file, but doesn’t handle the more advanced items required by PXELINUX. If so, it is possible to use the built-in PXE stack to load gPXE, which can then load PXELINUX.

* [iPXE](http://ipxe.org/start) is the open source network boot firmware.

It provides a full PXE implementation enhanced with additional features. 

* [Chainloading iPXE](http://ipxe.org/howto/chainloading)

* [PXELINUX](http://www.syslinux.org/wiki/index.php?title=PXELINUX)

PXELINUX is a Syslinux derivative, for booting from a network server using a network ROM conforming to the Intel PXE (Pre-Execution Environment) specification.

* [Syslinux download](http://www.syslinux.org/wiki/index.php?title=Download)

The Syslinux download includes PXELINUX, ISOLINUX and MEMDISK as well.

* [Clover EFI bootloader](https://sourceforge.net/projects/cloverefiboot/)

Clover is EFI-based bootloader for BIOS-based computers created as a replacement to EDK2/Duet bootloader (tianocore.org).

* [UEFI GPT fdisk](https://sourceforge.net/projects/uefigptfdisk/)

EFI GPT fdisk is a port to UEFI of the famous GPT fdisk partitioning tool. Now since this program runs directly under UEFI shell you don't need to *boot* the system to convert/edit partition tables.

#### PXE Servers

* [Tftp.Net](https://tftp4net.codeplex.com/) is a project that implements the TFTP (Trivial File Transfer) protocol (client/server) in an easy-to-use **C#/.NET** library. 

* [Tftpd32](http://tftpd32.jounin.net/) is a free, opensource IPv6 ready application which includes DHCP, TFTP, DNS, SNTP and Syslog servers as well as a TFTP client. **C** language.

* [PyPXE](https://github.com/psychomario/pypxe) is a working PXE server (via HTTP, TFTP, DHCP, and/or iPXE) implemented purely in **Python**.

* [proxyDHCPd](https://github.com/gmoro/proxyDHCPd) is a proxy DHCP implementation made in pure **python** and is fully 
compliant with the PXE specification. As a pure python project, it can run on 
Windows, Linux and MacOS (or any other platform that supports python)

#### Drivers

* [efifs](https://github.com/pbatard/efifs) (EFI File System Drivers) is a GPLv3+ implementation of standalone EFI File System drivers, based on the GRUB 2.0 read-only drivers.

### Blogs

* [UEFI](http://uefi.blogspot.com/)
* [Count Chu](http://countchu.blogspot.fi/search/label/UEFI)
* [Vincent Zimmer's blog](http://vzimmer.blogspot.fi/search/label/UEFI)

### Other sources

* [Programming for EFI](http://www.rodsbooks.com/efi-programming/) by Roderick W. Smith.

### Utilities

* [QEMU](http://qemu.org) Installers for Windows - [64-bit](https://qemu.weilnetz.de/w64/) and [32-bit](https://qemu.weilnetz.de/w32/)

* [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/) - A tool for writing images to USB sticks or SD/CF cards

This program is designed to write a raw disk image to a removable device or backup a removable device to a raw image file.

* [BOOTICE](http://www.usbdev.ru/files/bootice/) by [iPauly](http://www.ipauly.com/)

BOOTICE is a powerful boot-related utility. It's desired to manipulate (install, backup, restore) the MBR and PBR of disks (or disk images), to partition and format disks, to edit disk sectors in hexadecimal, to erase all the data on your disk or logical drive (by filling with customizable characters), to edit Grub4DOS boot menu, and to edit BCD file of Windows NT 6.x.

[Download any version here](http://www.usbdev.ru/files/bootice/)

* [USBDev.ru](http://www.usbdev.ru/) - a lot of USB flash instructions and utilities (in Russian)

### Hardware

* [Supporting PXE over USB Deployment Scenarios for tablets and ultrabooks](http://plugable.com/2013/10/27/supporting-pxe-over-usb-deployment-scenarios-for-tablets-and-ultrabooks/) - based on ASIX AX88772 (AX8872B) chipset
