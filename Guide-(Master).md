# Welcome to the ISM Guide!

> **Experimental guide**  
> This guide follows the `master` branch. Commands and port definitions can change together. Use matching versions of ISM and the ports, and take a VM snapshot before you begin.

## 1. Introduction

This guide walks you through building an x86-64 Linux system with ISM in VirtualBox. You'll start from a Kubuntu live session, build the base system and a KDE Plasma desktop with OpenRC, then configure GRUB for UEFI boot.

You'll work in three different environments.

| Environment | What you'll do |
|---|---|
| Kubuntu live session | Prepare the disk, build ISM and mount the target system at `/mnt/ism`. |
| ISM account | Choose components, set build options and install software. |
| Target chroot | Configure the installed system before its first boot. |

## 2. Set up the virtual machine

Allow at least **100 GiB of disk space** and **16 GiB of RAM** for the VM. Enable EFI in VirtualBox before starting the Kubuntu live image. A full Plasma build can require additional space for sources and temporary files.

### Prepare the target disk

In Kubuntu, identify the VM's disk and confirm that the live session booted in UEFI mode.

```bash
lsblk -f
test -d /sys/firmware/efi && echo "UEFI boot confirmed"
```

Use the partition manager to create and format a FAT32 EFI system partition and a Linux root partition on the **empty VM disk**. Formatting erases existing data. The examples below assume `/dev/sda1` is the EFI partition and `/dev/sda2` is the Btrfs root partition. Substitute the devices shown by `lsblk`.

```bash
sudo mkdir -p /mnt/ism
sudo mount /dev/sda2 /mnt/ism
findmnt --mountpoint /mnt/ism
```

Check the mounted device before continuing. In this layout, `/boot` is part of the root filesystem. The EFI partition will be mounted at `/boot/efi`.

### Install the host tools and create the ISM account

```bash
sudo apt update
sudo apt install build-essential gawk crystal texinfo autoconf automake bison \
    meson ninja-build patch git gdisk util-linux e2fsprogs pkg-config \
    libssl-dev libevent-dev libgc-dev libpcre2-dev libyaml-dev libgmp-dev zlib1g-dev
crystal --version
command -v setpriv
```

The current ISM source was tested with Crystal 1.22.3. If Kubuntu supplies an older compiler that cannot build ISM, install a compatible Crystal release before proceeding.

Check that UID and GID 250 are available with `getent passwd 250` and `getent group 250`. If either belongs to an unrelated account, stop and resolve the conflict first.

```bash
sudo groupadd --system --gid 250 ism
sudo useradd --system --uid 250 --gid ism --create-home --home-dir /var/lib/ism --shell /bin/bash ism
sudo chown ism:ism /mnt/ism
sudo -u ism mkdir -p /mnt/ism/boot/efi
sudo mount /dev/sda1 /mnt/ism/boot/efi
findmnt -R /mnt/ism
```

Change ownership only on the empty target root. ISM assigns ownership and permissions as it installs files. Never recursively change ownership of a populated target.

### Build and install ISM on Kubuntu

Use a fresh checkout of the source you intend to test. If you already have an ISM source archive, extract it into an empty directory and enter the directory containing `Main.cr` instead of cloning the repository.

```bash
git clone --branch master https://github.com/Fulgurance/ism.git
cd ism
crystal build --release Main.cr -o ism
sudo install -d -m 0755 /usr/lib/ism
sudo cp -R ISM Main.cr RequiredLibraries.cr /usr/lib/ism/
sudo chown -R root:root /usr/lib/ism
sudo install -o root -g root -m 6755 ism /usr/bin/ism
```

ISM uses the source files in `/usr/lib/ism` to compile installation tasks. Keep them in sync with the executable. Only install trusted source and restrict membership in the `ism` group to trusted administrators.

### Configure the target

Start a shell as the ISM account. Run the remaining commands in Sections 2–4 in this shell.

