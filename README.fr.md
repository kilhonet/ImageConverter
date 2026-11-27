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
- **6 formats de sortie** — JPG · PNG · GIF · WEBP · TIFF · PDF.
- **Nombreux formats d'entrée** — JPG, PNG, GIF, BMP, WEBP, TIFF, HEIC, AVIF, PSD, PDF, SVG, TGA, ICO, etc.
- **Des JPG plus légers** — MozJPEG enregistre la même qualité en moins d'octets.
- **Redimensionnement proportionnel** — Fixez seulement la largeur ou la hauteur ; l'autre suit les proportions.
- **PDF → images** — Enregistre chaque page d'un PDF de plusieurs pages comme une image distincte.
- **Réunir en un seul PDF** — Rassemble les images et les PDF de la liste dans un seul PDF, dans l'ordre de la liste.
- **Reconnu même sans extension** — Le format est lu dans le contenu du fichier, pas dans son nom.
- **Originaux protégés** — Si le nom est déjà pris, le fichier est enregistré sous `photo (1).jpg`.
- **Renommer** — Enregistrez les résultats sous le nom d'origine, ou avec un numéro séquentiel (`MyImage001`), un texte ajouté avant/après ou un nom aléatoire.
- **Regrouper sous le dossier d'origine** — Rassemblez les résultats dans un dossier comme `Converted` placé dans le dossier de chaque original.
- **Ranger après la conversion** — Retirez de la liste les fichiers convertis et envoyez les originaux convertis à la Corbeille.
- **Menu du clic droit de l'Explorateur** — Sous Windows 10 et 11, y compris dans le menu par défaut de Windows 11.
- **Glisser pour convertir** — Pendant que vous faites glisser des fichiers dans l'Explorateur, appuyez sur `Alt` : un menu de formats apparaît autour du curseur, et les déposer dessus les convertit aussitôt.
- **23 langues** — Suit le format régional de Windows, ou choisissez-en une vous‑même dans Paramètres.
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
4. Vérifiez le format de sortie. Le bouton en bas à droite l'indique, par exemple **Convertir en JPG**. Pour le changer, faites un **clic droit** sur le bouton et choisissez JPG · PNG · GIF · WEBP · TIFF · PDF.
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
| Bouton engrenage | À droite de la barre de titre (à gauche de Réduire). Ouvre la fenêtre **Paramètres** |

**Paramètres → Général**

| Élément | Rôle |
|---|---|
| **Chemin de sortie** | **Dossier du fichier d'origine** · **Sous-dossier** · un dossier choisi (par défaut `Bureau\ImageConverter`). Choisissez **Sélectionner un dossier…** pour le changer |
| **Nom du dossier** | Avec **Sous-dossier**, le nom du dossier créé dans le dossier de l'original (par défaut `Converted`) |
| **Format** | JPG · PNG · GIF · WEBP · TIFF · PDF (le même réglage que le menu du clic droit du bouton). Avec JPG · WEBP · PDF, une case de qualité (40 à 100, 75 par défaut) apparaît à côté ; la qualité est mémorisée pour chaque format |
| **Thème** | **Système** · **Clair** · **Sombre** |
| **Langue** | **Système** (format régional de Windows) ou l'une des 23 langues |
| **Lancer au démarrage** | Place l'icône de la zone de notification à l'ouverture de session Windows, pour que le glisser pour convertir soit prêt (version installée uniquement) |
| **Maintenir et glisser** | Commencer à glisser en maintenant cette touche ouvre le menu du glisser pour convertir — **Désactivé** (par défaut) · Ctrl · Shift · Alt |
| **Appuyer en glissant** | Appuyer sur cette touche pendant le glissement ouvre le menu du glisser pour convertir — Alt par défaut |

**Paramètres → Conversion**

| Élément | Rôle |
|---|---|
| **Renommer** | **Nom d'origine** (par défaut) · **Numéro séquentiel** · **Ajouter avant/après** · **Aléatoire** |
| **Nom et chiffres** | Avec **Numéro séquentiel** — le texte de début et le nombre de chiffres (1 à 6). Ex. : `MyImage` + `001` → `MyImage001`, `MyImage002` … |
| **Texte à ajouter** | Avec **Ajouter avant/après** — **Avant** ou **Après**, et le texte. Ex. : `Fix_photo`, `photo_Fix` |
| **Longueur** · **Caractères** | Avec **Aléatoire** — la longueur du nom (4 à 64, 8 par défaut) et les caractères utilisés (majuscules · minuscules · chiffres · symboles, au choix) |
| **Exemple** | Montre le nom que produira la règle actuelle |
| **Après la conversion** | **Retirer de la liste les fichiers convertis** · **Envoyer les originaux convertis à la Corbeille** |

