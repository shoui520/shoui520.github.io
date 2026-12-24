# Guide des visual novels 

### Que sont les visual novels ?

Les visual novels (souvent abrégés en **VN**) peuvent être décrits comme un mélange de roman et de jeu : ils proposent une histoire principalement textuelle et très peu d’interactions de la part du joueur. La plupart des VN utilisent des visuels inspirés des anime et sont généralement accompagnés de doublages, de musiques d’ambiance et d’effets sonores. Pendant le jeu, plusieurs choix peuvent être proposés au joueur ; ils affectent le déroulement de l’histoire. Ainsi, une seconde partie avec d’autres choix peut donner une intrigue entièrement différente.

![Image](img/vn1.jpg)

### Pourquoi les visual novels ?
Lire en japonais est extrêmement important, mais tout le monde n’aime pas lire des livres : vous pouvez vous fatiguer après un certain temps avec un roman classique sans illustration, alors que vous pourriez lire des VN pendant des heures sans éprouver cette fatigue. Les VN mêlent prose littéraire et japonais conversationnel : ils sont donc parfaits pour l’immersion par la lecture.
Pour celles et ceux qui n’apprécient probablement pas la lecture et trouvent même les mangas ennuyeux, les VN pourraient être la solution idéale.
![Image](img/vn2.jpg)

### Jouer à des visual novels pour apprendre le japonais

Ce guide explique comment jouer à des visual novels en japonais et apprendre la langue avec eux. Il suppose que vous avez déjà configuré et fait fonctionner un visual novel japonais ; sinon, consultez [Configuration des VN sur toutes les plateformes](vn-setup.fr.md).

??? question "Insertion depuis le presse-papiers"
	Google Chrome a supprimé la prise en charge des extensions Manifest V2. Cela signifie que des extensions comme Clipboard Inserter et uBlock Origin ne fonctionnent plus.  
	Les utilisateurs qui souhaitent continuer à utiliser ces navigateurs doivent donc utiliser des WebSockets.   
	Si vous utilisez un navigateur prenant en charge les extensions Manifest V2, comme Microsoft Edge, Brave ou Firefox, vous pouvez continuer à utiliser Clipboard Inserter.   

Prérequis :

