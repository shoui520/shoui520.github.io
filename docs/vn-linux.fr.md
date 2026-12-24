# Visual novels sous Linux

À vous de choisir :
=== "Machine virtuelle"
	!!! warning "Performances graphiques."
		Certains VN auront du mal à maintenir un taux de rafraîchissement constant, subiront des ralentissements ou une latence élevée des entrées. Cela peut nécessiter un réglage de l’adaptateur vidéo choisi. Consultez la section [adaptateurs vidéo](#adaptateurs-video).

	Cette méthode est simple et **ne nécessite pas** de matériel puissant. Il suffit d’avoir VT-x. J’ai obtenu un fonctionnement impeccable sur un vieux portable avec un seul cœur CPU et 1 Go de RAM attribué à la machine virtuelle, avec le mode économie d’énergie activé.  

	Les visual novels japonais ne nécessitent presque jamais un ordinateur puissant ni une version récente de Windows. La majorité a été conçue pour fonctionner parfaitement sous *Windows Vista SP2, 32 bits*. Ainsi, utiliser Windows 10 ou 11 et une version 64 bits de Windows pour les VN est inutile et gaspille des ressources. Il faut noter que les nouvelles sorties indiquent seulement Windows 10/11 comme systèmes pris en charge, simplement parce qu’elles n’ont pas été testées sur d’autres versions. J’ai fait fonctionner la dernière 美少女万華鏡 sous Windows 8.1, alors que le jeu indique Windows 10/11 comme pris en charge.  
	Certains cas particuliers existent, mais la plupart des VN fonctionneront sur les versions 32 bits suivantes :  

	- Vista
	- 7
	- 8
	- 8.1

	Windows 10 et 11 sont donc **inutiles**. Comme les VN nécessitent rarement une version 64 bits de Windows, cette dernière est également inutile et ne fera que gaspiller de la mémoire. 

	Vous pouvez utiliser Windows 7 32 bits, mais je recommande **Windows 8.1 32 bits**, notamment pour la prise en charge de DirectX 11. Vous pouvez choisir l’édition ou la source que vous voulez, mais je recommande fortement une ISO Windows déjà mise à jour (par exemple SP1 pour Windows 7, Update 3 pour Windows 8.1). 

	J’ai utilisé **Windows 8.1 Embedded Industry Pro 32-bit, ja-JP, avec Update 3**. C’est un système très optimisé, sans logiciels superflus après l’installation. Je l’ai obtenu [ici](https://files.rg-adguard.net/file/d4264c0b-6bc1-a0a9-39c6-3f1e0923c0d1) (Windows est nécessaire pour générer le lien).  

	Je recommande d’emblée une version japonaise de Windows, car tous les paramètres corrects (paramètres régionaux, etc.) sont déjà définis et les polices japonaises sont installées, sans passer par les serveurs Windows Update. Certains VN, notamment ceux de KEY, utilisent des « gaijin checks » qui vérifient aussi le fuseau horaire, la langue d’installation, la région, etc. Pour éviter totalement ces problèmes, installez simplement Windows en japonais.  

	L’activer est simple. Si une clé produit est demandée à l’installation, utilisez l’une des clés disponibles [ici](https://github.com/iMoeAriaCG/Windows-Key-Collection).  
	Après l’installation, vous pouvez activer Windows hors ligne avec [MAS](https://massgrave.dev/) en utilisant la version `.cmd` avec TSforge.  

	### 1. Installer VirtualBox

	**Consultez la documentation de votre distribution !**  

	J’ai réussi avec l’article [Arch Wiki](https://wiki.archlinux.org/title/VirtualBox).  

	(Les noyaux mainline utilisent `virtualbox-host-modules-arch`, les noyaux LTS utilisent `virtualbox-host-modules-lts`.)
	```bash
	sudo pacman -S virtualbox virtualbox-guest-iso virtualbox-host-dkms
	```
	```bash
	sudo modprobe vboxdrv
	```
	```bash
	sudo usermod -aG vboxusers <utilisateur>
	```

	### 2. Configurer la VM 

	Ouvrez VirtualBox et cliquez sur le bouton bleu « New ».  
	Sélectionnez l’image ISO Windows téléchargée.   
	Pour les ressources de la machine virtuelle, les valeurs par défaut conviennent parfaitement. Elle fonctionnera avec 1 cœur CPU et 1 Go de RAM. Augmentez à 2 Go si vous constatez une pression mémoire.    
	Vous pouvez effectuer la configuration automatiquement avec « Proceed with Unattended Installation ». Choisissez simplement un mot de passe pour l’utilisateur Windows, **cliquez sur « Install Guest Additions »**, puis sur Terminer.   

	Après l’installation, redémarrez une fois Windows pour activer les Additions invité VirtualBox.   

	Une fois les Additions invité installées et opérationnelles, configurez les dossiers partagés : Devices > Shared Folders > Shared Folders Settings...  

	C’est ainsi que vous transférerez les fichiers vers votre VM. Créez un nouveau dossier sur votre système Linux. Cliquez sur l’icône « + », ajoutez ce dossier comme Folder Path. Vous pouvez laisser les autres champs vides. Activez Auto-mount, Make Machine-permanent et Make Global, puis cliquez sur OK.  

	Téléchargez [WinCDEmu](https://wincdemu.sysprogs.org/) et faites-le glisser dans votre dossier partagé pour y accéder depuis la VM. Installez-le.  
	Installez aussi quelques redistribuables :

	- [Microsoft Visual C++ 2015-2022 Redistributable (x86)](https://aka.ms/vs/17/release/vc_redist.x86.exe)  
	- [DirectX End User Runtimes](https://www.guru3d.com/download/directx-end-user-runtimes-(june-2010)/)  
	- [Autres runtimes : Visual Cpp Redist All-in-One](https://github.com/abbodi1406/vcredist/releases) (utilisez uniquement la version x86)

	<h2> <b>CONSEIL</b> : Si vous rencontrez le <b>MOINDRE</b> problème pour accéder, exécuter, utiliser ou monter des fichiers depuis le dossier partagé, <u><b>COPIEZ/DÉPLACEZ</b></u>-les dans un <u>dossier situé sous Windows</u>, puis réessayez.</h2>

	Les instructions d’installation des VN sous Windows sont détaillées dans mon guide [Visual novels sous Windows](vn-win.fr.md). Suivez-le pour installer vos VN.

	Pour Textractor, redirigez le port `6677` afin d’utiliser le WebSocket depuis Linux. Éteignez la VM puis lancez cette commande (remplacez YOUR_VM_NAME par le nom de votre VM) :
	```bash
	VBoxManage modifyvm "YOUR_VM_NAME" --natpf1 "vnport,tcp,,6677,,6677"
	```

	Vous pouvez ensuite suivre le guide [Apprendre le japonais avec les VN](vn.fr.md).  

	### 3. Mode fenêtré

	Voici la méthode que je recommande pour jouer à vos VN :

	- Désactivez Auto-resize guest display (View > Auto-resize guest display)
	- Redimensionnez la VM (View > Virtual Screen 1) selon le format du visual novel (4:3 → 1024x768, 16:9 → 1280x720 ou la résolution maximale prise en charge)
	- Masquez la barre d’outils inférieure : Machine > Settings > Expert > User Interface, puis décochez la case correspondante.
	- Activez le mode plein écran (全画面表示/フルスクリーン) dans les options du visual novel.  
	- Activez le mode échelle (View > Scaled Mode), raccourci : right ctrl+C. Le raccourci du menu est right ctrl+Home.

	Ajoutez une règle de fenêtre KDE comme celle-ci pour « verrouiller » la fenêtre VirtualBox en mode échelle :

	Exemple en 4:3

	![Image](img/vnlinux_vmwindowrule4x3.png){: .invertable-light .bg .bw }

	Exemple en 16:9

	![Image](img/vnlinux_vmwindowrule16x9.png){: .invertable-light .bg .bw }

	### Dépannage

	#### Adaptateurs vidéo
	Certains jeux n’apprécient vraiment pas l’adaptateur VBoxSVGA. Ils peuvent planter, refuser de démarrer ou ne pas passer en plein écran. Dans ces cas, basculez sur VMSVGA.  

	* VBoxSVGA : défaut, prend en charge l’accélération 3D. Potentiellement le plus rapide pour les VN exigeants en GPU, mais moins compatible.
	* VBoxVGA : meilleure compatibilité, vitesse correcte selon le moteur.
	* VMSVGA : meilleure compatibilité, prend en charge les résolutions 4:3 plus élevées. Recommandé pour les VN anciens.

	#### Textractor ne démarre pas / erreur d’installation du runtime Visual C++ 2015-2022

	Vérifiez que votre version Windows est à jour. La méthode la plus simple consiste à utiliser une ISO contenant déjà les service packs ou mises à jour.  

	Recommandations :  

	* Windows 7 SP1, 32 bits
	* Windows 8.1 avec Update 3, 32 bits

	### Économie d’énergie

	Je recommande ce réglage pour les ordinateurs portables.  
	Vous pouvez réduire la consommation en limitant les threads de VirtualBox à un seul cœur. Même si la VM ne reçoit qu’un cœur CPU, VirtualBox reste multithread sur le système hôte. Ainsi, tant que la VM tourne, le planificateur de l’hôte empêche les autres cœurs d’entrer dans les états C profonds PC6/PC8, ce qui vide inutilement la batterie.  

	Vous pouvez forcer VirtualBox à utiliser un seul cœur avec `taskset`.  
	Pour exécuter la VM sur le cœur physique 0 (premier cœur) et son frère hyperthreadé :  
	```bash
	taskset -c 0,4 VirtualBoxVM --startvm "VotreNomDeVM"
	```  

	Vérifiez la topologie CPU détectée par Linux avec `lscpu -e`. Sur la plupart des processeurs Linux, CPU 0 et CPU 4 correspondent au premier cœur physique et à son frère hyperthreadé. Cette correspondance diffère de celle utilisée par Windows (CPU 0 et CPU 1).  

	```
	% lscpu -e    
	CPU SOCKET CORE L1d:L1i:L2:L3 ONLINE    MAXMHZ   MINMHZ      MHZ
	0      0    0 0:0:0:0          yes 3600.0000 400.0000 799.9090
	1      0    1 1:1:1:0          yes 3600.0000 400.0000 798.5420
	2      0    2 2:2:2:0          yes 3600.0000 400.0000 799.9970
	3      0    3 3:3:3:0          yes 3600.0000 400.0000 800.2590
	4      0    0 0:0:0:0          yes 3600.0000 400.0000 800.1550
	5      0    1 1:1:1:0          yes 3600.0000 400.0000 799.9570
	6      0    2 2:2:2:0          yes 3600.0000 400.0000 800.0190
	7      0    3 3:3:3:0          yes 3600.0000 400.0000 799.9650
	```

	Avec VirtualBox limité à un cœur, la VM sera plus lente et aura une latence d’entrée plus élevée, mais la batterie du portable durera davantage.  

=== "Wine"
	!!! failure "Lecture des vidéos"
		Les visual novels utilisent la technologie Microsoft Media Foundation pour la lecture vidéo, introduite avec Windows Vista. Même si les jeux AAA peuvent lire les vidéos correctement (en utilisant notamment BINK Video ou sans dépendre d’une technologie Windows centrale), la lecture vidéo des visual novels peut être capricieuse. Media Foundation n’a pas encore été entièrement réimplémentée dans Wine upstream, et Proton n’apporte aucun correctif ou amélioration pour Media Foundation. Vous pouvez toutefois obtenir des améliorations en installant mf-fix, le pack de codecs K-Lite, wmp9/wmp10/wmp11, lavfilters ou ffdshow dans votre préfixe avec Winetricks.

	Remarque : je ne suis pas expert en exécution de VN sous Linux, [mais cette personne l’est](https://www.vnwiki.xyz/linux/wineprefixes.html#creating-wineprefixes) ; je vous conseille donc de consulter aussi ce guide.  

	Les visual novels sont uniquement des programmes Microsoft Windows : vous devez donc utiliser Wine pour les exécuter sous Linux. Grâce aux progrès récents du jeu sous Linux, cette opération est devenue beaucoup plus simple et fiable.  

	Suivez les étapes ci-dessous. 

	## Prérequis

	Les exigences générales pour exécuter des visual novels (des jeux Windows, donc mieux adaptés à une version de Proton) sont :

	- Prise en charge Vulkan
	- Wine avec toutes ses dépendances (dont les versions lib32)
	- Steam
	- Lutris
	- Proton-GE installé dans Lutris
	- Utilitaire de CD-ROM virtuel si une installation manuelle est nécessaire ou si aucun crack n’est disponible
	- Paramètres régionaux ja_JP.UTF-8 générés

	### Pilotes Vulkan

	Pour exécuter des visual novels ou tout autre jeu sous Linux via Wine/Proton, votre GPU doit prendre en charge Vulkan, avec les pilotes Vulkan appropriés installés pour votre distribution et votre matériel. Consultez le wiki de votre distribution.  

	Liens utiles :  

	- [Vulkan - ArchWiki](https://wiki.archlinux.org/title/Vulkan)  
	- [Vulkan - Gentoo Wiki](https://wiki.gentoo.org/wiki/Vulkan)  

	### Wine avec toutes les dépendances

	Suivez le guide de Glorious-Eggroll, « How To Get Out Of Wine Dependency Hell ».

	Liens utiles :  

	- [How to get out of Wine Dependency hell - Blog de GloriousEggroll](https://www.gloriouseggroll.tv/how-to-get-out-of-wine-dependency-hell/)  

	Consultez le dépôt de paquets de votre distribution si les instructions ne sont pas fournies pour celle-ci.  
	N’oubliez pas les dépendances lib32 !

	### Runtime Steam

	Installez Steam si ce n’est pas déjà fait. Consultez le gestionnaire de paquets de votre distribution.  

	Liens utiles :
	
	- [Steam - ArchWiki](https://wiki.archlinux.org/title/Steam)  

	### Lutris  

	Lutris est un lanceur de jeux qui nous aidera à démarrer nos visual novels. Les instructions d’installation pour votre distribution sont disponibles [ici](https://lutris.net/downloads).    

	### ProtonUp-Qt

	ProtonUp-Qt permet de télécharger, installer et gérer les versions de Proton. 

	Liens utiles :

	- [Télécharger ProtonUp-Qt](https://davidotek.github.io/protonup-qt/)  
	- [AUR (en) protonup-qt](https://aur.archlinux.org/packages/protonup-qt)  

	### Utilitaire de CD-ROM virtuel : CDemu

	Cette étape est facultative et nécessaire uniquement si :

	- Les fichiers d’installation de votre VN sont extraits vers une image disque (.mds, .cdi, etc.) que les outils standards ne peuvent pas monter ;
	- Aucun patch NoDVD n’est disponible ;
	- Vous tentez de jouer à une copie personnelle de VN sans accès au disque original ni à un lecteur DVD ;
	- Comme au point 1, le jeu nécessite une réinstallation dans le préfixe Wine afin d’écrire les informations d’installation dans le registre Windows.  

	Lien utile :

	- [CDemu - ArchWiki](https://wiki.archlinux.org/title/CDemu)  

	### Générer les paramètres régionaux ja_JP.UTF-8  

	Décommentez la ligne `ja_JP.UTF-8 UTF-8` dans `/etc/locale.gen`, puis lancez `sudo locale-gen`.  

	![Décommenter la ligne](img/new_vn_linux6.png)  

	Lien utile :  

	- [Paramètres régionaux - ArchWiki](https://wiki.archlinux.org/title/locale)  

	## Configuration  
	### Installer Proton-GE  
	Après avoir installé tous les paquets requis, installez Proton-GE avec ProtonUp-Qt. Lutris pourra voir les versions Proton installées dans Steam, peu importe leur emplacement.  

	Comme la compatibilité varie selon les versions de Proton-GE, utilisez Proton-GE 9.10 pour reproduire exactement l’environnement décrit ici. 

	![Protonup-qt](img/new_vn_linux1.png){: .invertable-light .bg }

	### Installer / lancer le visual novel
	La procédure dans Lutris dépend du fait que le VN soit déjà installé ou non.  

	=== "Le VN doit être installé"

		<img src="/img/disc.png" style="display: block; margin: 0 auto;" / alt="Disc">
		<figcaption>Ces instructions supposent que les fichiers sont présents sur un disque ou une image disque.</figcaption>
		</figure> <br>

		Commencez par monter le disque. Si vous possédez le disque, insérez-le dans votre lecteur DVD. Je recommande de monter avec votre environnement de bureau ; sans environnement graphique, utilisez `mount` pour monter sur `/media/cdrom`.  

		Si une copie du disque est disponible sous forme de `.ISO`, `.MDS`, `.CDI` ou autre, installez CDemu.  
		Montez l’image avec :
		```bash
		cdemu load 0 /path/to/disc_image.mds
		```
		L’image sera chargée dans un lecteur DVD virtuel. Montez-la via votre environnement de bureau ou manuellement avec `mount`, par exemple `mount /dev/sr0 /media/cdrom`.  

		![Montage de l’image](img/new_vn_linux3.png){: .invertable-light .bg }

		Dans Lutris, définissez Wine Runner sur la version Proton-GE installée avec ProtonUp-Qt.

		![Lutris runners 1](img/new_vn_linux7.png){: .invertable-light }
		![Lutris runners 2](img/new_vn_linux8.png){: .invertable-light }

		Définissez ensuite les variables d’environnement.  
		![Variables d’environnement Lutris](img/new_vn_linux12.png){: .invertable-light }

		| Clé | Valeur |
		| -------- | ------- |
		| LC_ALL | ja_JP.UTF-8 |
		| TZ | Asia/Tokyo |

		Dans Lutris, cliquez sur `+` en haut à gauche pour ajouter un jeu, puis choisissez `Install a Windows game from an executable`.

		![Menu Lutris](img/new_vn_linux2.png){: .invertable-light }

		Il est recommandé d’utiliser les paramètres régionaux japonais lors de l’exécution d’un visual novel, même sous Windows.  

		![Lutris - définir les paramètres régionaux](img/new_vn_linux4.png){: .invertable-light }

		Définissez le dossier du préfixe Wine. Ce n’est pas le chemin des fichiers d’installation.  

		**UTILISEZ UN PRÉFIXE VIDE.** Je conseille `~/Games/VNs`. Ce préfixe peut être partagé avec tous les autres VN à condition d’utiliser **la même version de Wine** ; changer de version sur un préfixe existant peut le rendre inutilisable !  

		![Lutris - préfixe Wine](img/new_vn_linux5.png){: .invertable-light }

		Choisissez l’exécutable d’installation du VN.
		![Lutris - choisir l’exécutable](img/new_vn_linux9.png){: .invertable-light }

		Poursuivez l’installation. Je déconseille d’y installer DirectX : refusez cette option. Une fois terminée, Lutris doit automatiquement définir le chemin du jeu grâce aux informations du registre/de l’installeur. 

		Vous pouvez ensuite jouer au visual novel sous Linux !  

	=== "Le VN est déjà installé"

		Dans Lutris, définissez le Wine Runner sur la version Proton-GE installée avec ProtonUp-Qt.

		Cliquez sur l’engrenage à côté de Wine sous « Runners ».  

		![Lutris runners 1](img/new_vn_linux7.png){: .invertable-light .bg }

		Sélectionnez GE-Proton9-10.

		![Lutris runners 2](img/new_vn_linux8.png){: .invertable-light .bg }

		Définissez ensuite les variables d’environnement. 

		![Variables d’environnement Lutris](img/new_vn_linux12.png){: .invertable-light .bg }

		| Clé | Valeur |
		| -------- | ------- |
		| LC_ALL | ja_JP.UTF-8 |
		| TZ | Asia/Tokyo |

		Dans Lutris, cliquez sur `+` en haut à gauche, puis choisissez `Add locally installed game`.

		![Lutris ajouter un jeu local](img/new_vn_linux13.png){: .invertable-light .bg }

		Sélectionnez Wine comme runner. Les paramètres doivent être corrects si vous avez suivi les étapes précédentes.  

		![Lutris définir le runner](img/new_vn_linux14.png){: .invertable-light .bg }

		Définissez maintenant le chemin de l’exécutable et le préfixe Wine. Ce préfixe doit être vierge lors de la première utilisation de Proton-GE. Après avoir exécuté un VN dans ce préfixe avec cette version de Proton-GE, vous pourrez aussi y partager les autres VN.
		![Lutris exe et préfixe](img/new_vn_linux15.png){: .invertable-light .bg }

		Vous êtes maintenant prêt à jouer à votre VN sous Linux !

	## Textractor 

	Cette étape peut être capricieuse. Il n’existe pas de bonne méthode pour lancer deux `.exe` simultanément afin qu’ils partagent les mêmes processus avec Proton, dont la conception consiste à lancer un seul programme à la fois dans un préfixe. Il existe des solutions ; la meilleure que j’ai trouvée utilise un script batch avec une invite de commande personnalisée.  

	### Télécharger Textractor

	- Téléchargez Textractor depuis son [dépôt GitHub](https://github.com/Artikash/Textractor/releases)  

	### Installer Textractor

	J’ai utilisé l’option « Run EXE inside Wine prefix » dans Lutris pour installer Textractor dans le préfixe. Pour une raison inconnue, l’installation comme nouveau jeu ne fonctionne pas pour moi.  

	![Lutris exécuter un exe dans le préfixe](img/new_vn_linux16.png){: .invertable-light .bg }

	J’ai choisi « Install for all users » lors de l’installation. 

	### Configurer Textractor pour qu’il se lance avec le VN  

	C’est un peu compliqué à cause de Proton, mais cela fonctionne avec un `cmd.exe` personnalisé et un fichier `.bat`. Vous aurez besoin d’un script `.bat` pour chaque VN ajouté à Lutris.  

	Le `cmd.exe` de Wine ne fonctionne pas exactement comme celui de Windows ; celui de [ReactOS](https://en.wikipedia.org/wiki/ReactOS), en revanche, fonctionne comme attendu. Nous allons donc télécharger le `cmd.exe` de ReactOS et l’exécuter avec Wine. Vous pouvez récupérer l’exécutable depuis ReactOS dans `C:\ReactOS\system32\cmd.exe`, ou télécharger celui que j’ai préparé ci-dessous.  

	- [Télécharger cmd.exe de ReactOS](https://drive.proton.me/urls/N3V2A1KY1W#dgCG2T5mQaGQ)  

	Je recommande de placer cet exécutable à la racine du préfixe Wine pour un accès facile, par exemple `/home/<utilisateur>/Games/VNs/cmd.exe`. Ce guide suppose que `cmd.exe` est placé à la racine du préfixe.  

	Modifiez maintenant un script `.bat` : 
	```bat
	@echo off

	:: Sans cela, les chemins japonais ne fonctionnent pas correctement.
	echo "Setting UTF-8..."
	chcp 65001 > nul

	echo "Launching VN..."
	:: Modifiez les lignes suivantes selon vos chemins. Z:\ représente votre système de fichiers Linux.
	cd /d "Z:/path/to/vn/folder/"
	start <NOM DE L’EXÉCUTABLE DU VN>.exe

	echo Launching Textractor...
	:: Cette partie fonctionne telle quelle si Textractor est installé dans le préfixe.
	:: Utilisez x86 pour les exécutables 32 bits et x64 pour les exécutables 64 bits.
	cd /d "C:\users\steamuser\Desktop\Textractor\x86"
	start Textractor.exe

	exit
	```

	Modifiez les lignes sous « Launching VN... » selon vos chemins. Enregistrez ensuite le script au format `.bat`, dans le dossier et sous le nom de votre choix.  
	Je recommande un dossier `scripts/` à la racine du préfixe Wine.

	!!! info "Architecture du VN inconnue ?"
		Utilisez la commande Linux [file](https://man7.org/linux/man-pages/man1/file.1.html) sur l’exécutable pour savoir si il est 32 ou 64 bits.
		Exemple : `file VN.exe`  
		Si le résultat est :
		```
		VN.exe: PE32 executable (GUI) Intel 80386, for MS Windows
		```
		Il s’agit d’un programme 32 bits.  
		S’il indique :
		```
		VN.exe: PE32+ executable (GUI) x86-64, for MS Windows
		```
		Il s’agit d’un programme 64 bits.

	Dans Lutris, sous « Game Options » du VN, remplacez l’exécutable par le `cmd.exe` ReactOS téléchargé, puis ajoutez l’argument permettant de démarrer le fichier `.bat` dans *Arguments* :  
	```
	/k /path/to/startup_script.bat
	```
	Je recommande un dossier `scripts/` à la racine du préfixe Wine.

	![Lutris exécuter un fichier bat](img/new_vn_linux17.png){: .invertable-light .bg }

	Créez un script de démarrage pour chaque VN ajouté : ce n’est pas compliqué, cela revient surtout à modifier les chemins.  

	Avec cette configuration, le VN et Textractor devraient se lancer ensemble.  

	Consultez [Apprendre le japonais avec les VN](vn.fr.md) pour plus d’informations sur Textractor.  

	## AlphaROMdiE  

	AlphaROMdiE est un patch NoDVD polyvalent, principalement destiné aux visual novels de KEY. Essayez-le si aucun patch NoDVD spécifique n’est disponible pour votre VN. Définissez d’abord son exécutable comme chemin de lancement afin de configurer les options. Fermez-le, puis modifiez le chemin afin de lancer AlphaROMdiE avec l’exécutable du VN en argument, par exemple : `/path/to/vn/AlphaROMdiE.exe <VN_executable.exe>`. 

	Vous pouvez aussi configurer AlphaROMdiE sans le lancer seul.  
	Pour la première option, créez un fichier vide `disable_conv` à côté de `AlphaROMdiE.exe`. Pour la troisième option, créez un fichier vide `other_engine` au même endroit. Faites-le avec :
		```bash
		touch disable_conv other_engine
		```

	## Dépannage

	### Jeux Nitroplus très lents / autres VN très lents 

	Certains VN Nitroplus, comme Soukou Akki Muramasa, Phenomeno, Totono ou Saya no Uta (non testé), peuvent être très lents sous Proton.  
	Ils fonctionnent correctement avec Wine standard. Je les ai testés avec `System (9.12)` dans Lutris sur un nouveau préfixe : ils fonctionnaient bien, mais les polices étaient incorrectes. Téléchargez les polices suivantes et copiez-les dans le dossier Fonts du préfixe (`drive_c/windows/Fonts`) :

	- [Polices japonaises Windows.zip - Google Drive](https://drive.google.com/file/d/1OiBgAmt3vPRu08gPpxFfzrtDgarBGszK/view)  

	Vous pouvez aussi continuer à utiliser Proton, mais il faut généralement désactiver Esync et Fsync, puis installer `xact` dans le préfixe avec Winetricks.    
	Les VN Nitroplus nécessitent souvent une configuration spéciale ; consultez ProtonDB pour plus d’informations. Si le jeu est sur Steam, utilisez `GAMEID=<steam game id>` et `STORE=steam` dans votre préfixe de commande afin que UMU trouve automatiquement les correctifs.  

	Liens utiles :
	
	- [ProtonDB](https://www.protondb.com/)  
	- [Correctifs Proton UMU](https://github.com/Open-Wine-Components/umu-protonfixes/tree/master/gamefixes-steam)  

	### Les polices ne s’affichent pas correctement 

	Dans ce cas, téléchargez puis importez les polices Windows dans le dossier des polices du préfixe Wine (`drive_c/windows/Fonts`).  
	Téléchargement :

	- [Polices japonaises Windows.zip - Google Drive](https://drive.google.com/file/d/1OiBgAmt3vPRu08gPpxFfzrtDgarBGszK/view)  

	### ゲームがインストールされていません / Erreur « jeu non installé »

	Cette erreur concerne les jeux qui lisent des valeurs dans le registre Windows pour vérifier que le jeu est installé dans le dossier indiqué lors de l’installation. Si cette erreur apparaît, les fichiers ont peut-être été déplacés, cassant la vérification du chemin, ou vous utilisez un autre préfixe Wine dépourvu de ces valeurs. Il n’existe pas de méthode manuelle fiable pour réparer ces valeurs ou les ajouter à un environnement qui ne les possède pas : je recommande donc de sauvegarder vos données puis de réinstaller le jeu dans le préfixe Wine où vous souhaitez y jouer.   

	Ce n’est pas une erreur propre à Wine ; elle peut aussi se produire sous Windows. Ces jeux sont simplement conçus ainsi. 

	![Jeu non installé - Wine](img/new_vn_linux10.png)  

	![Jeu non installé - Windows](img/new_vn_linux11.png)

	### Mise à l’échelle étrange, étirement ou souris mal suivie.

	Essayez de passer le jeu en mode fenêtré puis relancez-le.  

<h3>Vous avez trouvé cela utile ? Pensez à me soutenir sur Patreon !</h3>  

[:fontawesome-brands-patreon: Me soutenir sur Patreon](https://www.patreon.com/shoui){: .md-button }
