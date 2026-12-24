# Visual novels sur FreeBSD
!!! failure "Cet article a quatre ans"
	Cette procédure a été testée pour la dernière fois en 2021 : rien de ce qui est décrit ici n’est garanti de fonctionner ou d’être encore pertinent. Voici une ressource potentiellement utile : [Lien](https://www.microsoft.com/en-gb/windows/get-windows-11)  

Les visual novels sont uniquement des programmes Microsoft Windows : vous devez donc utiliser *Wine* pour les exécuter.  

Suivez les étapes ci-dessous pour lancer des VN sous FreeBSD.  

## Prise en charge du japonais et UTF-8  

Par défaut, FreeBSD ne peut pas afficher le texte japonais. 
### Installation d’une police japonaise  

Assurez-vous d’avoir une police japonaise avant de continuer.
Je recommande les polices suivantes :  
**ja-font-ipa**   
**ja-font-koruri**  
**ja-font-sazanami**  
**ja-font-kochi**  
**ja-font-mplus-ipa**  
**ja-font-vlgothic**  
**hanazono-fonts-ttf**  
  
Vous pouvez les installer depuis les paquets binaires avec :  
```bash
sudo pkg install ja-font-ipa ja-font-koruri ja-font-sazanami ja-font-kochi ja-font-mplus-ipa ja-font-vlgothic hanazono-fonts-ttf
```  
Vous pouvez vérifier que votre système FreeBSD affiche correctement le japonais si le texte suivant est lisible :  

> てすとテスト試験  

### Activation d’Unicode UTF-8  

FreeBSD n’utilise pas Unicode par défaut. Les noms de fichiers japonais risquent donc d’être mal interprétés. Ajoutez ces lignes à `/etc/login.conf` :  

```{linenums="25 1" hl_lines="3 4"}
default:\
			[...]
			:charset=UTF-8:\
			:lang=en_US.UTF-8:
```  
Reconstruisez ensuite la base de données correspondante :  

```bash
sudo cap_mkdb /etc/login.conf
```
Déconnectez-vous avec `pkill -u $USER`, puis reconnectez-vous.  

!!! info "KDE5/SDDM"  
	Si vous utilisez KDE, créez un fichier nommé `locale.sh` dans `$HOME/.config/plasma-workspace/env/`. Si le dossier n’existe pas, créez-le. Ajoutez le contenu suivant :  
	```{linenums="1 1" hl_lines="1 2"}
	export LANG=en_US.UTF-8
	export MM_CHARSET=UTF-8
	```

## Pilotes graphiques  

Cette étape est importante, car nous aurons besoin de l’accélération matérielle. Si les pilotes graphiques ne sont pas encore installés sur FreeBSD, faites-le maintenant.  

[[AMD/ATI Radeon et Intel Graphics]](https://wiki.freebsd.org/Graphics)  
[[Pilotes NVIDIA Graphics]](https://wiki.ghostbsd.org/index.php/Nvidia_driver_installation)  

## Installation de Wine et de ses dépendances 

!!! tip "Conseil"  
	En cas de problème avec les paquets binaires, essayez la compilation depuis les ports.  

Wine sur FreeBSD dispose de fonctionnalités limitées par rapport à sa version Linux. Par exemple, WOW64 (Windows 64 bits capable d’exécuter des applications 32 bits) n’est pas disponible, et il faut utiliser le paquet `i386-wine` sur un système amd64. Ne vous laissez pas tromper par le nom : sur un système 32 bits, utilisez le paquet `wine` standard. Toutefois, l’absence de WOW64 ne pose pas de problème pour les visual novels, car ils sont tous 32 bits.    
Installez d’abord toutes les dépendances nécessaires à Wine afin d’éviter de tomber dans « l’enfer des dépendances Wine » :  

!!! warning "lib32"
	Vous devez avoir lib32 pour que cela fonctionne ! Vérifiez que `/usr/lib32` existe ! Si vous ne l’avez pas obtenu lors de l’installation de FreeBSD, installez-le maintenant.  
	Téléchargez `lib32.txz` correspondant à votre version de FreeBSD [ici](https://download.freebsd.org/ftp/releases/amd64/)  
	Puis exécutez `sudo tar -C / -xpf lib32.txz`, suivi de `sudo freebsd-update`  

```bash
sudo pkg install p7zip cabextract freetype libosmesa libpcap libjpeg-turbo sane-backends ncurses ocl-icd liberation-fonts-ttf libgphoto2 json-c unixODBC nss_mdns gstreamer1 gstreamer1-plugins-good gstreamer1-plugins-ugly gstreamer-plugins-bad alsa-plugins libx11 libXcursor libXi libXext libXxf86vm libXrandr libXinerama libGLU libXrender libzip lcms2 cups libxml2 libxslt flac libICE libSM libXtst libXcomposite openal-soft gtk3 libva libexif mpg123
```  

Installez maintenant Wine :  

```bash
sudo pkg install i386-wine-devel
``` 

Nous aurons aussi besoin de `winetricks`. N’utilisez pas celui disponible dans les dépôts FreeBSD : il est obsolète et provoquera des difficultés.  
Téléchargez la dernière version de Winetricks avec `curl` :  
```bash
curl https://raw.githubusercontent.com/Winetricks/winetricks/master/src/winetricks --output winetricks
```
Avec `chmod`, rendez-le exécutable :  
```bash
chmod +x winetricks
```  
Copiez-le ensuite dans `/usr/local/bin` afin de pouvoir l’utiliser depuis la ligne de commande :  
```bash
sudo cp winetricks /usr/local/bin
```  

## Configuration de Wine et installation des runtimes  

### Création du préfixe Wine

Nous devons d’abord créer un préfixe Wine 32 bits, qui offre la meilleure compatibilité, tous les visual novels étant 32 bits.

```bash
WINEPREFIX=~/.winevn WINEARCH=win32 wineboot
```  

Lors du premier lancement de Wine, laissez-le installer les paquets Gecko et Mono.  

### Utilisation de Winetricks
Nous devons maintenant installer les redistribuables courants : DirectX, runtimes Visual C++, .NET Framework 3.5, ainsi que les composants nécessaires à la lecture des scènes vidéo. 

!!! tip "Facultatif : lissage des polices"
	Vous pouvez exécuter `winetricks fontsmooth=rgb`, sans quoi le rendu des polices sera médiocre.  

!!! tip "Facultatif : amélioration de l’interface"
	Vous pouvez ouvrir l’Éditeur du registre avec `wine regedit` puis importer [ce fichier `.reg`](https://www.gnome-look.org/p/1259774) ; l’interface devrait alors devenir plus agréable.  

Commencez par mettre à jour Winetricks, sinon il ne fonctionnera pas. 
```bash
sudo winetricks --self-update
```
Nous pouvons maintenant utiliser Winetricks :  

```bash
WINEPREFIX=~/.winevn winetricks ffdshow quartz wmp10 d3dx9 dotnet35 vcrun2003 vcrun2005 vcrun2008 vcrun2010 vcrun2012 vcrun2013 vcrun2015
```  
!!! tip "ffdshow"
	Lors de l’installation de ffdshow, cochez ☑ tous les codecs/formats, sinon il ne fonctionnera pas !  

Pour certains VN, notamment ceux de TYPE-MOON, LAVFilters peut être nécessaire pour lire les vidéos.  
```bash
WINEPREFIX=~/.winevn winetricks lavfilters
```  
!!! failure "ffdshow et LAVFilters"
	Certains jeux peuvent dysfonctionner si ffdshow et LAVFilters sont tous les deux installés ! Faites des tests !  

Puis désactivez les substitutions de DLL afin d’utiliser les DLL natives :

```bash
WINEPREFIX=~/.winevn winetricks alldlls=default
```   

### Polices japonaises dans Wine  

Vous devez maintenant installer des polices japonaises dans Wine. Téléchargez le paquet ci-dessous.  
[[Google Drive]](https://drive.google.com/file/d/1OiBgAmt3vPRu08gPpxFfzrtDgarBGszK/view?usp=drivesdk)  
Décompressez le fichier et déplacez les fichiers de polices dans le dossier `Fonts` situé à `~/.winevn/drive_c/windows/Fonts`.    

!!! question "Pourquoi ne pas installer `cjkfonts` via Winetricks ?"
	Parce qu’il ne fonctionne pas correctement avec les VN.

## Installation du visual novel  

FreeBSD ne propose pas CDEmu, FUSEISO ou un outil équivalent : vous devrez monter normalement le fichier image disque. Heureusement, FreeBSD ne distingue pas les lecteurs virtuels des lecteurs physiques.  
Cependant, FreeBSD ne permet pas de monter simplement des lecteurs sans mdconfig et sans exécuter les opérations en tant que super-utilisateur ! Même l’accès à une image disque montée nécessite les droits root.   
Vous ne pouvez pas exécuter Wine en tant que root ; nous ne monterons donc pas les fichiers image, mais utiliserons 7zip.

### Extraction de l’ISO  

!!! info "MDS/MDF"  
	Pour les images CD/DVD Alcohol 120 % (MDS/MDF), utilisez un outil tel que `mdf2iso`. Syntaxe courante :
	```bash
	mdf2iso <source>.MDF <sortie>.ISO
	```
	Dans certains cas, renommer le fichier `.MDF` avec l’extension `.ISO` suffit.  
 
Créez d’abord le dossier de destination puis placez-vous dedans :  
```bash
mkdir ~/extracted
cd ~/extracted
```  

Extrayez l’image avec `7z` :  

```bash
7z -x /path/to/<disc_image>.ISO
```  
### Lancement de l’installeur  

Nous pouvons enfin lancer l’installeur avec Wine :  

```bash
LC_ALL="ja_JP.UTF-8" TZ="Asia/Tokyo" WINEPREFIX=~/.winevn wine <setup_executable>.exe
```  
!!! info "Installeur `.msi`"
	Si l’installeur est un fichier `.msi`, utilisez `msiexec` au lieu de `wine`.  

Poursuivez l’installation. Notez le dossier d’installation : `C:\` correspond à `$WINEPREFIX/drive_c`.  

### Lancement du visual novel  

J’ai utilisé Kanon Memorial Edition pour ce guide. Je peux accéder à `$WINEPREFIX/drive_c/KEY/KANON_ME_ALL` puis lancer `REALLIVE.EXE` avec Wine pour démarrer le VN à tout moment.  

```bash
cd /path/to/visualnovelfolder
LC_ALL="ja_JP.UTF-8" TZ="Asia/Tokyo" WINEPREFIX=~/.winevn wine <vn_executable.exe>
```

!!! info "AlphaROMdiE"
	Pour AlphaROMdiE, lancez-le avec Wine et indiquez l’exécutable du VN en argument :  
	```bash
	LC_ALL="ja_JP.UTF-8" TZ="Asia/Tokyo" WINEPREFIX=~/.winevn wine AlphaROMdiE.exe <VN_executable.exe>
	``` 
	Pour la première option, créez un fichier vide `disable_conv` à côté de `AlphaROMdiE.exe`. Pour la troisième option, créez un fichier vide `other_engine` au même endroit. Vous pouvez le faire simplement avec :
	```bash
	touch disable_conv other_engine
	```

Et voilà ! Voici une démonstration de deux VN fonctionnant simultanément :

![Image](img/vnbsd1.jpg)  

Les jeux eux-mêmes fonctionnent correctement :  

![Image](img/vnbsd2.jpg)  

Retournez maintenant au [Guide des visual novels](https://learnjapanese.moe/vn/#playing-visual-novels-to-learn-japanese) pour apprendre à utiliser Textractor : il fonctionne parfaitement sous Wine. Notez qu’il doit être lancé avec la variable d’environnement `LC_ALL=ja_JP.UTF-8`.

!!! tip "Besoin de raccourcis ?"  
	Vous pouvez ajouter des raccourcis dans `${HOME}/Desktop`. Créez un fichier comme `[vn].desktop`, ou placez-le dans `/usr/local/share/applications` pour qu’il apparaisse dans les lanceurs d’applications. Voici comment j’ai lancé Kanon depuis un raccourci (avec son icône !)  
	```conf
	#!/usr/bin/env xdg-open
	[Desktop Entry]
	Name=Kanon Memorial Edition
	Name[ja]=Kanon メモリアルエディション 全年齢対象版
	Icon=/home/shoui/.winevn/drive_c/KEY/KANON_ME_ALL/KANON_ME_ALL.ICO
	Exec=LC_ALL=ja_JP.UTF-8 TZ=Asia/Tokyo wine ~/.winevn/drive_c/KEY/KANON_ME_ALL/RealLive.exe
	Terminal=false
	Type=Application
	Categories=Game
	```
	Les chemins des icônes doivent être absolus !
??? tip "Aperçu"
	![Image](img/vnbsd3.gif)  

### Dépannage : VN Fuguriya

Les VN de Fuguriya, comme Sono *Hanabira ni Kuchizuke o* et *Hanahira*, ne se lancent pas avec Wine par défaut. Suivez les étapes suivantes pour corriger cela.  

Téléchargez fjfix [ici](https://drive.google.com/file/d/15P7WXO-mlDzaH1MsE4G5fnzC89aeRmO2/view?usp=sharing).   
Extrayez l’archive.   
Dans le terminal, lancez :  
```bash
LC_ALL=ja_JP.UTF-8 WINEPREFIX=~/.winevn wine fjfix.exe -f /path/to/MGD
```

Cela devrait maintenant fonctionner.  

<h3>Vous avez trouvé cela utile ? Pensez à me soutenir sur Patreon !</h3>   

[:fontawesome-brands-patreon: Me soutenir sur Patreon](https://www.patreon.com/shoui){: .md-button }