```bash
sudo -iu ism
ism version show
ism settings setrootpath /mnt/ism
ism settings show
```

Confirm that the installation root is `/mnt/ism/`. The following optional settings allow up to eight parallel jobs. Reduce the number if the VM runs low on memory.

```bash
ism settings system setmakeoptions -j8
ism settings chroot setmakeoptions -j8
```

### Open and synchronise the ports

Ports contain software, component and implementation descriptions. Choose either remote repositories or a matching local ports directory before running the loop. The following Bash loop opens the full set used by this guide. It stops at the first error so you can check the failing port.

```bash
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
    LanguageModels-Main
    MultimediaLibraries-Main
    MultimediaSoftwares-Main
    NetworkingLibraries-Main
    NetworkingSoftwares-Main
    OfficeSoftwares-Main
    ProgrammingLanguages-Main
    ProgrammingTools-Main
    QtLibraries-Main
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
```

If a port is unavailable remotely, open a matching local copy and continue with the remaining ports. For example, `ism port open /path/to/Implementations-Main` opens a local port. Replace the example path with a directory readable by the ISM account. For a complete ports archive, you can replace the URL inside the loop with `"/path/to/ports/$port"`. Use a plain directory without `.git` if you want ISM to read uncommitted changes from an extracted working tree.

After opening all the ports, synchronise them and inspect the available choices.

```bash
ism port synchronize
ism component show
ism implementation Argp show
```

ISM uses precompiled dependency graphs when available. The usual installation workflow requires no manual graph compilation.

## 3. Choose the base system

The system plan replaces the old `SystemConfiguration` package. Components describe the choices that shape your system. ISM finds the software and dependencies needed to implement them.

Use `select` for a single choice and `activate` for components that accept several providers.

```bash
ism component Architecture select X86
ism component Kernel select Linux-Kernel-Sources
ism component C-Library select Glibc
ism component Init select Openrc
ism component Shell activate Bash
ism component FileSystem activate Btrfs-Progs
ism component FileSystem activate Dosfstools
ism component FileSystem activate E2fsprogs
ism component Bootloader select Grub
ism component Cron select Cronie
ism component Logger select Sysklogd
```

For this x86-64 build, leave additional 32-bit ABIs disabled. Choose your C library carefully. Switching between Glibc and Musl on an existing system is a system migration.

### Set the language and time zone

Choose a default locale and a time zone before resolving the plan. They are independent. This example uses British English and London time.

```bash
ism component Language select en_GB.UTF-8
ism component Timezone select Europe/London
ism plan show
```

To make French available as an additional locale, run `ism component Language activate fr_FR.UTF-8`. The default remains British English. The Language and Timezone components manage `/etc/locale.conf` and `/etc/localtime`.

You can run `ism plan resolve` here to build the base first. For a single installation that includes Plasma, continue to Section 4 before resolving. ISM brings in SystemBase and the cross-toolchain through the selected requirements.

## 4. Install KDE Plasma

### Select the desktop components

```bash
ism component GraphicalServer activate Wayland-Protocols
ism component GraphicalServer activate Xwayland
ism component GraphicalServer activate Xorg-Server
ism component WindowManager activate Kwin
ism component DesktopEnvironment activate Plasma-Desktop
ism component DisplayManager activate Display-Manager-Init
ism component DisplayManager activate Sddm
```

`Display-Manager-Init` supplies the OpenRC service. SDDM supplies the graphical login screen.

### Enable software options

Use `enableoption` once per option. The port prefix disambiguates packages such as Cronie, which also has system user and group definitions.

