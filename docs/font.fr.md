# Utilisez-vous la bonne police ?

![Police chinoise contre police japonaise](img/font1.png){: .invertable-light }

Par défaut, votre ordinateur ou votre téléphone affiche les kanji avec une police chinoise. Les kanji japonais présentent quelques différences graphiques, et apprendre à les reconnaître avec leur apparence chinoise peut être problématique.

**Vérifier si votre navigateur utilise actuellement une police japonaise**

Le caractère qui diffère le plus nettement entre les polices japonaise et chinoise est [直](https://jisho.org/search/%E7%9B%B4%20%23kanji), utilisé dans le mot [直す](https://jpdb.io/search?q=%E7%9B%B4%E3%81%99) (*naosu*), qui signifie *guérir, soigner, réparer*.

<figure>
  <img src="/img/font2.png" width="300" class="invertable-light" />
  <figcaption>Naosu avec une police chinoise (DengXian)</figcaption>
</figure>

<figure>
  <img src="/img/font3.png" width="300" class="invertable-light" />
  <figcaption>Naosu avec une police japonaise (IPAex Gothic)</figcaption>
</figure>

Si votre caractère 直 ressemble à celui de la deuxième image, félicitations ! Vous utilisez une police japonaise. Sinon, changez de police.

## Windows 11
=== "Méthode 1 : définir les polices manuellement"
	1. Ouvrez les Paramètres (++win++++i++)
	2. Accédez à **Système** > **Fonctionnalités facultatives**.
	3. Cliquez sur le bouton **« Ajouter une fonctionnalité »**.
	4. Tapez **« Japonais »** dans la barre de recherche.
	5. Cochez **Polices japonaises supplémentaires**.
	6. Cliquez sur **Suivant**, puis sur **Installer**.

	??? tip "Utilisateurs avancés : Powershell"
		Les polices japonaises peuvent aussi être installées avec **Windows PowerShell (Administrateur)** :
		```powershell
		Add-WindowsCapability -Online -Name Language.Fonts.Jpan~~~und-JPAN~0.0.1.0
		```
		Cela ne nécessite pas de redémarrage.

=== "Méthode 2 : définir le japonais comme langue d’affichage"
	C’est un moyen sûr d’afficher les kanji avec des formes japonaises.

	1. Accédez à **Paramètres** \> **Heure et langue** \> **Langue et région**.
	2. Cliquez sur **Ajouter une langue**.
	3. Recherchez `Japanese`.
	4. Sélectionnez-la et cliquez sur **Suivant**.
	5. Cochez **Définir comme langue d’affichage de Windows**. Vérifiez aussi que « Module linguistique » et « Saisie de base » sont cochés.
	6. Cliquez sur **Installer**.
	7. Une fois le téléchargement terminé, Windows vous proposera de **vous déconnecter** pour appliquer la nouvelle interface.

Accédez ensuite aux paramètres de police de votre navigateur et utilisez les polices suivantes :

Police standard : Meiryo UI
Police Serif : Yu Mincho
Police Sans-serif : Meiryo
Police monospace : MS Gothic

## macOS

Il suffit d’ajouter le japonais comme langue préférée dans les Préférences système.
 > Préférences système, puis cliquez sur Langue et région. Cliquez sur Général, puis sur Ajouter une langue et choisissez Japanese 日本語.

## Linux

Vous devez disposer de `ja_JP.UTF-8` parmi vos paramètres régionaux. Sinon, décommentez la ligne `#ja_JP.UTF-8 UTF-8` dans `/etc/locale.gen` puis exécutez :

```bash
sudo locale-gen
```

Installez ensuite le paquet [noto-fonts-cjk](https://archlinux.org/packages/extra/any/noto-fonts-cjk/). Il est disponible dans les dépôts officiels d’Arch Linux et configure généralement automatiquement les règles fontconfig nécessaires.

Si **une seule** partie de ces instructions ne s’applique pas à votre système (par exemple, une autre distribution, une autre police ou une autre méthode d’installation), fontconfig peut ne pas avoir été correctement configuré.
Si vous ne savez pas comment vérifier cela, créez simplement un nouveau fichier contenant les règles fontconfig nécessaires dans le dossier `~/.config/fontconfig/conf.d` (créez le dossier s’il n’existe pas) pour le texte japonais. Vous pouvez consulter [cette section](https://wiki.archlinux.org/title/Font_configuration/Examples#Japanese) du wiki Arch ou [cet excellent fichier de configuration](https://github.com/tatsumoto-ren/dotfiles/blob/main/.config/fontconfig/conf.d/99-japanese-fonts.conf) créé par tatsumoto-ren comme références.

#### Cas particuliers

#### Navigateurs

##### Basés sur Chromium

Les polices chinoises peuvent persister même après une configuration correcte (sans qu’on sache pourquoi). Vous devrez peut-être les forcer ainsi :

:material-dots-vertical: > **Paramètres** > cliquez sur **Apparence** à gauche > **Personnaliser les polices**

Police standard : Noto Sans CJK JP Regular
Police Serif : Noto Serif CJK JP Regular
Police Sans-serif : Noto Sans CJK JP Regular

##### Firefox

À moins que Firefox ait le japonais parmi ses langues ou que la page web (ou une de ses sections) indique explicitement être en japonais (`lang="ja"`), il a tendance à utiliser des caractères chinois. Cela vient du fait que les polices chinoises disposent généralement d’une couverture de caractères plus complète.
Pour y remédier :

1. Ouvrez un nouvel onglet sur `about:config`
2. Acceptez l’avertissement (si nécessaire)
3. Recherchez `font.cjk_pref_fallback_order`
4. Placez `ja` au début de la valeur

!!! warning "Les virgules sont importantes"
	Elles servent à séparer les valeurs linguistiques de cette phrase ; veillez à ne pas en supprimer une par inadvertance.

Avant :

![Paramètres Firefox 1](img/font10.png){: .invertable-dark .bg }

Après :

![Paramètres Firefox 2](img/font11.png){: .invertable-dark .bg }

## Android

Ajoutez simplement le japonais (日本語) comme langue secondaire ; cela ne changera pas la langue d’affichage du système tant que vous ne le placerez pas en premier.

![Paramètres Android](img/font9.jpg){: .invertable-light .bg }

## iOS

Ajouter le clavier japonais (kana ou romaji, peu importe) devrait suffire.

## Anki

Je trouve que les polices chinoises sont particulièrement mauvaises sur les cartes Anki, car les kana sont en sans-serif, les kanji en serif, déformés et chinois ; tout semble décalé.

<figure>
  <img src="/img/font4.png" width="900" class="invertable-light bg bw" />
  <figcaption>Oh là là. Malheureusement, beaucoup de cartes ressemblent à celle-ci.</figcaption>
</figure>

Après avoir installé les polices japonaises sur votre système, elles *devraient* être utilisées automatiquement. Sinon, vous devrez les forcer.

### Forcer une police japonaise dans Anki

IPAex Gothic est une bonne police japonaise sans-serif que je recommande pour Anki. Vous pouvez la télécharger [ici](https://moji.or.jp/wp-content/ipafont/IPAexfont/ipaexg00401.zip).

Installez la police sur votre système et redémarrez.

Windows : double-cliquez dessus, puis cliquez sur Installer.
macOS : glissez la police dans Font Book.
Linux : déplacez le fichier vers `~/.local/share/fonts/`, puis exécutez `fc-cache -f -v`.

Dans Anki, cliquez sur « Ajouter », puis sur « Cartes », puis sur « Style », et modifiez la famille de polices en conséquence.

```css
.card {
 font-family: IPAexGothic; /* ici, définissez la police */
}
```

Vous pouvez aussi changer la police en placant le fichier dans le dossier collection.media de votre collection Anki.

Windows : `C:\Users\<user>\AppData\Roaming\Anki2\(profile)\collection.media`
macOS : ` ~/Library/Application Support/Anki2/(profile)/collection.media`
Linux : `~/.local/share/Anki2/(profile)/collection.media`
Android : `/storage/emulated/0/AnkiDroid/collection.media`

Puis cliquez dans Anki sur « Ajouter », « Cartes », puis « Style », et modifiez la famille de polices en conséquence.

!!! warning "Ne copiez pas exactement !"
	Ajoutez simplement ce que vous n’avez pas déjà.

```css
.card {
 font-family: CustomFont; /* ici, définissez la police */

 @font-face {
 	font-family: CustomFont; src: url('ipaexg.ttf'); } /* ici, définissez la police */

}
```

Aperçu :

<figure>
  <img src="/img/font5.png" width="900" class="invertable-light bg" />
  <figcaption>Avec une définition entièrement japonaise.</figcaption>
</figure>

<figure>
  <img src="/img/font6.png" width="900" class="invertable-light bg" />
  <figcaption>Avec une définition bilingue.</figcaption>
</figure>

Modifiez aussi la police de l’**éditeur** Anki. Cliquez sur « Ajouter », puis sur « Champs », et changez la police d’édition de chaque champ pour l’une de celles-ci (ou toute autre police japonaise) :

IPAexGothic
Meiryo
MS Gothic
Yu Gothic
Hiragino Kaku Gothic Pro
Noto Sans CJK JP Regular

## Yomichan

La police de Yomichan devrait changer selon celle de votre navigateur, mais vous pouvez forcer une police japonaise si ce n’est pas le cas.

Dans le CSS de la fenêtre contextuelle :

```css
.kanji-link {
   font-family: IPAexGothic;
}

.source-text {
   font-family: IPAexGothic;
}

.gloss-content {
   font-family: IPAexGothic;
}

.tag-label-content {
   font-family: IPAexGothic;
}
```

<figure>
  <img src="/img/font7.png" width="900" class="invertable-light bg" />
  <figcaption>Définition japonais-japonais avec la police IPAexゴシック.</figcaption>
</figure>
