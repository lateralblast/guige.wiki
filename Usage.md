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

You can get more usage information by using the usage tag with the the option of action switch, e.g.:

```
./guige.sh --usage options

Usage: guige.sh --action [action] --option [option]

option(s):
---------
activate (default = true)
   Active network
aptnews (default = false)
   Enable apt news
autoinstall (default = false)
   Enable autoinstall
autoupgrade (default = false)
   Enable auto upgrade
biosdevname (default = false)
   Use biosdevname
bootserverfile (default = false)
   Enable bootserver file
checkci (default = false)
   Check cloud-init
checkdocker (default = false)
   Check docker
checkworkdir (default = false)
   Check work directory
chroot (default = true)
   Do chroot
clean (default = false)
   Clean up old files
clusterpackages (default = false)
   Enable cluster packages
compression (default = true)
   Enable compression
createautoinstall (default = false)
   Create autoinstall files
createansible (default = false)
   Create ansible
createexport (default = false)
   Create export
createisovm (default = false)
   Create ISO based VM
checkracadm (default = false)
   Create racadm config
createcivm (default = false)
   Create cloud-init base VM
createiso (default = true)
   Create ISO
createvm (default = false)
   Create VM
daily (default = false)
   Build daily ISO
debug (default = false)
   Enable debug flag
defaultroute (default = true)
   Enable default route
deletecivm (default = false)
   Delete cloud-init based VM
deleteisovm (default = false)
   Delete ISO base VM
deletevm (default = false)
   Delete VM
dhcp (default = true)
   Enable DHCP
distupgrade (default = false)
   Enable dist-upgrade
docker (default = false)
   Use docker
earlypackages (default = false)
   Enable early packages
executeracadm (default = false)
   Execute racadm cofngi
firstboot (default = disabled)
   Enable first boot
force (default = false)
   Force actions
forceall (default = false)
   Force all actions
fulliso (default = false)
   Perfom all ISO functions
geoip (default = true)
   Enable GeoIP
getiso (default = false)
   Get ISO
grubfile (default = false)
   Create GRUB file
grubparse (default = false)
   Enable GRUB parser
grubparseall (default = false)
   Enable all GRUB parsers
help (default = true)
   Enable help
hwekernel (default = true)
   Enable HWE kernel
installcodecs (default = false)
   Install codecs
installdrivers (default = false)
   Install drivers
installpackages (default = false)
   Install packages
installrequiredpackages (default = false)
   Install required packages
installserver (default = false)
   Install server
installuser (default = false)
   Enable install user
interactivemode (default = false)
   Run in interactive mode
ipv4 (default = true)
   Emable IPv4
ipv6 (default = true)
   Enable IPv6
isolinuxfile (default = false)
   Create isolinux file
justiso (default = false)
   Create ISO only
ksquiet (default = false)
   Enable Kickstart quiet mode
kstest (default = false)
   Perform Kickstart validation
kstext (default = false)
   Enable kickstart text mode
kvmpackages (default = false)
   Enable KVM packages
latepackages (default = false)
   Enable late packages
latest (default = false)
   Enable latest
listisos (default = false)
   List ISOS
listvms (default = false)
   List VMs
lockpassword (default = false)
   Lock password
lockroot (default = true)
   Lock root
mediacheck (default = false)
   Enable media check
multipath (default = false)
   Enable multipath
networkupdates (default = false)
   Enable network based updates
nomultipath (default = false)
   Enable no multipath
nounmount (default = false)
   Do not unmount ISOs etc after creating ISO
nvme (default = false)
   Enable NVMe
oldinstaller (default = false)
   Enable old installer
packageupdates (default = false)
   Enable package updates
packageupgrades (default = false)
   Enable package upgrades
plaintextpassword (default = false)
   Enable plain text passwords
preservesources (default = false)
   Preserve sources
printenv (default = false)
   Print environment
query (default = false)
   Enable query
refreshinstaller (default = false)
   Refresh installer
reorderuefi (default = false)
   Re-order UEFI
runchrootscript (default = false)
   Run chroot script
scpheader (default = false)
   Enable SCP header
searchdrivers (default = false)
   Enable search drivers
secureboot (default = true)
   Enable secure boot
serial (default = true)
   Enable serial
sshkey (default = true)
   Enable SSH key
strict (default = false)
   Enable strict mode
testmode (default = false)
   Enable test mode
unmount (default = true)
   Unmount ISO etc after creating ISO
updatesquashfs (default = false)
   Update squashfs
verbose (default = false)
   Enable verbose mode
zfs (default = false)
   Enable ZFS
zfsfilesystems (default = false)
   Enable XFS datasets
```

Information about actions:

```
./guige.sh --usage action

Usage: guige.sh --action [action]

action(s):
---------
checkdocker)
    Check Docker
checkracadm)
    Check racadm
checkshellcheck|shellcheck)
    Shellcheck script
checkworkdir|checkdirs)
    Check work directories
createansible)
    Create ansible
createautoinstall)
    Create autoinstall
createcivm)
    Create cloud-init based VM
createdockeriso)
    Create ISO using docker
createdockerisoandsquashfs)
    Create ISO and update squashfs using docker
createexport)
    Ceate export
createiso|fulliso)
    Create ISO
createisoandsquashfs)
    Create ISO and update squashfs
createisovm)
    Create ISO based VM
deletecivm)
    Delete cloud-init based VM
deleteisovm)
    Delete ISO based VM
getiso)
    Get ISO
help|printhelp)
    Print help
installreq*|checkreq*)
    Install/Check required packages
listalliso*|listiso*)
    List ISOs
listswitches)
    List switches
listvm)
    List VMs
printenv)
    Print environment
queryiso)
    Query ISO
runansible)
    Run ansible
runchrootscript)
    Run chroot script
runracadm)
    Run racadm
unmount)
    Unmount ISOs etc
usage|printusage)
    Print usage information
```

