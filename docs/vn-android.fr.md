# Visual novels sur Android

## Google Play Store

Des visual novels Android natifs existent, mais la plupart sont des jeux gacha opportunistes de mauvaise qualité. Quelques ports Android de visual novels Windows peuvent être achetés sur le Play Store japonais ou… _clin d’œil_ par « d’autres moyens ». Vous pouvez basculer vers le Play Store japonais en utilisant un VPN japonais, puis en effaçant les données et le cache du Play Store.

## Émulation PSP

L’une des meilleures options pour émuler les jeux PSP est l’émulateur [PPSSPP](https://play.google.com/store/apps/details?id=org.ppsspp.ppsspp).

![Image](img/vnpsp1.jpg)

## Émulation PS Vita

Avec les progrès technologiques, une tâche autrefois presque totalement impossible est devenue courante. C’est probablement la meilleure façon de présenter [Vita3K](https://github.com/Vita3K/Vita3K-Android/releases/) sur téléphones Android. Avec ce logiciel, il est possible d’émuler de nombreux meilleurs jeux japonais disponibles sur la meilleure console portable qu’un étudiant japonais puisse souhaiter. Plusieurs visual novels ont reçu des ports officiels ou non officiels sur Vita, tous de très bonne qualité !

Comme prévu, cet émulateur est assez exigeant. La plupart des smartphones milieu de gamme et haut de gamme des 5 ou 6 dernières années peuvent faire tourner la plupart des VN ; autrement dit, certaines exigences minimales doivent être respectées avant de télécharger l’émulateur. Je liste ici toutes les exigences importantes pour exécuter des VN, sachant que les jeux commerciaux non-VN sont plus lourds et demandent davantage à votre téléphone. N’espérez donc pas faire tourner grand-chose d’autre que des VN avec les spécifications indiquées.

Prérequis :

- Au moins 4 Go de RAM
- Processeur 64 bits
- EGL 3.2
- Performances comparables au Snapdragon 732G

Toutes les informations nécessaires à la configuration de Vita3K sont disponibles sur son [site officiel](https://vita3k.org/quickstart.html), avec les liens vers les fichiers nécessaires. C’est très simple et il faut moins de dix minutes pour mettre l’émulateur en route.

## Émulation Nintendo Switch

L’émulation Nintendo Switch est également disponible sur Android grâce à Yuzu. Grâce au travail acharné des développeurs de Yuzu, nous pouvons aujourd’hui exécuter la plupart des jeux Switch sur les téléphones Android. Mieux encore, combinée à certains pilotes personnalisés, cette émulation ne présente quasiment aucun problème graphique.

Comme Nintendo a retiré le dépôt Yuzu original, deux options existent pour télécharger l’émulateur. La première consiste à obtenir la dernière version disponible dans les [archives](https://web.archive.org/web/20240304142742/https://github.com/yuzu-emu/yuzu-android/releases/tag/android-278). La seconde consiste à télécharger [Suyu](https://git.suyu.dev/suyu/suyu/releases), un fork (dont le développement a disparu) de Yuzu avec quelques améliorations mineures.

Si Vita3K était déjà exigeant, Yuzu est encore plus gourmand et nécessite un appareil plus récent. Heureusement, la plupart des VN disponibles sur Switch sont extrêmement simples et faciles à émuler en raison de leur nature proche de diapositives PowerPoint.

Prérequis :

- Au moins 6 Go de RAM\*
- Processeur 64 bits
- Android 11+
- Performances comparables au Snapdragon 865\*

!!! warning "Fuites de mémoire"
    J’ai fixé 6 Go de RAM comme exigence minimale pour l’émulateur, mais je recommande de le fermer toutes les 50 à 60 minutes, puis de redémarrer le téléphone. Sinon, il risque de planter à cause du manque de RAM provoqué par les fuites de mémoire de Yuzu. Même si la plupart des VN fonctionnent avec 6 Go, certains jeux peuvent nécessiter davantage de RAM.

!!! info "SoC minimum requis"
    Même si le Snapdragon 865 est officiellement recommandé, il peut rencontrer des difficultés avec certains jeux exigeants. Néanmoins, ce SoC fonctionne bien avec tous les VN que j’ai testés. J’ai aussi essayé un Snapdragon 732G, mais plusieurs VN accusaient des ralentissements. À mon avis, un SoC plus puissant que le Snapdragon 732G devrait permettre de faire tourner la plupart des VN sur cet émulateur.

Toutes les informations de configuration sont disponibles [ici](https://yuzu-mirror.github.io/entry/yuzu-android/) et [ici](https://www.youtube.com/watch?v=RxBGJdafY6k). L’installation est simple et contient des liens vers toutes les ressources nécessaires. Vous y trouverez même une brève explication des pilotes personnalisés mentionnés précédemment. Vous pouvez maintenant lire vos VN sur téléphone !

## Émulation Windows… ou quelque chose d’approchant

Il est temps de parler de mes chouchous ! Il faut préciser que, bien que je les appelle « émulateurs Windows », ils sont plus proches d’émulateurs Wine. Ceci dit, passons aux choses importantes. Pour l'instant, nous disposons de trois émulateurs chargés d’exécuter des programmes Windows sur Android : ExaGear, Winlator et Mobox. Voici leur présentation.

### ExaGear

!!! warning "N’utilisez ExaGear qu’en cas de besoin !"
    Utilisez ExaGear uniquement si votre téléphone ne peut pas exécuter les autres émulateurs de cette page, ou si vous souhaitez tester un programme qui ne fonctionne pas avec les autres émulateurs Windows.

ExaGear était un projet payant dont l’objectif principal était d’exécuter des programmes Windows 32 bits sous Android. Comme mentionné précédemment, même si je les appelle « émulateurs Windows », ce ne sont en réalité que des émulateurs Wine.

Cela dit, ExaGear est le plus lent et celui qui bénéficie du moins de compatibilité. Comme indiqué, il ne fonctionne qu’avec les programmes 32 bits : aucun visual novel 64 bits ne pourra donc tourner dessus. De plus, son fonctionnement correct dépend beaucoup du VN. Je recommande également un téléphone correct ; toutefois, comparé à Yuzu et Vita3K, un appareil aux performances équivalentes ou supérieures à un Snapdragon 845 devrait suffire. Même avec un très bon appareil, votre VN peut légèrement ralentir ou mettre dix minutes à s’ouvrir : tout dépend du jeu. Testez chaque jeu.

Fichiers d’installation :

- [ExaGear APK + OBB](https://mega.nz/file/ZcMnXIQA#_uhqRyS0-YeTmMQzgKOCGLa5x0wARQoEMzYEqvCmX6c)
- [Fichiers ExaGear de base](https://mega.nz/file/VQ1RySQD#TwVTuEJB-woteCXr2ul-VfcHgQJgNwRPwDHkhzeyW9I)

Tutoriel détaillé pour cette configuration :

1. Après avoir téléchargé et extrait l’APK + l’OBB ExaGear, déplacez le dossier `com.eltechs.ee` dans le dossier `OBB`, situé sous le dossier Android de votre téléphone : `0/android/obb`.
2. Installez l’APK ExaGear inclus dans les fichiers extraits.
3. Ouvrez l’application, balayez vers la droite et allez dans l’onglet `Manage Containers`. Balayez vers la gauche puis appuyez sur « + » en haut à droite.
4. Après la création du conteneur, cliquez sur les trois points à côté, puis sur `Properties`. Changez la profondeur de couleur en `32bit`, définissez les paramètres régionaux sur `Japanese` et décochez toutes les options en dessous.
5. Revenez à la page du conteneur, cliquez à nouveau sur les trois points et choisissez `Run Explorer`. Son démarrage peut prendre un certain temps.
6. Une fois ouvert, dans la fenêtre de fichiers et sous `Computer`, naviguez vers le dossier contenant les fichiers ExaGear de base téléchargés précédemment.
7. Double-cliquez sur `K-Lite...`. Choisissez `Advanced` au lieu de `Normal`.
8. Cliquez sur `Next`, puis, sous `Preferred audio player`, choisissez `Media Player Classic...`.
9. Continuez à cliquer sur `Next` jusqu’à atteindre `Additional Tasks and Options`. Décochez les quatre cases du champ `System tray icons`.
10. Cliquez sur `Next` jusqu’à la fin de l’installation.
11. Installez tous les fichiers du dossier `Visual-C...`.
12. Revenez au dossier des fichiers ExaGear de base et lancez `MPSetupXP.exe`.
13. Cliquez sur `Next` jusqu’à la fin de l’installation. La première tentative échoue généralement. Si c’est votre cas, relancez `MPSetupXP.exe` jusqu’à la réussite.
14. Vous pouvez maintenant lancer votre jeu !

!!! info "Besoin d’aide supplémentaire ?"
    Cette procédure m’a demandé beaucoup de tests. En cas d’erreur, mentionnez-moi (@elderruna) sur le Discord de TMW pour trouver une solution.

Installez le jeu comme sur PC. Je recommande les VN 32 bits ne nécessitant pas d’installation, pour lesquels il suffit d’ouvrir l’exécutable. Tous les VN ne fonctionnent pas : il faut tester ou consulter les forums, notamment Reddit, où les utilisateurs discutent de la compatibilité avec ExaGear.

### Winlator

C’EST LE GOAT ! LE GOAT !!!

Plus sérieusement, Winlator est probablement, avec Mobox, le meilleur émulateur Windows sur Android. Contrairement à ExaGear, il fonctionne réellement avec les programmes 64 bits. Une recherche en ligne permettra de trouver des vidéos de personnes jouant à toutes sortes de jeux avec.

Malheureusement, la qualité a un prix : les performances. Vous avez besoin d’un bon téléphone pour profiter au mieux de Winlator. Je recommande un Snapdragon 855 ou supérieur, même si un appareil au-dessus du Snapdragon 732G devrait suffire pour la plupart des VN.

!!! info "Problèmes avec les nouveaux émulateurs"
    Winlator étant relativement récent, il peut être capricieux. Vous devrez tester chaque VN et ajuster les paramètres de l’émulateur. L’avantage est que la communauté est active : en cas de problème, vous pouvez lui demander de l’aide.

Fichiers d’installation « du GOAT » :

- [APK Winlator](https://github.com/brunodev85/winlator/releases)
- [Polices japonaises](https://mega.nz/file/Ew4kgbLZ#50_ZK6tLdcv5AlWs9c00LOGoql_bA6HAbHDqTt1y0Rc)

Tutoriel détaillé pour configurer « the GOAT » :

<ol>
  <li>Téléchargez et extrayez les polices japonaises depuis <code>MSFonts.zip</code>, elles seront nécessaires plus tard.</li>
  <li>Téléchargez l’APK ci-dessus, installez-le et ouvrez l’application avec une connexion Internet. Les données nécessaires au fonctionnement seront téléchargées.</li>
  <li>Après l’installation, balayez vers la droite ou cliquez sur le bouton à trois lignes en haut à gauche, allez dans <code>Containers</code>, puis appuyez sur « + » pour créer un conteneur.</li>
  <li>Paramètres du conteneur :
    <ul>
      <li><code>Name</code> → vous pouvez choisir n’importe quel nom.</li>
      <li><code>Screen Size</code> → choisissez <code>800x600</code> uniquement si votre téléphone est faible. Vous perdrez la compatibilité avec de nombreux VN ne prenant pas cette résolution en charge. Pour privilégier la compatibilité, utilisez <code>1280x720</code> si votre téléphone peut la gérer.</li>
      <li><code>Graphics Driver</code> → choisissez <code>Turnip</code> pour un SoC Snapdragon, sinon <code>VirGL</code>.</li>
      <li><code>DX Wrapper</code> → choisissez <code>DXVK</code> pour Snapdragon, sinon <code>WineD3D</code>. Avec <code>DXVK</code>, une icône d’engrenage apparaît à côté du paramètre : elle ouvre un menu permettant de choisir le nombre d’images par seconde, la version du pilote et la quantité de RAM allouée. Pour un VN, 2 Go (2048 Mo) suffisent généralement. Si le VN ne fonctionne pas, augmentez la RAM et réessayez.</li>
      <li><code>Audio Driver</code> → <code>PulseAudio</code></li>
      <li>Activez toutes les cases CPU (0, 1, 2, 3...).</li>
      <li>Dans l’onglet <code>Wine Configuration</code>, choisissez un GPU et allouez sa mémoire. Selon votre choix, le conteneur peut planter. Testez d’abord le GPU par défaut <code>GT 9800GT</code>. S’il ne fonctionne pas, créez un autre conteneur avec un autre GPU jusqu’à obtenir une configuration valide.</li>
      <li>Dans l’onglet <code>Wine Configuration</code>, faites glisser le curseur vers la gauche jusqu’à voir <code>ENVIRONMENT VARIABLES</code>. Cliquez sur <code>Add</code>. Dans <code>Name</code>, saisissez <code>LC_ALL</code>, et dans <code>Value</code>, <code>ja_JP.UTF-8</code>. Cliquez sur <code>OK</code>.</li>
      <li>Faites glisser le curseur vers la gauche jusqu’à voir l’onglet <code>Advanced</code>, puis définissez <code>Box86</code> et <code>Box64</code> sur <code>Compatibility</code>.</li>
    </ul>
  </li>
  <li>Cliquez sur le bouton de validation pour enregistrer les paramètres du conteneur.</li>
  <li>Dans le menu <code>Containers</code>, cliquez sur les trois points du nouveau conteneur, puis sur <code>Run</code>.</li>
  <li>Dans l’explorateur de fichiers qui s’ouvre, allez sur le lecteur <code>D:</code> et trouvez le dossier contenant les polices extraites.</li>
  <li>Copiez-collez <code>msgothic.ttc</code> et <code>msmincho.ttc</code> dans <code>C:\windows\Fonts</code>.</li>
  <li>Vous pouvez maintenant lancer votre jeu !</li>
</ol>

## Kirikiroid2

Tous les jeux utilisant le moteur Kirikiri2 (par exemple les fichiers `.xp3`) peuvent être chargés et exécutés nativement, sans virtualisation, sous Android.

L’installation est très simple : j’ai réussi en quelques minutes.

Vous aurez besoin :

- [APK Kirikiroid2](https://github.com/enaix/Kirikiroid2-debloated)
- Visual novel compatible avec le moteur Kirikiri2 (cherchez les fichiers `.xp3`)
- [Patch Kirikiroid2 pour _VOTRE_ VN](https://zeas2.github.io/Kirikiroid2_patch/patch/)

Suivez ces étapes :

1. Installez l’APK de Kirikiroid2. Vous devrez peut-être autoriser « l’installation d’applications inconnues » pour cette source.
2. Sur votre ordinateur, copiez les fichiers du patch dans le même dossier que les fichiers du jeu.
3. Transférez tous ces fichiers sur votre téléphone.
4. Lancez Kirikiroid2, naviguez jusqu’au dossier et sélectionnez le `.exe` du VN, exactement comme sur PC.

## ONScripter

Tous les jeux utilisant le moteur NScripter (par exemple ceux contenant un fichier `nscript.dat`) peuvent être chargés et exécutés nativement, sans virtualisation, sous Android.

À venir

<h3>Vous avez trouvé cela utile ? Pensez à me soutenir sur Patreon !</h3>

[:fontawesome-brands-patreon: Me soutenir sur Patreon](https://www.patreon.com/shoui){: .md-button }
