# Saisie du japonais

Aujourd’hui, les ordinateurs et les téléphones prennent tous en charge la saisie des caractères japonais. Le système permettant d’entrer du japonais sur un ordinateur est souvent appelé *IME* (Input Method Editor, éditeur de méthode de saisie).  

## Windows

Sous Windows, vous pouvez activer l’IME japonais en ajoutant le *japonais* à la liste des langues de Windows. 

### Installation de l’IME
=== "Windows 11"

	Sous Windows 11, vous pouvez ajouter l’IME depuis :  

	- *Paramètres* → *Heure et langue* → *Langue et région*.  
	- Ensuite, pour ajouter le japonais, cliquez sur *Ajouter une langue*, recherchez **Japanese** puis cliquez sur *Suivant*.  

=== "Windows 10"

	Sous Windows 10, vous pouvez ajouter l’IME depuis :

	- *Paramètres* → *Heure et langue* → *Langue* (dans la barre latérale gauche).  
	- Ensuite, pour ajouter le japonais, sous *Langues préférées*, cliquez sur *Ajouter une langue*, recherchez **Japanese**, puis cliquez sur *Suivant*.  

Les paramètres par défaut installent des fonctionnalités facultatives telles que le pack linguistique, la reconnaissance vocale et la prise en charge de l’écriture manuscrite, ainsi que les fonctionnalités nécessaires comme la saisie de base (l’IME). Toutefois, aucune des cases facultatives n’est nécessaire si vous souhaitez uniquement utiliser l’IME. 

### Utilisation de l’IME

Après avoir installé l’IME, vous pouvez l’utiliser en sélectionnant la disposition de clavier « Japonais ».  

Vous pouvez le faire :

- en cliquant sur « ENG » en bas à droite de la barre des tâches, puis en choisissant « Japonais (Microsoft IME) » ;
- avec le raccourci clavier ++win++++space++ pour parcourir les dispositions de clavier.

Pour commencer à utiliser l’IME, cliquez d’abord dans une zone de texte, par exemple la zone de recherche Windows, la barre d’adresse du navigateur ou une fenêtre du Bloc-notes. 

#### Modes de saisie  
La disposition de clavier japonais possède plusieurs modes de saisie, mais vous n’en utiliserez probablement que deux. Voici ces deux modes :  

<h4> Alphanumérique demi-chasse (saisie directe) et hiragana (saisie romaji) </h4>
Il s’agit respectivement des icônes « A » et « あ ». Un indicateur dans la barre des tâches vous indique le mode actif.  
Le mode Saisie directe permet d’inscrire les lettres exactement comme elles apparaissent sur votre clavier, comme avec un clavier anglais.  
Le mode Hiragana active l’éditeur de méthode de saisie (IME) pendant la frappe et tente d’interpréter votre saisie en japonais. 

Vous pouvez passer de l’un à l’autre :

- en cliquant sur l’icône A ou あ dans la barre des tâches ;  
- avec le raccourci clavier ++alt++++grave++. (Remarque : ++grave++ est la touche à gauche de ++1++. )  

Windows mémorise le mode de saisie utilisé, **application par application**. Ce n’est pas un paramètre global.   
Le mode par défaut est la saisie directe (icône *A*) : vous utiliserez donc probablement ++alt++++grave++ chaque fois que vous voudrez saisir du japonais.  
??? info "Un défaut de comportement notoire de l’IME"
	![ime in top left corner](img/ime1.png){: .invertable-light }
	La plupart des applications modernes ignorent l’IME tant qu’une zone de texte n’est pas active, mais certains anciens logiciels Windows (comme Gestion de l’ordinateur) et applications Java (comme Minecraft) peuvent activer l’IME en mode « あ », même lorsqu’aucune zone de texte n’est active.  
	L’IME apparaît alors dans le coin supérieur gauche de l’écran, comme sur l’image ci-dessus. Pour essayer, ouvrez Gestion de l’ordinateur, activez le mode あ avec ++alt++++grave++, puis commencez à taper.  
	Pour cette raison, il est prudent de rester en mode *A*, ou d’utiliser ++win++++space++ pour revenir au clavier anglais si cela vous gêne.  

En mode あ, vous pouvez maintenant essayer de saisir quelques mots :  