Les changements sont enregistrés aussitôt ; appuyez sur `Esc` pour fermer la fenêtre. **À propos** affiche la version, l'auteur, le site web et la licence.

### Que faire quand…

**Convertir des photos d'iPhone (HEIC) en JPG**
Glissez les fichiers HEIC, ou le dossier qui les contient, dans la liste, laissez le format sur **JPG** et cliquez. Les photos sont enregistrées **à l'endroit** selon la rotation enregistrée par le téléphone : inutile de redresser à la main les photos couchées.

**Dimensionner des photos pour un blog ou une boutique en ligne**
Choisissez **Largeur** dans la case de taille et sélectionnez la largeur voulue, par exemple `1280`. La hauteur suit les proportions, rien n'est déformé. Pour une valeur absente de la liste, tapez simplement le nombre (1 à 30000). Les photos plus étroites que cette largeur y sont aussi amenées.

**Donner la même hauteur à toutes les images, comme des vignettes**
Choisissez **Hauteur** : tous les résultats ont la même hauteur et chaque largeur suit ses propres proportions. Pratique pour aligner sur une ligne un mélange de photos en paysage et en portrait.

**Alléger des fichiers pour les envoyer par e‑mail ou messagerie**
Avec **JPG**, MozJPEG enregistre la même qualité dans un fichier plus petit. Pour aller plus loin, baissez la case de qualité à côté de **Paramètres → Format** vers 60 et réduisez aussi la taille avec **Largeur**. L'enregistrement en **WEBP** donne généralement un fichier plus petit que le JPG.

**Conserver un fond transparent**
Les PNG, SVG et autres images avec transparence la conservent lorsqu'elles sont enregistrées en **PNG** ou **WEBP**. Le JPG ne peut pas contenir de transparence : choisissez PNG ou WEBP pour les logos et les icônes.

**Exporter un logo SVG en PNG à la taille voulue**
Ajoutez le SVG, réglez **Largeur** sur `512` par exemple, et convertissez en **PNG**. Au lieu d'agrandir une petite image, il **redessine l'image à cette taille** : elle reste nette même en grand.

**Transformer un PDF en une image par page**
Ajoutez un PDF et convertissez : chaque page est enregistrée dans un fichier numéroté — `document-001.jpg`, `document-002.jpg` … Avec **Original**, les pages sortent à la taille de l'écran ; avec **Largeur**, elles sont dessinées nettement à cette largeur. Le fond est blanc. Le statut affiche `Succès` une fois toutes les pages enregistrées.

**Réunir plusieurs photos ou documents en un seul PDF**
Faites un clic droit sur le bouton, choisissez **PDF** puis cliquez sur **Convertir en PDF** : tous les fichiers de la liste vont dans un seul PDF, **dans l'ordre de la liste**. Images et PDF peuvent être mélangés ; les pages d'un PDF y entrent telles quelles.
- Pratique pour envoyer plusieurs photos de reçus en un seul document, ou pour réunir des images numérisées avec un PDF existant.
- Le nom et l'emplacement du fichier suivent le premier fichier de la liste, et la règle **Renommer** s'applique aussi. Ex. : si `receipt1.jpg` vient en premier, vous obtenez `receipt1.pdf`.
- Le réglage de taille s'applique aux images, et les zones transparentes deviennent blanches. Mettez la case de qualité à côté de **Paramètres → Format** sur **100** pour inclure les images sans aucune perte de qualité.

**Changer un GIF animé en WEBP**
Quand le format de sortie est **GIF** ou **WEBP**, toutes les images de l'animation sont conservées. Convertir un GIF animé en WEBP garde le mouvement et réduit la taille. En JPG · PNG · TIFF, seule la première image est enregistrée.

**Enregistrer en WEBP sans aucune perte de qualité**
Réglez **Paramètres → Format** sur **WEBP** et montez la case de qualité à côté à **100** : il est enregistré sans perte. Utile pour garder une copie identique au pixel près, plus petite qu'un PNG.

