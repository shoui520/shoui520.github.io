# Configuration de la lecture mobile

- [(Android) Hoshi Reader](https://github.com/HuangAntimony/Hoshi-Reader-Android)
- [(iOS) Hoshi Reader](https://apps.apple.com/app/hoshi-reader/id6758244332)
- [(Android) PopLingo — recherches OCR dans toutes les applications (manga, visual novels, jeux)](https://play.google.com/store/apps/details?id=com.aktaris.chattranslator)
- [Manatan — recommandé pour les mangas](#manatan-tout-en-un-pour-anime-manga-et-romans)
- [(Android) Chimahon](https://github.com/sohilsayed/chimahon)

À l’heure actuelle, la meilleure application pour lire sur mobile est **Hoshi Reader**, disponible sur iOS et Android. La version Android prend parfaitement en charge les appareils à encre électronique.

## Android

Téléchargez Hoshi Reader [ici](https://github.com/HuangAntimony/Hoshi-Reader-Android/releases). Elle n’est actuellement disponible que sous forme de fichier `.apk`, vous devrez donc effectuer une installation externe.  

1. Téléchargez le fichier `.apk`, puis ouvrez le gestionnaire de fichiers de votre appareil et appuyez sur l’`.apk` téléchargé.  
2. Accordez l’autorisation d’installation depuis des applications inconnues à l’application gestionnaire de fichiers, si demandé.
3. Appuyez sur « Install » une fois l’autorisation accordée.  

![img](img/hoshireader_android_1.jpg){: .invertable-dark .bg style="max-height: 800px; width: auto; display: block; margin: 0 auto;" }

Ouvrez l’application : le bouton « Import EPUB » apparaît. C’est ainsi que vous importerez un livre dans Hoshi Reader.

Cela ouvre le sélecteur de fichiers ; sélectionnez un fichier EPUB pour importer votre livre.  
![img](img/hoshireader_android_2.jpg){: style="max-height: 800px; width: auto; display: block; margin: 0 auto;" }  
Par défaut, vos livres apparaissent dans « Unshelved ». L’icône représentant un dossier en haut à droite permet de gérer vos *étagères*. Cela sert à classer vos livres (à lire, priorité haute ou basse, abandonné, en attente, terminé, etc.).  

Pour configurer le dictionnaire contextuel, allez dans *Settings*, puis « Dictionaries ». Pour importer des fichiers `.zip`, appuyez sur le « + » en haut à droite. Hoshi Reader peut télécharger automatiquement la dernière version de JMdict grâce à l’option « Download Recommended Dictionaries ».  

![img](img/hoshireader_android_3.jpg){: .invertable-dark .bg style="max-height: 800px; width: auto; display: block; margin: 0 auto;" }

Commencez la lecture en appuyant sur le livre importé dans *Books*.  

Appuyez sur un mot pour afficher le dictionnaire contextuel.  

![img](img/hoshireader_android_4.jpg){: .invertable-dark .bg style="max-height: 800px; width: auto; display: block; margin: 0 auto;" }

Vous pouvez ajuster l’apparence du lecteur en appuyant sur le bouton Paramètres en bas à droite. Vous pouvez également régler la taille de la fenêtre du dictionnaire dans ce menu, tout en bas.  
![img](img/hoshireader_android_5.jpg){: style="max-height: 800px; width: auto; display: block; margin: 0 auto;" }  
### Configuration d’Anki

Cette fonction nécessite l’installation de [AnkiDroid](https://play.google.com/store/apps/details?id=com.ichi2.anki).  

Dans Hoshi Reader, allez dans *Settings* → *Anki* → appuyez sur *Fetch* dans AnkiDroid. Accordez l’autorisation lorsqu’elle est demandée.  

Choisissez ensuite le paquet Anki.  

![img](img/hoshireader_android_6.jpg){: .invertable-light .bg style="max-height: 800px; width: auto; display: block; margin: 0 auto;" }

Le type de carte « Model » sera automatiquement configuré sur Lapis, qui est le type recommandé. Les champs seront eux aussi configurés automatiquement. Pour la plupart des utilisateurs, la configuration d’Anki est alors terminée.  

Vous pouvez ensuite ajouter des cartes Anki en ouvrant un livre, en appuyant sur un mot pour le rechercher, puis en appuyant sur le bouton **+** dans la fenêtre du dictionnaire :

![img](img/hoshireader_android_7.jpg){: .invertable-light .bg style="max-height: 800px; width: auto; display: block; margin: 0 auto;" }

### Audio local

Remarque : la base de données audio locale utilise 5,79 Go d’espace sur votre appareil. Vérifiez que votre appareil dispose de suffisamment d’espace pour éviter toute saturation lors de l’importation de la base.

Téléchargement : [android.db](https://drive.google.com/file/d/1Fn11_nN04zM89yKFYBWVTi0Xpaf6I3qe/view)  

La configuration de l’audio local est simple : il suffit d’importer le fichier android.db. 

Configuration : *Settings* → *Advanced* → *Audio* → Local Audio : Enable → appuyez sur « Import » et choisissez le fichier `android.db`.  

![img](img/hoshireader_android_8.jpg){: .invertable-light .bg style="max-height: 800px; width: auto; display: block; margin: 0 auto;" }

Hoshi Reader ajoutera automatiquement la source *Local* et lui donnera la priorité sur les sources par défaut.  

Vous avez terminé !  
## iOS

Hoshi Reader pour iOS est disponible directement sur l’[App Store](https://apps.apple.com/app/hoshi-reader/id6758244332) pour les appareils sous iOS 18 ou ultérieur.

Ouvrez l’application : un signe plus apparaît en haut à droite. Appuyez dessus pour ouvrir un sélecteur de fichiers permettant d’importer vos fichiers EPUB.

![img](img/hoshireader_ios_1.png){: style="max-height: 800px; width: auto; display: block; margin: 0 auto;" }

Vous pouvez aussi partager directement des livres avec Hoshi Reader lors de téléchargements depuis, par exemple, Discord. Appuyez simplement sur *Open in Hoshi* ou sur le bouton Plus/Partager pour sélectionner Hoshi dans la liste des applications.

![img](img/hoshireader_ios_2.png){: style="max-height: 400px; width: auto; display: block; margin: 0 auto;" }

Hoshi Reader n’inclut aucun dictionnaire par défaut. Allez dans *Settings* → *Dictionaries* pour importer vos propres dictionnaires Yomitan ou télécharger un ensemble de dictionnaires recommandés (JMdict, JMnedict, Jiten) en appuyant sur le bouton. Vous pouvez réorganiser les dictionnaires par glisser-déposer et les supprimer en les faisant glisser vers la gauche.

![img](img/hoshireader_ios_3.png){: .invertable-dark .bg style="max-height: 800px; width: auto; display: block; margin: 0 auto;" }

Ouvrez un livre et appuyez sur un mot pour le rechercher.

![img](img/hoshireader_ios_4.png){: style="max-height: 800px; width: auto; display: block; margin: 0 auto;" }

Vous pouvez configurer le lecteur et la fenêtre contextuelle à votre convenance en appuyant sur le menu contextuel en bas à droite, puis en choisissant *Appearance*.

![img](img/hoshireader_ios_5.png){: style="max-height: 800px; width: auto; display: block; margin: 0 auto;" }
### Configuration d’Anki

L’extraction de vocabulaire nécessite soit l’application officielle payante [AnkiMobile](https://apps.apple.com/app/ankimobile-flashcards/id373493387), soit une instance d’AnkiConnect hébergée sur un PC.
#### AnkiMobile

Dans Hoshi Reader, allez dans *Settings* → *Anki*. Appuyez sur *Fetch decks and models from Anki*. Vous serez redirigé vers AnkiMobile. AnkiMobile vous demandera l’autorisation permettant à Hoshi Reader de consulter vos paquets et types de notes ; appuyez sur *OK*.

Vous serez ensuite redirigé vers Hoshi Reader. Choisissez votre paquet Anki et votre type de note, puis remplissez les champs correspondants en bas. Vous trouverez un guide d'utilisation de Lapis [ici](https://github.com/donkuri/lapis#how-to-use-lapis).

AnkiMobile ne fournit pas de moyen pratique de vérifier les doublons dans votre collection. Vous pouvez toutefois importer une sauvegarde de votre collection ou de votre paquet afin que Hoshi Reader puisse rechercher les doublons.

Pour créer une sauvegarde, ouvrez AnkiMobile puis appuyez sur *Add/Export* → *Export Collection* en bas à gauche, ou balayez un paquet vers la droite et appuyez sur *Export*, selon la portée dans laquelle vous souhaitez rechercher les doublons.

Décochez *Include media* puis appuyez sur *Export to Share Sheet*. Vous devriez pouvoir choisir Hoshi Reader dans la liste des applications. Hoshi Reader vérifiera alors les doublons dans le paquet ou la collection de cette sauvegarde, puis ajoutera automatiquement les mots minés à la sauvegarde.

Si vous extrayez des mots depuis d’autres appareils, il est recommandé d’importer périodiquement une nouvelle sauvegarde afin de maintenir la synchronisation.

![img](img/hoshireader_ios_6.png){: .invertable-dark .bg style="max-height: 800px; width: auto; display: block; margin: 0 auto;" }
#### AnkiConnect

Si vous n’avez pas accès à AnkiMobile, vous pouvez utiliser Anki avec [AnkiConnect](https://ankiweb.net/shared/info/2055492159) depuis votre PC.

Commencez par vérifier que AnkiConnect est installé dans Anki. Dans Anki, allez dans *Tools* → *Add-ons*. Sélectionnez AnkiConnect et appuyez sur *Config* en bas à droite.

Remplacez `webBindAddress` par `0.0.0.0`. Redémarrez Anki.

![img](img/hoshireader_ios_7.png){: .invertable-light .bg style="max-height: 700px; width: auto; display: block; margin: 0 auto;" }

Vous aurez besoin de l’adresse IPv4 locale de votre PC. Sous Windows, ouvrez *Settings* → *Network & internet* → *Wi-Fi* ou *Ethernet* selon votre connexion. Sous macOS, allez dans *Settings* → *Wi-Fi* → *Details* du réseau connecté. Faites défiler jusqu’à trouver l’adresse IPv4 (il ne s’agit pas de celle du routeur ou de la passerelle).

Dans Hoshi Reader, allez dans *Settings* → *Advanced* → *AnkiConnect*. Cochez *Use AnkiConnect* et saisissez `http://localip:8765` dans le champ d’adresse.

Appuyez sur *Connect* : Hoshi Reader vous demandera l’autorisation de détecter les appareils sur les réseaux locaux. Appuyez sur *Allow*, puis appuyez à nouveau sur *Connect*. Une fenêtre du pare-feu Windows Defender peut apparaître sur votre PC et demander à autoriser Anki à communiquer sur votre réseau local. Appuyez sur *Allow access*. Si la connexion échoue, appuyez une nouvelle fois sur *Connect*. 

![img](img/hoshireader_ios_8.png){: .invertable-light .bg style="max-height: 800px; width: auto; display: block; margin: 0 auto;" }

Vous pouvez maintenant suivre les mêmes étapes pour configurer votre paquet et votre type de note dans *Settings* → *Anki*. Une sauvegarde n’est pas nécessaire avec AnkiConnect : la vérification des doublons fonctionne directement. Vous devrez laisser votre PC allumé pour ajouter des cartes.

Ajoutez une carte à Anki en appuyant sur le bouton **+** dans la fenêtre du dictionnaire. Avec AnkiMobile, cela bascule brièvement vers AnkiMobile, puis revient à Hoshi Reader.

![img](img/hoshireader_ios_9.jpg){: style="max-height: 300px; width: auto; display: block; margin: 0 auto;" }

### Audio local

Assurez-vous de disposer d’environ 13 Go d’espace pendant l’importation.

Téléchargement : [android.db](https://drive.google.com/file/d/1Fn11_nN04zM89yKFYBWVTi0Xpaf6I3qe/view)

Allez dans *Settings* → *Advanced* → *Audio*. Faites défiler jusqu’en bas et activez Local Audio. Appuyez sur *Import* et choisissez *android.db*. La base est copiée dans le stockage de l’application ; vous pouvez donc supprimer la copie dans votre dossier Téléchargements (n’appuyez pas sur le bouton de suppression dans l’application).

![img](img/hoshireader_ios_10.png){: .invertable-dark .bg style="max-height: 800px; width: auto; display: block; margin: 0 auto;" }

Hoshi Reader ajoutera automatiquement la source *Local* et lui donnera la priorité sur les sources par défaut.  

Vous avez terminé !
## Android - PopLingo (recherches OCR dans toutes les applications)

PopLingo fournit instantanément des recherches de dictionnaire par **OCR** dans toutes les applications (manga, visual novels, jeux), grâce aux dictionnaires Yomitan.

### Installation
1. Installez [**PopLingo**](https://play.google.com/store/apps/details?id=com.aktaris.chattranslator) depuis le Play Store.
2. Terminez la courte configuration initiale : elle installe automatiquement les composants nécessaires et un dictionnaire de démarrage.

### Utiliser PopLingo
1. Lancez la superposition de PopLingo (onglet flottant).
2. Ouvrez l’application souhaitée (manga, visual novel, jeu, etc.).
3. **Faites glisser l’onglet sur un mot** pour le rechercher.

### Ajouter d’autres dictionnaires (facultatif)
1. Ouvrez PopLingo → **Add Dictionaries → Import Local Dictionary**.
2. Importez vos fichiers ZIP de dictionnaires au format Yomitan (les mêmes que ceux utilisés sur ordinateur).
3. Attendez la fin de l’importation.

??? info "Conseils"
    - Un **contraste élevé** (texte sombre sur fond clair) améliore la précision.
    - Si les résultats semblent incorrects, **zoomez** légèrement et réessayez.
    - L’OCR a du mal avec les **images floues** ou les **polices très stylisées**.

## Manatan (tout-en-un pour anime, manga et romans)

Manatan est une application tout-en-un pour les anime, les manga et les romans. Elle prend en charge ordinateur, iOS et Android.

### Installation
1. Téléchargez et installez la dernière version **native Android** (`.apk`) depuis [les versions de Manatan](https://github.com/KolbyML/Manatan/releases).
2. Lancez Manatan.

### Utiliser Manatan
1. Ouvrez **Browse** dans la barre latérale, puis allez dans l’onglet **Extensions**.
2. Si nécessaire, ajoutez les dépôts d’extensions depuis `https://manatan-community.github.io/extensions/add-repo/`.
3. Appuyez sur **Install** pour les extensions de sources souhaitées.
4. Ouvrez **Sources**, choisissez un titre, puis commencez à lire ou regarder.

## Chimahon (manga, romans, OCR)

Chimahon est un lecteur Android de mangas et de romans basé sur [Mihon](https://mihon.app), avec dictionnaire, OCR sur l’appareil et création de cartes Anki.

- **Lecteur de manga** : prise en charge complète des extensions Mihon — accès à des milliers de sources de manga via les extensions communautaires.
- **Lecteur de romans** : lecteur EPUB avec recherche au toucher.
- **OCR local** : reconnaissance de texte sur appareil pour les pages de manga, sans connexion Internet.
- **.mokuro** : prise en charge des manga déjà traités par OCR.

> Pour les instructions générales (ajout d’extensions, navigation parmi les sources, gestion de la bibliothèque), consultez [Mihon Getting Started Guide](https://mihon.app/docs/guides/getting-started) — Chimahon hérite de toutes les fonctions principales de Mihon.
> Vous pouvez ajouter des sources de manga via le [dépôt d’extensions Keiyoushi](https://raw.githubusercontent.com/keiyoushi/extensions/repo/index.min.json).

### Téléchargement

Téléchargez la dernière APK depuis [GitHub Releases](https://github.com/sohilsayed/chimahon/releases). Android 8.0 ou ultérieur est requis.

### Configuration

Ouvrez *Settings* → *Dictionary* pour accéder à tous les paramètres liés aux dictionnaires et à Anki. Lapis est utilisé par défaut comme type de carte.

![img](img/chimahon1_2_3.jpg){: .invertable-dark .bg style="max-height: 800px; width: auto; display: block; margin: 0 auto;" }

### Manga local

Appuyez sur l’icône **+** dans *Browse* → *Sources* pour ajouter un dossier local d’images de manga ou des archives (par exemple `.cbz`) afin de lire hors ligne. Vous pouvez aussi sélectionner directement le fichier `.mokuro` avec vos manga.

![img](img/chimahon4.jpeg){: .invertable-dark .bg style="max-height: 800px; width: auto; display: block; margin: 0 auto;" }

### Mokuro

Les fichiers Mokuro (`.mokuro`) contiennent les données OCR prétraitées des pages de manga, permettant des recherches instantanées sans utiliser l’OCR sur appareil. Ils peuvent être utilisés de deux façons :

- **Local** : placez le fichier `.mokuro` à côté des fichiers manga :
  - Pour les archives (`.cbz`, `.zip`, `.rar`, `.cbr`, `.cb7`, `.tar`, `.cbt`) : placez `MangaName.mokuro` à côté du fichier d’archive
  - Pour les dossiers d’images : placez le fichier `.mokuro` dans le dossier manga
  Activez ensuite l’OCR dans les paramètres du lecteur.
- **Extension** : si vous utilisez l’extension Mokuro, activez simplement l’OCR dans le lecteur : aucune configuration supplémentaire n’est nécessaire.

Pour générer vos propres fichiers Mokuro, consultez le projet [mokuro](https://github.com/kha-white/mokuro).
