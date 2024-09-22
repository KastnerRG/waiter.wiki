# Ubuntu 24.04 Installation Guide
Due to the exotic configuration of this server, it will be necessary to perform the Ubuntu install manually as the Ubuntu 24.04 server installer does not support ZFS.

To support this, you must have a Linux environment to boot into.  This can be a Linux live disk or an installation on a disk. For this guide, I have Ubuntu Server 24.04 installed on `/dev/nvme3n1`.

To perform the installation, we will be leveraging `debootstrap` and a few of the Arch Linux install tools.

## Prepare the technician operating system
Execute the following command to ensure that the dependencies are installed
```bash
sudo apt-get install -y debootstrap arch-install-scripts zfsutils-linux
```

## Prepare the disks
On the primary drive, we will add a specific partition to be our boot partition and fill the remainder of the drive with a ZFS partition.  Each of the remaining drives will have a ZFS partition that takes the remaining disk.  The final disk will be left untouched as it has our technician OS.

On `/dev/nvme0n1`, we will add the efi partition.
```bash
sudo fdisk /dev/nvme0n1
g
n
<enter>
<enter>
+1G
t
1
n
<enter>
<enter>
<enter>
w
```

On `/dev/nvme1n1` we will create one partition that spans the entire disk
```bash
sudo fdisk /dev/nvme1n1
g
n
<enter>
<enter>
<enter>
w
```


On `/dev/nvme2n1` we will create one partition that spans the entire disk
```bash
sudo fdisk /dev/nvme2n1
g
n
<enter>
<enter>
<enter>
w
```

Finally, we will leave `/dev/nvme3n1` untouched since it has the OS we are using to install.  My `lsblk` produces the following result:
```
NAME                      MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda                         8:0    1    0B  0 disk
sr0                        11:0    1 1024M  0 rom
nvme1n1                   259:0    0  3.6T  0 disk
└─nvme1n1p1               259:10   0  3.6T  0 part
nvme2n1                   259:1    0  3.6T  0 disk
└─nvme2n1p1               259:9    0  3.6T  0 part
nvme3n1                   259:2    0  3.6T  0 disk
├─nvme3n1p1               259:6    0    1G  0 part /boot/efi
├─nvme3n1p2               259:7    0    2G  0 part /boot
└─nvme3n1p3               259:8    0  3.6T  0 part
  └─ubuntu--vg-ubuntu--lv 252:0    0  100G  0 lvm  /
nvme0n1                   259:3    0  3.6T  0 disk
├─nvme0n1p1               259:13   0    1G  0 part
└─nvme0n1p2               259:14   0  3.6T  0 part
```

Finally, format the efi partition.

```bash
sudo mkfs.fat -F 32 -n boot /dev/nvme0n1p1
```

## Create the ZFS Pools
Since Waiter has four NVME SSDs, we will stripe them together into a single ZFS Pool.  We will then leverage multiple subpools to allow us to snapshot and restore the machine.  The pools are configured as follows

* `zpool`
  * `zpool/root` mounted to `/`
  * `zpool/home` mounted to `/home`

Create the main pool:
```bash
sudo zpool create \
    -o ashift=12 \
    -o autotrim=on \
    -O acltype=posixacl -O xattr=sa -O dnodesize=auto \
    -O compression=lz4 \
    -O normalization=formD \
    -O relatime=on \
    -O canmount=off -O mountpoint=none \
    zpool /dev/nvme0n1p2
```

Add two of the other drives to `zpool`
```bash
sudo zpool add zpool /dev/nvme1n1p1
sudo zpool add zpool /dev/nvme2n1p1
```

Confirm the size of the pool using `zpool list`.  The results should look like
```
NAME    SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
zpool  10.9T   828K  10.9T        -         -     0%     0%  1.00x    ONLINE  /mnt
```

