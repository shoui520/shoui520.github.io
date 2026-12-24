# Visual novels sous Windows

Les visual novels sont généralement conçus pour Windows. Si vous utilisez un PC Windows, vous pourrez toujours exécuter des visual novels, à condition que le jeu prenne en charge la version de Windows utilisée. Voici les exigences système de base :

- Windows Vista ou ultérieur
- Adaptateur graphique compatible DirectX 9  
- Paramètres régionaux japonais configurés sur votre PC.

## Étape 1. Paramètres régionaux japonais

Les paramètres régionaux japonais constituent la configuration minimale nécessaire pour exécuter des jeux japonais sous Windows. Les visual novels japonais ne fonctionneront pas correctement sans ces paramètres. Attention : « paramètres régionaux » ne désigne pas la langue du système, le pays ou le format de date/heure, mais les paramètres régionaux administratifs pour les programmes autres que Unicode. 

### Pourquoi ?
Les moteurs de visual novels utilisent une technologie obsolète qui n’a pas été mise à jour depuis environ 2006. Ils ignorent que les caractères anglais, japonais et tous les autres caractères représentables sur ordinateur peuvent utiliser le même encodage. Ils supposent plutôt que le monde entier utilise l’encodage Shift-JIS, employé au Japon. Cela est courant dans les anciens logiciels, mais la majorité du monde est passée à autre chose.  
Pour assurer la compatibilité rétroactive avec ces anciens programmes, Windows propose un paramètre indiquant quel encodage utiliser pour les programmes non Unicode. Il s’agit probablement d’un encodage occidental ou anglais dans votre cas.  
Ainsi, si le jeu tente de lire un fichier contenant des caractères japonais, ou si son code contient des chaînes japonaises, votre système essaiera de les interpréter avec un encodage anglais, ce qui fera dysfonctionner le jeu.

<h3>🔥 Suivez les étapes ci-dessous pour définir les paramètres régionaux japonais sur votre PC Windows. 👇</h3>  

!!! abstract "Configurer les paramètres régionaux japonais"
	1. Ouvrez la boîte de dialogue Exécuter avec ++windows+r++.
	2. Saisissez `intl.cpl` puis appuyez sur ++enter++.
	3. Cliquez sur l’onglet *Administratif*, puis sur *Modifier les paramètres régionaux du système…* et sélectionnez **Japanese (Japan)**. Cliquez sur OK.	
	4. Redémarrez votre PC pour appliquer les modifications.  

<video style="width: 100%; height: auto;" controls>
  <source src="/img/vnwin-locale.mp4" type="video/mp4">
  Votre navigateur ne prend pas en charge la balise vidéo.
</video>

??? question "FAQ : Que faire avec « Utiliser Unicode UTF-8 pour la prise en charge mondiale des langues » ?"
	**Gardez cette option désactivée**. Elle est destinée à des scénarios de développement *très spécifiques*. Elle n’est pas nécessaire pour les VN, n’est pas liée à eux et peut provoquer des problèmes aléatoires dans votre système.   
	À titre informatif : cette option définit la page de codes 65001 et remplace la page de codes 932 (paramètres régionaux japonais), ce que nous ne voulons pas.  

??? tip "Utilisateurs avancés : Powershell"
	Les paramètres régionaux japonais peuvent également être activés via **Windows Powershell (Administrateur)** :
	```powershell
	Set-WinSystemLocale -SystemLocale ja-JP; Restart-Computer
	```  
	Cette commande redémarrera votre PC.

## Étape 2. Monter les fichiers d’installation  

