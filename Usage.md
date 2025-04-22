Usage
-----

You can get help using the -h or --help switch:

```
./guige.sh --help

Usage: guige --action [action] --options [options]

--action                 Action to perform
--allowlist              Allow/load additional kernel modules(s)
--allowpassword          Allow password access via SSH (default: false)
--allowservice           Allow Services (default: ssh)
--arch                   Architacture (default: arm64)
--autoinstalldir         Directory where autoinstall config files are stored on ISO (default: autoinstall)
--blocklist              Block kernel module(s)
--bmcip                  BMC/iDRAC IP
--bmcpassword            BMC/iDRAC password (default: calvin)
--bmcusername            BMC/iDRAC User (default: root)
--disk                   Boot Disk devices (default: first-disk)
--bootloader             Boot Loader Location (default: mbr)
--bootserverfile         Boot sever file (default: /Users/spindler/Documents/guige/ubuntu/server/24.04.2/files/ubuntu-24.04.2-live-server-arm64-efi-autoinstall.iso)
--bootserverip           NFS/Bootserver IP
--bootsize               Boot partition size (default: 2048)
--boottype               Boot type (default: efi)
--build                  Type of ISO to build (default: server)
--chrootpackages         List of packages to add to ISO (default: zfsutils-linux zfs-initramfs xfsprogs btrfs-progs net-tools curl lftp wget sudo file rsync dialog setserial ansible apt-utils whois squashfs-tools duperemove jq btrfs-compsize iproute2)
--cidr                   CIDR (default: 22)
--codename               Linux release codename or distribution (default: jammy)
--compression            Compression algorithm (default: lzo)
--country                Country (default: us)
--debug                  Set debug flag (set -x)
--delete                 Remove previously created files
--disableservice         Disable service(s) (default: cupsd)
--diskfile               Disk file
--diskserial             Disk serial (default: first-serial)
--disksize               Disk size (default: 20G)
--diskwwn                Disk WWN (default: first-wwn)
--dns                    DNS server IP (default: 8.8.8.8)
--dockerworkdir          Disk WWN (default: /root/guige/ubuntu/server/24.04.2)
--enableservice          Enable service(s) (default: sshd)
--fallback               Installation fallback (default: continue-anyway)
--firewall               Firewall (default: enabled)
--firstoption            First menu option (e.g. grub menu) (default: zfs)
--gateway                Gateway IP (default: 192.168.1.254)
--gecos                  User GECOS field (default: Administrator)
--groups                 Groups to add user to (default: adm,cdrom,dip,plugdev,lxd,sudo)
--grubfile               Import grub file (default: /Users/spindler/Documents/guige/ubuntu/server/24.04.2/grub.cfg)
--grubmenu               Import grub menu (default: 0)
--grubtimeout            Grub timeout (default: 10)
--grubparseall           Parse grub for all parameters
--grubcidr               Pass CIDR to config from grub boot command
--grubdisk               Pass disk to config from grub boot command
--grubdns                Pass nameserver to config from grub boot command
--grubgateway            Pass gateway to config from grub boot command
--grubhostname           Pass hostname to config from grub boot command
--grubip                 Pass IP to config from grub boot command
--grubkernel             Pass kernel package to config from grub boot command
--grublocale             Pass locale to config from grub boot command
--grublayout             Pass keyboard layout to config from grub boot command
--grubnic                Pass NIC to config from grub boot command
--grubpassword           Pass password to config from grub boot command
--grubrealname           Pass realname to config from grub boot command
--grubusername           Pass username to config from grub boot command
--help                   Print help
--hostname               Hostname (default: ubuntu)
--inputci                Import Cloud Image (default: /Users/spindler/Documents/guige/ubuntu/server/24.04.2/files/ubuntu-24.04.2-server-cloudimg-arm64.img)
--inputfile              Import ISO (default: /Users/spindler/Documents/guige/ubuntu/server/24.04.2/files/ubuntu-24.04.2-live-server-arm64.iso)
--installmode            Install mode (default: text)
--installmount           Where the install mounts the CD during install (default: /cdrom)
--installpassword        Temporary install password for remote access during install (default: install)
--installsource          Install source (default: cdrom)
--targetmount            Install target (default: /target)
--installusername        Install user (default: install)
--ip                     IP address
--kernel                 Kernel to install (default: linux-generic)
--kernelargs             Kernel arguments (default: console=tty0 console=vt0)
--kernelserialargs       Kernel serial arguments (default: console=ttyS0,115200 console=ttyS1,115200)
--isolinuxfile           Import isolinux file
--packages               Additional packages to install (default: zfsutils-linux zfs-initramfs xfsprogs btrfs-progs net-tools curl lftp wget sudo file rsync dialog setserial ansible apt-utils whois squashfs-tools duperemove jq btrfs-compsize iproute2 ipcalc)
--url                    ISO URL
--volid                  ISO Volume ID (default: Ubuntu 24.04.2 Server)
--layout                 Keyboard layout (default: us)
--lcall                  LC_ALL (default: en_US)
--locale                 Local (default: en_US.UTF-8)
--lvname                 Logical Volume Name (default: ubuntu-lv)
--netmask                Netmask (default: 255.255.252.0)
--nic                    NIC to use for installation (default: first-nic)
--oeminstall             OEM Install (default: auto)
--oldinputfile           Old release ISO (default: /Users/spindler/Documents/guige/ubuntu/server/23.04/files/ubuntu-23.04-live-server-arm64.iso)
--oldisourl              Old ISO URL
--oldrelease             Old release (default: 23.04)
--onboot                 Enable network on boot (default: on)
--options                Options (e.g. verbose)
--outputci               Output CI file (default: /Users/spindler/Documents/guige/ubuntu/server/24.04.2/files/ubuntu-24.04.2-server-cloudimg-arm64-efi-autoinstall.img)
--outputfile             Output ISO file (default: /Users/spindler/Documents/guige/ubuntu/server/24.04.2/files/ubuntu-24.04.2-live-server-arm64-efi-autoinstall.iso)
--password               Password (default: ubuntu)
--passwordalgorithm      Password Algorithm (default: sha512)
--pesize                 PE size (default: 32768)
--postinstall            Import post install script
--prefix                 Output file name prefix
--preworkdir             Docker work directory
--pvname                 Physical Volume Name (default: ubuntu-pv)
--ram                    RAM size (default: 2048000)
--realname               User real name field (default: Ubuntu)
--release                OS release (default: 24.04.2)
--rootsize               Root volume size (default: -1)
--search                 Search output for value
--selinux                SELinux Mode (default: enforcing)
--serialport             Serial port (default: ttyS0,ttyS1)
--serialportaddress      Serial port address (default: 0x02f8,0x03f8)
--serialportspeed        Serial port speed (default: 115200,115200)
--shell                  User shell (default: /bin/bash)
--sourceid               Source ID (default: ubuntu-server)
--squashfsfile           Squashfs file (default: /Users/spindler/Documents/guige/ubuntu/server/23.04/isomount/casper/ubuntu-server-minimal.squashfs)
--sshkey                 SSH key
--sshkeyfile             SSH key file (default: /Users/spindler/.ssh/id_rsa.pub)
--sudoers                Sudoers entry (default: ALL=(ALL) NOPASSWD: ALL)
--suffix                 Output file name suffix
--swap                   Swap device
--swapsize               Swap size (default: 2G)
--timezone               Timezone (default: Australia/Melbourne)
--updates                Updates to install (default: security)
--autoinstallfile        Import autoinstall config file
--username               Username (default: ubuntu)
--usage                  Usage information
--version                Display version
--vgname                 Volume Group Name (default: ubuntu-vg)
--vmcpus                 Number of CPUs
--vmname                 VM name
--vmtype                 VM type
--volumemanager          Volumemanager(s) (default: zfs auto ext4 xfs btrfs)
--workdir                Work directory (default: /Users/spindler/Documents/guige/ubuntu/server/24.04.2)
--zfsfilesystems         Additional ZFS filesystems (default: /var /var/lib /var/lib/AccountsService /var/lib/apt /var/lib/dpkg /var/lib/NetworkManager /srv /usr /usr/local /var/games /var/log /var/mail /var/snap /var/spool /var/www)
--zfsroot                ZFS root name (default: zfsroot)
❯ ./guige.sh --help |sed 's/spindler/user/g'

Usage: guige --action [action] --options [options]

--action                 Action to perform
--allowlist              Allow/load additional kernel modules(s)
--allowpassword          Allow password access via SSH (default: false)
--allowservice           Allow Services (default: ssh)
--arch                   Architacture (default: arm64)
--autoinstalldir         Directory where autoinstall config files are stored on ISO (default: autoinstall)
--blocklist              Block kernel module(s)
--bmcip                  BMC/iDRAC IP
--bmcpassword            BMC/iDRAC password (default: calvin)
--bmcusername            BMC/iDRAC User (default: root)
--disk                   Boot Disk devices (default: first-disk)
--bootloader             Boot Loader Location (default: mbr)
--bootserverfile         Boot sever file (default: /Users/user/Documents/guige/ubuntu/server/24.04.2/files/ubuntu-24.04.2-live-server-arm64-efi-autoinstall.iso)
--bootserverip           NFS/Bootserver IP
--bootsize               Boot partition size (default: 2048)
--boottype               Boot type (default: efi)
--build                  Type of ISO to build (default: server)
--chrootpackages         List of packages to add to ISO (default: zfsutils-linux zfs-initramfs xfsprogs btrfs-progs net-tools curl lftp wget sudo file rsync dialog setserial ansible apt-utils whois squashfs-tools duperemove jq btrfs-compsize iproute2)
--cidr                   CIDR (default: 22)
--codename               Linux release codename or distribution (default: jammy)
--compression            Compression algorithm (default: lzo)
--country                Country (default: us)
--debug                  Set debug flag (set -x)
--delete                 Remove previously created files
--disableservice         Disable service(s) (default: cupsd)
--diskfile               Disk file
--diskserial             Disk serial (default: first-serial)
--disksize               Disk size (default: 20G)
--diskwwn                Disk WWN (default: first-wwn)
--dns                    DNS server IP (default: 8.8.8.8)
--dockerworkdir          Disk WWN (default: /root/guige/ubuntu/server/24.04.2)
--enableservice          Enable service(s) (default: sshd)
--fallback               Installation fallback (default: continue-anyway)
--firewall               Firewall (default: enabled)
--firstoption            First menu option (e.g. grub menu) (default: zfs)
--gateway                Gateway IP (default: 192.168.1.254)
--gecos                  User GECOS field (default: Administrator)
--groups                 Groups to add user to (default: adm,cdrom,dip,plugdev,lxd,sudo)
--grubfile               Import grub file (default: /Users/user/Documents/guige/ubuntu/server/24.04.2/grub.cfg)
--grubmenu               Import grub menu (default: 0)
--grubtimeout            Grub timeout (default: 10)
--grubparseall           Parse grub for all parameters
--grubcidr               Pass CIDR to config from grub boot command
--grubdisk               Pass disk to config from grub boot command
--grubdns                Pass nameserver to config from grub boot command
--grubgateway            Pass gateway to config from grub boot command
--grubhostname           Pass hostname to config from grub boot command
--grubip                 Pass IP to config from grub boot command
--grubkernel             Pass kernel package to config from grub boot command
--grublocale             Pass locale to config from grub boot command
--grublayout             Pass keyboard layout to config from grub boot command
--grubnic                Pass NIC to config from grub boot command
--grubpassword           Pass password to config from grub boot command
--grubrealname           Pass realname to config from grub boot command
--grubusername           Pass username to config from grub boot command
--help                   Print help
--hostname               Hostname (default: ubuntu)
--inputci                Import Cloud Image (default: /Users/user/Documents/guige/ubuntu/server/24.04.2/files/ubuntu-24.04.2-server-cloudimg-arm64.img)
--inputfile              Import ISO (default: /Users/user/Documents/guige/ubuntu/server/24.04.2/files/ubuntu-24.04.2-live-server-arm64.iso)
--installmode            Install mode (default: text)
--installmount           Where the install mounts the CD during install (default: /cdrom)
--installpassword        Temporary install password for remote access during install (default: install)
--installsource          Install source (default: cdrom)
--targetmount            Install target (default: /target)
--installusername        Install user (default: install)
--ip                     IP address
--kernel                 Kernel to install (default: linux-generic)
--kernelargs             Kernel arguments (default: console=tty0 console=vt0)
--kernelserialargs       Kernel serial arguments (default: console=ttyS0,115200 console=ttyS1,115200)
--isolinuxfile           Import isolinux file
--packages               Additional packages to install (default: zfsutils-linux zfs-initramfs xfsprogs btrfs-progs net-tools curl lftp wget sudo file rsync dialog setserial ansible apt-utils whois squashfs-tools duperemove jq btrfs-compsize iproute2 ipcalc)
--url                    ISO URL
--volid                  ISO Volume ID (default: Ubuntu 24.04.2 Server)
--layout                 Keyboard layout (default: us)
--lcall                  LC_ALL (default: en_US)
--locale                 Local (default: en_US.UTF-8)
--lvname                 Logical Volume Name (default: ubuntu-lv)
--netmask                Netmask (default: 255.255.252.0)
--nic                    NIC to use for installation (default: first-nic)
--oeminstall             OEM Install (default: auto)
--oldinputfile           Old release ISO (default: /Users/user/Documents/guige/ubuntu/server/23.04/files/ubuntu-23.04-live-server-arm64.iso)
--oldisourl              Old ISO URL
--oldrelease             Old release (default: 23.04)
--onboot                 Enable network on boot (default: on)
--options                Options (e.g. verbose)
--outputci               Output CI file (default: /Users/user/Documents/guige/ubuntu/server/24.04.2/files/ubuntu-24.04.2-server-cloudimg-arm64-efi-autoinstall.img)
--outputfile             Output ISO file (default: /Users/user/Documents/guige/ubuntu/server/24.04.2/files/ubuntu-24.04.2-live-server-arm64-efi-autoinstall.iso)
--password               Password (default: ubuntu)
--passwordalgorithm      Password Algorithm (default: sha512)
--pesize                 PE size (default: 32768)
--postinstall            Import post install script
--prefix                 Output file name prefix
--preworkdir             Docker work directory
--pvname                 Physical Volume Name (default: ubuntu-pv)
--ram                    RAM size (default: 2048000)
--realname               User real name field (default: Ubuntu)
--release                OS release (default: 24.04.2)
--rootsize               Root volume size (default: -1)
--search                 Search output for value
--selinux                SELinux Mode (default: enforcing)
--serialport             Serial port (default: ttyS0,ttyS1)
--serialportaddress      Serial port address (default: 0x02f8,0x03f8)
--serialportspeed        Serial port speed (default: 115200,115200)
--shell                  User shell (default: /bin/bash)
--sourceid               Source ID (default: ubuntu-server)
--squashfsfile           Squashfs file (default: /Users/user/Documents/guige/ubuntu/server/23.04/isomount/casper/ubuntu-server-minimal.squashfs)
--sshkey                 SSH key
--sshkeyfile             SSH key file (default: /Users/user/.ssh/id_rsa.pub)
--sudoers                Sudoers entry (default: ALL=(ALL) NOPASSWD: ALL)
--suffix                 Output file name suffix
--swap                   Swap device
--swapsize               Swap size (default: 2G)
--timezone               Timezone (default: Australia/Melbourne)
--updates                Updates to install (default: security)
--autoinstallfile        Import autoinstall config file
--username               Username (default: ubuntu)
--usage                  Usage information
--version                Display version
--vgname                 Volume Group Name (default: ubuntu-vg)
--vmcpus                 Number of CPUs
--vmname                 VM name
--vmtype                 VM type
--volumemanager          Volumemanager(s) (default: zfs auto ext4 xfs btrfs)
--workdir                Work directory (default: /Users/user/Documents/guige/ubuntu/server/24.04.2)
--zfsfilesystems         Additional ZFS filesystems (default: /var /var/lib /var/lib/AccountsService /var/lib/apt /var/lib/dpkg /var/lib/NetworkManager /srv /usr /usr/local /var/games /var/log /var/mail /var/snap /var/spool /var/www)
--zfsroot                ZFS root name (default: zfsroot)
```

