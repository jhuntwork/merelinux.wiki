These steps walk through the manual process of creating a very minimal Mere Linux image for use as a starting point. Because this involves running the static Mere Linux pacman binary, _**a Linux system of some sort is required**_ for running the following commands.

# Setup an Environment

First, create a temporary directory, and change to it:
```shell
TMPDIR=$(mktemp -d)
cd $TMPDIR
```
Next, grab the latest Mere Linux pacman static binary and extract it:
```shell
curl -L http://repo.merelinux.org/stable/pacman-latest-x86_64.pkg.tar.xz | tar -xJf -
```
Create a location to mount our image and interact with it:
```shell
ROOT="${TMPDIR}/mere"
install -d $ROOT
```
# Create the Raw Image
Create a raw, blank disk image for holding our installation. The installation of a minimal Mere Linux system will only take up around 10Mb, so a 5Gb image is more than enough room.
```shell
IMG="${TMPDIR}/meredisk.img"
dd if=/dev/zero of=$IMG bs=1 count=0 seek=5G
```
The image will need a single partition on it and a filesystem.  Before we can do that, we need to attach it to a loopback device:
```shell
losetup -f $IMG
lodev=$(losetup -a | grep "$IMG" | cut -d: -f1)
```
The last command above should have populated the `lodev` variable with the name of a loop device, like `/dev/loop0`. If it hasn't, try using `lodev=$(losetup -j $IMG)`

Now we are ready to partition and create a file system:
```shell
parted -s $lodev mklabel msdos
parted -a optimal -s $lodev mkpart primary 0% 100%
parted -s $lodev set 1 boot on
lopart="${lodev}p1"
yes | mkfs.ext4 $lopart
```
The variable `lopart` above is being set to the device corresponding to the first partition on the loopback device we are using to interact with the raw disk image.

Mount the partition:
```shell
mount -o loop $lopart $ROOT
```
# Install Mere Linux
Now we can install the basic set of packages required to boot and login via ssh:
```shell
mkdir -p "${ROOT}/var/lib/pacman"
"${TMPDIR}/bin/pacman" --config "${TMPDIR}/etc/pacman.conf" \
  -Sy --noconfirm -r ${ROOT} \
  base-layout \
  pacman \
  busybox-static \
  dropbear \
  execline \
  linux \
  mksh \
  s6
```
# Configuration
Set the password. This example uses 'merepass' but use whatever you like:
```shell
yes merepass | chroot $ROOT /bin/passwd
```
The `dropbear` package was installed earlier, which provides a very lightweight, but functional ssh service. However, by default, Mere Linux services don't enable themselves to auto start at boot when installed. Since it is highly likely that you will want to ssh into this machine right away, enable the service manually:
```shell
ln -s ../available/dropbear ${ROOT}/etc/s6/services/enabled/
```
Configure and install the boot loader. This requires that your host system has the `extlinux` command, possibly provided by the `syslinux` package:
```shell
install -d ${ROOT}/boot/extlinux
cat >${ROOT}/boot/extlinux/extlinux.conf <<EOF
SERIAL 0
DEFAULT linux

LABEL linux
  KERNEL /boot/vmlinux
  APPEND root=/dev/sda1 quiet
EOF
extlinux -i ${ROOT}/boot/extlinux
```
Set up a default login screen:
```shell
clear >${ROOT}/etc/issue

cat >>${ROOT}/etc/issue <<EOF

 mere linux | \m \r


EOF
```
Set the hostname:
```shell
echo 'merelinux' >${ROOT}/etc/hostname
```
Setup a typical network configuration:
```shell
cat >${ROOT}/etc/network/interfaces <<EOF
auto lo eth0

iface lo inet loopback

iface eth0 inet dhcp
EOF
```
Add a basic hosts file:
```shell
cat >${ROOT}/etc/hosts <<EOF
127.0.0.1 localhost
EOF
```
# Finalize the Image
Unmount the image and deactivate the loopback device:
```shell
umount ${ROOT}
losetup -d $lodev
```
At this point, you have a 5Gb raw disk image containing a minimal, but fully functional Mere Linux system. To do something with it, you will likely need to transfer it over the network. If that is the case, you will no doubt want to compress it first:
```shell
xz $IMG
```
# Using the Image
The image at this point should be usable in a number of virtualized environments. Below I will outline using it with VirtualBox.

First, if you have compressed the image for transfer to another machine, decompress it:
```shell
xz -d merelinux.img
```
Change it to a native format for VirtualBox:
```shell
VBoxManage convertdd meredisk.img meredisk.vdi --format VDI
```
Now create a virtual machine as you might otherwise do through the VirtualBox interface. The default, lowest settings should well suffice for running a functional server. When adding a disk, just choose the existing `meredisk.vdi` image created above.

Before launching the machine, you will need to change at least two settings under _Settings->Network->Adapter 1->Advanced_:
  1. Change the 'Adapter Type' to 'Paravirtualized Network (virtio-net)'
  2. If you are using a 'NAT' interface, add a Port Forwarding rule for ssh. Simply add a port number for the host, like '10220' and port '22' for the Guest. Then when connecting via ssh you can do `ssh root@localhost -p 10220`

# Explore!
That should be enough to launch the image and explore what Mere Linux can do. Perhaps you'd be interested in setting up a lightweight web service and want packages like `nginx` to serve it. While the repository isn't completely fleshed out yet, there are a number of things already present. Run `pacman -Sl` to list all available packages, `pacman -Si` to show more info about them, and `pacman -Sy [packagename]` to install one.