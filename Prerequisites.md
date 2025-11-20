Prerequisites
-------------

The Following packages are required on Linux (or in the Docker container when building ISO on non Linux platforms):

- p7zip-full (created to extract ISO contents)
- lftp (required to fetch files)
- wget (required to fetch files)
- xorriso (required to create ISO)
- whois (required for mkpasswd to create password hashes - MacOS will use openssl)
- squashfs-tools (required for copying/manipulating root filesystem on ISO)
- sudo (required for mounting loop back filesystems e.g. ISO and squashfs)
- file (required to check files have downloaded correctly)
- rsync (required for copying from base ISO and to to destination ISO image)
- dialog (required for installing packages in chroot environment)
- jq (for getting brew package information)

The following packages are optional for additional features:

- docker (required to create ISO on non Linux platforms)
- nfs-kernel-server (required for racadm and redfish based ISO deployment)
- ansible (required for iDRAC redfish ISO deployment)
- kvm (required for building KVM test VM for testing ISO)
- Use ksvalidator to check kickstart files if available (pip install pykickstart)

For creating and testing KVM VMs:

- libvirt-clients 
- libosinfo-bin
- libguestfs-tools
- virt-manager
- cloud-image-utils

For best results:

- When creating ZFS based installs UEFI should be used for the entirety of install process
- When using UEFI based installs with USB sticks, the ISO should be written to the USB stick in UEFI mode

Hints / Observations:

- I've found Rufus the most reliable for creating bootable USB sticks
- When using Rufus and using UEFI based installs, change the Target system to UEFI (non CSM)
- To get the Ubuntu ISO to boot on ARM reliably it's best to go with the very latest release (e.g. use --build daily-live)
- A lot of older/earlier BIOS/BMCs will still boot in legacy BIOS mode even when the system is configured to use UEFI
  - iDRAC version 7 and earlier appear to do this
  - Booting to a USB stick created with a GPT partition and UEFI (non CSM) with Rufus addresses this issue
