# Les visual novels sur macOS (Apple Silicon)
![Visual novels sur Apple Silicon](img/vnmac1.jpg)  

Avec la sortie annuelle des mises à jour majeures de macOS et l’arrivée à terme de la transition d’Apple vers l’architecture Apple Silicon, il devient de plus en plus difficile d’utiliser des couches de traduction (comme Wine, le Game Porting Toolkit 2, CrossOver, etc.) pour exécuter des jeux Windows sous macOS.  
La seule solution offrant la meilleure compatibilité, la meilleure facilité d’utilisation et la meilleure précision consiste à exécuter une **machine virtuelle Windows 11 pour ARM avec Parallels Desktop**.

Attention : **les Mac avec 8 Go de RAM ne sont pas recommandés.** Vous aurez peut-être besoin d’un Mac avec au moins 16 Go de RAM pour une expérience fluide.  

## Exécuter des visual novels sur votre Mac

Voici une liste des opérations à effectuer pour exécuter des visual novels sur votre Mac :

- Installez Parallels Desktop sur votre Mac. Une version testée est disponible [ici](https://mega.nz/file/beABBBQB#jOjUrYHZbJY2umbvqYA3MRHFKeUNh5QhL3vgP5wwPcw). Téléchargez le fichier .dmg, *ne l’ouvrez pas encore*, puis ouvrez le Terminal, saisissez : "sudo xattr -r -d com.apple.quarantine " (notez l’espace à la fin), faites glisser le dmg dans le Terminal, puis appuyez sur Entrée. Saisissez votre mot de passe et appuyez à nouveau sur Entrée. Vous pourrez ensuite ouvrir le dmg et lancer l’installeur normalement.
- Installez Windows 11 pour ARM dans Parallels. L’installeur automatique de Parallels convient parfaitement.
- Configurez les paramètres régionaux de Windows en japonais. (voir les [instructions du guide Windows](vn-win.fr.md).)  
- Vérifiez les paramètres réseau de Parallels (Préférences -> Réseau) et assurez-vous qu’ils correspondent à ceux-ci :
![Paramètres réseau de Parallels](img/parallels_network.png)
- Vérifiez les paramètres réseau de la machine virtuelle (roue dentée à côté du nom de la VM -> Matériel -> Réseau) et assurez-vous qu’ils correspondent à ceux-ci :
![Paramètres réseau de la VM](img/vm_network.png)
- Dans les paramètres Windows, ouvrez Ethernet. Vérifiez que le type de profil est défini sur « Réseau privé » (cela permet de réduire les désagréments liés au pare-feu Windows). Vérifiez également que les paramètres IP/IPV4/DNS ressemblent à ceci :
![Paramètres réseau de la VM](img/windows_network.png)
- Désactivez Microsoft Defender dans Windows afin d’éviter les problèmes avec les outils de capture de texte (il *supprimera* automatiquement les outils de capture de texte, sans avertissement). Vous pouvez aussi ajouter une exclusion pour un dossier spécifique, puis extraire soigneusement les fichiers zip dans ce dossier.
- Configurez les fichiers nécessaires pour jouer à votre visual novel. (voir les [instructions du guide Windows](vn-win.fr.md).)  
- Activez le mode Coherence dans Parallels pour une expérience fluide.
- Vous êtes maintenant prêt à jouer à des visual novels sur votre Mac ! Consultez le [guide d’apprentissage du japonais avec les VN](vn.fr.md) pour savoir comment rechercher des mots.  

![Visual novel lancé sur Mac avec Parallels](img/vnmac2.jpg)

Concernant la capture de texte, je suis généralement la marche à suivre suivante :
- Essayez d’abord Agent (il ne fonctionne que pour les jeux directement pris en charge, mais excellent dans ce cas)
- Si cela échoue, utilisez LunaHook ou la variante de Textractor de Chen.

- Pour utiliser Agent, vous pouvez utiliser la version macOS et lancer [frida-server](https://mega.nz/file/W0xxFCST#c2606h631XCd6TcLLeUInY9ZfxSoS0q6kdif_WyhsaQ) dans la VM Windows (avec le fichier frida64.bat). Après avoir lancé le jeu, vérifiez le nom du fichier .exe du jeu et configurez Agent ainsi (notez que 192.168.100.3 correspond à l’adresse IP définie dans les paramètres Windows) :
![Agent sur mac](img/agent_mac.png)
Vous aurez alors un serveur WebSocket que vous pourrez utiliser avec une page de text hooker comme [celle de Renji](https://renji-xd.github.io/texthooker-ui/) (configurez-la avec ws://localhost:9001)
- Pour utiliser LunaHook, téléchargez le fichier LunaHook_readytouse.zip depuis https://github.com/AuroraWright/LunaTranslator/releases/tag/LunaHook . Si le pare-feu Windows demande une autorisation, acceptez. Vous disposerez alors d’un serveur WebSocket accessible depuis une page de text hooker comme [celle de Renji](https://renji-xd.github.io/texthooker-ui/) (configurez-la avec ws://192.168.100.3:6677 — notez que 192.168.100.3 correspond à l’adresse IP définie dans les paramètres Windows)
- La configuration de la variante Textractor de Chen est similaire : téléchargez-la [ici](https://github.com/Chenx221/Textractor/releases/tag/dev) puis ajoutez manuellement le [plugin WebSocket](https://github.com/AuroraWright/textractor-websocket/releases). Elle fonctionne ensuite comme LunaHook.

Sinon, comme option OCR, vous pouvez essayer [owocr](https://github.com/AuroraWright/owocr/releases) (téléchargez le fichier .dmg pour Apple Silicon). Le port WebSocket pour la page de Renji est ws://localhost:7331 .

## Conseils pour les utilisateurs de Mac avec 8 Go

### Limitez la machine virtuelle à 4 Go de RAM
Il s’agit du minimum officiellement pris en charge par Windows 11.
### Fermez toutes les applications que vous n’utilisez pas
Utilisez ++cmd++++q++ pour quitter les applications inutilisées afin de libérer davantage de mémoire.
### Utilisez une version épurée de Windows 11
Il existe une version officielle sans logiciels superflus de Windows 11 pour ARM, appelée **Windows 11 IoT Enterprise LTSC (Arm64)**, idéale pour limiter l’utilisation des ressources.

## macOS classique sur processeur Intel

Vous pouvez toujours exécuter des VN sans machine virtuelle, avec des résultats variables, sur les Mac Intel sous Catalina ou une version antérieure, en utilisant les versions Wine de Gcenx et en installant les paquets nécessaires dans le préfixe Wine pour faire fonctionner DirectX 9.  
Cette méthode est gratuite, mais sa compatibilité n’égale pas celle d’une machine virtuelle ; vous devriez donc envisager Parallels sur votre Mac Intel. L’avantage est que vous pouvez utiliser n’importe quelle version de Windows, notamment Windows 7, qui ne nécessite pas beaucoup de RAM.
