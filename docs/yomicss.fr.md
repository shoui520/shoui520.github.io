# CSS personnalisée pour Yomichan

!!! info "Tutoriel facultatif."
    Pour installer Yomichan, consultez [ce guide](yomichan.fr.md).
!!! info "Mise à jour de Yomichan"
    Yomichan a été mis à jour et ses anciennes classes ont changé ou ont été complétées. Ce guide ne fonctionne plus. Revenez plus tard, lorsque ce message aura été supprimé.


L’apparence de la fenêtre contextuelle Yomichan peut être modifiée grâce à du [CSS](https://en.wikipedia.org/wiki/CSS) personnalisé configuré dans les paramètres.  

Dans la page de paramètres v2, accédez à « Appearance », puis « Configure custom CSS » et « Popup CSS ».  

Le CSS personnalisé permet de nombreuses modifications avancées ; nous n’en verrons ici que quelques exemples. 

## Mot-repère

Le mot-repère peut être modifié avec les classes suivantes :  
```css
/* Pour les kanji */
.kanji-link {

}

/* Pour le kana et les caractères alphanumériques */
.source-text {

}

/* Pour les furigana */
ruby {

}
```   

!!! info "Couleur des furigana"
	Si aucun `color` n’est spécifié pour le sélecteur `ruby`, il reprend la couleur de la classe `source-text`.

### Exemple : modifier la taille et la couleur du mot-repère

Avec le CSS suivant :  
```css
.kanji-link {
	font-size: 25px;
	color: #00FBFF;

}

.source-text {
	font-size: 25px;
	color: #FA73FF;

}
```
Résultat :  

![Yomichan CSS Demo](img/yomicss1.jpg){: .invertable-light .bg }

Cet exemple utilise des couleurs différentes pour les kanji et les kana. Modifiez-les librement.

## Définition

La définition peut être modifiée avec la classe suivante :  

```css
.glossary {

}
```

### Exemple : changer la police des définitions

!!! info "Polices personnalisées"
	Pour utiliser une police dans Yomichan, celle-ci doit être installée sur votre système. Vous trouverez les polices installées dans :  
	Windows : `C:\Windows\Fonts`  
	Linux : `/usr/share/fonts`, `/usr/share/local/fonts` ou `$HOME/.fonts`  
	macOS : `/System/Library/Fonts` ou `$HOME/Library/Fonts`  
	Une police nouvellement installée peut nécessiter un redémarrage du système avant d’être détectée par Yomichan.  

Avec le CSS suivant :  
```css
.glossary {
	font-family: MS Mincho; /* Police sérif japonaise fournie avec Windows */

}
```  
Résultat :

![Yomichan CSS Demo](img/yomicss2.jpg)  

Cet exemple change la police des définitions en MS Mincho. Les utilisateurs Linux peuvent utiliser `Noto Serif CJK JP` comme alternative. 

!!! question "Police installée mais non détectée ?"
    Essayez les guillemets `""`, par exemple : `font-family: "07やさしさゴシック";`

### Exemple : utiliser la police de quiz de DJT (effet amusant)

Avec le CSS suivant :
```css
/* 衡山毛筆フォント行書 doit être installé sur votre système. */
.glossary {
	   font-family: "衡山毛筆フォント行書";

}
```  
Résultat :

![Yomichan CSS Demo](img/yomicss3.jpg)  

Vous pouvez modifier cet exemple à votre convenance.  

## Étiquettes

Les étiquettes peuvent être modifiées avec les classes suivantes :  

```css
.tag {

}

.tag-label {

}

.tag-label-content {

}
```

### Exemple : supprimer toutes les étiquettes

Avec le CSS suivant :  
```css
.tag {
    display: none;

}
```

Résultat :    

![Yomichan CSS Demo](img/yomicss4.jpg)   

Vous pouvez modifier cet exemple à votre convenance.  

### Exemple : changer la couleur des étiquettes  

Vous pouvez modifier la couleur des étiquettes en changeant les variables suivantes :  

```css
:root { /* Thème clair */ 
# :root[data-theme="dark"]  { /* Décommentez pour le thème sombre */

    --tag-text-color:
    --tag-border-color:
    --tag-default-background-color:
    --tag-name-background-color:
    --tag-expression-background-color:
    --tag-popular-background-color:
    --tag-frequent-background-color:
    --tag-archaism-background-color:
    --tag-dictionary-background-color:
    --tag-frequency-background-color:
    --tag-part-of-speech-background-color:
    --tag-search-background-color:
    --tag-pitch-accent-dictionary-background-color:

}
```

### Exemple : thème Nord complet

Vous trouverez ci-dessous un thème Nord complet que j’ai créé pour Yomichan :  

```css
body {
    background: #2E3440;

}
 
.kanji-link {
    color: #ebffff;
 
}
 
.source-text {
    color: #ebffff;

}
 
 
.glossary {
    color: #ebffff;
 
}
 
 
:root {
    --background-color: #2E3440;
    --tag-text-color: white;
    --tag-border-color: transparent
    --tag-default-background-color: #88C0D0;
    --tag-name-background-color: #88C0D0;
    --tag-expression-background-color: #88C0D0;
    --tag-popular-background-color: #88C0D0;
    --tag-frequent-background-color: #88C0D0;
    --tag-archaism-background-color: #88C0D0;
    --tag-dictionary-background-color: #8FBCBB;
    --tag-frequency-background-color: #81A1C1;
    --tag-part-of-speech-background-color: #88C0D0;
    --tag-search-background-color: #88C0D0;
    --tag-pitch-accent-dictionary-background-color: #5E81AC;
    --accent-color: #8FBCBB;
    --text-color: #ebffff;
    --pitch-accent-annotation-color: #ebffff;
    --input-background-color: #3B4252;
    --reason-text-color: #5E81AC;
    --notification-text-color: #ebffff;
    --notification-background-color: #3B4252;
    --progress-bar-track-color: #D8DEE9;
    --light-border-color: #E5E9F0;
    --sidebar-background-color: #2E3440;
    --sidebar-button-background-color: transparent;
    --sidebar-button-background-color-hover: #81A1C1;
    --sidebar-button-background-color-active: #6d88a3;
    --sidebar-button-danger-background-color: transparent;
    --sidebar-button-danger-background-color-hover: #BF616A;
    --sidebar-button-danger-background-color-active: #8a373f;
    --sidebar-button-icon-color: #ebffff;
    --sidebar-button-disabled-icon-color: #808c8c;
    --sidebar-button-danger-icon-color: #ebffff;

}

::-webkit-scrollbar {
    display: none;

}
```  

Résultat :  

![Yomichan CSS Demo](img/yomicssnord.jpg)  

## Arrière-plan

L’arrière-plan peut être modifié avec le sélecteur suivant :  

```css
body {

}
```

### Exemple : changer la couleur d’arrière-plan

Avec le CSS suivant :  
```css
body {
    background: #FFA8F8;

}
```

Résultat :

![Yomichan CSS Demo](img/yomicss5.jpg)

Vous pouvez modifier cet exemple à votre convenance.  

### Utiliser une image comme arrière-plan  

*Instructions pour Chromium pour le moment*  

Pour cela, vous devez installer la version de développement de Yomichan depuis GitHub au lieu du Chrome Web Store, car nous allons modifier les fichiers de l’extension, modification que le Chrome Web Store détecterait.  
Vous trouverez la version ci-dessous.  
[[GitHub]](https://github.com/FooSoft/yomichan/releases)  

!!! warning "Données Yomichan"
    Toutes les données Yomichan, y compris les dictionnaires, seront réinitialisées. Vous pourrez peut-être copier les fichiers depuis votre installation actuelle de Yomichan.

Téléchargez **yomichan-chrome-dev.zip** et décompressez-le n’importe où sur votre ordinateur.  
Ouvrez **chrome://extensions** et activez **Developer Mode** en haut à droite.  
Cliquez sur « **Load Unpacked** » puis sélectionnez le dossier extrait.  

Placez ensuite l’image souhaitée dans le dossier `fg`, au même emplacement que celui où vous avez décompressé Yomichan.  

Vous pouvez alors utiliser le CSS suivant :  

```css
body {
   background-image: url("name_of_file.png") !important;

}
```

Résultat :  
![Yomichan CSS Demo](img/yomicss10.jpg)

## Divers 

Voici quelques modifications supplémentaires que j’ai trouvées intéressantes.  

### Supprimer l’indicateur d’entrée actuelle

Depuis la mise à jour de Yomichan, un indicateur bleu a été ajouté. Il a gêné de nombreux utilisateurs de longue date.

Avec le CSS suivant :  
```css
.term-expression-current-indicator {
	display: none;

}
```

Résultat :
![Yomichan CSS Demo](img/yomicss6.jpg){: .invertable-light }

### Supprimer la barre de progression

Avec le CSS suivant :  
```css
.top-progress-bar-container {
	display: none;

}
```

### Couleurs de l’indicateur et de la barre de progression

Si vous n’aimez pas la couleur actuelle de l’indicateur ou de la barre, vous pouvez la modifier au lieu de les supprimer.  
Ajoutez la pseudo-classe et la propriété personnalisée suivantes :  

```css
:root {
	--accent-color: #FF00DD; /* Remplacer par une couleur rose */
	--progress-bar-track-color: #00F7FF; /* Remplacer la piste par une couleur bleue */

}
```  
Si vous utilisez le thème sombre, utilisez plutôt :
```css
:root[data-theme="dark"]  {
```  
  
Résultat :  

![Yomichan CSS Demo](img/yomicss7.jpg){: .invertable-light }

### Supprimer les marqueurs Edict

Dans les dictionnaires Edict comme JMdict et KireiCake, certains marqueurs ressemblent à ○ et peuvent gêner.  
Ils peuvent être supprimés avec le CSS suivant :  

```css
.term-glossary-list {
  padding: 0;
  list-style-type: none;

} 
```

Résultat :  
![Yomichan CSS Demo](img/yomicss8.jpg){: .invertable-light }


### CSS variables selon le mode clair ou sombre

Voici un exemple de CSS différent selon le mode clair ou sombre.  

```css
:root[data-theme="dark"] {
    --glossary-color: #a89984;
    --ruby-color: #b8bb26;
    --kanji-text-color: #fabd2f;
    --background-color: #282828;
    --accent-color: #689d6a;
    --progress-bar-track-color: #458588;

}

:root {
    --glossary-color: #504945;
    --ruby-color: #98971a;
    --kanji-text-color: #d79921;
    --background-color: #fbf1c7;
    --accent-color: #689d6a;
    --progress-bar-track-color: #458588;

}

.kanji-link {
    font-family: UD Digi Kyokasho N-R;

}

ruby {
    color: var(--ruby-color);

}

.source-text {
    font-family: UD Digi Kyokasho N-R;

}

.term-glossary {
    color: var(--glossary-color);

}
```