You can get more usage information by using the usage tag with the action switch:

```
./guige.sh --usage

actions
-------

checkracadm:            Check RACADM requirements are installed
runracadm:              Run racadm to deploy image
createexport:           Create export for image (e.g. NFS)
createansible:          Create ansible stanza
runansible:             Run ansible stanza
printenv:               Prints environment
checkdocker:            Check docker config
checkdirs:              Check work directories
getiso:                 Download ISO
justiso:                Just perform the ISO creation steps rather than all steps
checkrequired:          Check required packages
installrequired:        Install required packages
createautoinstall:      Just create autoinstall files
runchrootscript:        Just run chroot script
createiso:              Create ISO
createisoandsquashfs:   Create ISO and squashfs
dockeriso:              Use Docker to create ISO
dockerisoandsquashfs:   Use Docker to create ISO
queryiso:               Query ISO for information
listalliso:             List all ISOs
listiso:                List ISOs
createvm:               Create VM (default: KVM)
deletevm:               Delete VM (default: KVM)

options
-------

cluster:                Install cluster related packages (pcs, gluster, etc)  (default: false)
kvm:                    Install KVM related packages (virt-manager, cloud-image-utils, etc) (default: false)
sshkey:                 Add SSH key from ~/.ssh if present (default fales)
biosdevname:            Enable biosdevname kernel parameters (default: false)
nounmount:              Don't unmount filesystems (useful for troubleshooting) (default: false)
testmode:               Don't execute commands (useful for testing and generating a script) (default: false)
efi:                    Create UEFI based ISO
bios:                   Create BIOS based ISO
verbose:                Verbose output (default: false)
interactive:            Interactively ask questions (default: false)
autoupgrades:           Allow autoupgrades
hwekernel:              Don't install HWE kernel packages (Ubuntu) (default: true)
nohwekernel:            Don't install HWE kernel packages
multipath:              Don't load multipath kernel module (default: false)
nomultipath:            Don't load multipath kernel module
plaintextpassword:      Use plaintext password (default: false)
mediacheck:             Do media check (default: false)
nolockroot:             Don't lock root account
noactivate:             Don't activate network
noipv4:                 Disable IPv4
noipv6:                 Disable IPv6
plaintext:              Plain text password
staticip:               Use static IP
dhcp:                   Use DHCP
nochroot:               Don't run chroot script (default: true)
chroot:                 Run chroot script
refreshinstaller:       Refresh installer (default: false)
norefreshinstaller:     Don't refresh installer
nvme:                   Additional NVMe config (default: false)
nonvme:                 No additional NVMe config
geoip:                  Use Geo IP (default: true)
nogeoip:                Don't use Geo IP
reorderuefi:            Reorder UEFI devices on reboot (default: true)
noreorderuefi:          Don't reorder UEFI devices on reboot
compression:            Compress filesystem(s) if supported (default: true)
nocompression:          Don't compress filesystem(s)
strict:                 Enable -eu shell options (useful for debuging) (default: false)
nostrict:               Disable -eu shell options
debug:                  Enable -x shell option (useful for debuging)   (default: false)
nodebug:                Disable -x shell option

postinstall
-----------

distupgrade:            Do distribution upgrade as part of install process
packages:               Install packages as part of install process
updates:                Do updates as part of install process
upgrades:               Do upgrades as part of install process
all:                    Do all updates as part of install process

Examples
--------

Create an ISO with a static IP configuration:

guige.sh --action createiso --options verbose --ip 192.168.1.211 --cidr 24 --dns 8.8.8.8 --gateway 192.168.1.254
```