To create the datasets
```bash
sudo zfs create -o mountpoint=legacy zpool/root
sudo zfs create -o mountpoint=legacy zpool/home

sudo mkdir -p /mnt
sudo mount -t zfs zpool/root /mnt
sudo mkdir /mnt/home
```

## Mount the efi file system
The following commands will mount the partitions in preparation for installing Ubuntu to them.
```bash
sudo mkdir /mnt/boot
sudo mount /dev/disk/by-label/boot /mnt/boot
```

## Mount tmpsfs
This is a required part of the install of Ubuntu.  It is necessary to store lock files.
```bash
sudo mkdir /mnt/run
sudo mount -t tmpfs tmpfs /mnt/run
sudo mkdir /mnt/run/lock
```

## Install the operating system
This installs the basic operating system.  `/etc/fstab` or bootloaders are not setup during this.
```
sudo debootstrap noble /mnt 
```

Configure the hostname
```bash
echo "waiter" | sudo tee /mnt/etc/hostname
```

Assuming you are using an installed instance of Ubuntu 24.04, you can copy the existing sources to the new install.
```bash
sudo cp /etc/apt/sources.list /mnt/etc/apt/sources.list
sudo cp -r /etc/apt/sources.list.d /mnt/etc/apt
```

Configure the network adapters by running `sudo vim /mnt/etc/netplan/01-netcfg.yaml` and setting the content to
```
network:
  version: 2
  ethernet:
    eno1np0:
      dhcp4: true
    eno2np1:
      dhcp4: true
```

## Chroot into the new system
```bash
sudo mount --make-private --rbind /dev  /mnt/dev
sudo mount --make-private --rbind /proc /mnt/proc
sudo mount --make-private --rbind /sys  /mnt/sys
sudo chroot /mnt /bin/bash
```

## Configure the system
Update the system
```bash
apt-get update
apt-get upgrade -y
```

Ensure that `en_US.UTF-8` is available.
```bash
dpkg-reconfigure locales tzdata keyboard-configuration console-setup
```

Install a text editor
```bash
apt-get install -y vim
```

Set the root password
```bash
passwd
```

## Install the bootloader
Create the efi filesystem
```bash
mkdir -p /boot/efi/grub
apt install --yes \
    grub-efi-amd64 grub-efi-amd64-signed linux-image-generic \
    shim-signed zfs-initramfs zsys
```
* Ignore any error messages saying Module zfs not found and couldn't connect to zsys daemon. The first seems to occur due to a version mismatch between the Live CD kernel and the chroot environment, but this is irrelevant since the module is already loaded. The second may be caused by the first but either way is irrelevant since zed is started manually later.

Since we are not in a dual boot system, we can remove the `os-prober`.
```bash
apt purge --yes os-prober
```

Update the initramfs
```bash
update-initramfs -c -k all
```

Disable memory zeroing.  This addresses a bug with ZFS expecting behavior of an earlier 5.x Linux kernel:
```
vim /etc/default/grub
# Add init_on_alloc=0 to: GRUB_CMDLINE_LINUX_DEFAULT
# Save and quit (or see the next step).
update-grub
```

Install grub
```bash
grub-install --target=x86_64-efi --efi-directory=/boot/efi \
    --bootloader-id=ubuntu --recheck --no-floppy
```

## Configuration
To allow further configuration, let's enable ssh
```bash
apt-get install -y openssh-server

vim /etc/ssh/sshd_config
# Set: PermitRootLogin yes
```

## Get ready to reboot into the new system
First, exit the chroot with `exit`.

The delete the bootloader from our technician system.  We will not be using it any further.
```bash
sudo rm -rf /boot/efi/EFI/ubuntu
```

Lastly, reboot into the new system
```bash
sudo reboot
```


## References
* https://wiki.archlinux.org/title/Install_Arch_Linux_on_ZFS
* https://nixos.wiki/wiki/ZFS
* https://openzfs.github.io/openzfs-docs/Getting%20Started/Ubuntu/Ubuntu%2022.04%20Root%20on%20ZFS.html
