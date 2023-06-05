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

_(Optionnel mais recommandé)_: Pour finir, ciblez la version correspondante à ISM pour tous les dépôts:
~~~
ism port -stv Alpha-13022023
~~~

ISM est désormais prêt pour utilisation !

## 3 - Installer le système de base

Dans cette section, nous allons commencer à installer toute la cross toolchain et certains outils temporaires nécessaires pour les étapes suivantes. Assurez vous de copier-coller correctement les commandes, parce qu'au début, toutes les commandes seront exécutés en tant que _**utilisateur normal**_, mais après, il sera requis de les exécuter avec _****sudo****_.

### Installer la cross toolchain and les outils temporaires

Maintenant, en tant qu'utilisateur normal, commencez à installer les outils minimum requis pour pouvoir faire un chroot dans le nouveau système:
~~~
ism software install chrootbase
~~~

ISM va calculer toutes les dépendances dont nous avons besoin , entrez juste **y** pour oui et ensuite pressez entrer pour démarrer l'installation du système de base.

Ensuite, installez avec sudo systembase avec l'option pass2, et ensuite désactivez la:
~~~
ism software systembase -eo pass2
sudo ism software install systembase-pass2
ism software systembase -do pass2
~~~

### Préparer le nouveau système pour la prochaine étape d'installation

Avant que nous installions les derniers outils temporaires, nous devons tout d'abord monter les systèmes de fichiers nécessaires.
En tant que **root**, exécutez:
~~~
mknod -m 600 /mnt/ism/dev/console c 5 1
mknod -m 666 /mnt/ism/dev/null c 1 3
mount -v --bind /dev /mnt/ism/dev
mount -v --bind /dev/pts /mnt/ism/dev/pts
mount -vt proc proc /mnt/ism/proc
mount -vt sysfs sysfs /mnt/ism/sys
~~~

### Installer la dernière partie du système de base

Maintenant nous pouvons installer les derniers logiciels requis pour la base du système.

En premier, nous pouvons activer le mode installation par chroot, parce que le système généré maintenant a les minimums de prérequis pour cela.
~~~
ism settings -eibc
~~~

_(Optionnel)_: Comme la fois précédente, vous pouvez spécifier un nombre de jobs adapté à votre machine virtuelle (changez 5 par la valeur adaptée):
~~~
ism settings -scmo -j5
~~~

Juste avant que nous commençions la partie la plus passionante, n'oubliez pas de copier les informations réseaux pour le nouveau système:

~~~
sudo cp /etc/resolv.conf /mnt/ism/etc/resolv.conf
~~~

Et maintenant, nous pouvons installer les derniers logiciels
~~~
sudo ism software install systembase
~~~

Nous sommes prêt pour installer les derniers logiciels les plus important pour le système: le noyau Linux et ISM:
~~~
sudo ism software install linux ism
~~~
Les sources du noyaux Linux sont installés dans **/usr/src**.

Actuellement, vous avez fini d'installer tous les logiciels nécessaires pour le socle d'un système Linux.

# Conclusion
Vous pouvez maintenant rentrer en chroot dans le nouveau système généré:
~~~
sudo chroot "/mnt/ism" /usr/bin/env -i   \
    HOME=/root                  \
    TERM="$TERM"                \
    PS1='(ISM Chroot) \u:\w\$ ' \
    PATH=/usr/bin:/usr/sbin     \
    /bin/bash --login +h
~~~

_(Optionnel)_:Désormais, vous pouvez essayer d'installer l'environnement de bureau  Plasma! C'est l'occasion pour vous d'essayer le logiciel.

Vous pouvez chercher un logiciel spécifique comme ceci:
~~~
ism software search softwarename
~~~

Vous allez voir également que certaines options sont disponibles. Si vous souhaitez en activer ou désactiver certaines, il faut procéder comme cela:
~~~
ism software -eo optiontoenable
ism software -eo optiontodisable
~~~

_Profitez !_