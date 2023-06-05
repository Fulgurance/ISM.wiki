# Bienvenue sur le guide de ISM!

## 1 - Introduction
C'est le vrai premier guide pour l'utilisation de ISM.

Cette documentation se concentre sur la version **Alpha-01072023** et aide l'utilisateur pour préparer un bon environment pour tester le logiciel.
S'il vous plaît, n'hésitez pas à contribuer au projet ISM en faisant des tests en machine virtuels et en reportant les bugs trouvés.

_Si vous avez également des suggestions, n'hésitez pas, sentez-vous libre !_


***

## 2 - Préparation
Actuellement tous les tests ont été réalisé en machine virtuel avec _VirtualBox_.
Vous pouvez prendre un autre hyperviseur si vous le souhaitez, mais je ne connais pas les bugs que vous pouvez potentiellement rencontrer.

Tout d'abord, démarrez une nouvelle machine virtuelle avec le liveCD de votre choix. Je vous recommande pour plus de facilité d'utiliser un liveCD avec un environnement de bureau graphique

_Normalement, n'importe quelle distribution peut faire le travail, mais il est possible que certaines d'entre elles demandent des efforts supplémentaires pour préparer un environnement correcte._

_**Assurez-vous d'allouer suffisamment d'espace ( je recommande 100GB)**_, car ISM va installer un nouveau système Linux.

**_Faite attention également à ce que l'utilisateur ai un accès sudo._**

### Préparation du système

Nous allons tout d'abord vérifier que le système ai les pré-requis minimum.
Exécutez dans un terminal:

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

Vérifiez le résultat de la commande exécutée et installez les programmes manquants.

À la fin de votre fichier **~/.bash_profile**, ajoutez la ligne suivante:
~~~
exec env -i HOME=$HOME TERM=$TERM PS1='\u:\w\$ ' /bin/bash
~~~

La même chose pour le fichier **~/.bashrc**:
~~~
set +h
umask 022
LC_ALL=POSIX
PATH=/usr/bin
if [ ! -L /bin ]; then PATH=/bin:$PATH; fi
PATH=/mnt/ism/tools/bin:$PATH
export LC_ALL PATH
~~~

Et pour finir, en root, exécutez cette commande:
~~~
[ ! -e /etc/bash.bashrc ] || mv -v /etc/bash.bashrc /etc/bash.bashrc.NOUSE
~~~

_**Maintenant, à chaque fois que vous lancez un nouveau terminal pour utiliser ISM, assurez vous vous ayez chargé le fichier ~/.bash_profile:**_
~~~
source ~/.bash_profile
~~~

Générez le dossier par défaut où vous allez installer le nouveau système:
~~~
sudo mkdir -pv /mnt/ism
~~~

Et assurez vous que le chemin /mnt/ism est accessible par l'utilisateur courant, et non pas root:
~~~
sudo chown -R username:username /mnt/ism
~~~

_(Optionnel)_: Vous pouvez changer le chemin vers lequel vous souhaitez installer le nouveau système Linux, ceci n'est pas un problème. Mais si vous faites cela , assurez vous de changer le chemin dans le fichier ~./bashrc généré précedemment, pour la variable PATH, et aussi dans les instructions suivantes lorsque vous allez définir le rootpath (le chemin root par défaut)
.
Pour finir, assurez vous que les logiciels **crystal** et **git** sont installés.

### Préparation de ISM

Pour commencer, clonez le dépôt ISM:

