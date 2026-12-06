<p align="center"><img src="crates/app/assets/brand/arke.svg" width="96" alt="Logo d'Arke"></p>

<h1 align="center">Arke</h1>

<p align="center"><b>Un explorateur de fichiers pour Windows qui ne se fige jamais.</b><br>
Rendu par GPU, écrit en Rust, un seul petit exe.</p>

<p align="center">
  <a href="https://github.com/Koimsurai/Arke/releases"><img src="https://img.shields.io/github/v/release/Koimsurai/Arke?label=download" alt="Dernière version"></a>
  <a href="https://github.com/Koimsurai/Arke/actions/workflows/ci.yml"><img src="https://github.com/Koimsurai/Arke/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4" alt="Windows 10 et 11">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0-blue" alt="AGPL-3.0"></a>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.de.md">Deutsch</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <b>Français</b></p>

<p align="center"><img src=".github/assets/preview.png" alt="Arke affichant un dossier avec le volet de visualisation ouvert"></p>

## Pourquoi Arke

**Il reste réactif.** Le listage, le tri, les miniatures, la taille des dossiers, la recherche et les opérations sur les fichiers s'exécutent tous hors du thread de l'interface. Un partage réseau injoignable ou un dossier de 100 000 fichiers ne vous empêche pas de faire défiler, de taper ou de changer d'onglet.

**Il trouve tout, instantanément.** Arke tient un index des noms de fichiers de vos lecteurs locaux. Avec le service d'arrière-plan facultatif, il lit directement la table de fichiers maîtresse NTFS (MFT), indexe des millions de fichiers en quelques secondes et suit le journal des modifications, de sorte que l'index est à jour dès que vous l'ouvrez.

**Les opérations sur les fichiers ne vous font pas attendre.** Un dossier de 20 000 fichiers part à la Corbeille en 0,2 s au lieu de 47 s dans l'Explorateur de fichiers, et se restaure normalement. Les copies et déplacements affichent leur progression, se mettent en file d'attente sur le même lecteur, peuvent être suspendus et peuvent être annulés.

**Il est conçu pour travailler dans plusieurs dossiers à la fois.** Les onglets vivent dans une barre latérale verticale, peuvent être épinglés et enregistrés comme espaces de travail nommés. N'importe quel onglet se scinde en deux volets qui naviguent de façon synchronisée ou comparent leur contenu, et glisser un fichier sur un onglet, un favori ou un segment de chemin le dépose directement à cet endroit.

**Il respecte votre système.** Arke ne contient aucune télémétrie. Hormis le service de recherche facultatif, que Windows enregistre lors de son installation, Arke n'écrit dans le registre que si vous activez « Ouvrir les dossiers dans Arke » : il s'enregistre alors comme gestionnaire de dossiers pour votre compte Windows (uniquement sous `HKEY_CURRENT_USER\Software\Classes`), et désactiver ce réglage remet tout en place. Les extensions du shell d'autres programmes s'exécutent dans un processus séparé, de sorte qu'une extension défectueuse ne peut pas faire tomber Arke.

Si Arke vous est utile, une ⭐ sur GitHub aide d'autres personnes à le découvrir.

