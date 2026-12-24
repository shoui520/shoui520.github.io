# Cartes animés en un clic - Autocards
<video style="width: 100%; height: auto;" controls>
  <source src="/img/autocards.mp4" type="video/mp4">
  Votre navigateur ne prend pas en charge la balise vidéo.
</video>

Une solution **tout-en-un** pour créer en un clic des cartes à partir de contenus sous-titrés, comme des animés (avec l’image, l’audio de la phrase et le contexte).

Aucune configuration compliquée requise. PAS DE RETOUR EN ARRIÈRE. PAS D’ENREGISTREMENT MANUEL. PAS DE COPIER-COLLER MANUEL.
Il suffit de lancer l’application, regarder, rechercher un mot et cliquer sur un bouton pour créer une carte complète.

Compatible avec les configurations Yomitan existantes. Aucun autre framework nécessaire.

## Prérequis
- Windows
- Anki ([guide de configuration rapide](mining.fr.md))
- AnkiConnect (identifiant du module : `2055492159`)
- Yomitan ([guide ici](yomichan.fr.md))
- Type de note avec les champs « Expression », « Picture », « Sentence » et « SentenceAudio ». Lapis est compatible. Retrouvez-le [ici](https://github.com/donkuri/lapis) ([guide de configuration rapide](mining.fr.md)).
- Yomitan déjà configuré pour la création de cartes (configuration minimale : `Expression` et `Sentence` ; Autocards se chargera du reste). Consultez le [guide de configuration rapide](mining.fr.md).
- Fichiers de sous-titres disponibles (par exemple des fichiers `.srt`) ; trouvez-les sur [Jimaku.cc](https://jimaku.cc/).

## Téléchargement

[➡Lien de téléchargement](https://mega.nz/file/pEMkjSrD#dOurrVzd_jN4yosZl-qlTNqcXoK3n0T3jg3OFdNbfZk)

## Configuration initiale

- Téléchargez le fichier `.zip`
- Extrayez le `.zip` et lancez l’application intégrée ![mpv_icon](img/mpv_icon.png) `mpv.exe`.
- Glissez-déposez un fichier vidéo ([avec des sous-titres synchronisés](https://github.com/shoui520/auto-sub-retimer-easy?tab=readme-ov-file#auto-sub-retimer-easy)) dans la fenêtre MPV.
- L’interface web s’ouvrira dans votre navigateur par défaut à l’adresse `http://127.0.0.1:6969/`. C’est ici que les lignes de sous-titres apparaîtront.
- Cliquez sur l’**icône en forme d’engrenage** en haut à droite, puis configurez vos paramètres :
    * **Mining Deck** : `"NOM DU PAQUET ENTRE GUILLEMETS"` — Conservez les guillemets et indiquez exactement le nom du paquet Anki. Par exemple, pour un paquet nommé *Mining Deck*, écrivez `"Mining Deck"`. Il doit s’agir du paquet dans lequel Yomitan ajoute les cartes.
    * **Sentence Field** : `Sentence` — préconfiguré pour Lapis.
    * **Expression Field** : `Expression` — préconfiguré pour Lapis.
    * **Picture Field** : `Picture` — préconfiguré pour Lapis.
    * **Sentence Audio Field** : `SentenceAudio` — préconfiguré pour Lapis.
    * **Previous Sentences** : `0` — combien de lignes de contexte précédent souhaitez-vous sur la carte ?
    * **Next Sentences** : `0` — combien de lignes de contexte suivant souhaitez-vous sur la carte ?
- Cliquez sur « Update » pour enregistrer.

La configuration initiale est terminée ! Lancez maintenant la lecture et créez vos cartes !

## Ajouter une carte

- Regardez votre vidéo avec les sous-titres. Pour extraire un mot, ouvrez [l’interface web](http://127.0.0.1:6969/), survolez-le avec Yomitan, puis cliquez sur le bouton vert « + ». C’est terminé !

L’audio de la phrase, l’image (photogramme de la vidéo) et le contexte (si vous l’avez demandé) seront automatiquement ajoutés ! Votre carte est complète !

## Conseils

- Vous préférez regarder sans sous-titres et n’extraire des mots qu’au besoin ? Appuyez sur `v` pour masquer les sous-titres, puis extrayez les mots plus tard dans l’interface web (`http://127.0.0.1:6969/`).
- Vous voulez diffuser une vidéo ? Faites Ctrl-C puis Ctrl-V sur un **lien d’épisode** hianime.to dans mpv, puis glissez-déposez votre fichier de sous-titres `.srt` dans mpv. Utilisez `z` / `Z` pour ajuster la synchronisation.
- Cela ne sert pas uniquement au japonais. Pour une autre langue, modifiez simplement les codes de langue dans `portable_config\mpv.conf`.
- MPV est difficile à utiliser ? Je comprends. Il faut [lire le manuel](https://mpv.io/manual/master/). La fonction la plus fondamentale (mettre en pause/lancer) ne passe pas par un bouton, mais par ++space++ ou un clic droit.

## Dépannage
- Les sous-titres n’apparaissent pas dans l’interface web ! — si les sous-titres sont intégrés, leur affichage peut prendre du temps, car ils doivent d’abord être extraits de la vidéo. Cette opération s’effectue en arrière-plan.
- mpv se ferme lorsque je colle un lien hianime — vérifiez que votre adresse IP n’est pas bloquée par hianime | assurez-vous que le lien est bien celui d’un **épisode** | vérifiez que Windows ne bloque pas le `yt-dlp` intégré. Consultez Smart App Control : est-il activé ? Il doit être désactivé. Faites un clic droit sur le fichier > Propriétés, puis vérifiez si « Ce fichier provient d’un autre ordinateur » (marque du Web) est indiqué ; dans ce cas, cliquez sur « Débloquer ».
- Le bouton « Update » n’apparaît pas dans le menu des paramètres d’Autocards — faites un zoom arrière !
- `[thumbfast] ERROR! cannot create mpv subprocess` — vous pouvez ignorer cette erreur. Elle est sans importance.
- L’image ou l’audio de la phrase ne sont pas ajoutés à la carte — cela peut arriver si vous consultez l’aperçu trop rapidement. Vérifiez aussi les paramètres d’intégration Yomitan-Anki et ceux d’Autocards : le nom du paquet est-il correct ?
- La phrase n’est pas capturée correctement — assurez-vous que l’« analyse tenant compte de la mise en page » est activée dans les paramètres avancés de Yomitan.

## Synchronisation des sous-titres
!!! tip "Synchronisation à la volée"
	Trop paresseux pour synchroniser les fichiers vous-même ? Vous pouvez ajuster le minutage des sous-titres directement dans mpv avec les touches `z` et `Z` (respectivement - et +).

Si vos sous-titres sont désynchronisés, voici comment synchroniser les fichiers de sous-titres avec la vidéo.

Téléchargez-le ici sur GitHub : [auto-sub-retimer-easy](https://github.com/shoui520/auto-sub-retimer-easy)

Un fork du fork du retimer de sous-titres d’Anacreon, conçu pour être aussi simple que possible à utiliser.
Il utilise le fork 9b046695 du retimer d’Anacreon pour une implémentation tout-en-un.

### Environnement prévu
- Windows
- Vidéos locales sur le disque (par exemple des animés téléchargés en `.mkv`)
- Fichiers de sous-titres japonais disponibles dans le même dossier
- Pour la méthode principale de resynchronisation (option 1), des sous-titres soft intégrés sont attendus. Les personnes disposant de fichiers raw (sans sous-titres intégrés) peuvent utiliser la synchronisation audio (option 2).

### Installation

1. Installez Python. Téléchargez-le [ici](https://apps.microsoft.com/detail/9nq7512cxl7t). Cliquez sur OUI pour l’ajouter à votre PATH.
2. Téléchargez ce projet en cliquant sur le bouton vert « **Code** », puis sur « **Download ZIP** ».
3. Dans l’explorateur de fichiers, *extrayez* le fichier `.zip` en cliquant sur « Extraire tout ».
4. Dans le dossier extrait, vous trouverez un autre dossier nommé `auto-sub-retimer-easy-master`.
5. Ce dossier contient les autres fichiers. Déplacez-le à la racine du disque `C:\` (directement dans le disque local C:) **Cette étape est importante !**
   ・Votre dossier devrait ressembler à `C:\auto-sub-retimer-easy-master`, avec `Install.reg`, `ffmpeg`, etc.
   ・PAS `C:\auto-sub-retimer-easy-master\auto-sub-retimer-easy-master` !
7. Installez le programme en *double-cliquant* sur le fichier `.reg` nommé `Install.reg`. Confirmez les fenêtres de dialogue. Cela nécessite des privilèges administrateur.

### Utilisation

1. Placez les fichiers de sous-titres (tels que ceux téléchargés depuis Jimaku.cc) dans le même dossier que les fichiers vidéo. Assurez-vous que le nombre de sous-titres corresponde au nombre d’épisodes (par exemple 24 épisodes, 24 sous-titres).
3. Dans l’Explorateur de fichiers, faites un clic droit sur le dossier contenant les vidéos et les sous-titres, puis choisissez « Afficher plus d’options » (Windows 11).
4. Passez la souris sur « Retime/Rename Subs », puis cliquez sur « RetimeSubs ».
5. Une fenêtre de terminal s’ouvre et affiche :
  [1] Retime using embedded subs. (Default)
  [2] Retime using audio.
6. Tapez le numéro souhaité (par exemple 1), puis appuyez sur Entrée. `[1]` convient à la plupart des cas*.
7. Le programme vous demande ensuite « Split Penalty ». Ignorez cette option. Appuyez simplement sur Entrée.
8. Attendez que le script fasse son travail** ; une fois terminé, la fenêtre du terminal affichera « Success! ».

*Vous pouvez rencontrer des cas particuliers où les sous-titres anglais et japonais ne contiennent pas les mêmes informations (par exemple, les sous-titres anglais traduisent les panneaux et les chansons, tandis que les sous-titres japonais contiennent les sous-titres pour sourds et malentendants concernant les sons). Dans ce cas, utilisez la synchronisation audio. Si vous utilisez des fichiers raw, vous devez de toute façon utiliser l’option `[2]`.

**Si vos vidéos contiennent des sous-titres anglais stylisés (panneaux/chansons/sous-titres haut+bas, etc.), il peut vous être demandé de choisir les « styles à conserver ». Les paramètres par défaut `(Entrée)` conviennent à la plupart des cas.

## Remerciements

Autocards a été rendu possible grâce aux logiciels open source et au travail de leurs contributeurs. Les logiciels suivants sont inclus dans le package :

* Script autonome Autocards (créé par かにふぁん. Contributeurs : shoui, Gilfar & manhhao) - GPL-3.0
* [mpv](https://github.com/mpv-player/mpv) - GPL-2.0
* [ffmpeg](https://github.com/FFmpeg/FFmpeg) - LGPL-2.1
* [thumbfast](https://github.com/po5/thumbfast) - MPL-2.0
* [uosc](https://github.com/tomasklaen/uosc) - LGPL-2.1
* [Microsoft, curl.exe](https://curl.se/windows/microsoft.html) - MIT
* [yt-dlp](https://github.com/yt-dlp/yt-dlp) - Unlicense
* [yt-dlp-hianime](https://github.com/pratikpatel8982/yt-dlp-hianime) - Unlicense
* [Package Python autonome](https://www.python.org/downloads/release/python-31311/) - PSF-2.0

En téléchargeant le package Autocards, vous acceptez les accords de licence ci-dessus.
