Parsing Grub Boot Command
-------------------------

To make the script more flexible I've added the ability to parse config options to the cloud-init
config by editing the grub boot command line. This can be enabled in a number of ways, on a per
parameter basis, e.g. specifying --grubhostname, or by using the grubparseall option, i.e.
--options grubparseall.

This is useful if you want to create a generic boot ISO that you can modify things like the
username, disk, NIC, etc on a per case basis. With past install options, like preseed based
installations of older version of Ubuntu, this was somewhat possible, e.g. deciding the locale, etc.
Currently with subiquity based cloud-init installations, this does not appear to be possible
out of the box, thus I've added the capability.

Currently, the following parameters are supported:

- Username
- Realname
- Hostname
- Password
- Disk
- NIC
- Kernel
- Layout
- Locale
- IP
- CIDR
- DNS
- Gateway

These options then become part of the grub boot command line on the ISO, and can thus be edited:

```
menuentry 'Ubuntu 24.04.2 Server arm64:zfs:first-disk:first-nic (console=ttyS0,115200 console=ttyS1,115200)' {
  set gfxpayload=keep
  linux   /casper/vmlinuz console=tty0 console=vt0 console=ttyS0,115200 console=ttyS1,115200 quiet autoinstall fsck.mode=skip ds=nocloud\;s=/cdrom/autoinstall/configs/zfs/first-disk/ hostname=ubuntu realname=Ubuntu username=ubuntu password=ubuntu disk=first-disk nic=first-nic ---
  initrd  /casper/initrd
}
```