**Convertir toutes les images d'un dossier**
Glissez un dossier entier : tous ses sous‑dossiers sont parcourus et seules les images sont ajoutées. Les autres fichiers, comme les documents ou les vidéos, sont écartés automatiquement, et un même fichier n'est jamais ajouté deux fois.

**Des fichiers sans extension ou avec la mauvaise**
ImageConverter lit le format dans le **contenu du fichier**, pas dans son nom. Les fichiers sans extension, ou un `.jpg` qui est en réalité un PNG, sont correctement reconnus, et le résultat reçoit la bonne extension.

**Regrouper les résultats dans un seul dossier**
Dans **Paramètres → Chemin de sortie**, choisissez l'option de dossier choisi : tous les résultats y sont placés. Par défaut, c'est `Bureau\ImageConverter`, créé lors de la conversion s'il n'existe pas encore. Choisissez **Sélectionner un dossier…** pour en prendre un autre. Pour garder les résultats à côté des originaux, choisissez **Dossier du fichier d'origine**.

**Garder les résultats dans leur propre dossier à côté des originaux**
Choisissez **Sous-dossier** dans **Paramètres → Chemin de sortie** : les résultats se regroupent dans un dossier `Converted` placé dans le dossier de chaque original. Le dossier est créé lors de la conversion s'il n'existe pas encore ; changez son nom dans la case **Nom du dossier**. Même si vous convertissez des photos de plusieurs dossiers à la fois, chaque résultat reste sous son propre dossier, sans se mêler aux originaux. Le menu de l'Explorateur et le glisser pour convertir suivent aussi ce réglage.

**Donner des noms séquentiels aux résultats**
Dans **Paramètres → Conversion → Renommer**, choisissez **Numéro séquentiel** et saisissez `MyImage` et `001` dans **Nom et chiffres** : les résultats sont enregistrés sous `MyImage001.jpg`, `MyImage002.jpg` … Si un nom est déjà pris dans le dossier de destination, il passe au numéro suivant. La case **Exemple** en dessous montre le nom à l'avance. Pour un PDF, le numéro de page suit ce nom, comme dans `MyImage001-001.jpg`.

**Marquer le nom d'origine, ou enregistrer sous un nom aléatoire**
Choisissez **Ajouter avant/après** et saisissez un texte dans **Texte à ajouter** : avec **Avant** vous obtenez `Fix_photo.jpg`, avec **Après** `photo_Fix.jpg`. **Aléatoire** enregistre sous un nom qui ne révèle pas l'original, selon la **Longueur** (4 à 64) et les **Caractères** (majuscules · minuscules · chiffres · symboles) choisis. Le renommage s'applique aussi bien dans la fenêtre principale que dans le menu de l'Explorateur et le glisser pour convertir.

**Ranger les originaux juste après la conversion**
Dans **Paramètres → Conversion → Après la conversion**, activez **Retirer de la liste les fichiers convertis** : les lignes converties avec succès quittent la liste à la fin. Activez **Envoyer les originaux convertis à la Corbeille** : chaque original converti avec succès part à la Corbeille. Rien n'est supprimé définitivement, vous pouvez donc les restaurer depuis la Corbeille ; les originaux situés là où il n'y a pas de Corbeille, comme un partage réseau, restent en place. Ces réglages s'appliquent aux conversions depuis la fenêtre principale et le menu de l'Explorateur, pas au glisser pour convertir.

**Un fichier du même nom existe déjà**
Rien n'est écrasé. Si `photo.jpg` existe, le résultat est enregistré sous `photo (1).jpg`, `photo (2).jpg`, etc. Même en réduisant un JPG en JPG, l'original reste intact.

**Convertir directement depuis l'Explorateur de fichiers**
Sélectionnez une ou plusieurs images dans l'Explorateur, clic droit → **Conversion d'image** → **Convertir en WebP**, **Convertir en PNG**, **Convertir en JPG** ou **Convertir en PDF**. Une fenêtre s'ouvre avec ces fichiers : choisissez une taille et cliquez sur le bouton. **Convertir en PDF** réunit tous les fichiers sélectionnés en un seul PDF.
- Les résultats sont enregistrés dans le **même dossier que les originaux** (dans son sous-dossier si le **Chemin de sortie** est **Sous-dossier**), et la fenêtre se ferme d'elle‑même une fois terminé.
- Faites un clic droit sur d'autres fichiers et convertissez à nouveau : chacun ouvre sa propre fenêtre, ils peuvent donc tourner en même temps.
- Le menu apparaît quand vous sélectionnez des fichiers JPG · PNG · GIF · BMP · WEBP · TIFF · HEIC · AVIF · PSD · PDF · SVG · TGA.

