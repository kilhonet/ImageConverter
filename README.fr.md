# ImageConverter

**Un convertisseur d'images gratuit pour Windows : glissez vos images et transformez‑les en JPG · PNG · GIF · WEBP · TIFF d'un seul clic.**

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · Français

> Ce document est une traduction. En cas de différence, la [version coréenne](README.ko.md) fait foi.

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20(64--bit)-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Download](https://img.shields.io/badge/download-kilho.net-orange)](https://down.kilho.net/imageconverter?lang=fr)

![Écran d'ImageConverter](images/imageconverter-en.png)

## Présentation

Une photo HEIC d'iPhone qui ne s'ouvre pas sur le PC, une série de photos à réduire pour un blog, un PDF à transformer en une image par page — ImageConverter s'en charge.

Glissez des fichiers ou des dossiers dans la fenêtre et cliquez sur le bouton **Convertir en**. C'est tout. Le JPG est enregistré plus léger grâce à MozJPEG et, si vous fixez une taille, l'image y est ajustée en gardant ses proportions. Vous pouvez aussi convertir directement depuis l'Explorateur de fichiers par un clic droit.

Les résultats sont toujours enregistrés comme **nouveaux fichiers**. ImageConverter n'écrase jamais vos originaux ni aucun fichier existant.

## Fonctionnalités

- **Plusieurs à la fois** — Ajoutez plusieurs fichiers ou des dossiers entiers (sous‑dossiers compris) et convertissez‑les en une fois.
- **5 formats de sortie** — JPG · PNG · GIF · WEBP · TIFF.
- **Nombreux formats d'entrée** — JPG, PNG, GIF, BMP, WEBP, TIFF, HEIC, AVIF, PSD, PDF, SVG, TGA, ICO, etc.
- **Des JPG plus légers** — MozJPEG enregistre la même qualité en moins d'octets.
- **Redimensionnement proportionnel** — Fixez seulement la largeur ou la hauteur ; l'autre suit les proportions.
- **PDF → images** — Enregistre chaque page d'un PDF de plusieurs pages comme une image distincte.
- **Reconnu même sans extension** — Le format est lu dans le contenu du fichier, pas dans son nom.
- **Originaux protégés** — Si le nom est déjà pris, le fichier est enregistré sous `photo (1).jpg`.
- **Menu du clic droit de l'Explorateur** — Sous Windows 10 et 11, y compris dans le menu par défaut de Windows 11.
- **Glisser pour convertir** — Pendant que vous faites glisser des fichiers dans l'Explorateur, appuyez sur `Alt` : un menu de formats apparaît autour du curseur, et les déposer dessus les convertit aussitôt.
- **22 langues** — Suit la langue d'affichage de Windows, ou choisissez-en une vous‑même dans Config.
- **Thème sombre** — Au choix : Système · Clair · Sombre.

## Téléchargement / Installation

| Type | Lien |
|---|---|
| Installateur | [Télécharger](https://down.kilho.net/imageconverter?lang=fr) |
| Portable (ZIP) | [Télécharger](https://down.kilho.net/imageconverter?lang=fr&nosetup) |

Avec l'installateur, ImageConverter s'ouvre dès la fin de l'installation, et l'entrée du menu Démarrer ainsi que le menu du clic droit de l'Explorateur sont ajoutés ; au démarrage de Windows, une icône est aussi placée dans la zone de notification pour que le glisser pour convertir soit prêt. Pour la version portable, décompressez le ZIP et lancez `ImageConverter.exe` — gardez le dossier `vendor` à côté de l'exécutable. **Le menu du clic droit de l'Explorateur et le glisser pour convertir sont fournis avec l'installateur.**

## Utilisation

### Premiers pas

1. Lancez ImageConverter. Une liste de fichiers vide s'affiche.
2. Glissez dans la liste les images ou dossiers à convertir. Seuls les fichiers dont le format est reconnu sont ajoutés ; la colonne **Type** indique le format d'origine et **Statut** affiche `Prêt`.
3. Dans la case de taille en bas à gauche, choisissez **Original**, **Largeur** ou **Hauteur**. Avec Largeur ou Hauteur, une case de taille (px) apparaît à côté.
4. Vérifiez le format de sortie. Le bouton en bas à droite l'indique, par exemple **Convertir en JPG**. Pour le changer, faites un **clic droit** sur le bouton et choisissez JPG · PNG · GIF · WEBP · TIFF.
5. Cliquez sur le bouton. Une barre de progression apparaît et le statut de chaque fichier passe de `Convertir` à `Succès`.
6. Par défaut, les fichiers convertis sont enregistrés dans le **même dossier que l'original**, sous le même nom avec la nouvelle extension.

### Organisation de l'écran

**Fenêtre principale**

| Élément | Rôle |
|---|---|
| Liste des fichiers | **Nom du fichier** · **Type** (format d'origine détecté) · **Statut** (`Prêt` / `Convertir` / `Succès` / `Échec`) |
| Clic droit sur la liste | **Supprimer** · **Tout supprimer** |
| Choix de la taille | **Original** · **Largeur** · **Hauteur** |
| Case de taille | Tapez un nombre ou choisissez une taille courante avec le bouton `▾` (visible seulement avec Largeur ou Hauteur) |
| Bouton **Convertir en JPG** | Cliquez pour démarrer. Clic droit pour choisir le format de sortie |
| Bouton engrenage | À droite de la barre de titre (à gauche de Réduire). Ouvre la fenêtre **Config** |

**Config → Général**

| Élément | Rôle |
|---|---|
| **Chemin de sortie** | **Dossier de Fichier Original** ou un dossier choisi (par défaut `Bureau\ImageConverter`). Choisissez **Sélectionner un dossier…** pour le changer |
| **Format** | JPG · PNG · GIF · WEBP · TIFF (le même réglage que le menu du clic droit du bouton). Avec JPG · WEBP, une case de qualité (40 à 100, 75 par défaut) apparaît à côté ; la qualité est mémorisée pour chaque format |
| **Thème** | **Système** · **Clair** · **Sombre** |
| **Langue** | **Système** (langue d'affichage de Windows) ou l'une des 22 langues |
| **Maintenir et glisser** | Commencer à glisser en maintenant cette touche ouvre le menu du glisser pour convertir — **Désactivé** (par défaut) · Ctrl · Shift · Alt |
| **Appuyer en glissant** | Appuyer sur cette touche pendant le glissement ouvre le menu du glisser pour convertir — Alt par défaut |

Les changements sont enregistrés aussitôt ; appuyez sur `Esc` pour fermer la fenêtre. **À propos** affiche la version, l'auteur, le site web et la licence.

### Que faire quand…

**Convertir des photos d'iPhone (HEIC) en JPG**
Glissez les fichiers HEIC, ou le dossier qui les contient, dans la liste, laissez le format sur **JPG** et cliquez. Les photos sont enregistrées **à l'endroit** selon la rotation enregistrée par le téléphone : inutile de redresser à la main les photos couchées.

**Dimensionner des photos pour un blog ou une boutique en ligne**
Choisissez **Largeur** dans la case de taille et sélectionnez la largeur voulue, par exemple `1280`. La hauteur suit les proportions, rien n'est déformé. Pour une valeur absente de la liste, tapez simplement le nombre (1 à 30000). Les photos plus étroites que cette largeur y sont aussi amenées.

**Donner la même hauteur à toutes les images, comme des vignettes**
Choisissez **Hauteur** : tous les résultats ont la même hauteur et chaque largeur suit ses propres proportions. Pratique pour aligner sur une ligne un mélange de photos en paysage et en portrait.

**Alléger des fichiers pour les envoyer par e‑mail ou messagerie**
Avec **JPG**, MozJPEG enregistre la même qualité dans un fichier plus petit. Pour aller plus loin, baissez la case de qualité à côté de **Config → Format** vers 60 et réduisez aussi la taille avec **Largeur**. L'enregistrement en **WEBP** donne généralement un fichier plus petit que le JPG.

**Conserver un fond transparent**
Les PNG, SVG et autres images avec transparence la conservent lorsqu'elles sont enregistrées en **PNG** ou **WEBP**. Le JPG ne peut pas contenir de transparence : choisissez PNG ou WEBP pour les logos et les icônes.

**Exporter un logo SVG en PNG à la taille voulue**
Ajoutez le SVG, réglez **Largeur** sur `512` par exemple, et convertissez en **PNG**. Au lieu d'agrandir une petite image, il **redessine l'image à cette taille** : elle reste nette même en grand.

**Transformer un PDF en une image par page**
Ajoutez un PDF et convertissez : chaque page est enregistrée dans un fichier numéroté — `document-001.jpg`, `document-002.jpg` … Avec **Original**, les pages sortent à la taille de l'écran ; avec **Largeur**, elles sont dessinées nettement à cette largeur. Le fond est blanc. Le statut affiche `Succès` une fois toutes les pages enregistrées.

**Changer un GIF animé en WEBP**
Quand le format de sortie est **GIF** ou **WEBP**, toutes les images de l'animation sont conservées. Convertir un GIF animé en WEBP garde le mouvement et réduit la taille. En JPG · PNG · TIFF, seule la première image est enregistrée.

**Enregistrer en WEBP sans aucune perte de qualité**
Réglez **Config → Format** sur **WEBP** et montez la case de qualité à côté à **100** : il est enregistré sans perte. Utile pour garder une copie identique au pixel près, plus petite qu'un PNG.

**Convertir toutes les images d'un dossier**
Glissez un dossier entier : tous ses sous‑dossiers sont parcourus et seules les images sont ajoutées. Les autres fichiers, comme les documents ou les vidéos, sont écartés automatiquement, et un même fichier n'est jamais ajouté deux fois.

**Des fichiers sans extension ou avec la mauvaise**
ImageConverter lit le format dans le **contenu du fichier**, pas dans son nom. Les fichiers sans extension, ou un `.jpg` qui est en réalité un PNG, sont correctement reconnus, et le résultat reçoit la bonne extension.

**Regrouper les résultats dans un seul dossier**
Dans **Config → Chemin de sortie**, choisissez l'option de dossier choisi : tous les résultats y sont placés. Par défaut, c'est `Bureau\ImageConverter`, créé lors de la conversion s'il n'existe pas encore. Choisissez **Sélectionner un dossier…** pour en prendre un autre. Pour garder les résultats à côté des originaux, choisissez **Dossier de Fichier Original**.

**Un fichier du même nom existe déjà**
Rien n'est écrasé. Si `photo.jpg` existe, le résultat est enregistré sous `photo (1).jpg`, `photo (2).jpg`, etc. Même en réduisant un JPG en JPG, l'original reste intact.

**Convertir directement depuis l'Explorateur de fichiers**
Sélectionnez une ou plusieurs images dans l'Explorateur, clic droit → **Conversion d'image** → **Convertir en WebP**, **Convertir en PNG** ou **Convertir en JPG**. Une fenêtre s'ouvre avec ces fichiers : choisissez une taille et cliquez sur le bouton.
- Les résultats sont enregistrés dans le **même dossier que les originaux**, et la fenêtre se ferme d'elle‑même une fois terminé.
- Faites un clic droit sur d'autres fichiers et convertissez à nouveau : chacun ouvre sa propre fenêtre, ils peuvent donc tourner en même temps.
- Le menu apparaît quand vous sélectionnez des fichiers JPG · PNG · GIF · BMP · WEBP · TIFF · HEIC · AVIF · PSD · PDF · SVG · TGA.

**Convertir en faisant glisser, sans ouvrir la fenêtre**
Pendant que vous faites glisser des images ou des dossiers dans l'Explorateur, appuyez une fois sur `Alt` : un menu rond à cinq cases — JPG · PNG · GIF · WEBP · TIFF — apparaît autour du curseur. Relâchez le bouton de la souris sur la case voulue et la conversion démarre aussitôt.
- Les résultats sont enregistrés dans le **même dossier que les originaux**, avec la taille et la qualité enregistrées dans ImageConverter.
- Le menu se réduit en anneau de progression pendant le travail et laisse un ✓ à la fin.
- Déposer au centre du menu ne fait rien. Pendant une conversion, cliquez sur l'anneau ou appuyez sur `Esc` pour l'arrêter.
- Les touches se changent dans **Config**. **Appuyer en glissant** (Alt par défaut) est la touche pressée en cours de glissement ; **Maintenir et glisser** (**Désactivé** par défaut) est celle que l'on maintient avant de commencer à glisser. Chacune peut être Ctrl · Shift · Alt, ou **Désactivé**.

**L'ouvrir vite depuis la zone de notification**
La version installée place une icône ImageConverter dans la zone de notification au démarrage de Windows. Cliquez dessus pour ouvrir ImageConverter, ou pour ramener sa fenêtre au premier plan s'il est déjà ouvert. Clic droit sur l'icône puis **Quitter** pour la fermer ; le glisser pour convertir est alors en pause jusqu'à son retour.

**Utiliser un écran sombre**
Choisissez **Sombre** dans **Config → Thème**. Avec **Système**, il suit le réglage clair · sombre de Windows.

**Afficher l'écran dans une autre langue**
Choisissez une langue dans **Config → Langue** et l'écran passe aussitôt à cette langue. Avec **Système**, il suit la langue d'affichage de Windows.

**Produire les mêmes photos dans plusieurs formats**
La liste reste après la conversion. Faites un clic droit sur le bouton, changez de format et cliquez à nouveau pour obtenir les mêmes fichiers dans un autre format.

**Ranger la liste**
Sélectionnez les lignes à retirer (`Ctrl` · `Shift` pour plusieurs), faites un clic droit sur la liste et choisissez **Supprimer**. Pour tout vider, choisissez **Tout supprimer**. Les lignes sont seulement retirées de la liste ; les fichiers eux‑mêmes ne sont pas supprimés.

**Arrêter en cours de conversion**
Fermez la fenêtre : la question **Arrêter la conversion et quitter ?** s'affiche. Cliquez sur **Oui** : le fichier en cours est terminé, puis le programme se ferme. Les résultats déjà enregistrés restent en place.

## Configuration

Les changements faits dans **Config** et le choix de taille dans la fenêtre principale sont mémorisés automatiquement pour la fois suivante.

| Élément | Valeur par défaut |
|---|---|
| Format | JPG |
| Taille | Original (Largeur 640 / Hauteur 540) |
| Qualité | 75 (JPG · WEBP chacun) |
| Chemin de sortie | Dossier de Fichier Original (dossier choisi par défaut : `Bureau\ImageConverter`) |
| Thème | Système |
| Langue | Système — langue d'affichage de Windows (anglais si elle n'est pas prise en charge) |
| Maintenir et glisser | Désactivé |
| Appuyer en glissant | Alt |

## Configuration requise

- Windows 10 · Windows 11 (64 bits)
- Tout ce qu'il faut pour convertir est inclus — rien d'autre à installer. Aucun droit d'administrateur n'est nécessaire pour exécuter le programme.
- La connexion Internet ne sert qu'aux avis de nouvelle version. Toutes les conversions se font sur votre PC.

## Mises à jour

ImageConverter ne se met **pas** à jour tout seul. Au lancement (et, pour la version installée, au démarrage de Windows), il vérifie si une nouvelle version existe et affiche un avis ; en cliquant sur **Oui**, la page de téléchargement s'ouvre et le programme se ferme. Les nouvelles versions sont publiées manuellement après vérification interne et annoncées sur la [page ImageConverter](https://kilho.net/imageconverter). Consultez l'[avis sur la politique de mise à jour](https://en.kilho.net/archives/notice/2940).

## Licence

ImageConverter est un **freeware**. Utilisez‑le gratuitement et sans restriction partout — au bureau, à la maison, dans les administrations, à l'école — et redistribuez‑le librement.

## Liens

- Site web : <https://kilho.net/imageconverter>
- Forum : <https://kilho.top/forum/qna>
- X (Twitter) : <https://www.twitter.com/kilhonet>

© KILHO.NET
