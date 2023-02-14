# Welcome to the ISM Guide!

## 1 - Introduction
This is the very first guide of usage for ISM.

This documentation focus on the **Alpha-13022023** version and help actually the tester to setup a good environment to test the software.
Please, contribute to ISM by test it in a virtual machine and report the bugs you can found.

_If you have as well any suggestions about the project, to improve it, feel free !_


***

**_Just for information, at the right of this page, you can download a ready to use VM to use ISM_**

## 2 - Setup
Actually all test was performed under virtual machine with _VirtualBox_.
It's up to you about the hypervisor you use, but I'm not aware about the bugs you can have.

First install a random Linux distribution in a freshly new virtual machine.

_I recommand you Calculate Linux actually, because this distribution can build properly Crystal (the language used to code ISM), and follow properly the requirement for the Linux From Scratch Book._

_**Just make sure to allocate enough memory**_, because ISM will install as well a new Linux system.

**_Make sure as well the user you will use can have sudo access._**

After, reboot your virtual machine and we can start to install required packages and set a proper environment before we use ISM.

### System setup

We will start to check if the installed linux system have the requirements.
Run in a terminal:

~~~
cat > version-check.sh << "EOF"
#!/bin/bash
# Simple script to list version numbers of critical development tools
export LC_ALL=C
bash --version | head -n1 | cut -d" " -f2-4
MYSH=$(readlink -f /bin/sh)
echo "/bin/sh -> $MYSH"
echo $MYSH | grep -q bash || echo "ERROR: /bin/sh does not point to bash"
unset MYSH

echo -n "Binutils: "; ld --version | head -n1 | cut -d" " -f3-
bison --version | head -n1

if [ -h /usr/bin/yacc ]; then
  echo "/usr/bin/yacc -> `readlink -f /usr/bin/yacc`";
elif [ -x /usr/bin/yacc ]; then
  echo yacc is `/usr/bin/yacc --version | head -n1`
else
  echo "yacc not found" 
fi

bzip2 --version 2>&1 < /dev/null | head -n1 | cut -d" " -f1,6-
echo -n "Coreutils: "; chown --version | head -n1 | cut -d")" -f2
diff --version | head -n1
find --version | head -n1
gawk --version | head -n1

if [ -h /usr/bin/awk ]; then
  echo "/usr/bin/awk -> `readlink -f /usr/bin/awk`";
elif [ -x /usr/bin/awk ]; then
  echo awk is `/usr/bin/awk --version | head -n1`
else 
  echo "awk not found" 
fi

gcc --version | head -n1
g++ --version | head -n1
ldd --version | head -n1 | cut -d" " -f2-  # glibc version
grep --version | head -n1
gzip --version | head -n1
cat /proc/version
m4 --version | head -n1
make --version | head -n1
patch --version | head -n1
echo Perl `perl -V:version`
python3 --version
sed --version | head -n1
tar --version | head -n1
makeinfo --version | head -n1  # texinfo version
xz --version | head -n1

echo 'int main(){}' > dummy.c && g++ -o dummy dummy.c
if [ -x dummy ]
  then echo "g++ compilation OK";
  else echo "g++ compilation failed"; fi
rm -f dummy.c dummy
EOF

bash version-check.sh
~~~

Check the result of the executed script and installed the missing programs.

At the end of your **~/.bash_profile**, add the following line:
~~~
exec env -i HOME=$HOME TERM=$TERM PS1='\u:\w\$ ' /bin/bash
~~~

The same for the **~/.bashrc** file:
~~~
set +h
umask 022
LC_ALL=POSIX
PATH=/usr/bin
if [ ! -L /bin ]; then PATH=/bin:$PATH; fi
PATH=/mnt/ism/tools/bin:$PATH
export LC_ALL PATH
~~~

And to finish, as root, run this command:
~~~
[ ! -e /etc/bash.bashrc ] || mv -v /etc/bash.bashrc /etc/bash.bashrc.NOUSE
~~~

_**Then, everytime you log in a terminal to use ISM, make sure to load the new ~/.bash_profile:**_
~~~
source ~/.bash_profile
~~~

Generate the default directory where we will install the new system:
~~~
sudo mkdir -pv /mnt/ism
~~~

And make sure actually the path /mnt/ism is owned by you current user, not root:
~~~
sudo chown -R username:username /mnt/ism
~~~

_(Optional)_: You can change the path where you would like to install the new generated Linux system, it's not a problem. But if you do that , just make sure to change the path as well in the ~./bashrc you generated before, for the PATH variable, and as well in the future instructions when we will set the root path
.
To finish, make sure in the running system **crystal** and **git** are installed.

### ISM setup

First clone the ISM repository:

_(Please notice actually probably a new revision of the focused release for this guide is probably available, if you wish you can use the last release, generally it fixe bugs and add new improvements and features)_
~~~
git clone https://github.com/fulgurance/ism --branch=Alpha-13022023
~~~

Move the ism directory to /usr/share with sudo:
~~~
sudo mv ism /usr/share/
~~~

