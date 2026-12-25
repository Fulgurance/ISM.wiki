# Welcome to the ISM Guide!

> **Experimental guide**  
> This guide follows the `master` branch. Commands and port definitions can change together. Use matching versions of ISM and the ports, and take a VM snapshot before you begin.

## 1. Introduction

This guide walks you through building an x86-64 Linux system with ISM in VirtualBox. You'll start from a Kubuntu live session, build the base system and a KDE Plasma desktop with OpenRC, then configure GRUB for UEFI boot.

## 2 - Setup
All tests are performed under a virtual machine with _VirtualBox_ and by using the _Kubuntu LiveCD_.

First start a new virtual machine from the _Kubuntu LiveCD_:

_**Minimal hardware requirements (for the virtual machine)**_.:
* 100GiB of storage
* 16GiB of RAM
* EFI enabled
***

**BEFORE THE NEXT STEP, FORMAT AND MOUNT THE PARTITION YOU NEED IN /mnt/ism**

**_Apart of the /boot/efi directory, all files and directories in /mnt/ism should be owned by the ism user, not root._**

***

Then install all required tools to build the crosstool chain on the host system (Kubuntu).
Just run:
```bash
sudo apt update
sudo apt install build-essential gawk crystal texinfo autoconf automake bison \
    meson ninja-build patch git gdisk util-linux e2fsprogs pkg-config \
    libssl-dev libevent-dev libgc-dev libpcre2-dev libyaml-dev libgmp-dev zlib1g-dev
```

Create the required group and user for ISM:
```bash
sudo groupadd -g 250 -r ism
sudo useradd -g 250 -u 250 -m -d /var/lib/ism -s /bin/bash -r ism
```

Now clone the ISM git repository, and install ISM:
```bash
git clone https://github.com/fulgurance/ism
cd ism
crystal build --release Main.cr -o ism
sudo mv ism /usr/bin/ism
cd ..
sudo mv ism /usr/lib/ism
sudo chown root:root /usr/bin/ism
sudo chmod ugo+s /usr/bin/ism
```

### ISM configuration

We will start to configure ISM to setup the root path, a proper make option to reduce the compilation time, synchronize the ports.

So first , set the root path where we will install the new system:
~~~bash
ism settings -srp /mnt/ism
~~~

_(Optional)_: Set an appropriate job number, adapted to your virtual machine capacity (replace by the correct number), for the host and the new system:
~~~bash
ism settings system -smo -j8
ism settings chroot -smo -j8
~~~

Open first the ports in your new system:
~~~bash
ports=(
    Archivers-Main
    BaseLibraries-Main
    Bootloaders-Main
    Components-Main
    DatabaseLibraries-Main
    DisplayManagers-Main
    FileSystems-Main
    Firmwares-Main
    Fonts-Main
    GraphicsLibraries-Main
    GraphicsSoftwares-Main
    Implementations-Main
    InitSystems-Main
    InputDriverLibraries-Main
    InputDrivers-Main
    KdeBase-Main
    KdeSoftwares-Main
    Kernels-Main
    MultimediaLibraries-Main
    MultimediaSoftwares-Main
    NetworkingLibraries-Main
    NetworkingSoftwares-Main
    OfficeSoftwares-Main
    PerlLibraries-Main
    ProgrammingLanguages-Main
    ProgrammingTools-Main
    PythonLibraries-Main
    QtLibraries-Main
    RustLibraries-Main
    SecurityLibraries-Main
    SecuritySoftwares-Main
    Sgml-Main
    Shells-Extra
    Shells-Main
    SystemBase-Main
    SystemGroups-Main
    SystemTimezones-Main
    SystemUsers-Main
    Terminals-Main
    TextEditors-Main
    Utilities-Main
    VideoDrivers-Main
    VirtualizationSoftwares-Main
    WebBrowsers-Main
    WindowManagers-Main
    Xml-Main
    XorgBase-Main
)