```bash
ism software Grub enableoption Efibootmgr
ism software Alsa-Lib enableoption Elogind
ism software Libxkbcommon enableoption Wayland
ism software ModemManager enableoption Elogind
ism software Polkit enableoption Elogind
ism software Udisks enableoption Btrfs-Progs
ism software Udisks enableoption Dbus
ism software Udisks enableoption Dosfstools
ism software Udisks enableoption Elogind
ism software Gtk enableoption Wayland
ism software Gtk enableoption Wayland-Protocols
ism software Eudev enableoption Openrc
ism software Alsa-Utils enableoption Openrc
ism software NetworkManager enableoption Openrc
ism software Acpid enableoption Openrc
ism software Chrony enableoption Openrc
ism software @Utilities-Main:Cronie enableoption Openrc
ism software Dbus enableoption Openrc
ism software Power-Profiles-Daemon enableoption Openrc
ism software Sysklogd enableoption Openrc
ism software Elogind enableoption Openrc
```

This example uses NetworkManager and Power Profiles Daemon. If you prefer standalone DHCP and Wi-Fi services or TLP, adjust the options and OpenRC services to match your choices.

### Review and apply the plan

```bash
ism plan show
ism plan resolve
```

`show` displays your selections and pending changes. `resolve` calculates the required installations and rebuilds. Review any security advisories, the affected versions and the proposed operations before confirming with **y** and **Enter**.

If a build fails, check the phase and log path in the error message. Correct the problem and run `ism plan resolve` again. ISM can resume from a compatible checkpoint. A change to the build settings may require a fresh build.

### Install additional software

Once the plan has been applied, individual software requests take effect immediately after confirmation. You don't need to resolve the plan again unless a pending component change affects the request.

```bash
ism software install Crystal Git Nano Iproute2 Chrony Dejavu-Fonts-Ttf
ism software install Alsa-Utils Sudo Konsole Upower Acpid Power-Profiles-Daemon Kbd Procps-Ng
ism software install Xkbcomp Xauth
```

The Xorg application, font and library bundles have been removed. This example requests the keyboard compiler, X authentication utility and desktop fonts explicitly.

If you need an initramfs for the root filesystem or storage controller, install a generator before entering the chroot. The example in Section 6 uses `ism software install Dracut`.

## 5. Prepare the chroot

### Install ISM in the new system

The target needs its own ISM executable built with the target's Crystal compiler. Use the same source you installed on Kubuntu. From the **ISM account on Kubuntu**, unlock the target's protected directories for this manual installation, then return to your regular Kubuntu shell.

```bash
ism security unlocksystem
exit
```

In **Kubuntu**, confirm that the target and EFI partition are still mounted. Check the target's ISM account and make sure `setpriv` is available. If it is missing, rebuild Util-Linux from the host using the updated port before continuing.

```bash
findmnt -R /mnt/ism
sudo chroot /mnt/ism id ism
sudo chroot /mnt/ism /bin/bash -c 'command -v crystal && command -v setpriv'
```

Prepare the virtual filesystems for the chroot. Check `findmnt -R /mnt/ism` first and skip any mounts that are already present. The recursive bind of `/sys` includes the live session's EFI variables when they are mounted.

```bash
sudo mkdir -p /mnt/ism/{dev,proc,sys,run}
sudo mount --rbind /dev /mnt/ism/dev
sudo mount --make-rslave /mnt/ism/dev
sudo mount -t proc proc /mnt/ism/proc
sudo mount --rbind /sys /mnt/ism/sys
sudo mount --make-rslave /mnt/ism/sys
sudo mount -t tmpfs tmpfs /mnt/ism/run
```

Copy the trusted source into the fresh target. Compile as `ism`, then install the binary as root.

```bash
sudo install -d -m 0755 /mnt/ism/usr/lib/ism
sudo cp -R /usr/lib/ism/{ISM,Main.cr,RequiredLibraries.cr} /mnt/ism/usr/lib/ism/
sudo chown -R root:root /mnt/ism/usr/lib/ism
sudo HOME=/var/lib/ism chroot --userspec=ism:ism /mnt/ism /bin/bash -c 'cd /usr/lib/ism && crystal build --release Main.cr -o /var/lib/ism/ism'
sudo chroot /mnt/ism install -o root -g root -m 6755 /var/lib/ism/ism /usr/bin/ism
sudo -iu ism ism security locksystem
```

