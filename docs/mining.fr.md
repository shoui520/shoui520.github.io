# Configuration d’Anki et extraction de vocabulaire

Ce guide explique comment créer des cartes Anki à partir des mots rencontrés pendant votre immersion, afin de les mémoriser.  

Vous pouvez le faire après avoir [configuré Yomitan](yomichan.fr.md).   

C’est étonnamment simple : voici comment procéder.  

Commencez par installer Anki ; nous expliquons cela ci-dessous.   

[Si Anki est déjà installé, passez directement à la section sur l'extraction de vocabulaire.](#extraction-de-vocabulaire)

## Installation d’Anki
### Installation  

Téléchargez Anki [ici](https://apps.ankiweb.net/). Installez la version correspondant à votre système d’exploitation.   
 
Après l’installation, vous verrez ceci :
![Image](img/shouianki1.png)

Appuyez sur ++enter++, puis le programme Anki sera installé.  

Une fois l’opération terminée, le message « Anki will start shortly. You can now close this window. » doit apparaître. Fermez la fenêtre noire du terminal.  
Une nouvelle fenêtre devrait s’ouvrir :

![Image](img/shouianki2.png){: .invertable-light .bg }

Cela définit la **langue d’affichage** de l’interface utilisateur d’Anki. Toute langue que vous pouvez lire convient.  

Vous voyez maintenant l’écran principal d’Anki.
Avant toute autre opération, je recommande d’installer les modules complémentaires essentiels :

- Cliquez sur « Tools » pour ouvrir le menu des outils.  
- Cliquez sur « Add-ons ».  
- Cliquez sur « Get Add-ons... ».
- Collez le *code du module* souhaité, puis cliquez sur OK. 

Voici les codes des modules complémentaires essentiels :  

- AnkiConnect : `2055492159`
- PassFail2 : `876946123`

![Image](img/shouianki3.png){: .invertable-light .bg }

![Image](img/shouianki4.png){: .invertable-light .bg }

![Image](img/shouianki5.png){: .invertable-light .bg }

Après avoir ajouté tous les modules, redémarrez complètement Anki en le fermant puis en le relançant.  

La configuration de base d’Anki est maintenant terminée. 

### Importer un paquet (Kaishi 1.5k)

Téléchargez le [paquet Kaishi 1.5k](https://github.com/donkuri/kaishi/releases), à savoir le fichier `.apkg`.  

Chargez le paquet dans Anki en double-cliquant sur le fichier `.apkg`. Vous pouvez aussi utiliser « Import File » dans Anki, puis sélectionner le fichier manuellement.  

Vous devriez voir cette fenêtre ; lancez l’importation en cliquant sur **Import** :

![Image](img/shouianki6.png){: .invertable-light .bg }

Vous pouvez ensuite fermer la fenêtre d’importation.  

Le paquet est maintenant importé. Il reste à ajuster les *paramètres du paquet*.   

Après l’importation, cliquez sur l’icône en forme d’engrenage, puis sur « Options ».
![Image](img/shouianki7.png){: .invertable-light .bg }

Modifiez les paramètres comme suit :

- Maximum reviews/day : `9999`

Cliquez sur « Save » en haut à droite.  

Vous êtes maintenant prêt à apprendre avec Kaishi ou tout autre paquet.  

## Extraction de vocabulaire

PRÉREQUIS :

- Yomitan. Guide d’installation [ici](yomichan.fr.md)  
- Module AnkiConnect installé dans Anki.  

Ensuite :

1. Téléchargez Lapis [ici](https://github.com/donkuri/lapis/releases/latest/download/Lapis.apkg). Vous obtiendrez un fichier `.apkg`.  
2. Importez-le dans Anki, puis supprimez le paquet « Lapis » ainsi créé. Nous n’avons besoin que du type de note.  
3. Dans Anki, cliquez sur « Create Deck » en bas. Donnez un nom à votre paquet (par exemple `Mining`, puis cliquez sur OK).  
4. Ouvrez les paramètres de Yomitan en cliquant sur l’icône Yomitan ![yomitan-icon](img/yomitan-icon.png) dans la barre d’outils du navigateur, puis sur l’icône en forme d’engrenage ![cog](img/yomitan-cog.png){: .invertable-light }.
5. Cliquez sur « **Anki** » dans la barre latérale, puis activez **Enable Anki integration**.  
6. Cliquez ensuite sur **Configure Anki flashcards…**
7. Remplacez « Deck » par le nom du paquet que vous venez de créer (par exemple `Mining`). Remplacez « Model » par `Lapis`.  

Configurez maintenant les champs des cartes. Yomitan préremplit la plupart d’entre eux, mais pas tous correctement : vérifiez-les donc attentivement ! :
<p style="color: #ff0000;">LE PRÉREMPLISSAGE DE YOMITAN EST INCORRECT ! VÉRIFIEZ ATTENTIVEMENT LES CHAMPS !</p>

| Champ | Valeur |
| --- | --- |
| Expression | `{expression}` |
| ExpressionFurigana | `{furigana-plain}` |
| ExpressionReading | `{reading}` |
| ExpressionAudio | `{audio}` |
| SelectionText | `{popup-selection-text}` |
| MainDefinition [1] | **lisez les informations ci-dessous !!** |
| DefinitionPicture |  |
| Sentence | `{cloze-prefix}<b>{cloze-body}</b>{cloze-suffix}` |
| SentenceFurigana |  |
| SentenceAudio |  |
| Picture |  |
| Glossary | `{glossary}` |
| Hint |  |
| IsWordAndSentenceCard |  |
| IsClickCard |  |
| IsSentenceCard |  |
| IsAudioCard |  |
| PitchPosition | `{pitch-accent-positions}` |
| PitchCategories | `{pitch-accent-categories}` |
| Frequency | `{frequencies}` |
| FreqSort | `{frequency-harmonic-rank}` |
| MiscInfo |   |

**Lisez attentivement :**   
[1] - Dans MainDefinition, utilisez le menu déroulant pour sélectionner votre dictionnaire préféré. Par exemple, pour JMdict, il s’agit de « single-glossary-jmdict ». Choisissez n’importe quel champ single-glossary correspondant à votre dictionnaire préféré, par exemple `{single-glossary-新和英}`.

Configuration terminée !  

## Ajouter une carte

C’est facile !  

Maintenez simplement ++shift++ sur un mot pour afficher Yomitan, puis cliquez sur le bouton vert + pour ajouter la carte.  

![Mining a card](img/mining1.png){: .invertable-light .bg }

Voici le résultat final :

![Mined card](img/mining2.png){: .invertable-light .bg }

La carte se trouve maintenant dans mon paquet Anki, prête à être mémorisée.  

Elle contient aussi l’audio du *mot* provenant des sources audio de Yomitan.  

Lorsqu’une carte est ajoutée, elle affiche une icône représentant un livre. Cliquez dessus pour ouvrir Anki et voir la carte dans le navigateur.  

### Conseils

- Mettez en surbrillance le texte du dictionnaire avant d’ajouter une carte. Cela rend vos cartes plus propres. Si le dictionnaire affiche beaucoup de mots alors que vous ne souhaitez conserver qu’une partie de cette définition sur votre carte Anki, sélectionnez le texte souhaité avec votre souris, *puis* appuyez sur le bouton vert.  
- Ajoutez des images pour les noms. S’il s’agit d’un nom, je recommande de rechercher une image sur Google, puis de la copier-coller dans le champ « Picture » ou « DefinitionPicture » de votre carte.  

## Tri par fréquence

Le « tri par fréquence » consiste à trier les mots minés selon leur degré de fréquence, afin de voir d’abord les mots les plus courants — donc les plus importants. 

Vous trouverez les instructions de configuration [ici](shouimethod.fr.md#trier-par-frequence-facile).  
