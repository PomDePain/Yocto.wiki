# Développer avec le SDK de Yocto Project
Ce tutoriel explique comment configurer un projet Eclipse pour développer sur une cible conçue avec Yocto Project et en se basant sur le SDK. Il commence par une rapide description de Yocto et du SDK, puis décrit les configurations. Cela n'étant pas très documenter sur internet, j'ai trouvé judicieux de partager une partie de mes travaux ! :)


## Présentation rapide de Yocto
Le projet Yocto est un projet de collaboration open source qui aide les développeurs à créer des systèmes Linux personnalisés pour les cibles embarquées, quelle que soit l’architecture matérielle. Le projet fournit un ensemble flexible d’outils et un espace où les développeurs embarqués du monde entier peuvent partager des technologies, des logiciels, des configurations et des astuces qui peuvent être utilisés pour créer des images Linux personnalisées pour les appareils embarqués. Historiquement, le projet est né en collaboration avec le projet OpenEmbedded : c’est de là que provient le système de build et certaines des metadatas. OpenEmbedded est un framework composé d’outils, de fichiers de configuration et de recipe pour créer des distributions Linux ciblées pour les périphériques embarqués. Au cœur d’OpenEmbedded se trouve l’exécuteur de tâches BitBake qui gère le processus de build, décrit plus en détails dans la suite du wiki. Par ailleurs, le projet Yocto se base sur la distribution Poky, conçu avec OpenEmbedded, qui est un bon point de départ fonctionnel pour la personnalisation d’un environnement Linux. 

## Présentation rapide du eSDK
Un kit de développement logiciel (SDK) est un ensemble d’outils logiciels destinés aux développeurs, facilitant le développement d’un logiciel sur une plateforme donnée. Le réel intérêt des SDK est qu’ils sont complètement autonomes. Les binaires sont liés à leur propre copie de libc, la bibliothèque standard du C, ce qui n’entraîne aucune dépendance sur le système cible. Le SDK standard permet de développer et tester indépendamment du code destiné à être exécuté sur une cible. Cependant, Yocto propose une version améliorée d’un SDK standard, appelé Extensible SDK (eSDK) et qui permet d’ajouter facilement de nouvelles applications et bibliothèques à une image, de modifier la source d’un composant existant, de tester les modifications sur le matériel cible ou encore d’intégrer facilement une application dans le système de build d’OpenEmbedded. Le eSDK comprend les éléments suivants :
* Une Cross-Development Toolchain : contient un cross-compiler, cross-linker et un cross-debugger qui sont utilisés pour développer des applications pour la carte cible. Cette toolchain fonctionne avec le sysroot cible correspondant.
* Un Sysroot : contient les headers et les librairies nécessaires pour générer des binaires qui s’exécutent sur l’architecture cible. Le sysroot est basé sur l’image du système conçue avec OpenEmbedded.
* L’Environment Setup Script : un fichier script, qui permet de configurer l’environnement de développement en définissant des variables d’environnement et en préparant l’utilisation du SDK.
Plus simplement, le eSDK, est un répertoire autonome qui contient un ensemble de ressources permettant la compilation de sources pour la génération de fichiers à destination d’une cible matériel.

## Configurer Eclipse pour cross-compiler avec Yocto **sans le plug-in**
Pour la suite du tutoriel, il faut avoir déjà déployé le SDK sur votre PC de développement.
### Développer une application (User space)
Pour configurer un **nouveau projet de développement C++ sous Eclipse** (Cross GCC), suivez les étapes ci-dessous :
1. Ouvrez une fenêtre de terminal
1. Sourcez le script d'environnement du SDK : source poky-glibc-x86_64-base-image-cortexa7t2hf-neon-toolchain-ext-2.6.4.sh (fenêtre bash) (faite unset LD_LIBRARY_PATH en cas de message d'erreur)
1. Lancez Eclipse depuis le même terminal
1. Dans Eclipse, Project → New project → C/C++ Project → C++ Managed Build
1. Choisir un projet Hello World C++ Project, Cross GCC et donner un nom à votre projet. Cliquer sur Next deux fois
1. Dans Cross GCC Command : 
   * Cross compiler prefix : arm-poky-linux-gnueabi-
   * Cross compiler path : /my_absolute_path_to_sdk/tmp/work/x86_64-linux/gcc-cross-arm/8.2.0-r0/sysroot-destdir/my_absolute_path_to_sdk/tmp/work/x86_64-linux/gcc-cross-arm/8.2.0-r0/recipe-sysroot-native/usr/bin/arm-poky-linux-gnueabi
   * Cliquer sur Finish