[(TÉLÉCHARGER) Textractor](https://github.com/Chenx221/Textractor/releases/download/dev/Textractor_260320.zip)  
[(TÉLÉCHARGER) Extension WebSocket pour Textractor](https://github.com/kuroahna/textractor_websocket/releases/tag/0.2.0)   
[(GUIDE) Yomitan](yomichan.fr.md)  
[(PAGE WEB) Texthooker UI](https://renji-xd.github.io/texthooker-ui/)    

**Étape 1 : lancer Textractor**  

- Extrayez d’abord le fichier `.zip` de Textractor.  
- Ensuite, cliquez sur le fichier `Textractor.exe` dans le dossier `x86` pour lancer Textractor.  
(La version `x64` est destinée aux VN 64 bits, qui sont *peu fréquents*. La plupart des VN utilisent la version **x86**.)

**Étape 2 : supprimer les mauvaises extensions de Textractor**  

- Cliquez sur le bouton « Extensions » dans la barre latérale gauche.  
- Supprimez les extensions suivantes en faisant un clic droit dessus puis en choisissant « Remove extension » :  
	- Google Translate  
	- Extra Window  
	- Extra Newlines  
	- Copy to Clipboard

**Étape 3 : ajouter l’extension WebSocket**  

- Téléchargez l’extension WebSocket correspondant à votre version de Textractor (`textractor_websocket_x86.zip`).
- Extrayez le fichier `.zip` pour obtenir le fichier `.dll` (`textractor_websocket_x86.dll`).  
- Copiez ce fichier dans le dossier Textractor (`Textractor_<version>\Textractor\x86\`).  
- Dans Textractor, ouvrez le menu Extensions (« Extensions » dans la barre latérale gauche), puis faites un clic droit et choisissez « Add Extension ».  
- Dans la fenêtre de sélection, assurez-vous que « Libraries (.dll) » est sélectionné dans le menu déroulant en **bas à droite**, et non « Extensions (.xdll) ».  
- Choisissez le fichier `textractor_websocket_x86.dll`.   
- Autorisez la connexion dans le pare-feu Windows si demandé.    

**Étape 4 : hooker le visual novel**  

- Ouvrez le visual novel et lancez le jeu (quittez le menu principal pour entrer dans le jeu).  
- Ouvrez Textractor, puis cliquez sur « Attach to game ». Si vous ne voyez pas votre jeu, relancez Textractor en tant qu’administrateur.  
- Une fois le jeu hooké, faites avancer le texte du visual novel (cliquez jusqu’à obtenir environ 2 à 3 lignes après le hooking).  
- **Trouvez le bon hook.** Dans Textractor, choisissez une option dans la liste déroulante en haut, puis utilisez les touches ++down++ / ++up++ pour trouver le hook correspondant au texte du jeu.

**Étape 5 : page Texthooker UI**   

!!! failure "Navigateur Brave"
	Désactivez Brave Shields pour cette page, car il bloque la connexion WebSocket locale pour une raison inconnue.  

- Accédez à [Texthooker UI de Renji-XD](https://renji-xd.github.io/texthooker-ui/).  
- Cliquez sur le bouton start ▶️ en haut à droite. **← IMPORTANT !!**  
- Avec le hook approprié choisi dans Textractor, avancez le texte dans le VN.
- Le texte devrait apparaître dans Texthooker UI.
- Avec Yomitan installé, maintenez ++shift++ pour rechercher un mot.  

### Besoin d’un mode d’emploi ?
Si vous n’avez pas l’habitude des visual novels ou des jeux dans lesquels les choix déterminent le destin de l’histoire, vous pouvez utiliser un guide de solution. Après tout, mieux vaut éviter une mauvaise fin.  
Vous trouverez des solutions en recherchant « [nom du VN] 攻略 », par exemple « Angel Beats! -1st Beat- 攻略 ».  

Si vous choisissez de ne pas utiliser de guide de solution, il est prudent de créer une sauvegarde à chaque fois que vous devez faire un choix. Les VN proposent souvent plus de 99 emplacements de sauvegarde, car ils supposent que vous les utiliserez à chaque point de décision.  

### Vous ne savez pas quoi jouer ?

Consultez les listes de visual novels ci-dessous :

[Liste de jamal](https://anacreondjt.gitlab.io/vn-chart/)  
[Cette fameuse liste](https://docs.google.com/document/u/1/d/1KnyyDt7jimEz-dgeMSKymRaT2r3QKBPm9AzqZ6oUWAs/pub)  
[Liste de Dinuz](dinuzlist.fr.md)  
[Liste de Chronopolize](https://docs.google.com/spreadsheets/d/18vCgQHhBNBeRJdcTcyUi2Atq-nAapQW--33qrwl5Yfw)  
[Les meilleurs visual novels jamais réalisés (selon les classements VNDB)](https://vndb.org/v?f=022gja3gja&s=34w)  

Bonne lecture !

Pensez à rejoindre notre **VN Club** sur [Discord](https://discord.gg/nhqjydaR8j) !

### Bonus : utiliser Textractor avec les visual novels PPSSPP
Pour hooker les visual novels PPSSPP, utilisez la version x86 (32 bits) de PPSSPP ainsi que la version x86 de Textractor.  
 
1. Lancez PPSSPP (32 bits).  
2. Lancez le visual novel.  
3. Attachez Textractor (x86) à PPSSPP (32 bits).  
4. Faites avancer le texte dans le VN (bouton O).  
5. Avec la fonction « Search for hooks », choisissez « search for specific text ».  
6. Recherchez le texte exact affiché dans le VN sous PPSSPP. Il doit être **exactement identique**.  
7. La recherche du hook prendra un certain temps ; votre émulateur peut ralentir pendant cette étape.  
8. Si Textractor le demande (surveillez la console), faites avancer rapidement le texte (bouton O) dans le VN PPSSPP.  
9. Le hook sera alors trouvé.  
10. Faites encore avancer le texte (bouton O).  
11. Parcourez les hooks pour voir lequel contient le texte nouvellement avancé.   
12. C’est terminé ! :tada: Vous pouvez enregistrer le hook pour simplifier le processus ultérieurement.  

Preuve que le text hooking fonctionne avec PPSSPP :  
  
![Image](img/vnpsp2.jpg)  