Arke a été présenté dans la [lettre tech hebdomadaire n° 420 de Ruan Yifeng](https://www.ruanyifeng.com/blog/2026/11/weekly-issue-420.html) et figure dans [awesome-rust](https://github.com/rust-unofficial/awesome-rust), [awesome-gpui](https://github.com/zed-industries/awesome-gpui) et sur AlternativeTo.

<p><a href="https://alternativeto.net/software/arke/about/?utm_source=badge&utm_medium=referral"><img src="https://alternativeto.net/static/badges/badge-compact-color.svg" alt="Arke sur AlternativeTo" height="40"></a></p>

## Fonctionnalités

<table>
  <tr>
    <td width="50%"><img src=".github/assets/split-view.png" alt="Un onglet scindé en deux volets, détails à gauche et icônes à droite"></td>
    <td width="50%"><img src=".github/assets/context-menu.png" alt="Menu contextuel d'Arke"></td>
  </tr>
  <tr>
    <td>Scindez n'importe quel onglet en deux volets qui naviguent de façon synchronisée ou comparent leur contenu.</td>
    <td>Un menu contextuel rapide qui lui est propre, avec le menu Windows complet à un clic.</td>
  </tr>
  <tr>
    <td width="50%"><img src=".github/assets/quick-look.png" alt="Aperçu rapide affichant un fichier Markdown"></td>
    <td width="50%"><img src=".github/assets/properties.png" alt="Fenêtre Propriétés d'Arke pour un dossier"></td>
  </tr>
  <tr>
    <td>L'Aperçu rapide (Espace) affiche le Markdown comme GitHub, ainsi que les images, les PDF, les fichiers Office et le code.</td>
    <td>Une fenêtre Propriétés qui lui est propre (Alt+Entrée) et qui indique où part l'espace d'un dossier.</td>
  </tr>
  <tr>
    <td width="50%"><img src=".github/assets/icons-light.png" alt="Affichage des icônes en thème clair"></td>
    <td width="50%"><img src=".github/assets/themes.png" alt="Paramètres de thème et de couleur d'accentuation"></td>
  </tr>
  <tr>
    <td>Affichages Détails, icônes et colonnes, avec un volet de visualisation pour la plupart des types de fichiers.</td>
    <td>Thèmes clair, sombre et gris foncé, couleurs d'accentuation, et une teinte ou une image d'arrière-plan.</td>
  </tr>
</table>

**Parcourir**
- Affichages Détails, icônes (toute taille jusqu'à 256 px, Ctrl+molette) et colonnes. En mode Détails, les dossiers peuvent se développer sur place, et vous pouvez trier selon plusieurs colonnes, réordonner les colonnes et afficher les cibles des liens. Les éléments peuvent être regroupés, et un clic sur l'en-tête d'un groupe le réduit.
- Chaque dossier mémorise son affichage et son tri.
- Onglets que vous pouvez épingler ou enregistrer comme espaces de travail. Scindez un onglet en deux volets avec un aperçu commun, une navigation synchronisée et une comparaison de dossiers. Clic molette ou Ctrl+clic sur un dossier de la barre latérale, dans Accueil ou dans la barre d'adresse pour l'ouvrir dans un nouvel onglet (Ctrl+double-clic dans la liste des fichiers) ; Ctrl+clic molette l'ouvre et y bascule.
- La zone de recherche se trouve au centre de la barre de titre et recherche dans le volet actif. Chaque volet a sa propre ligne avec le bouton Monter, son chemin et ses boutons d'affichage, de sorte qu'en affichage scindé chaque côté conserve son propre filtre.
- Faites glisser un onglet pour lui donner sa propre fenêtre, ou déposez des fichiers sur un onglet pour les copier ou les déplacer dans son dossier.
- Favoris en haut de la barre latérale et dans Accueil, sous forme de tuiles et de liste : ajoutez un dossier ou un onglet depuis son menu, ou faites-le glisser ici. Faites-les glisser pour les réordonner (les autres se décalent, comme les icônes d'applications sur un téléphone) ou hors de la liste pour les retirer, et renommez-les sans renommer le dossier. Les dossiers épinglés à l'Accès rapide de l'Explorateur de fichiers apparaissent aussi.
- Une seule fenêtre par défaut (depuis la 0.7) : les dossiers ouverts depuis d'autres applications, Win+E et un nouveau lancement d'Arke ajoutent un onglet à la fenêtre utilisée en dernier. Désactivez « Fenêtre unique » dans les paramètres pour avoir une fenêtre chacun.
- Avec « Ouverture des nouvelles fenêtres : Derniers onglets », les fenêtres ouvertes au moment où vous quittez Arke (ou quand Windows s'éteint) reviennent avec leurs onglets. Une fenêtre que vous fermez alors que d'autres restent ouvertes n'est pas conservée.
- Dossiers à ouverture automatique, une étagère pour rassembler des fichiers provenant de dossiers différents, et une page Accueil avec vos favoris, les fichiers récents, les lecteurs et les emplacements réseau, chacun avec son propre menu contextuel (les lecteurs proposent Éjecter, Formater, Nettoyage de disque et Propriétés).
- Balayez avec deux doigts sur le pavé tactile pour revenir en arrière ou avancer, comme dans un navigateur.
- La barre latérale peut être élargie en faisant glisser son bord et se réduit en une colonne d'icônes (Ctrl+B), qui peut être configurée pour s'ouvrir par-dessus le contenu lorsque vous posez le pointeur dessus (désactivé par défaut). Favoris, Ce PC et Réseau se replient chacun d'un clic sur leur titre ; Accueil, Favoris et Ce PC peuvent être masqués, et l'arborescence des dossiers suit le dossier dans lequel vous êtes. Le › devant le lecteur dans la barre de chemin mène à Accueil, Documents, n'importe quel lecteur ou un partage réseau que vous avez ouvert. Les colonnes de l'affichage en colonnes peuvent être redimensionnées.
- Échelle de l'interface de 80 % à 150 %, en plus de l'échelle propre à Windows.
- Palette de commandes (Ctrl+Shift+P) pour chaque commande, et raccourcis clavier modifiables.

**Aperçu**
- Un volet de visualisation redimensionnable et l'Aperçu rapide (Espace) pour les images (SVG aussi), les PDF, Word, Excel et PowerPoint, le texte et le code avec coloration syntaxique, le Markdown, les archives, les fichiers `.gz` et les dossiers.
- Les vidéos affichent une image et les PDF leur première page comme miniature. L'Aperçu rapide zoome sur le texte, les documents et les pages PDF (Ctrl+molette), et Espace peut ouvrir à la place un autre programme de prévisualisation, comme QuickLook.

**Recherche**
- Dès la frappe, dans ce dossier, ses sous-dossiers ou tout l'ordinateur, avec une correspondance approximative et des filtres de type, de taille et de date ([syntaxe de recherche](#syntaxe-de-recherche)).
- Recherche dans le contenu des fichiers, y compris les PDF et les documents Office, dans un dossier et ses sous-dossiers.
- Les fichiers et dossiers que vous ouvrez souvent apparaissent en premier dans les résultats sur tout l'ordinateur.

**Fichiers**
- Copie et déplacement via le moteur de shell de Windows, avec progression, annulation et rétablissement. Les opérations sur le même lecteur se mettent en file d'attente et peuvent être suspendues, avec une vérification facultative après la copie ou un transfert vers un autre programme de copie, comme TeraCopy (expérimental). De nombreux petits fichiers entre SSD locaux sont copiés plusieurs à la fois, bien plus vite qu'un par un.
- Renommage par lot, « Déplacer vers un nouveau dossier », et un menu déplacer / copier / créer un raccourci lorsque vous glissez avec le bouton droit ou déposez en maintenant Alt.
- Une fenêtre Propriétés qui lui est propre (Alt+Entrée) : tailles, répartition de l'espace d'un dossier, attributs, application d'ouverture d'un fichier, SHA-256 et déblocage des fichiers téléchargés. Celle de Windows n'est qu'à un clic. Un lecteur entier est compté en quelques secondes, à partir de l'index de recherche ou, avec le service de recherche, à partir de la table de fichiers du lecteur, comme le fait WizTree.

**Emplacements**
- Partages réseau qui échouent rapidement lorsqu'un serveur est hors ligne et affichent le dernier contenu connu ; `\\server` liste ses partages. Emplacements SFTP et WebDAV (expérimental ; en HTTP simple seulement après l'avoir autorisé pour cet emplacement). Les lecteurs réseau connectés et les emplacements réseau peuvent recevoir des noms propres, conservés uniquement dans Arke.
- OneDrive et autres dossiers cloud avec l'état de synchronisation. Les aperçus ne téléchargent jamais les fichiers disponibles en ligne uniquement.
- Les téléphones et autres appareils connectés en USB apparaissent sous Ce PC : vous pouvez les parcourir, ouvrir des fichiers et les copier sur le PC (en lecture seule pour l'instant, donc rien ne change sur l'appareil).
- Archives : aperçu et extraction des fichiers zip et 7z (même protégés par mot de passe), tar (.gz, .xz, .bz2, .zst) et RAR, compression en zip. RAR et les tar xz / bzip2 / zstd utilisent libarchive, intégrée à Windows (idéalement sous Windows 11 23H2 et plus récent).

**Windows**
- Les gros dossiers vont à la Corbeille immédiatement sur les lecteurs locaux : 20 000 fichiers en environ un quart de seconde au lieu de 40 s, puisque Windows ne vérifie pas d'abord chaque fichier. La restauration fonctionne normalement, et tout ce dont Arke ne peut pas répondre (lecteurs réseau, OneDrive, fichiers en cours d'utilisation, stratégies) est laissé à Windows. Cela se désactive dans les paramètres. Les fichiers isolés prennent quelques millisecondes chacun, soit encore deux à six fois plus vite que Windows. Lorsque la Corbeille est pleine, les éléments les plus anciens font de la place, comme dans l'Explorateur de fichiers, sans ralentir la suppression.
- Les mises à jour se téléchargent discrètement en arrière-plan et s'installent au prochain redémarrage d'Arke, jamais pendant la copie de fichiers et jamais sur une connexion à volume limité.
- Les menus s'ouvrent dans leurs propres fenêtres, comme les menus Windows : près du bord, ils dépassent de la fenêtre d'Arke au lieu d'être écrasés. Les commandes Windows que vous épinglez depuis « Plus d'options » (Git Bash, Windows Terminal, VS Code, 7-Zip, NanaZip...) apparaissent dès l'ouverture du menu, et Shift+clic droit ajoute les commandes étendues, comme dans l'Explorateur de fichiers.
- Lanceurs et scripts (Listary, ALTRun, AutoHotkey, PowerShell) peuvent lire les fenêtres, onglets et sélection d'Arke et ouvrir des dossiers via une interface JSON unique ([docs/integration.md](docs/integration.md)).
- Silencieux à l'inactivité : si rien ne change à l'écran, rien n'est redessiné, y compris lorsque la fenêtre est réduite. Les calculs de taille de dossiers, l'indexation et le service de recherche s'exécutent en priorité basse dans le mode d'efficacité de Windows, et lorsqu'il ne reste que l'icône de la zone de notification, Arke libère ses caches.
- Ouvrir facultativement (expérimental) les dossiers dans Arke au lieu de l'Explorateur de fichiers (y compris ceux ouverts depuis d'autres applications), ainsi que « Afficher dans le dossier » depuis les navigateurs et « Ouvrir l'emplacement du fichier » depuis d'autres applications. Cela enregistre Arke comme gestionnaire de dossiers pour votre compte, et c'est annulé quand vous désactivez le réglage. L'Explorateur de fichiers que vous lancez vous-même (Win+E, la barre des tâches, le menu Démarrer) reste l'Explorateur de fichiers, sauf si vous activez aussi « Win+E et l'icône de l'Explorateur de fichiers ouvrent aussi Arke ».
- Prise en charge des lecteurs d'écran, builds x64 et ARM64 (testées toutes deux sur du matériel réel), liste de raccourcis de la barre des tâches, zone de notification, éjection USB sécurisée, sauvegarde des paramètres. Anglais, chinois simplifié et traditionnel, japonais, allemand, espagnol et portugais du Brésil (les corrections de formulation sont les bienvenues dans les tickets).

*Les fonctionnalités expérimentales* sont couvertes par des tests automatisés et des serveurs de test locaux, mais pas encore largement utilisées ; voir le [journal des modifications](CHANGELOG.md). Les retours dans les tickets sont les bienvenus.

## Performances

<p align="center"><img src=".github/assets/responsive.gif" alt="Arke ouvrant un dossier de 100 000 fichiers, le faisant défiler, le retriant et le filtrant d'un coup, puis signalant un serveur hors ligne en moins d'une seconde pendant que la navigation continue (temps réel)"></p>

<p align="center"><img src=".github/assets/search-compare.gif" alt="Recherche d'un fichier dans tout C: avec l'Explorateur de fichiers, Files et Arke (vitesse 3×; le chronomètre affiche les secondes réelles)"></p>

<p align="center"><img src=".github/assets/delete-compare.gif" alt="Envoi du même dossier de 20 000 fichiers (2,48 Go) vers la Corbeille : Arke en 0,2 s, l'Explorateur de fichiers en 47,3 s, puis restauration depuis la Corbeille (vitesse 5×; les chronomètres affichent les secondes réelles)"></p>

| | Arke | Pour comparaison |
| --- | --- | --- |
| Construire l'index de tout le disque depuis zéro (environ 4 millions de fichiers) | environ 10 s, environ 130 Mo de mémoire ensuite | Everything 1.4.1 : 21 s, environ 400 Mo |
| Trouver un fichier n'importe où sur C: | les résultats apparaissent pendant la frappe | Files 4.3 : environ 26 s · Explorateur de fichiers : aucun résultat après 30 s* |
| Ouvrir un dossier de 100 000 fichiers | environ 0,7 s, 128 Mo | File Pilot 0.8.5 : 1,0–1,4 s, 563 Mo · Explorateur de fichiers : 2–3 s |
| Envoyer 20 000 fichiers (2,48 Go) à la Corbeille | 0,2 s | Explorateur de fichiers : 47,3 s |

\* Le fichier se trouvait hors des dossiers indexés par la recherche Windows. Dans ces dossiers, l'Explorateur de fichiers trouve les fichiers beaucoup plus vite.

<details>
<summary>Méthode de mesure</summary>

Un PC : Intel i9-13900, 64 Go de RAM, NVMe Samsung 990 PRO, Windows 11 (build 26200), avec l'analyse antivirus en temps réel activée, ce qui ralentit chaque programme. Les caches du système de fichiers étaient chauds.

- **Index** : le service de recherche d'Arke lisant la table de fichiers maîtresse NTFS, dans un profil vierge ; Everything 1.4.1 Lite avec son service, la taille et la date de modification indexées (les valeurs par défaut), après suppression de sa base de données. Les chiffres d'Arke proviennent de `arke --bench index`, ceux d'Everything de son journal de débogage ; la mémoire est le working set une fois l'indexation terminée.
- **Recherche** : chaque programme lancé dans `C:\` et cherchant le même nom de fichier ; le chronomètre démarre au début de la frappe. L'Explorateur de fichiers et Files s'appuient sur la recherche Windows pour les dossiers indexés et analysent le disque ailleurs.
- **Dossier** : un dossier de 100 000 fichiers générés (`cargo run -p genfiles -- 100000`), ouvert à partir d'un démarrage à froid de chaque programme ; médiane de trois exécutions après un échauffement, chronométrée jusqu'à ce que la fenêtre cesse de changer. File Pilot (bêta gratuite) n'est présent que dans ce test : il n'a pas encore de recherche sur tout le disque.
- **Corbeille** : le même dossier (20 000 fichiers dans 20 dossiers, 2,48 Go) envoyé à la Corbeille depuis chaque programme en une seule fois, chronométré depuis la touche Suppr jusqu'à ce que le dossier quitte la liste. Arke utilise sa Corbeille rapide (activée par défaut pour les lecteurs locaux) ; les deux restaurent depuis la Corbeille Windows normalement.

Vos chiffres seront différents. Arke consigne ses propres temps dans `%LOCALAPPDATA%\Arke\arke.log`.

Exécutez `arke --bench index` pour mesurer l'index sur votre machine.

</details>

## Installation

Téléchargez depuis les [Releases](https://github.com/Koimsurai/Arke/releases). Les deux téléchargements sont le même Arke, avec les mêmes fonctionnalités et mises à jour, et tous deux conservent les paramètres dans `%APPDATA%\Arke` :

- **Portable**, `arke-<version>.exe` : un seul exe sans runtime, qui s'exécute depuis n'importe quel dossier. Rien n'est installé, donc il n'apparaît ni dans le menu Démarrer ni dans Paramètres › Applications ; Paramètres › À propos › **Supprimer Arke de ce PC** le supprime.
- **Programme d'installation**, `arke-<version>-setup.exe` : installe Arke pour votre compte sans approbation administrateur, ou pour tous les utilisateurs dans Program Files, et l'ajoute au menu Démarrer et à Paramètres › Applications, où vous pouvez le désinstaller.

Sur les PC ARM64, utilisez les fichiers `-arm64` (`arke-<version>-arm64.exe`,
`arke-<version>-arm64-setup.exe`).

Avec [Scoop](https://scoop.sh) :

```bash
scoop bucket add arke https://github.com/Koimsurai/scoop-bucket
scoop install arke/arke
```

Scoop se charge ensuite de la mise à jour (`scoop update arke`), et Arke lui délègue la mise à jour.

Les builds ne sont pas encore signées numériquement, donc SmartScreen peut demander une confirmation la première fois. La signature via SignPath Foundation est en cours, voir [Politique de signature de code](#politique-de-signature-de-code).

Arke vérifie sur GitHub la présence d'une nouvelle version environ une fois par heure et n'en installe une que lorsque vous le demandez (Paramètres › À propos). Les mises à jour sont signées : Arke n'installe que les fichiers signés avec sa propre clé. Si GitHub est lent, vous pouvez définir une route de téléchargement (voir [Confidentialité](#confidentialité)).

<details>
<summary><b>Service d'arrière-plan facultatif</b></summary>

Paramètres › Recherche › Mises à jour en direct installe un petit service Windows, avec approbation administrateur. Il lit uniquement le journal des modifications et la table de fichiers maîtresse du système de fichiers, jamais le contenu des fichiers, et ne signale jamais les noms présents dans les dossiers de profil d'autres utilisateurs. Vous pouvez le retirer au même endroit.

</details>

## Syntaxe de recherche

Saisissez dans la zone de recherche (Ctrl+F). Le panneau situé dessous choisit la portée (ce dossier, les sous-dossiers ou tout l'ordinateur) et les filtres ; Tab permet d'y accéder. Ce dossier est filtré de façon approximative, donc `rprt` trouve `report`. Les sous-dossiers et tout l'ordinateur listent les noms qui contiennent les mots tels que saisis ; les noms dont seules les lettres apparaissent dans le même ordre attendent sous « Résultats similaires » jusqu'à son ouverture, et apparaissent aussitôt lorsque rien ne correspond exactement à la saisie. Commencez par `'` (`'report`) pour n'obtenir que des correspondances exactes. Les filtres peuvent aussi être saisis et combinés :

| Filtre | Exemple | Signification |
| --- | --- | --- |
| `type:` | `type:image;video`, `type:folder` | Type de fichier : folder, document, image, audio, video, archive, code, app |
| `ext:` ou `*.` | `ext:pdf;docx`, `*.png` | Extension de fichier |
| `size:` | `size:>10mb`, `size:1mb..10mb`, `size:large` | Taille du fichier (`empty`, `tiny`, `small`, `medium`, `large`, `huge`, `gigantic`, comme dans Everything) |
| `dm:` | `dm:today`, `dm:7d`, `dm:2026-11`, `dm:>2026-01-01` | Date de modification : un mot-clé, les N dernières heures / jours / semaines, ou une plage de dates |
| `file:` / `folder:` | `folder: photos` | Uniquement les fichiers ou uniquement les dossiers |
| `folder\name` | `docs\report` | Nom situé dans un dossier dont le nom correspond à `docs` |
| `content:` | `content:"due date"` | Texte à l'intérieur des fichiers, y compris les PDF et documents Office (ce dossier et ses sous-dossiers) |

Avec des filtres sans nom (`ext:pdf dm:7d`), les résultats sont listés du plus récent au plus ancien. Les mots-clés de date fonctionnent aussi dans la langue de l'interface (今天, 本周, 本週…). Sur tout l'ordinateur, ce que vous ouvrez souvent est mieux classé ; désactivez-le ou videz-le dans Paramètres › Recherche.

## Clavier

<details>
<summary>Raccourcis</summary>

| Touches | Action |
| --- | --- |
| Ctrl+T | Aller à un dossier (lieux récents, onglets ouverts et chemins) |
| Ctrl+Maj+P | Palette de commandes : rechercher n'importe quelle commande et l'exécuter ; chaque raccourci est modifiable dans Paramètres › Raccourcis clavier |
| Ctrl+N | Nouvelle fenêtre sur le dossier actuel |
| Ctrl+W · Ctrl+Maj+T | Fermer l'onglet (en affichage scindé, le côté actif) · rouvrir l'onglet fermé |
| Ctrl+Tab · Ctrl+Maj+Tab · Ctrl+1…9 | Changer d'onglet |
| Ctrl+Maj+S · Ctrl+Maj+D | Double volet : navigation synchronisée · comparer les dossiers |
| Alt+C · Alt+M | Affichage scindé : copier · déplacer la sélection vers l'autre volet |
| Ctrl+F · Ctrl+Maj+F · Ctrl+K | Rechercher dans ce dossier · dans ce dossier et ses sous-dossiers · dans tout l'ordinateur ; Tab permet d'accéder à la portée et aux filtres |
| Ctrl+L · Alt+D | Modifier le chemin |
| F6 · Maj+F6 | Zone suivante · précédente : liste des fichiers, barre latérale, barre de chemin, barre d'outils, zone de recherche |
| Tab · Maj+Tab | Arrêt suivant · précédent : chaque liste de fichiers (donc aussi l'autre volet), barre latérale, barre de chemin, chaque bouton de la barre d'outils, zone de recherche |
| Alt+← · Alt+→ · Alt+↑ | Retour · avance · monter |
| F5 · Ctrl+R | Actualiser |
| Espace | Aperçu rapide |
| F2 | Renommer (plusieurs sélectionnés : les renommer tous) |
| Maj+F10 | Menu contextuel |
| Ctrl+Maj+N | Nouveau dossier |
| Ctrl+C · Ctrl+X · Ctrl+V | Copier · couper · coller, partagés avec l'Explorateur de fichiers |
| Ctrl+Maj+C | Copier le chemin |
| Ctrl+Z · Ctrl+Y ou Ctrl+Maj+Z | Annuler · rétablir la dernière opération sur les fichiers |
| Ctrl+Maj+A | Ajouter à l'étagère |
| Suppr · Maj+Suppr | Mettre à la Corbeille · supprimer définitivement |
| Ctrl+H | Afficher les éléments masqués |
| Ctrl+Maj+1…4 · Ctrl+Maj+6 | Icônes, de très grandes à petites · affichage Détails |
| Ctrl+, | Paramètres |

</details>

## Accessibilité

Arke fonctionne avec les lecteurs d'écran de Windows via UI Automation, l'interface qu'utilisent Narrateur et NVDA ; JAWS devrait aussi fonctionner. Il a été testé avec NVDA et avec des outils UI Automation. Les retours de personnes qui utilisent un lecteur d'écran au quotidien sont très bienvenus, y compris pour les autres lecteurs d'écran.

Ce qui fonctionne, au clavier et avec un lecteur d'écran : la liste des fichiers, la barre latérale, les onglets, la barre de chemin, la barre d'outils, la recherche, les Paramètres, les menus et la fenêtre Propriétés. F6 et Shift+F6 permettent de passer d'une zone à l'autre. Certaines boîtes de dialogue n'ont pas encore été vérifiées.

Le [guide du clavier](docs/keyboard.md) liste chaque raccourci par zone. Si quelque chose est inaccessible ou n'est pas annoncé, merci d'[ouvrir un ticket](https://github.com/Koimsurai/Arke/issues) en indiquant votre lecteur d'écran et sa version.

## FAQ

<details>
<summary><b>L'AGPL me concerne-t-il si j'utilise seulement Arke, à la maison ou au travail ?</b></summary>

Non. La licence n'ajoute des obligations que lorsque vous distribuez une version modifiée d'Arke (ou que vous la proposez sur un réseau) ; l'utiliser, y compris dans une entreprise, n'en entraîne aucune.

</details>

<details>
<summary><b>Que modifie-t-il sur mon système ?</b></summary>

Rien, sauf si vous le demandez. L'installation du service de recherche facultatif (avec votre approbation) l'enregistre auprès de Windows, qui range les services sous
`HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\ArkeIndex`. Par ailleurs, la seule modification du registre est le réglage facultatif « Ouvrir les dossiers dans Arke », qui enregistre Arke comme gestionnaire de dossiers pour votre compte Windows, uniquement sous `HKEY_CURRENT_USER\Software\Classes` : les verbes `open` et `explore` de `Folder` (ainsi, chaque dossier ouvert par le shell, y compris « Afficher dans le dossier » des navigateurs et des éditeurs, lance Arke au lieu de l'Explorateur de fichiers ; ce qu'Arke ne peut pas afficher, comme le Panneau de configuration, est transmis directement à l'Explorateur) et, uniquement avec « Win+E et l'icône de l'Explorateur de fichiers ouvrent aussi Arke », le gestionnaire de Win+E. Ce qui existait avant est sauvegardé dans `%APPDATA%\Arke\folder-handler-backup.json` et rétabli à l'identique lorsque vous désactivez le réglage ou exécutez `arke --restore-explorer`. Les programmes lancés en administrateur (« Ouvrir l'emplacement du fichier » du Gestionnaire des tâches, par exemple) ne lisent pas les enregistrements par utilisateur ; activer le réglage demande donc aussi une fois l'approbation administrateur pour enregistrer la classe COM d'ouverture de dossiers d'Arke sous `HKEY_LOCAL_MACHINE\Software\Classes` (`CLSID` et `AppID` `{8F3B6C21-4E7A-4D2B-9C5E-A1D04F7E3340}`, avec « exécuter en tant qu'utilisateur connecté », de sorte qu'Arke ne s'exécute jamais en administrateur) ; le programme d'installation pour tous les utilisateurs l'écrit lui-même. Si vous refusez, seuls ces programmes continuent d'utiliser l'Explorateur de fichiers ; désactiver le réglage ou supprimer Arke demande de le retirer à nouveau. Arke surveille aussi les nouvelles fenêtres de l'Explorateur pour les cas qu'un enregistrement ne peut pas atteindre, comme `explorer.exe /select,...`. Sur les PC où Windows envoie Win+E directement à l'Explorateur de fichiers sans passer par cet enregistrement (une modification que Windows déploie depuis fin 2026), Arke intercepte Win+E avec un crochet clavier pendant son exécution en arrière-plan : il ne réagit à E que lorsqu'une touche Windows est maintenue enfoncée et n'enregistre rien. Les paramètres se trouvent dans `%APPDATA%\Arke`, l'index de recherche, le journal et les mises à jour téléchargées dans `%LOCALAPPDATA%\Arke`. « Démarrer à l'ouverture de session Windows » est un raccourci dans votre dossier Démarrage, et « Afficher Arke dans le menu Démarrer » un raccourci dans votre dossier du menu Démarrer. Les mots de passe des emplacements SFTP et WebDAV sont confiés au Gestionnaire d'identification Windows, et uniquement si vous cochez « Mémoriser ». Le service de recherche facultatif et la classe pour les programmes lancés en administrateur décrits ci-dessus sont les seules parties qui nécessitent l'approbation administrateur. Le programme d'installation, si vous l'utilisez, ajoute l'entrée de désinstallation que Windows affiche dans Paramètres › Applications (pour votre compte, ou pour tous les utilisateurs si vous l'installez ainsi) et ne demande d'approbation que pour une installation pour tous les utilisateurs.

</details>

<details>
<summary><b>Comment le supprimer complètement ?</b></summary>

Paramètres › À propos › **Supprimer Arke de ce PC**. Cela supprime le service de recherche si vous l'avez installé (Windows demande l'approbation administrateur pour cette partie), les raccourcis du menu Démarrer et de « Démarrer à l'ouverture de session Windows », les mots de passe SFTP et WebDAV enregistrés, la liste de raccourcis de la barre des tâches, `%LOCALAPPDATA%\Arke`, `%APPDATA%\Arke` (sauf si vous cochez « Conserver mes paramètres ») et enfin l'exe lui-même, puis affiche ce qui a été supprimé.

Depuis un terminal ou un script : `arke --uninstall`, avec `--keep-settings`, `--quiet` (sans boîtes de dialogue, seule l'invite administrateur pour le service) ou `--dry-run` (liste seulement ce qui serait supprimé). Installé avec Scoop ou winget (une fois Arke disponible sur winget) ? `arke --uninstall` laisse l'exe au gestionnaire de paquets ; supprimez-le avec `scoop uninstall arke` ou `winget uninstall Koimsurai.Arke`.

Cela désactive aussi « Ouvrir les dossiers dans Arke » et rétablit le gestionnaire de dossiers précédent. Vous préférez supprimer Arke à la main ? Désactivez ce réglage (ou exécutez `arke --restore-explorer`) **avant** de supprimer l'exe, pour que les dossiers continuent de s'ouvrir dans l'Explorateur de fichiers.

</details>

<details>
<summary><b>Pourquoi SmartScreen ou mon antivirus le signalent-ils ?</b></summary>

Les builds ne sont pas encore signées numériquement, et un nouvel exe non signé n'a aucune réputation auprès de SmartScreen. Chaque version est accompagnée, dans ses notes, d'une somme de contrôle SHA-256 et d'une analyse VirusTotal des exe, et vous pouvez toujours la compiler vous-même depuis les sources. Pour les versions postérieures à 0.1.0, `gh attestation verify arke-<version>.exe -R Koimsurai/Arke` confirme qu'un exe a été compilé par le workflow de publication de ce dépôt.

Certains antivirus bloquent chaque nouvelle version tant que vous ne l'avez pas autorisée. S'il arrête la nouvelle version au redémarrage d'Arke après une mise à jour, Arke rétablit la version que vous aviez et le signale ; autorisez `arke.exe` dans votre antivirus, puis mettez à jour à nouveau.

</details>

<details>
<summary><b>Y aura-t-il une version Linux ou macOS ?</b></summary>

Pas pour l'instant. `crates/core` est en grande partie indépendant de la plateforme, mais les parties qui rendent Arke rapide sous Windows (l'index MFT, l'intégration au shell) sont propres à Windows. Dites-moi dans un ticket ce dont vous auriez besoin.

</details>

## Ce qu'Arke ne fera pas

Certaines demandes reviennent sans cesse, et la réponse est définitive. Voici ce qu'Arke ne fera pas, pourquoi, et quoi utiliser à la place, afin que vous n'ayez pas à ouvrir un ticket et attendre la même réponse. Les tickets qui demandent ces choses sont fermés avec un lien vers cette section.

### Plugins ou extensions qui s'exécutent dans Arke

Arke remplace un programme que vous ouvrez des centaines de fois par jour. Quand du code à l'intérieur se comporte mal, se fige ou plante, c'est Arke qui semble défaillant, et l'on ne sait pas à qui était ce code. Une API de plugins devrait aussi rester compatible pendant des années, et avec un seul mainteneur, elle bloquerait chaque modification du code d'Arke lui-même. C'est pourquoi même les extensions du menu contextuel que Windows charge lui-même s'exécutent dans un processus séparé, jamais dans Arke. Un bac à sable n'y change rien : les commandes, panneaux et paramètres d'un plugin resteraient dans les menus, la barre latérale et les opérations sur les fichiers d'Arke.

**À la place :** d'autres programmes travaillent avec Arke depuis l'extérieur, via l'[API d'intégration](docs/integration.md) (lire ce qu'Arke affiche, ouvrir un dossier, exécuter une commande), comme les lanceurs et les scripts travaillent avec Everything. Ajouts prévus : une recherche en lecture seule dans l'index d'Arke, des notifications lorsque le dossier ou la sélection change, et des commandes personnalisées qui exécutent un programme de votre choix sur les fichiers sélectionnés, depuis le menu contextuel ou la barre d'outils. Vers la version 1.0, il y aura aussi un endroit qui recense les outils de la communauté construits dessus.

### Injecter du code dans d'autres programmes

Arke n'injecte pas de code dans d'autres processus et ne remplace pas les composants de Windows. Il ne remplacera donc pas les boîtes de dialogue Ouvrir et Enregistrer des autres applications : ces boîtes s'exécutent dans chaque application, et Windows n'offre aucun moyen pris en charge de les remplacer par un autre programme. Tout outil qui le fait enregistre sa propre DLL à la place de celle du système, et les logiciels de sécurité y voient une prise de contrôle.

### S'exécuter seul en tant qu'administrateur

Arke ne s'élève pas lui-même : il s'exécute avec les droits normaux, et même lorsque quelque chose le lance en administrateur, il redémarre avec les droits normaux. Un programme exécuté en administrateur, ainsi que chaque extension du shell qu'il charge, peut modifier n'importe quoi sur votre PC, et un gestionnaire de fichiers reste ouvert toute la journée. Lorsqu'une opération nécessite les droits administrateur (coller dans Program Files, par exemple), Arke demande à Windows (UAC) pour cette seule opération, et elle s'exécute hors d'Arke.

### Prise en charge spéciale d'un seul programme

Arke ne contient aucun code écrit pour une application, un lanceur ou un client de synchronisation en particulier. Chaque outil bénéficie de la même API d'intégration et des mêmes mécanismes Windows, de sorte que la mise à jour d'un outil ne peut pas casser Arke et que tous les outils sont traités de la même manière.

### Un accès réseau que vous n'avez pas demandé

Arke ne se connecte qu'aux emplacements que vous ajoutez (partages réseau, SFTP, WebDAV) et à GitHub pour vérifier les mises à jour, que vous pouvez désactiver (voir [Confidentialité](#confidentialité)). Les téléchargements sont vérifiés par rapport à leur signature. Il n'y a aucune télémétrie, et tout ce qui enverrait des données à un service tiers reste désactivé tant que vous ne l'activez pas.

### Un navigateur web

Aucun navigateur intégré : pas de pages web dans la barre d'adresse, et pas d'aperçus HTML qui exécutent la page. Un moteur de navigateur ajouterait beaucoup de taille, de mémoire et de surface d'attaque à chaque fenêtre d'Arke.

### Un réglage pour chaque préférence

Les réglages ne sont ajoutés que lorsque les habitudes des gens se séparent nettement et qu'il n'existe aucune autre solution, pas pour transformer chaque détail en option. La façon dont je pèse les suggestions d'interface et de design est expliquée dans [À propos des suggestions d'interface et de design](https://github.com/Koimsurai/Arke/discussions/620).

### Tout ce qui ralentirait Arke

La vitesse est la raison d'être d'Arke. Une fonctionnalité qui coûte du temps à chaque dossier, à chaque clic droit ou à chaque démarrage n'est pas ajoutée, même derrière un réglage. Le travail qui peut attendre s'exécute en arrière-plan.

### Pull requests (pour l'instant)

Arke n'accepte pas encore de pull requests (voir [CONTRIBUTING](CONTRIBUTING.md)) ; je prévois de les ouvrir vers la version 1.0. D'ici là, un ticket qui décrit le problème, ou qui indique où vous avez trouvé sa cause dans le code, est plus utile.

## Signaler un problème

Le plus simple est depuis Arke : **Paramètres › À propos › Signaler un problème › Ouvrir un ticket sur GitHub**. Le rapport renseigne vos versions d'Arke et de Windows, les principaux paramètres et les dernières lignes du journal, en retirant vos noms de compte, d'ordinateur, de serveur et de fichiers. Vous pouvez aussi copier le rapport ou l'enregistrer dans un fichier pour l'envoyer autrement, et **Afficher le fichier journal** ouvre le journal lui-même.

Si Arke ne démarre pas, le journal se trouve dans `%LOCALAPPDATA%\Arke\arke.log`.

## Compiler depuis les sources

Il vous faut Windows 10 ou 11, les outils de build MSVC et rustup ; la version de la chaîne d'outils est fixée dans `rust-toolchain.toml` et installée automatiquement.

```bash
cargo arke                     # run
cargo arke -- "C:\Windows"     # open a folder
cargo nextest run --workspace  # tests
cargo lint                     # clippy, as strict as CI
```

| Chemin | |
| --- | --- |
| `crates/core` | Modèle indépendant de la plateforme : listage, tri, filtrage, recherche, index |
| `crates/formats` | Formats de fichiers pour les aperçus et la recherche dans le contenu : Office, Markdown, EXIF, encodages de texte, coloration syntaxique |
| `crates/app` | L'application GPUI, et le code Windows qui en a besoin |
| `crates/platform` | La couche système d'exploitation, sans l'application : opérations sur les fichiers, menus du shell, lecteurs, Corbeille (Windows uniquement pour l'instant) |
| `crates/ui` | Le système de design et les widgets GPUI : thème, icônes, animations, saisie de texte, popups |
| `crates/indexd` | Le service d'arrière-plan facultatif (MFT et journal USN) |
| `crates/notes` | Notes de version : le format des changesets et les journaux des modifications (la page Nouveautés et xtask) |
| `tools/xtask` | Outils de publication : changesets, versionnement, empaquetage, publication |

Arke n'accepte pas encore de pull requests, mais les rapports de bogues et les idées sont très bienvenus sous forme de [tickets](https://github.com/Koimsurai/Arke/issues). Voir [CONTRIBUTING.md](CONTRIBUTING.md) pour les conventions et le processus de publication.

## Remerciements

Arke est construit sur [GPUI](https://github.com/zed-industries/zed/tree/main/crates/gpui), le framework d'interface de l'éditeur Zed, et sur les crates open source listées dans [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md). La syntaxe de recherche reprend celle de [Everything](https://www.voidtools.com/), l'apparence doit beaucoup à l'application [Files](https://files.community/), et la barre latérale à onglets est un clin d'œil au navigateur Arc.

Merci à la communauté [LINUX DO](https://linux.do).

Le nom vient de la mythologie grecque : Arke est la sœur jumelle d'Iris, toutes deux messagères ailées.

## Politique de signature de code

Signature de code gratuite fournie par [SignPath.io](https://about.signpath.io/), certificat de [SignPath Foundation](https://signpath.org/).

- Committers et relecteurs : [Koimsurai](https://github.com/Koimsurai)
- Approbateurs : [Koimsurai](https://github.com/Koimsurai)

Seuls les exe compilés par le workflow de publication de ce dépôt sur GitHub Actions, à partir d'un commit étiqueté, sont signés, et chaque version est approuvée à la main avant d'être signée.

## Confidentialité

Arke ne collecte ni n'envoie aucune donnée sur vous ou vos fichiers. Il ne se connecte à Internet que pour vérifier sur GitHub la présence d'une nouvelle version (environ une fois par heure, désactivable dans Paramètres › À propos), pour en télécharger une lorsque vous choisissez de l'installer, et pour atteindre les partages réseau, les emplacements SFTP et WebDAV que vous ouvrez vous-même.

Si GitHub est lent ou bloqué là où vous êtes, Paramètres › À propos › Mises à jour › Route de téléchargement fait passer les vérifications et téléchargements de mises à jour par un miroir (une adresse `https://` placée devant celle de GitHub) ou par un proxy HTTP (`hôte:port`) que vous choisissez. Arke n'en fournit aucun et n'en utilise un que si vous le saisissez vous-même. La personne qui l'exploite voit votre adresse IP et la version d'Arke que vous vérifiez ou téléchargez ; rien d'autre ne passe par lui. En cas d'échec, Arke interroge GitHub directement et l'indique sous ce réglage. Arke n'installe que les téléchargements signés avec sa propre clé, de sorte qu'un miroir ou un proxy ne peut pas glisser une version modifiée ou plus ancienne.

## Licence

[AGPL-3.0](LICENSE). Les mentions des tiers se trouvent dans [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md), et les textes complets des licences des dépendances de l'exe se trouvent dans [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) (également sous Paramètres › À propos › Licences).