for port in "${ports[@]}"; do
    ism port open "https://github.com/Fulgurance/$port" || break
done
~~~

Now we synchronize them to get the last updates:
~~~bash
ism port synchronize
~~~

ISM is now ready to use !

## 3 - Install the system base

In this section, we will start now to install the cross toolchain and some temporary tools needed for the next steps.

First we must setup the system components. You can setup them manually or run the following command to setup them all with default values (everything will be disable by default):

~~~bash
ism system component -sa
~~~

Just before we install the minimal tools for a chroot, we need first to set the desire kernel, the default C library and the targeted architecture, or ism will complain about unselected unique dependencies:

~~~bash
ism software kernel-sources -sd linux-kernel-sources
ism software c-library -sd glibc
ism software architecture -sd x86
~~~

Now, start to install the minimal stuff for a chroot under the new system:
~~~bash
ism software install systembase
~~~

ISM will calculate all the dependencies we need , and just enter **y** for yes and then press enter to start the installation of the main base.

## 4 - Install the desired configuration

Then we can start to install a full plasma desktop environment.

The main configuration is managed by a virtual software called **SystemConfiguration**.

**SystemConfiguration** have as options other virtual softwares those manage the main components of the system.
By this options, you can select the **bootloader, kernel, init system, the used filesystems, languages, timezones, shells, loggers, crons, windowmanagers, desktop environments, display managers** and graphical **servers**.

First for each components, we will select the options we need/want. We will in this example enable the support for the Openrc init.

~~~bash
ism software bootloader -eo grub
ism software grub -eo efibootmgr
ism software init -eo openrc
ism software filesystem -eo dosfstools
ism software filesystem -eo btrfs-progs
ism software filesystem -eo e2fsprogs
ism software language -eo english
ism software timezone -eo europe
ism software europe -eo london
ism software shell -eo bash
ism software cron -eo cronie
ism software logger -eo sysklogd
ism software windowmanager -eo kwin
ism software desktopenvironment -eo plasma-desktop
ism software displaymanager -eo sddm
ism software graphicalserver -eo xwayland
ism software graphicalserver -eo wayland
ism software graphicalserver -eo xorg-server
ism software alsa-lib -eo elogind
ism software libxkbcommon -eo wayland
ism software modemmanager -eo elogind
ism software polkit -eo elogind
ism software udisks -eo btrfs-progs
ism software udisks -eo dbus
ism software udisks -eo dosfstools
ism software udisks -eo elogind
ism software gtk -eo wayland
ism software gtk -eo wayland-protocols
ism software eudev -eo openrc
ism software alsa-utils -eo openrc
ism software @networkingSoftwares-main:dhcpcd -eo openrc
ism software networkmanager -eo openrc
ism software acpid -eo openrc
ism software chrony -eo openrc
ism software @utilities-main:cronie -eo openrc
ism software dbus -eo openrc
ism software power-profiles-daemon -eo openrc
ism software sysklogd -eo openrc
ism software tlp -eo openrc
ism software init -eo openrc
ism software wpa-supplicant -eo openrc
ism software elogind -eo openrc
~~~

Now we can install the configuration we setup:

~~~bash
ism software install systemconfiguration
~~~

Now actually, you finished to install all needed softwares for the very first base of your new linux system. 

## 5 - Preparation for chroot
We are ready now to perform a chroot under the generated system to prepare the last details to be able to boot our new system properly.

First, we will install in our new system **ism**. For that, first install the required dependencies:
~~~bash
ism software install crystal git
~~~

Mount the uefi partition:

~~~bash
sudo mount -t efivarfs none /mnt/ism/sys/firmware/efi/efivars
~~~

Then we can chroot under our system:

~~~bash
sudo chroot /mnt/ism
~~~

Now clone the ism repository and then install it:

~~~bash
git clone https://github.com/fulgurance/ism
mv ism /usr/lib/ism
cd /usr/lib/ism
crystal build --release Main.cr -o ism && cp ism /usr/bin/ism && rm ism && chmod ugo+s /usr/bin/ism && cd
~~~