_(Veuillez noter qu'il est possible qu'une nouvelle révision de la version ciblé pour ce guide soit disponible, si vous le souhaitez, vous pouvez l'utiliser, généralement cela règle des bugs et ajoute des optimisations ou fonctionnalités)_
~~~
git clone https://github.com/fulgurance/ism --branch=Alpha-01072023
~~~

Déplacez le dossier ism vers /usr/share avec sudo:
~~~
sudo mv ism /usr/share/
~~~

Et changez le propriétaire du dossier par défaut:
~~~
sudo chown -R username:username /usr/share/ism
~~~

Maintenant rendez-vous dans le répertoire des sources de ISM:
~~~
cd /usr/share/ism
~~~

Compilez le:
~~~
crystal build Main.cr -o ism
~~~
Et maintenant, en root, copiez le binaire vers /usr/bin et nettoyez le répertoire courant:
~~~
sudo cp ism /usr/bin/ism && rm ism
~~~

Avant les étapes qui vont suivre, pensez à monte les partitions dont vous avez besoin remember dans /mnt/ism

Pour finir, nous avons besoin maintenant de générer les répertoires minimum nécessaires pour ISM et appliquer les bonnes permissions:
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

### Configuration de ISM

Maintenant nous allons commencer à configurer ISM pour définir le répertoire root, définir de bonnes variables pour make pour réduire le temps de compilation, ouvrir les ports nécessaires pour installer la base du système et les synchroniser.

Donc en premier , définissez le répertoire vers lequel nous allons installer le nouveau système:
~~~
ism settings -srp /mnt/ism
~~~

_(Optionnel)_: Entrer un valeur appropriée pour le nombre de job, adapté aux capacités de votre machine virtuelle (remplacez 5 par le bon nombre):
~~~
ism settings -smo -j5
~~~

Maintenant ouvrez les ports dont nous avons besoin:
~~~
ism port open https://github.com/Fulgurance/Utilities-Main
ism port open https://github.com/Fulgurance/DisplayManagers-Main
ism port open https://github.com/Fulgurance/Shells-Main
ism port open https://github.com/Fulgurance/InitSystems-Main
ism port open https://github.com/Fulgurance/SecurityLibraries-Main
ism port open https://github.com/Fulgurance/BaseLibraries-Main
ism port open https://github.com/Fulgurance/KdeSoftwares-Main
ism port open https://github.com/Fulgurance/WebBrowsers-Main
ism port open https://github.com/Fulgurance/ProgrammingLanguages-Main
ism port open https://github.com/Fulgurance/ProgrammingTools-Main
ism port open https://github.com/Fulgurance/MultimediaSoftwares-Main
ism port open https://github.com/Fulgurance/NetworkingLibraries-Main
ism port open https://github.com/Fulgurance/GraphicsLibraries-Main
ism port open https://github.com/Fulgurance/NetworkingTools-Main
ism port open https://github.com/Fulgurance/Bootloaders-Main
ism port open https://github.com/Fulgurance/Fonts-Main
ism port open https://github.com/Fulgurance/Kernels-Main
ism port open https://github.com/Fulgurance/XorgBase-Main
ism port open https://github.com/Fulgurance/FileSystems-Main
ism port open https://github.com/Fulgurance/MultimediaLibraries-Main
ism port open https://github.com/Fulgurance/SystemBase-Main
ism port open https://github.com/Fulgurance/Security-Main
ism port open https://github.com/Fulgurance/NetworkingTools-Extra
ism port open https://github.com/Fulgurance/NetworkingSoftwares-Main
ism port open https://github.com/Fulgurance/Archivers-Main
ism port open https://github.com/Fulgurance/Xml-Main
ism port open https://github.com/Fulgurance/WindowManagers-Main
ism port open https://github.com/Fulgurance/VideoDrivers-Main
ism port open https://github.com/Fulgurance/TextEditors-Main
ism port open https://github.com/Fulgurance/Terminals-Main
ism port open https://github.com/Fulgurance/SoftwareManagers-Main
ism port open https://github.com/Fulgurance/KdeBase-Main
ism port open https://github.com/Fulgurance/InputDrivers-Main
ism port open https://github.com/Fulgurance/InputDriverLibraries-Main
ism port open https://github.com/Fulgurance/GraphicsTools-Main
ism port open https://github.com/Fulgurance/Sgml-Main
ism port open https://github.com/Fulgurance/Shells-Extra
~~~

Maintenant on peut synchronizer les ports distants:
~~~
ism software synchronize
~~~

_(Optionnel mais recmmandé)_: Pour finir, ciblez la version correspondante à ISM pour tous les dépôts:
~~~
ism port -stv Alpha-13022023
~~~

ISM est désormais prêt pour utilisation !

## 3 - Installer le système de base

Dans cette section, we will start now to install the cross toolchain and some temporary tools needed for the next steps. Make sure to copy past properly the commands, because at the beginning, all commands will be execute with _**normal user**_, but after, it will be required to run it with _****sudo****_.

### Install the cross toolchain and temporary tools

Now, as a normal user, start to install the minimal stuff for a chroot under the new system:
~~~
ism software install chrootbase
~~~

ISM will calculate all the dependencies we need , and just enter **y** for yes and then press enter to start the installation of the main base.

Then, install with sudo systembase with the pass2 option, and then disable the option:
~~~
ism software systembase -eo pass2
sudo ism software install systembase-pass2
ism software systembase -do pass2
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

First we can enable the installation by chroot, because the generated system now have the minimal requirements for that.
~~~
ism settings -eibc
~~~

_(Optional)_: Again as before, you can set an appropriate job number for the generated system adapted to your virtual machine capacity (replace 5 by the correct number):
~~~
ism settings -scmo -j5
~~~

Just before to start the most exciting part, don't forget to copy the network information for the new system:

~~~
sudo cp /etc/resolv.conf /mnt/ism/etc/resolv.conf
~~~

And now, we can install the last required softwares
~~~
sudo ism software install systembase
~~~

We are ready to install the last important softwares for the system: the Linux kernel and ISM:
~~~
sudo ism software install linux ism
~~~
The Linux sources are installed in the path **/usr/src**.

Now actually, you finished to install all needed softwares for the very first base of your new linux system. 

# Conclusion
You can now chroot under the new generated system:
~~~
sudo chroot "/mnt/ism" /usr/bin/env -i   \
    HOME=/root                  \
    TERM="$TERM"                \
    PS1='(ISM Chroot) \u:\w\$ ' \
    PATH=/usr/bin:/usr/sbin     \
    /bin/bash --login +h
~~~

_(Optional)_:Now you can try to install the plasma desktop environment ! It's a good oportunity for you to try the software.

You can search a specific software like that:
~~~
ism software search softwarename
~~~

You will see as well some availables options. If you wish to enable or disable some, it's like that:
~~~
ism software -eo optiontoenable
ism software -eo optiontodisable
~~~

_Enjoy !_