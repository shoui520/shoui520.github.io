# Tutoriel d’installation de Yomitan

## Qu’est-ce que Yomitan ?
Yomitan est une extension de navigateur qui permet de rechercher facilement sur les pages web les mots japonais avec leur signification et leur lecture.  

## Pour commencer 
Yomitan est disponible pour les navigateurs basés sur Chromium et Firefox. Vous trouverez les versions correspondantes ci-dessous.  
[Chrome Web Store](https://chromewebstore.google.com/detail/yomitan/likgccmbimhjbgkjambclfkhldnlhbnn)  
[Extensions Microsoft Edge](https://microsoftedge.microsoft.com/addons/detail/yomitan-popup-dictionary/idelnfbbmikgfiejhgmddlbkfgiifnnn)  
[Modules Firefox](https://addons.mozilla.org/en-GB/firefox/addon/yomitan/)  
Après l’installation, une nouvelle page s’ouvre : fermez-la pour l'instant afin d’éviter toute confusion.  

## Acquérir des dictionnaires
Lors de la première installation de Yomitan, vous devez y charger des dictionnaires pour pouvoir l’utiliser.  
Ces fichiers portent l’extension `.zip` et **ne doivent pas être extraits par l’utilisateur**.

Vous trouverez ci-dessous ma collection de dictionnaires Yomitan. Elle contient tout ce dont vous avez besoin, ou dont vous n’avez probablement pas besoin. :slight_smile:  
→→→→[Collection de dictionnaires Yomitan de Shoui](https://learnjapanese.link/dictionaries)←←←←　　    

Les dictionnaires sont répartis dans leurs dossiers respectifs.  
Je recommande d’installer les dictionnaires suivants :  
	- `Bilingual/[Bilingual] JMdict (Recommended).zip`  
	- `Bilingual/[Bilingual] 新和英.zip`  
	- `Kanji/[Kanji] KANJIDIC (English).zip`  
	- `Grammar/Dictionary of Japanese Grammar.zip`  
	- `Pitch Accent/アクセント辞典v2 (Recommended).zip`

## Installation des dictionnaires et utilisation de base
  
1. Cliquez sur l’icône ![yomitan-icon](img/yomitan-icon.png) dans la barre d’outils du navigateur.  
2. Cliquez sur l’icône ![cog](img/yomitan-cog.png){: .invertable-light } pour accéder aux paramètres.
3. Dans la barre latérale gauche, cliquez sur « Dictionaries », puis sur « Configure installed and enabled dictionaries… »  
4. Cliquez sur le bouton « Import » en bas.  
5. Sélectionnez les dictionnaires à importer. Importez uniquement les suivants : 
	- `Bilingual/[Bilingual] JMdict (Recommended).zip`  
	- `Bilingual/[Bilingual] 新和英.zip`  
	- `Kanji/[Kanji] KANJIDIC (English).zip`  
	- `Grammar/[Grammar] Dictionary of Japanese Grammar 日本語文法辞典 (Recommended).zip` 
	- `Pitch Accent/アクセント辞典v2 (Recommended).zip`

6. Attendez que les dictionnaires soient importés. Cette opération peut prendre du temps.
7. Une fois terminée, testez Yomitan en maintenant la touche ++shift++ puis en passant la souris sur du texte japonais. Exemple : 日本語. Une fenêtre contextuelle affichera les définitions, séparées par dictionnaire.  

![Yomichan Demo](img/yomidemo1.png){: .invertable-light .bg }

Cliquez n’importe où à l’extérieur de la fenêtre ou appuyez sur ++esc++ pour la fermer.
Cliquez sur un kanji individuel dans le mot-repère pour afficher les informations sur ce kanji (fonction uniquement disponible avec KANJIDIC installé).

Vous pouvez cliquer sur le bouton ![audio](img/yomichan-audio.png){: .invertable-light } pour écouter la prononciation du mot par un locuteur natif.

Dans la barre d’extensions du navigateur, cliquez sur le logo Yomitan, puis sur l’icône ![search icon](img/yomitan-search.png){: .invertable-light }, ou utilisez le raccourci ++alt+insert++, pour accéder à Yomitan Search. Vous pouvez alors utiliser Yomitan comme dictionnaire autonome japonais‑anglais.

La taille de la fenêtre contextuelle peut être modifiée lorsque les paramètres avancés sont activés.  
Un mode sombre complet peut également être activé dans les paramètres.  

**JMdict** est un dictionnaire japonais‑anglais libre et gratuit, utilisé par de nombreux projets tels que Jisho.org, Akebi, Shirabe Jisho, Takoboto, etc. 

**新和英** (Shinwaei) est un dictionnaire japonais‑anglais destiné aux Japonais. Il contient de nombreuses phrases exemple, très utiles aux apprenants de japonais. Une variante encore plus riche, `[Bilingual] 研究社　新和英大辞典　第５版.zip`, est également disponible dans ma collection.  

**KANJIDIC** est un dictionnaire de kanji permettant d’afficher les informations propres à chaque caractère.  

**Dictionary of Japanese Grammar**, ou 日本語文法辞典(全集), est un dictionnaire permettant de rechercher la grammaire (sans surprise !).  

**アクセント辞典v2** permet d’afficher les informations d’accent tonique des mots. 

## Dictionnaires de fréquence recommandés  

Yomitan prend en charge des dictionnaires de fréquence indiquant à quel point un mot est courant.  

**JPDB** — Liste de fréquence créée à partir de jpdb.io, un site ayant analysé de nombreux light novels, visual novels, anime et dramas japonais. Il s’agit donc d’une liste de fréquence issue de médias japonais de fiction.  

**CC100** — Liste de fréquence provenant de corpus de données issus d’Internet japonais. Les mots formels y apparaissent plus fréquemment. Exemple : 審議会 (conseil) est classé 9733e sur CC100 et 58730e sur JPDB.  

**Qu’est-ce qu’un mot courant ?**  

* Très courant : 1-10 000  
* Courant : 10 001-20 000    
* Assez courant : 20 001-30 000   
* Peu courant : 30 001-40 000  
* Peu fréquent : 40 001-50 000  
* Rare : 50 001-100 000  
* Niveau « probablement inconnu des locuteurs natifs » : 100 000+  

## Audio local (MEILLEUR que la source par défaut)

L’utilisation de la source audio par défaut (JapanesePod101) dans Yomitan n’est pas recommandée, car JapanesePod101 prononce parfois les mots avec le mauvais accent tonique et contient de nombreux mots manquants.  

[Suivez ce guide pour obtenir l’audio local.](shouimethod.fr.md#audio-local-facile){ .md-button }
{: style="text-align: center" }

Vous pouvez aussi consulter [Ultimate Yomitan Audio Source](https://animecards.site/yomitan_audio/).  

## Autoriser l’accès aux URL de fichiers

Cette option permet d’utiliser Yomitan sur des fichiers locaux, comme des fichiers `.HTML`.  

!!! failure "Fichiers PDF"
    Sous Chrome, vous devez utiliser [PDF.js](https://mozilla.github.io/pdf.js/web/viewer.html). 

Chromium :  
	- Faites un clic droit sur ![yomi icon](img/yomitan-icon.png)  
	- Cliquez sur « Manage Extensions »  
	- Activez « Allow access to file URLs »  

Firefox :  
	- Activé par défaut.  

## Bonus : utilisation sur Android avec Edge Canary

![Yomitan sur Android](img/yomichan_android_updated.jpg)

Consultez [Lecteurs mobiles](mobile-reading.fr.md).  

## Configuration d’Anki

Consultez le [guide d'extraction de vocabulaire](mining.fr.md).

<h3>Vous avez trouvé cela utile ? Pensez à me soutenir sur Patreon !</h3>   

[:fontawesome-brands-patreon: Me soutenir sur Patreon](https://www.patreon.com/shoui){: .md-button }
