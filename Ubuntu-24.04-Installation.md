# Ubuntu 24.04 Installation Guide
Due to the exotic configuration of this server, it will be necessary to perform the Ubuntu install manually as the Ubuntu 24.04 server installer does not support ZFS.

To support this, you must have a Linux environment to boot into.  This can be a Linux live disk or an installation on a disk. For this guide, I have Ubuntu Server 24.04 installed on `/dev/nvme3n1`.

To perform the installation, we will be leveraging `debootstrap` and a few of the Arch Linux install tools.

## Prepare the technician operating system
Execute the following command to ensure that the dependencies are installed
```bash
sudo apt-get install -y debootstrap arch-install-scripts
```

## Prepare the disks
Since Waiter has four NVME SSDs, we will stripe them together into a single ZFS Pool.  We will then leverage multiple subpools to allow us to snapshot and restore the machine.  The pools are configured as follows

* `zpool`
  * `zpool/root` mounted to `/`
  * `zpool/home` mounted to `/home` 

## References
* https://wiki.archlinux.org/title/Install_Arch_Linux_on_ZFS
* https://nixos.wiki/wiki/ZFS
* https://openzfs.github.io/openzfs-docs/Getting%20Started/Ubuntu/Ubuntu%2022.04%20Root%20on%20ZFS.html