And change the default owner for this directory:
~~~
sudo chown -R username:username /usr/share/ism
~~~

Go now to the ism source path:
~~~
cd /usr/share/ism
~~~

And build it:
~~~
crystal build Main.cr -o ism
~~~

Then, as root, copy it to /usr/bin and clean the current directory:
~~~
sudo cp ism /usr/bin/ism && rm ism
~~~

To finish, we need now just to generate the minimal required directories for Ism and set rights properly:
~~~
sudo mkdir -pv /etc/ism
sudo mkdir -pv /run/ism/softwares
sudo mkdir -pv /run/ism/installedsoftwares
sudo mkdir -pv /run/ism/ports
sudo mkdir -pv /mnt/ism/etc/ism
sudo mkdir -pv /mnt/ism/run/ism/softwares
sudo mkdir -pv /mnt/ism/run/ism/installedsoftwares
sudo mkdir -pv /mnt/ism/run/ism/ports
sudo chown -R username:username /etc/ism
sudo chown -R username:username /run/ism
sudo chown -R username:username /mnt/ism
~~~

### ISM configuration

Now we will start to configure ISM to setup the root path, a proper make option to reduce the compilation time, open the ports we need to install the system base , synchronize them.

So first , set the root path where we will install the new system:
~~~
ism settings -srp /mnt/ism
~~~

_(Optional)_: Set an appropriate job number, adapted to your virtual machine capacity (replace 5 by the correct number):
~~~
ism settings -smo -j5
~~~

Now open the required ports we need for ISM and some optionals as well:
~~~
ism port open https://github.com/fulgurance/SystemBase-CrossToolchain
ism port open https://github.com/fulgurance/SystemBase-TemporaryTools
ism port open https://github.com/Fulgurance/SystemBase-Basic
ism port open https://github.com/Fulgurance/Shells-Extra
ism port open https://github.com/Fulgurance/ProgrammingLanguages-Main
ism port open https://github.com/Fulgurance/BaseLibraries-Main
ism port open https://github.com/Fulgurance/Kernels-Main
ism port open https://github.com/Fulgurance/NetworkingSoftwares-Main
ism port open https://github.com/Fulgurance/NetworkingLibraries-Main
ism port open https://github.com/Fulgurance/ProgrammingTools-Main
ism port open https://github.com/Fulgurance/SoftwareManagers-Main
~~~

Now we can synchronize ism with the remotely ports:
~~~
ism software synchronize
~~~

_(Optional but highly recommended)_: And to finish, target the matching release of ISM for all repositories:
~~~
ism port -stv Alpha-13022023
~~~

ISM is now ready to use !

## 3 - Install the system base

In this section, we will start now to install the cross toolchain and some temporary tools needed for the next steps. Make sure to copy past properly the commands, because at the beginning, all commands will be execute with _**normal user**_, but after, it will be required to run it with _****sudo****_.

### Install the cross toolchain and temporary tools

Now, as a normal user, we can install the main base of the new Linux system:
~~~
ism software install gcc-pass2
~~~

ISM will calculate all the dependencies we need , and just enter **y** for yes and then press enter to start the installation of the main base.

Then, install with sudo the systembase-pass2 software:
~~~
sudo ism software install systembase-pass2
~~~

### Prepare the new system for the next installation step

Before we will install the last needed temporary tools, we need first to mount some required file systems.
As **root**, run:
~~~
mknod -m 600 /mnt/ism/dev/console c 5 1
mknod -m 666 /mnt/ism/dev/null c 1 3
mount -v --bind /dev /mnt/ism/dev
mount -v --bind /dev/pts /mnt/ism/dev/pts
mount -vt proc proc /mnt/ism/proc
mount -vt sysfs sysfs /mnt/ism/sys
~~~

### Install the last part of the base system

Now we can start to install the last required softwares for the system base.

First we will can enable the installation by chroot, because the generated system now have the minimal requirements for the installation by chroot
~~~
ism settings -eibc
~~~

_(Optional)_: Again as before, you can set an appropriate job number for the generated system adapted to your virtual machine capacity (replace 5 by the correct number):
~~~
ism settings -scmo -j5
~~~

And now, we can install the last required softwares
~~~
sudo ism software install systembase-pass4
~~~

We are ready to install the last important softwares for the system: the Linux kernel and ISM:
~~~
sudo ism software install linux ism
~~~
The Linux sources are installed in the path **/usr/src**.

Now actually, you finished to install all needed softwares for the very first base of your new linux system. 

# Conclusion
You can try now the new generated system to see if it work properly.
With sudo, you can perform a chroot:
~~~
sudo chroot "/mnt/ism" /usr/bin/env -i   \
    HOME=/root                  \
    TERM="$TERM"                \
    PS1='(ISM Chroot) \u:\w\$ ' \
    PATH=/usr/bin:/usr/sbin     \
    /bin/bash --login +h
~~~

_(Optional and Experimental)_:And you can try to install a very cool shell addon named ble inside the chroot:
~~~
ism software install ble
~~~

_Enjoy !_