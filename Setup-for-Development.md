# Setup for Development

Note: *This page is outdated and will be updated very soon*

Create a separate file system:
```shell
dd if=/dev/zero of=disk.img bs=1 count=1 seek=100G
yes | mkfs.ext4 disk.img
mkdir /mere
mount -o loop disk.img /mere
```
Grab the pacman static binary and extract it:
```
mkdir /tmp/pacman
cd /tmp/pacman
curl -L http://repo.merelinux.org/stable/pacman-4.2.1-3-x86_64.pkg.tar.xz | tar -xJf -
```
Prepare pacman and install a base suite of packages useful for building:
```
mkdir -p /mere/var/lib/pacman
/tmp/pacman/bin/pacman -Sy --noconfirm \
  --config /tmp/pacman/etc/pacman.conf -r /mere \
  base-layout pacman-build vim-extra git lxc acl busybox
```