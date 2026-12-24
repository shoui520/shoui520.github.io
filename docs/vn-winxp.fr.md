# Visual novels sur une machine virtuelle Windows XP

Certains anciens visual novels refusent de fonctionner sur les versions modernes de Windows. Dans ces cas particuliers, vous devez exécuter Windows XP pour y jouer.

## Prérequis
	
Oracle VM VirtualBox [(Lien)](https://www.virtualbox.org/wiki/Downloads)  

Image disque (.ISO) de Windows XP Professional SP3. Vous pouvez facilement la trouver sur des sites comme Archive.org ou WinWorld.

Au moins 4 Go de RAM (recommandé)  

Au moins 30 Go d’espace disque libre. (Recommandé) 

Technologie de virtualisation activée dans le BIOS. (Fortement recommandée : vous pouvez rechercher sur Google comment procéder pour votre ordinateur.)  

## Installation complète

Je vais vous guider tout au long du processus, depuis l’installation de Windows XP jusqu’au hook et au fonctionnement d’un VN.

1. Installez Oracle VM VirtualBox  
2. Procurez-vous une image disque de Windows XP Professional SP3  
3. Ouvrez Oracle VM VirtualBox, puis cliquez sur le bouton bleu « New » en haut.  
4. Vous pouvez choisir le nom que vous souhaitez.  
5. Définissez « Type » sur `Microsoft Windows` et « Version » sur `Windows XP (32-bit)`. Cliquez sur Suivant.   
6. Pour la taille de mémoire, choisissez au moins `768` Mo. Cliquez sur Suivant.  
7. Continuez à cliquer sur Suivant jusqu’à « File location and size ». Définissez la taille du disque dur virtuel sur `30.00 GB`. Puis cliquez sur Create.  
8. Double-cliquez maintenant sur la machine virtuelle qui vient d’apparaître dans le menu de gauche pour la lancer.    
9. Dans la boîte de dialogue « Select start-up disk », cliquez sur l’icône représentant un dossier, puis sur « Add ».  
10. Recherchez l’image disque (.ISO) de Windows XP Professional SP3, ouvrez-la, puis cliquez sur « Choose ».  
11. Cliquez maintenant sur « Start » et attendez que Windows XP démarre pour commencer l’installation.  
12. Un écran d’installation bleu apparaîtra. Ne vous inquiétez pas : appuyez simplement sur ++enter++.  
13. Une fois la première configuration terminée, Windows XP démarrera un nouvel écran d’installation. Attendez.  
14. Avant la fin de l’installation, vous devrez saisir votre nom, le nom de l’ordinateur et un mot de passe. Faites comme vous voulez. J’ai utilisé « shoui » dans tous les champs. Vous devrez aussi définir un fuseau horaire ; choisissez Tokyo, car certains VN vérifient réellement le fuseau japonais.
15. Une fois l’installation terminée et l’ordinateur redémarré, vous verrez l’assistant de configuration de Windows XP. Profitez de la musique !  
16. Cliquez sur Next, puis Yes, Next, No, Next, No, saisissez votre nom, puis Finish.  
17. Attendez que Windows XP démarre sur le Bureau. Cela fait un peu nostalgique, non ?  
18. Éteignez la machine virtuelle Windows XP. Appuyez sur ++alt+f4++ > Turn Off  
19. Nous allons maintenant augmenter les ressources de votre VM. Cliquez sur la VM dans le menu de gauche, puis sur le bouton orange « Settings ».  
20. Allez dans System > Processor et augmentez le nombre de cœurs CPU jusqu’à la limite indiquée par la barre verte. Pour moi, c’est `2` CPU. Si vous souhaitez utiliser plus de 4 Go de mémoire dans cette VM, activez également PAE/NX.
21. Allez ensuite dans Display, activez l’accélération 3D et définissez la mémoire vidéo sur `128 MB`.
22. Lancez à nouveau la VM en double-cliquant dessus dans le menu de gauche.
23. Une fois sur le Bureau XP, dans la fenêtre VirtualBox, cliquez sur « Devices », puis sur « Insert Guest Additions CD Image ».  
24. L’installeur VBox Guest Additions devrait se lancer automatiquement. Installez-le et redémarrez la VM. Retournez dans Devices et définissez Drag and Drop sur Bidirectional. Cela nous permettra de faire glisser des fichiers depuis votre PC vers la VM.  
25. Nous allons maintenant activer les paramètres régionaux japonais. Toujours dans « Devices », cliquez sur Optical Drives > sélectionnez l’image disque utilisée pour installer Windows XP. Quittez l’assistant en cas de demande.  
26. Ouvrez la boîte de dialogue Exécuter avec ++windows+r++, puis saisissez `intl.cpl`. Dans l’onglet `Languages`, cochez « Install files for East Asian languages », puis cliquez sur Apply. Ne redémarrez pas encore.   
27. Dans l’onglet Regional Options, définissez le format sur Japonais et l’emplacement sur Japon. Cliquez sur Apply.  
28. Dans l’onglet Advanced, définissez « Language for non-Unicode programs » sur Japonais. Cliquez sur Apply, puis redémarrez la VM lorsque vous y êtes invité.  
29. Installez maintenant quelques logiciels. Je vous recommande de les télécharger sur votre PC réel, puis de les glisser-déposer dans la VM.  
		[7-Zip (32 bit)](https://www.7-zip.org/a/7z1900.exe)  	
		[Mozilla Firefox 52.9.0 ESR](https://ftp.mozilla.org/pub/firefox/releases/52.9.0esr/win32/en-US/Firefox%20Setup%2052.9.0esr.exe) — navigateur le plus récent prenant en charge XP.  
		[ITHVNR](https://drive.proton.me/urls/C2QY84DYX0#vRIWAHdwnAb0) — Textractor n’étant pas pris en charge sur XP. Installez vcredist_x86 pour le faire fonctionner.  
		[MacType](https://github.com/snowie2000/mactype/releases/download/2019.1-beta6/MacTypeInstaller_2019.1-beta6.exe) — corrige les polices CJK pixellisées. Utilisez le mode registre. :slight_smile:  
30. Dans « Devices », activez le presse-papiers bidirectionnel.
31. Téléchargez le visual novel de votre choix et glissez-déposez-le dans la VM. S’il nécessite une installation, installez-le.
32. Ouvrez ITHVNR et votre VN. Dans ITHVNR, allez dans « Process », trouvez le processus du VN, puis cliquez sur « Attach » et « OK ».
33. Faites avancer un peu le texte dans le VN. Parcourez ensuite les hooks dans ITHVNR pour trouver celui qui convient.
34. ITHVNR copie automatiquement le texte dans votre presse-papiers, partagé avec votre PC réel. Je vous recommande d’utiliser le moniteur du presse-papiers de [Yomitan](yomichan.fr.md) :)
35. Voilà, c’est tout : amusez-vous !
![Image](img/winxp1.jpg)
*depuis la VM*
![Image](img/winxp2.jpg)  
*depuis le PC réel*  

<h3>Vous avez trouvé cela utile ? Pensez à me soutenir sur Patreon !</h3>   

[:fontawesome-brands-patreon: Me soutenir sur Patreon](https://www.patreon.com/shoui){: .md-button }