=== "Non piraté"

	Si vous avez acheté le jeu sur disque optique, insérez le disque dans votre lecteur DVD. Un nouveau volume apparaîtra dans la barre latérale de l’Explorateur ; cliquez dessus et lancez l’installeur pour continuer.  

	![Image](img/vnwin-nopiracy1.png){: .invertable-light .bg }

	Si vous avez acheté le jeu en téléchargement numérique, il sera fourni dans un fichier `.zip` ; extrayez-le avec [7-Zip](https://www.7-zip.org/)  
	Dans certains cas, aucune installation ne sera nécessaire ; dans d’autres, vous devrez lancer l’installeur et activer le produit via son DRM.  

	![Image](img/vnwin-nopiracy2.png){: .invertable-light .bg }

=== "Piraté"

	Si vous ne l’avez pas acheté, le jeu sera probablement archivé au format `.rar`, `.7z` ou `.zip`, et pourra contenir des fichiers image disque. Suivez les instructions ci-dessous pour extraire et monter les fichiers d’installation.

	Prérequis :  
	[Obtenir 7-Zip](https://www.7-zip.org/)  
	[Obtenir WinCDEmu](https://wincdemu.sysprogs.org/download/)  

	**7-Zip** permet de créer et d’extraire des archives `.zip`, `.tar` et `.7z`, tandis que **WinCDEmu** permet de monter des fichiers image tels que `.mds/.mdf` ou `.iso`.  
	
	Si vous avez téléchargé un visual novel sous forme d’archive `.rar`, `.zip` ou `.7z`, vous devez l’extraire avant de pouvoir monter les fichiers d’installation. Utilisez 7-Zip.

	> Faites un clic droit sur l’archive > 7-Zip > Extract to %folder%

	![Image](img/vnwin1.jpg)

	Cet exemple montre l’extraction d’une archive avec 7-Zip.  

	Après l’extraction, utilisez WinCDEmu pour monter l’image extraite.  

	> Faites un clic droit sur l’image > Select drive letter & mount > OK

	![Image](img/vnwin2.jpg){: .invertable-light .bg }

	Puis :

	![Image](img/vnwin3.jpg){: .invertable-light .bg }

	L’image disque est maintenant montée. Un nouveau volume devrait apparaître dans la barre latérale de l’Explorateur.

	![Image](img/vnwin4.jpg){: .invertable-light .bg }

	!!! info "Fichiers .MDS/.MDF"
		La procédure est légèrement différente pour les fichiers `.MDS/.MDF` ; consultez ci-dessous.  

	![Image](img/vnwin5.jpg){: .invertable-light .bg }

## Étape 3. Installer le VN et appliquer le patch

Cliquez sur le nouveau volume affiché dans la barre latérale et lancez l’installeur. Consultez les détails ci-dessous.  

![Image](img/vnwin6.jpg){: .invertable-light .bg }

Poursuivez l’installation et notez l’emplacement choisi. J’ai installé Angel Beats! dans `D:\Games\KEY\AngelBeats!`.

Si votre visual novel est accompagné d’un crack, vous devrez l’appliquer avant de pouvoir lancer le jeu. Les cracks sont souvent sous forme de fichiers `.exe/.dll` placés dans des dossiers ou archives nommés « AlphaROM », « NoDVD », « Patch » ou « Crack » ; dans tous les cas, copiez ces fichiers dans le dossier d’installation du jeu.  
Cette étape n’est pas nécessaire si vous avez acheté le jeu.  

Voir l’exemple ci-dessous.  

![Image](img/vnwin7.gif)  

Vous devriez ensuite pouvoir lancer le jeu ! 

Retournez maintenant au [Guide des visual novels](https://learnjapanese.moe/vn/#playing-visual-novels-to-learn-japanese) pour apprendre à utiliser Textractor avec Yomichan.

## Jeux Steam

Si vous avez obtenu votre visual novel sur Steam, vérifiez d’abord que « Japanese » figure parmi les langues d’interface et de sous-titres prises en charge sur la page du magasin. Vous pourrez ensuite définir le japonais dans le client Steam.

1. Ouvrez votre bibliothèque Steam.
2. Sur la page du jeu, cliquez sur Gérer > Propriétés.
3. Ouvrez l’onglet Général.
4. Sous « Language », sélectionnez Japanese dans le menu déroulant.

Dans d’autres cas, la langue du jeu peut être définie dans le jeu lui-même.  

Si vous n’avez pas acheté le **jeu Steam** sur Steam (par exemple, une copie crackée), vous pouvez modifier le fichier de configuration de l’émulateur Steam (par exemple `steam_api.ini`) dans le dossier d’installation du jeu.  
```txt
language=japanese
```

## Windows : dépannage

!!! info "Veuillez insérer le disque original / オリジナルディスクを入れてください"
	Vérifiez que vous avez appliqué le crack ou le patch. Certains VN nécessitent que le disque original soit inséré au moins une fois avant le lancement. Dans ce cas, utilisez WinCDEmu pour monter le fichier `.ISO` ou `.MDS` comme lecteur DVD. Si le problème persiste, redémarrez votre PC.
!!! tip "Pas de crack ?"
	Si aucun crack n’est disponible pour votre VN et que celui-ci ne se lance pas, utilisez [AlphaROMdiE](https://drive.proton.me/urls/48JPY1NPCR#EMdWSfVBBG1V). Les instructions figurent dans les images de l’archive `.rar`. Faites simplement glisser l’exécutable installé sur la fenêtre AlphaRomdiE ; il insérera un crack NoDvD et créera aussi un raccourci dans le dossier.
!!! info "Problèmes Direct3D/DirectX ou liés à MSVC/Visual C++" 
	Cela se corrige facilement en installant DirectX [ici](https://www.microsoft.com/en-gb/download/details.aspx?id=8109) ainsi que tous les redistribuables Visual C++ [ici](https://kutt.it/vcppredist).  
!!! info "Texte illisible (文字化け)"  
	Solution 1 : vérifiez les [paramètres régionaux japonais](#etape-1-parametres-regionaux-japonais) et redémarrez votre PC.  
	Solution 2 : installez les polices japonaises. Appuyez sur ++win+i++ pour ouvrir **Paramètres** > **Système** > **Fonctionnalités facultatives** > **Ajouter une fonctionnalité**, recherchez **« Japanese supplemental fonts »** et installez-la.   
!!! info "Fuseau horaire japonais requis"
	Vérifiez les paramètres régionaux japonais et assurez-vous que tous les patches/cracks ont été appliqués. Si le problème persiste, utilisez un [émulateur de paramètres régionaux](https://xupefei.github.io/Locale-Emulator/) : il émule également le fuseau horaire japonais.
!!! info "Ce jeu est réservé au Japon !"
	Vérifiez les paramètres régionaux japonais et assurez-vous qu’un crack ou patch est appliqué. S’il n’y a pas de crack, essayez [AlphaROMdiE](https://archive.org/details/alpha-romdi-e-build-20140214), ou le patch Rewrite Gaijin Check, disponible [ici](https://drive.proton.me/urls/JB2AMDD43R#XklluPok30uB). Il est conçu pour Rewrite de KEY, mais j’ai obtenu des résultats avec d’autres VN. Vous pouvez aussi essayer un [émulateur de paramètres régionaux](https://xupefei.github.io/Locale-Emulator/), qui émule aussi le fuseau horaire japonais.
!!! info "Les scènes coupées ou vidéos ne fonctionnent pas"
	Vérifiez d’abord que vous n’utilisez pas une édition N ou KN de Windows. Appuyez sur ++windows+r++, saisissez `winver`, puis appuyez sur ++enter++. Vous verrez la version et l’édition de Windows. Si vous utilisez une édition N, vous devez obtenir le Media Feature Pack de Microsoft [ici](https://www.microsoft.com/en-gb/download/details.aspx?id=48231). Il se peut aussi que des fonctionnalités multimédias attendues par le jeu soient absentes. Installez-les via **Programmes et fonctionnalités** (appwiz.cpl) > **Activer ou désactiver des fonctionnalités Windows** > **Fonctionnalités multimédias**, puis redémarrez votre PC.  
	Si vous n’utilisez pas une édition N ou KN, vérifiez que les fichiers du jeu sont correctement installés puis réinstallez-le. Si le problème persiste, essayez d’installer [ffdshow](https://sourceforge.net/projects/ffdshow-tryout/files/SVN%20builds%20by%20clsid/generic%20builds/ffdshow_rev4532_20140717_clsid.exe/download) et [LAVFilters](https://github.com/Nevcairiel/LAVFilters/releases/download/0.74.1/LAVFilters-0.74.1-Installer.exe).  
!!! info "Visual novels anciens"
	Si votre visual novel est particulièrement ancien et ne fonctionne pas avec les versions récentes de Windows, essayez une [machine virtuelle Windows XP](vn-winxp.fr.md).  

<h3>Vous avez trouvé cela utile ? Pensez à me soutenir sur Patreon !</h3>   

[:fontawesome-brands-patreon: Me soutenir sur Patreon](https://www.patreon.com/shoui){: .md-button }