**Convertir en faisant glisser, sans ouvrir la fenêtre**
Pendant que vous faites glisser des images ou des dossiers dans l'Explorateur, appuyez une fois sur `Alt` : un menu rond à six cases — JPG · PNG · GIF · WEBP · TIFF · PDF — apparaît autour du curseur. Relâchez le bouton de la souris sur la case voulue et la conversion démarre aussitôt. Relâcher sur **PDF** réunit tous les fichiers glissés en un seul PDF.
- Les résultats sont enregistrés dans le **même dossier que les originaux** (dans son sous-dossier si le **Chemin de sortie** est **Sous-dossier**), avec la taille, la qualité et le renommage enregistrés dans ImageConverter.
- Le menu se réduit en anneau de progression pendant le travail et laisse un ✓ à la fin.
- Déposer au centre du menu ne fait rien. Pendant une conversion, cliquez sur l'anneau ou appuyez sur `Esc` pour l'arrêter.
- Les touches se changent dans **Paramètres**. **Appuyer en glissant** (Alt par défaut) est la touche pressée en cours de glissement ; **Maintenir et glisser** (**Désactivé** par défaut) est celle que l'on maintient avant de commencer à glisser. Chacune peut être Ctrl · Shift · Alt, ou **Désactivé**.

**L'ouvrir vite depuis la zone de notification**
La version installée place une icône ImageConverter dans la zone de notification au démarrage de Windows. Cliquez dessus pour ouvrir ImageConverter, ou pour ramener sa fenêtre au premier plan s'il est déjà ouvert. Clic droit sur l'icône puis **Quitter** pour la fermer ; le glisser pour convertir est alors en pause jusqu'à son retour. Si vous désactivez **Paramètres → Lancer au démarrage**, l'icône n'apparaît plus à partir de la prochaine ouverture de session.

**Utiliser un écran sombre**
Choisissez **Sombre** dans **Paramètres → Thème**. Avec **Système**, il suit le réglage clair · sombre de Windows.

**Afficher l'écran dans une autre langue**
Choisissez une langue dans **Paramètres → Langue** et l'écran passe aussitôt à cette langue. Avec **Système**, il suit le format régional de Windows.

**Produire les mêmes photos dans plusieurs formats**
La liste reste après la conversion (sauf si **Retirer de la liste les fichiers convertis** est activé). Faites un clic droit sur le bouton, changez de format et cliquez à nouveau pour obtenir les mêmes fichiers dans un autre format.

**Ranger la liste**
Sélectionnez les lignes à retirer (`Ctrl` · `Shift` pour plusieurs), faites un clic droit sur la liste et choisissez **Supprimer**. Pour tout vider, choisissez **Tout supprimer**. Les lignes sont seulement retirées de la liste ; les fichiers eux‑mêmes ne sont pas supprimés.

**Arrêter en cours de conversion**
Fermez la fenêtre : la question **Arrêter la conversion et quitter ?** s'affiche. Cliquez sur **Oui** : le fichier en cours est terminé, puis le programme se ferme. Les résultats déjà enregistrés restent en place.

## Configuration

Les changements faits dans **Paramètres** et le choix de taille dans la fenêtre principale sont mémorisés automatiquement pour la fois suivante.

| Élément | Valeur par défaut |
|---|---|
| Format | JPG |
| Taille | Original (Largeur 640 / Hauteur 540) |
| Qualité | 75 (JPG · WEBP · PDF chacun) |
| Chemin de sortie | Dossier du fichier d'origine (dossier choisi par défaut : `Bureau\ImageConverter`) |
| Nom du dossier | `Converted` |
| Renommer | Nom d'origine |
| Après la conversion | Les deux désactivés |
| Thème | Système |
| Langue | Système — format régional de Windows (anglais si la langue n'est pas prise en charge) |
| Lancer au démarrage | Activé (version installée) |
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