The system is ready to setup the last things we need !

## 6 - Last setup before reboot

First under the chroot, we will install few softwares we will need.

~~~bash
ism software install nano \
                     iproute2 \
                     chrony \
                     dejavu-fonts-ttf \
                     alsa-utils \
                     sudo \
                     konsole \
                     upower \
                     tlp \
                     acpid \
                     power-profiles-daemon \
                     kbd \
                     procps-ng
~~~

**Then configure the file /etc/fstab (this step depend how your partition the new system)**.
The following text is just an example:

```bash
# <fs>                  <mountpoint>    <type>          <opts>                                          <dump/pass>

/dev/sda1               /boot           btrfs           defaults                                        0    2
/dev/sda2               /               btrfs           defaults                                        0    1
```

Set the hostname in **/etc/hostname**:
~~~bash
hostname
~~~

Now we will enable the required services:

~~~bash
rc-update add acpid default
rc-update add tlp default
rc-update add sysklogd boot
rc-update add alsasound boot
rc-update add dhcpcd default
rc-update add wpa-supplicant default
rc-update add networkmanager default
rc-update add elogind boot
rc-update add dbus default
rc-update add display-manager default
rc-update add udev sysinit
rc-update add udev-trigger sysinit
rc-update add chronyd default
rc-update add power-profiles-daemon default
~~~

Then we will setup the bootloader.
First we will need to configure the kernel.

~~~bash
cd /usr/src/main-kernel-sources && make menuconfig
~~~

When you are happy with the configuration, now you can start to build it (substitute the number by the appropriate one for your virtual machine):

~~~bash
make -j8 modules_prepare && make -j8 && make -j8 modules_install && make -j8 install
~~~

Now we will install the bootloader:

~~~bash
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=ISM
~~~

Setup the **/etc/default/grub** file according to your partition scheme.
This is the minimal variables you will need to set (this is just an example):

~~~bash
GRUB_DISTRIBUTOR="ISM"
GRUB_CMDLINE_LINUX_DEFAULT="root=/dev/sda2 root_trim=yes selinux=0 enforcing=0 quiet"
GRUB_GFXPAYLOAD_LINUX=keep
~~~

Name the generated boot files and copy the current kernel config into /boot:

~~~bash
cd /boot && mv System.map System.map-linux-6.11.0 && mv vmlinuz vmlinuz-linux-6.11.0 && cp /usr/src/main-kernel-sources/.config /boot/config-linux-6.11.0
~~~

### **(Optional: Initramfs)**

If it is required for your system, you can generate an initramfs, like to unlock encrypted filesystem for example:

**With Ugrd (Recommended):**
~~~bash
ism software install @bootloaders-main:ugrd
ugrd --force-out /boot/initramfs-6.11.0.cpio.xz
~~~

**With Dracut:**
~~~bash
ism software install @bootloaders-main:dracut
dracut --force --kver=6.11.0 /boot/initramfs-6.11.0.img
~~~

### **(Optional: Enable lvm and encryption at boot)**

If it is required for your system, you can enable encryption via dmcrypt and lvm support at boot time:

~~~bash
rc-update add lvm boot
rc-update add dmcrypt boot
~~~

Then we can finally build the grub configuration:

~~~bash
grub-mkconfig -o /boot/grub/grub.cfg
~~~

And finally create a new user in the required groups to run sudo and use plasma properly:

~~~bash
useradd -m -G wheel,video,plugdev fulgurance
passwd fulgurance
~~~

And now before the reboot, just set the default display manager for your system in the file **/etc/conf.d/display-manager**:

~~~bash
DISPLAYMANAGER="sddm"
~~~

# Conclusion

As you can see now, even the project is still in test, bit experimental at some part, it start to be really usable.
I hope you will appreciate the work already done.

_Enjoy !_