1. Aller dans Project -> Propreties et faites les configurations suivantes :
   * Dans C/C++ Build -> Settings -> Cross G++ Compiler : Command = g++ -march=armv7ve -mthumb -mfpu=neon -mfloat-abi=hard -mcpu=cortex-a7 --sysroot=${SDKTARGETSYSROOT}
   * Dans C/C++ Build -> Settings -> Cross G++ Compiler -> Miscellaneous : Other flags : -c -fmessage-length=0 --sysroot=${SDKTARGETSYSROOT}
   * Dans C/C++ Build -> Settings -> Cross G++ Linker -> Miscellaneous : Command : g++ -march=armv7ve -mthumb -mfpu=neon -mfloat-abi=hard -mcpu=cortex-a7
Other flags : --sysroot=${SDKTARGETSYSROOT}
1. Pour ajouter des dépendances :
   * Dans C/C++ Build -> Settings -> Cross G++ Compiler -> Includes : cliquer sur l’icone [page + vert] et renseigner le chemin d’accès vers vos headers. 
   * Dans C/C++ Build -> Settings -> Cross G++ Linker-> Librairies : cliquer sur l’icone [page + vert] et renseigner le chemin d’accès vers vos librairies.

### Développer un driver (Kernel space)
Le premier besoin est d'ajouter les sources du noyau Linux au SDK, nécessaire au développement d'un driver. Pour cela, Yocto propose le package kernel-devsrc qu'il est possible d'intégrer au SDK grâce à la ligne TOOLCHAIN_TARGET_TASK_append=" kernel-devsrc" dans le fichier local.conf. 
Mettez à jour votre SDK s'il ne contenait pas les sources, puis redéployer le sur votre PC de développement.

Il convient ensuite de **compiler les sources du noyau** pour pouvoir développer le driver :
1. Ajouter export KERNEL_SRC=/absolute_path_to_sdk/layers/meta-kernelsrc/recipes-kernelsrc/kernel_source/kernel-build-artifacts au script d'environnement du SDK
1. Sourcez le script d'environnement.
1. Exécutez les commandes suivantes : 
   * cd ${KERNEL_SRC}
   * sudo make ARCH=arm CROSS_COMPILE=${OECORE_NATIVE_SYSROOT}/usr/bin/arm-poky-linux-gnueabi/arm-poky-linux-gnueabi-
   * Attendez la fin de le compilation du noyau

Pour configurer un **nouveau projet de développement driver C sous Eclipse**, suivez les étapes ci-dessous :
1. Ouvrez une fenêtre de terminal
1. Sourcez le script d'environnement du SDK : source poky-glibc-x86_64-base-image-cortexa7t2hf-neon-toolchain-ext-2.6.4.sh (fenêtre bash) (faite unset LD_LIBRARY_PATH en cas de message d'erreur)
1. Lancez Eclipse depuis le même terminal
1. Go to File → New Project → Makefile Project with existing code
   * Renseignez un nom au projet et indiquer la position de hello-mod : my_path_to_sdk/layers/meta-kernelsrc/recipes-module/hello-mod/files
   * Décochez C++ puis cliquez sur Finish
1. Aller dans Project -> Properties et faites les configurations suivantes :
   * Dans C/C++ Build → Build command : make ARCH=${ARCH} CROSS_COMPILE=${CROSS_COMPILE}
   * Dans C/C++ Build → Behavior → Build (incremental build) → cochez et supprimez le "all" (la case doit être vide)
   * Dans C/C++ General → Enable project specific setting
   * Dans C/C++ General → Indexer : Enable project specific setting
   * Dans C/C++ General → Preprocessor Includes → GNU C → CDT User Setting Entries → Add → Preprocessor Macors File (File System Path) : 
    _/my_path_to_sdk/layers/meta-kernelsrc/recipes-kernelsrc/kernel_source/kernel-build-artifacts/include/generated/autoconf.h_
   * Dans C/C++ General → Paths and Symbols → Includes → GNU C → Add
     _my_path_to_sdk/layers/meta-kernelsrc/recipes-kernelsrc/kernel_source/kernel-build-artifacts/arch/arm/include/generated/asm_
     _my_path_to_sdk/layers/meta-kernelsrc/recipes-kernelsrc/kernel_source/kernel-build-artifacts/source/include_
     _my_path_to_sdk/layers/meta-kernelsrc/recipes-kernelsrc/kernel_source/kernel-build-artifacts/source/arch/arm/include_
   * Dans C/C++ General → Paths and Symbols → Symbols → GNU C → Add : __KERNEL__ = 1
1. Appuyez sur Apply and Close et compilez le driver avec le marteau !