If a step fails, restore protection with `sudo -iu ism ism security locksystem` before leaving the VM unattended.

To run ISM inside the target, enter the chroot as `ism`. Verify that the target's own installation root is `/`. Exit this shell before starting the next section.

```bash
sudo HOME=/var/lib/ism chroot --userspec=ism:ism /mnt/ism /bin/bash
ism settings show
ism plan show
exit
```

For background on these mounts, see [Preparing Virtual Kernel File Systems in Linux From Scratch](https://www.linuxfromscratch.org/lfs/view/stable/chapter07/kernfs.html).

## 6. Prepare for the first boot

In Kubuntu, record the UUIDs of the root and EFI partitions. Then enter the target as **root** for the remaining system administration tasks.

```bash
lsblk -f
sudo chroot /mnt/ism /bin/bash
```

### Configure the filesystems and hostname

Edit `/etc/fstab` with `nano /etc/fstab`. Preserve any other entries your system needs. Replace both placeholders with the UUIDs you recorded. This example assumes a Btrfs root without a separate boot partition or a custom subvolume.

```fstab
# Device           Mount point  Type   Options     Dump  Pass
UUID=ROOT-UUID     /            btrfs  defaults    0     0
UUID=EFI-UUID      /boot/efi    vfat   umask=0077  0     2
```

Choose a hostname and verify the filesystem table.

```bash
printf '%s\n' ism-desktop > /etc/hostname
findmnt --verify --tab-file /etc/fstab
```

### Check OpenRC and SDDM

ISM enables automatic service deployment by default. Check what the installers have already registered.

```bash
rc-update show -v
```

Use the following commands only for services that are installed and missing from the intended runlevel.

```bash
rc-update add udev sysinit
rc-update add udev-trigger sysinit
rc-update add alsasound boot
rc-update add elogind boot
rc-update add dbus default
rc-update add sysklogd default
rc-update add cronie default
rc-update add networkmanager default
rc-update add chronyd default
rc-update add acpid default
rc-update add power-profiles-daemon default
rc-update add display-manager default
```

In `/etc/conf.d/display-manager`, set the following value and preserve the other settings.

```bash
DISPLAYMANAGER="sddm"
```

### Check the kernel and prepare an initramfs if needed

ISM builds the kernel automatically by default and installs the versioned boot image, configuration and system map. Check the installed files before configuring GRUB.

```bash
ls -l /boot/vmlinuz-* /boot/config-* /boot/System.map-*
ls -l /lib/modules/
```

Choose the image you intend to boot. Enter the exact release suffix when prompted. For example, if the image is `vmlinuz-6.17.7-selinux`, enter `6.17.7-selinux`. In a chroot, `uname -r` reports the live system's kernel.

```bash
read -r -p 'Installed kernel release: ' release
ls -l "/boot/vmlinuz-$release" "/boot/config-$release" "/boot/System.map-$release"
grep -E '^CONFIG_(BTRFS_FS|EXT4_FS|BLK_DEV_INITRD|SATA_AHCI|BLK_DEV_NVME)=' "/boot/config-$release"
```

Stop if the selected files are missing. For a direct boot without an initramfs, the kernel must have built-in support for the root filesystem and the VM's storage controller. For example, `CONFIG_BTRFS_FS=m` means Btrfs is a module. A Btrfs root then needs an initramfs that loads it, or a kernel rebuilt with `CONFIG_BTRFS_FS=y`.

If you installed Dracut, verify that the matching module directory exists and generate an image for the chosen release.

```bash
test -d "/lib/modules/$release" && dracut --force --kver "$release" "/boot/initramfs-$release.img"
```

Ugrd is another available generator. Use the syntax shown by `ugrd --help` for the installed version and target the same kernel release. For encrypted or LVM roots, configure early userspace to unlock or activate the root volume before mounting it. Enabling the `dmcrypt` or `lvm` OpenRC service alone cannot perform that early boot step.

### Install GRUB for UEFI

Verify both mounts. The EFI system partition should be mounted at `/boot/efi` and the firmware variables should be accessible through `efivarfs`.

```bash
findmnt --mountpoint /boot/efi
findmnt --mountpoint /sys/firmware/efi/efivars
```

If either check fails, correct the mounts before continuing. If the VM booted in UEFI mode and only `efivarfs` is missing, mount it with `mount -t efivarfs efivarfs /sys/firmware/efi/efivars`.

```bash
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=ISM
```

Edit `/etc/default/grub` to suit your installation. A minimal example follows.

```bash
GRUB_DISTRIBUTOR="ISM"
GRUB_CMDLINE_LINUX_DEFAULT="quiet"
GRUB_GFXPAYLOAD_LINUX=keep
```

Generate the boot menu and inspect the entries.

```bash
grub-mkconfig -o /boot/grub/grub.cfg
grep -E '^[[:space:]]*(linux|initrd)' /boot/grub/grub.cfg
```

Verify the kernel filename, the root device and any required initramfs. ISM preserves existing boot entries, so repeat this check after kernel updates. See the [GNU GRUB installation guide](https://www.gnu.org/software/grub/manual/grub/html_node/Installing-GRUB-using-grub_002dinstall.html) for other layouts.

### Create your user account

Replace `fulgurance` with your preferred username. Set the root password and create the desktop account.

```bash
passwd
useradd -m -s /bin/bash -G wheel fulgurance
passwd fulgurance
visudo
```

Use `visudo` to check whether the `wheel` group has the intended sudo privileges. Add other groups only when you need them. Keep the dedicated `ism` account separate from your desktop login.

### Leave the chroot and reboot

```bash
exit
```

Back in **Kubuntu**, close any other chroot shells, move outside the target and unmount it.

```bash
cd /
sync
findmnt -R /mnt/ism
sudo umount -R /mnt/ism
```

If a mount is busy, close the process using it and retry. Once the target is unmounted, shut down the VM, detach the live image and start the VM from its virtual disk.

## 7. Maintain your system

Run ISM as the `ism` user. After booting the installed system, you can enter that account with `sudo -iu ism` from an authorised administrator account.

| Task | Command |
|---|---|
| Inspect the system plan | `ism plan show` |
| Apply component changes | `ism plan resolve` |
| Refresh port metadata | `ism port synchronize` |
| Review and apply system-wide updates | `ism plan update` |
| Update selected software | `ism software update Firefox` |
| Rebuild an installed package | `ism software rebuild Firefox` |
| Ignore an existing build checkpoint | `ism software installwithoutcheckpoint Gcc` |
| Install without adding a permanent request | `ism software installtemporary Nano` |
| Review unused software before removal | `ism plan clean` |
| Audit installed software | `ism security audit` |
| Inspect build variables | `ism software Python showbuildenvironment` |
| Find a kernel configuration symbol | `ism kernel search CONFIG_BTRFS_FS` |

### Edit software configuration

For installed software with a configuration descriptor, ISM can find and validate settings across the files it manages. For example, with OpenSSH installed, you can inspect the available settings and search for a specific keyword.

```bash
ism software Openssh showconfiguration
ism software Openssh searchconfiguration MaxAuthTries
```

Use `ism software Openssh editconfiguration` to make changes interactively. Review the affected file and verify the service configuration before restarting it.

### Troubleshoot a failed installation

Read the error title, the current phase and the log path printed by ISM. A kernel build can fail after all software has finished installing. In that case, use the kernel log indicated by ISM.

Check any local build variables, patches or dependency overrides mentioned in the warning. If ISM reports that a pending component change affects your request, inspect `ism plan show` and run `ism plan resolve` before retrying. Unrelated software requests can continue.

Enjoy your new system!