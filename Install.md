# Installing LightCube OS

## Boot From the Live CD

Grab the iso from here: http://dev.lightcube.us/pub/LightCubeOS/testing/lightcubecd-4.iso

Burn it, boot from it and follow the rest of the instructions on this page.

## Partition Setup

The following commands use sda as the disk, you should use whatever device is appropriate for your hardware.

Create a new, empty disk label.
<pre>
parted /dev/sda -s mklabel msdos
</pre>

Create the partition layout. This example uses a 300MB boot partition, 1024MB for swap space and the rest for the root partition.
<pre>
parted /dev/sda -s mkpart primary 1MB 300MB
parted /dev/sda -s mkpart primary 300MB 1324MB
parted /dev/sda -s mkpart primary 1324MB 100%
</pre>

Format the partitions
<pre>
mkfs.ext4 /dev/sda1
mkswap /dev/sda2
mkfs.xfs /dev/sda3
</pre>

## Prepare the Install Environment

Mount all necessary partitions
<pre>
swapon /dev/sda2
mount /dev/sda3 /mnt
mkdir /mnt/{boot,dev,proc,sys}
mount /dev/sda1 /mnt/boot
mount --bind /dev /mnt/dev
mount -t proc proc /mnt/proc
mount -t sysfs sysfs /mnt/sys
</pre>

## Install the Base System

First, be sure you are pointing at the right repository. The 'stable' version isn't quite stable yet, so for now, use 'testing'
<pre>
sed -i 's/stable/testing/' /usr/lib/smart/distro.py
</pre>

Now, make sure that smart has the latest repository information
<pre>
smart update
</pre>

Install the base system
<pre>
smart install -o rpm-root=/mnt base-system
</pre>

Move the rpm db logs to their proper location
<pre>
mv /mnt/var/lib/rpm/log.* /mnt/var/lib/rpm/log/
</pre>

And make sure the final system will also use the testing repository:
<pre>
cp /usr/lib/smart/distro.py /mnt/usr/lib/smart/
</pre>

## Configure the System

The rest of the commands will be done _inside_ our newly installed system. We can accomplish that by performing a Change Root command:
<pre>
chroot /mnt /bin/bash --login
</pre>
 
Now we need to edit the _**/etc/fstab**_ file to look like below. 
<pre>
# filesystem    mount-point    fs-type    options         dump    fsck-order
/dev/sda1       /boot          ext4       defaults        1       2
/dev/sda2       swap           swap       pri=1           0       0
/dev/sda3       /              xfs        defaults        1       1
proc            /proc          proc       defaults        0       0
sysfs           /sys           sysfs      defaults        0       0
devpts          /dev/pts       devpts     gid=4,mode=620  0       0
tmpfs           /var/run       tmpfs      defaults        0       0
</pre>

Create the _**/etc/shadow**_ and _**/etc/gshadow**_ files by doing:
<pre>
pwconv
grpconv
</pre>

Set a root password. Type the following and follow the prompts
<pre>
passwd
</pre>

Some networking defaults:
<pre>
sed -i 's/HOSTNAME=/&somehost.somedomain.com/' /etc/default/rc.site
echo '127.0.0.1 localhost.localdomain localhost somehost.somedomain.com somehost' > /etc/hosts
</pre>

Set the local timezone:
<pre>
cp /usr/share/zoneinfo/America/New_York /etc/localtime
</pre>

Set up the eth0 interface with DHCP. Edit _**/etc/network/ifconfig.eth0**_ to look like:
<pre>
ONBOOT=yes
SERVICE=dhclient
DHCP_START=""
DHCP_STOP="-r"
PRINTIP=yes
PRINTALL=yes
</pre>

Or, if you want to use a static IPv4 address, the format is:
<pre>
ONBOOT=yes
SERVICE=ipv4-static
IP=192.168.1.100
PREFIX=24 # The number of bits to mask off for the network, this example is equal to 255.255.255.0
BROADCAST=192.168.1.255
GATEWAY=192.168.1.1
</pre>

If you choose static, you'll also need to edit your DNS in the _**/etc/resolv.conf**_ file:
<pre>
nameserver 8.8.8.8
nameserver 4.2.2.2
</pre>

Set up the boot loader:
<pre>
grub-install /dev/sda
grub-mkconfig -o /boot/grub/grub.cfg
</pre>

That's it! Now you should be able to unmount the attached partitions and reboot
<pre>
umount /mnt/{proc,sys,dev,boot,}
reboot
</pre>