- こんにちは (tapez : `konnnitiha` puis appuyez sur ++enter++ pour valider la modification)
- 案内 (tapez : `annnai`, appuyez sur ++space++ pour sélectionner le candidat de conversion 案内, puis appuyez sur ++enter++ pour valider)
- 私は日本語を勉強しています (tapez : `watasihanihonngowobennkyousiteimasu`, utilisez ++tab++ pour choisir le candidat de saisie semi-automatique, ++space++ pour parcourir les conversions, puis appuyez sur ++enter++)
- コレハカタカナニュウリョクテストデス (tapez : `korehakatakananyuuryokutesutodesu`, utilisez ++f7++ pour convertir toute la saisie en katakana, puis appuyez sur ++enter++)
- 記号も入力できます←→ (tapez : `kigoumonyuuryokudekimasu`, utilisez ++tab++ pour terminer automatiquement la conversion, puis appuyez sur ++enter++ pour valider cette modification ; tapez ensuite `hidari`, utilisez ++space++ pour trouver la flèche gauche dans les candidats, appuyez sur ++enter++ ; tapez `migi`, utilisez ++space++ pour trouver la flèche droite, puis appuyez une dernière fois sur ++enter++)
- かきくけこabc (tapez : `kakikukeko`, puis, tout en maintenant ++shift++, saisissez `abc`, puis appuyez sur ++enter++. Maintenir ++shift++ pendant la saisie permet de basculer rapidement en saisie directe pour la modification en cours.)
- `１２３123` (tapez : `123`, appuyez sur ++shift++++caps-lock++ pour basculer temporairement en saisie directe, puis saisissez `123`. Terminez en appuyant sur ++enter++)
- `ＡＢＣ` (maintenez ++shift++, tapez `abc`, puis appuyez sur ++enter++)

**Qu’est-ce qu’une « modification » ?** En bref, l’IME doit « modifier » le texte que vous avez tapé afin qu’il s’affiche sous la forme prévue. Le texte actuellement « modifié » par l’IME est souligné. Une mémoire de saisie trop chargée complique les choses : il est généralement recommandé de « terminer » ou « valider » les modifications avec ++enter++ dès que vous obtenez la forme souhaitée.  

Vous avez peut-être remarqué que j’utilise `ti` pour saisir ち. Il s’agit de la romanisation Kunrei-shiki. Je procède ainsi parce que cela est plus rapide que de taper `chi`. Kunrei-shiki n’est pas obligatoire pour utiliser l’IME : vous pouvez aussi utiliser le romaji Hepburn, qui fonctionnera, à l’exception de は/わ (qui doivent toujours être saisis respectivement `ha` et `wa`). (Essayez : `chikurin`, `an'nai`, `on'na`)  

Vous avez également peut-être remarqué les grands chiffres et lettres inhabituels que l’IME peut saisir. Il s’agit de caractères pleine chasse. Comme leur nom l’indique, ils sont larges et conçus pour occuper la largeur des caractères japonais, eux-mêmes plus larges que les caractères latins. Cela permet une apparence harmonieuse conforme aux standards japonais. Exemple : `あいうえおＡＢＣＤＥＦABCDEF`  
Les caractères pleine chasse ne peuvent être saisis qu’en mode あ. Maintenez ++shift++ puis tapez avant une modification, ou appuyez sur ++f9++ pendant une modification.  

N’hésitez pas à expérimenter vous-même avec l’IME dans Copilot ou le Bloc-notes !  

<h2> Antisèche Microsoft IME </h2>

Voici une antisèche de base pour Microsoft IME sur un clavier non JIS :  

Terminer et valider la modification : ++enter++  
Abandonner la modification en cours : ++esc++  
Convertir, ou appuyer à nouveau pour choisir un autre candidat : ++space++  
Compléter automatiquement, ou parcourir les candidats : ++tab++  
Naviguer parmi les candidats : ++arrow-up++ et ++arrow-down++, ou les touches numériques pour une sélection rapide  
Basculer entre hiragana et saisie directe : ++alt++++grave++  
Convertir en hiragana : ++f6++  
Convertir en katakana : ++f7++  
Convertir en katakana demi-chasse : ++f8++  
Convertir en romaji pleine chasse : ++f9++  
Convertir en romaji : ++f10++  
Répéter la conversion : ++win++++slash++  
Annuler la dernière modification : ++ctrl++++z++  
Revenir au hiragana (sans effet après validation) : ++ctrl++++backspace++  
Rechercher le candidat avec Bing : ++ctrl++++b++  
Saisir le symbole yen : tapez `えん` et trouvez `¥` parmi les candidats de conversion.  
Saisir n’importe quel symbole : tapez sa lecture japonaise et trouvez-le parmi les candidats. Par exemple, `らむだ` peut donner le symbole grec `λ`, `ぽんど` le symbole livre britannique `£`, `みぎ` peut donner `→`, etc.  

Par défaut, l’IME japonais utilise la disposition américaine du clavier anglais (++shift++++num2++ = `@`).  
La seule autre option officiellement prise en charge est la disposition JIS, que vous pouvez sélectionner en modifiant la disposition matérielle du clavier utilisée par l’IME et en choisissant *Clavier japonais (106/109 touches)*, puis en redémarrant votre PC. Vous ne devriez pas le faire si vous ne possédez pas de clavier JIS physique avec les touches 無変換, etc.  
