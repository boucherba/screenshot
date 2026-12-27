# 📸 Screenshot Gallery

Une galerie web personnelle pour retrouver, organiser et consulter toutes ses captures d'écran depuis un navigateur, directement à partir d'un dossier local.

![HTML](https://img.shields.io/badge/HTML-5-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-3-1572B6?logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/Hébergement-GitHub%20Pages-222222)

## 📖 Sommaire

- [Problématique](#-problématique)
- [Solution](#-solution)
- [Fonctionnalités](#-fonctionnalités)
- [Installation](#-installation)
- [Utilisation](#-utilisation)
- [Architecture technique](#-architecture-technique)
- [Confidentialité](#-confidentialité)
- [Compatibilité et limites](#-compatibilité-et-limites)
- [Évolutions envisagées](#-évolutions-envisagées)

## 🎯 Problématique

Lors d'une utilisation quotidienne de mon ordinateur, je réalise de nombreuses captures d'écran : informations importantes, extraits de code, documents, erreurs, idées, pages web, etc.

Au fil des jours, ces images s'accumulent dans différents dossiers. Il devient alors difficile de retrouver rapidement une ancienne capture, de se rappeler quand elle a été enregistrée ou de naviguer efficacement parmi des centaines de fichiers.

## 💡 Solution

**Screenshot Gallery** propose une interface web permettant de sélectionner un dossier sur son ordinateur et d'afficher automatiquement toutes les images qu'il contient, y compris celles présentes dans les sous-dossiers.

L'objectif est de transformer un simple dossier d'images en une bibliothèque visuelle facile à consulter.

Le site peut être hébergé gratuitement sur GitHub Pages. Seule l'interface est hébergée : les captures d'écran restent stockées localement sur l'ordinateur.

Aucun serveur backend, aucune base de données, aucun compte utilisateur et aucun envoi des images ne sont nécessaires.

## ✨ Fonctionnalités

### 📁 1. Sélection d'un dossier local

- Sélection interactive d'un dossier depuis le navigateur.
- Lecture des images dans le dossier sélectionné et dans tous ses sous-dossiers.
- Détection des fichiers image grâce à leur type MIME ou à leur extension.
- Affichage du nom du dossier actuellement ouvert.
- Possibilité de changer de dossier à tout moment.
- Bouton d'actualisation permettant de récupérer les captures ajoutées depuis la dernière lecture.

Les fichiers non reconnus comme images sont ignorés.

Par exemple, la galerie peut explorer une structure de fichiers comme celle-ci :

```text
Captures d'écran/
├── Capture-001.png
├── Capture-002.png
├── Travail/
│   ├── Terminal.png
│   └── Documentation.png
└── Personnel/
    ├── Idee.png
    └── Navigateur.jpg
```

### 🖼️ 2. Galerie d'images

Toutes les captures sont présentées dans une grille de miniatures.

Chaque carte contient :

- Un aperçu de l'image, lorsque le navigateur sait la décoder.
- Le nom du fichier.
- Son heure de dernière modification si le regroupement par jour est activé, ou sa date dans le cas contraire.
- Sa taille.

Le survol d'une carte permet également d'identifier son chemin relatif. Les images conservent leurs proportions et ne sont pas étirées pour remplir les miniatures.

Un curseur permet de modifier la taille des miniatures sur ordinateur : une grille dense pour parcourir rapidement beaucoup de fichiers ou des miniatures plus grandes pour mieux distinguer leur contenu.

### 📅 3. Regroupement par journée

La galerie peut regrouper les images selon leur date de dernière modification.

```text
Dimanche 27 décembre 2026
  ├── Screenshot_01.png
  ├── Screenshot_02.png
  └── Screenshot_03.png

Samedi 26 décembre 2026
  ├── Terminal.png
  └── Dashboard.png
```

Chaque groupe affiche la date et le nombre d'images correspondantes. Le regroupement est activé par défaut et peut être désactivé pour afficher une grille continue.

> La date utilisée est la dernière modification du fichier, et non nécessairement sa date de création ou l'heure exacte de la capture d'écran.

### 🔎 4. Recherche instantanée

Une barre de recherche permet de retrouver une capture par son nom de fichier ou son chemin relatif.

La recherche s'effectue à mesure que l'utilisateur saisit du texte. Elle ne tient pas compte des majuscules et minuscules.

Exemples :

| Recherche | Résultat possible |
| --- | --- |
| `terminal` | `Travail/Terminal.png` |
| `2026-12-27` | `Screenshot_2026-12-27.png` |
| `.jpg` | Images dont le nom contient cette extension |
| `Travail` | Images situées dans un chemin contenant Travail |

La recherche porte uniquement sur les noms et chemins de fichiers. Elle ne reconnaît pas le texte présent à l'intérieur des images.

### 🔃 5. Options de tri

Plusieurs modes de tri sont disponibles :

| Mode | Description |
| --- | --- |
| Plus récentes | Dernière modification, de la plus récente à la plus ancienne. |
| Plus anciennes | Dernière modification, de la plus ancienne à la plus récente. |
| Nom (A–Z) | Ordre alphabétique et numérique selon le chemin relatif. |
| Plus volumineuses | Taille du fichier, de la plus grande à la plus petite. |

Lorsque le regroupement par journée est activé, les journées restent ordonnées chronologiquement (du plus récent au plus ancien, sauf avec le tri « Plus anciennes »). Le tri choisi s'applique à l'intérieur de chaque journée.

Pour un tri global par taille ou par nom, il suffit de désactiver le regroupement.

### 🗓️ 6. Filtrage par période

Il est possible de limiter l'affichage à une période :

- Toutes les dates.
- Aujourd'hui.
- Les 7 derniers jours.
- Les 30 derniers jours.

Les périodes sont calculées selon le calendrier local de l'appareil et incluent la journée en cours.

Les filtres peuvent être combinés avec la recherche, le tri et la navigation dans les dossiers.

### 🗂️ 7. Navigation dans les sous-dossiers

La barre latérale sur ordinateur présente une bibliothèque contenant :

- Toutes les images du dossier principal et de ses sous-dossiers.
- La liste des dossiers contenant des images.
- Le nombre d'images directement présentes dans chaque dossier.

Un clic sur un dossier affiche uniquement les images qui s'y trouvent directement. Un clic sur **Toutes les images** réinitialise ce filtre.

### 🔍 8. Visionneuse intégrée

Un clic sur une miniature ouvre l'image dans une visionneuse grand format.

Les outils disponibles sont :

- Affichage de l'image en conservant ses proportions.
- Passage à l'image précédente ou suivante dans les résultats filtrés.
- Zoom et dézoom.
- Ajustement automatique à la taille de la fenêtre.
- Mode plein écran, si le navigateur l'autorise.
- Téléchargement du fichier original.
- Consultation du nom, du chemin, de la date, de l'heure et de la taille du fichier.
- Indicateur de position, par exemple `3 / 25`.

### ⌨️ 9. Raccourcis clavier

Lorsque la visionneuse est ouverte :

| Touche | Action |
| --- | --- |
| ← | Image précédente |
| → | Image suivante |
| + ou = | Zoomer |
| - | Dézoomer |
| 0 | Ajuster l'image à la fenêtre |
| Échap | Fermer la visionneuse ou quitter le plein écran selon le navigateur |

### 📊 10. Informations et statistiques

L'interface affiche :

- Le nombre total d'images détectées dans le dossier sélectionné.
- La taille totale de ces fichiers.
- Le nombre d'images correspondant aux filtres actifs.
- Le nombre d'images dans chaque dossier et chaque journée.

La taille des fichiers est représentée en octets, Ko, Mo, Go ou To.

### 🌙 11. Personnalisation de l'interface

- Mode sombre par défaut.
- Mode clair alternatif.
- Taille réglable des miniatures sur ordinateur.
- Activation ou désactivation du regroupement par jour.
- Mémorisation locale du mode d'affichage, du tri, du regroupement et de la taille des miniatures.

Ces préférences sont enregistrées dans le stockage local du navigateur afin d'être restaurées lors d'une prochaine visite.

### ⚡ 12. Gestion des grandes collections

Pour éviter de créer immédiatement des milliers de miniatures :

- Les 120 premières images correspondant aux filtres sont affichées.
- Le bouton **Afficher plus** ajoute jusqu'à 120 images supplémentaires à chaque clic.
- Les miniatures utilisent le chargement différé natif du navigateur (`loading="lazy"`).
- Les images sont affichées à partir des fichiers locaux grâce aux URL d'objet (`blob:`).
- Les URL créées sont libérées lorsqu'un nouveau dossier est chargé.

L'ensemble du dossier est néanmoins analysé au départ afin de calculer les statistiques et permettre la recherche et le tri.

### 🔄 13. Actualisation de la galerie

Lorsqu'une nouvelle capture d'écran est enregistrée dans le dossier sélectionné, le bouton **Actualiser** permet de relire ce dossier.

Avec l'API File System Access, et tant que la permission reste disponible, le dossier peut être relu directement. Sinon, le navigateur invite l'utilisateur à le sélectionner de nouveau.

L'application ne surveille pas automatiquement les changements sur le disque en temps réel.

## 🚀 Installation

### Option 1 — Utilisation locale

1. Télécharger le fichier `index.html`.
2. L'ouvrir avec son navigateur web, idéalement Chrome ou Microsoft Edge.
3. Cliquer sur **Choisir un dossier**.
4. Sélectionner le dossier contenant ses captures d'écran.

Aucune installation de logiciel, de dépendance ou de serveur n'est requise.

### Option 2 — Déploiement sur GitHub Pages

1. Créer un dépôt GitHub nommé `screenshot-gallery`.
2. Ajouter les fichiers `index.html` et `README.md` à la racine du dépôt.
3. Valider les fichiers sur la branche `main`.
4. Ouvrir les paramètres du dépôt (**Settings**).
5. Accéder à la section **Pages**.
6. Dans **Build and deployment**, sélectionner :
   - Source : **Deploy from a branch**
   - Branch : **main**
   - Folder : **/ (root)**
7. Cliquer sur **Save** puis attendre la fin du déploiement.

L'URL publique du site sera généralement de la forme :

```text
https://TON-PSEUDO.github.io/screenshot-gallery/
```

Remplacer `TON-PSEUDO` par son nom d'utilisateur GitHub.

> Ne pas ajouter ses captures d'écran personnelles au dépôt GitHub. Seuls les fichiers de l'application doivent y être publiés.

## 🖱️ Utilisation

### Parcourir ses captures d'écran

1. Ouvrir la galerie.
2. Sélectionner son dossier de captures.
3. Consulter les images regroupées par jour.
4. Utiliser les sous-dossiers, le filtre de période ou la recherche pour affiner les résultats.
5. Cliquer sur une image pour l'afficher en grand.

### Retrouver une ancienne capture

Par exemple, pour retrouver une capture du terminal enregistrée au cours du mois :

1. Choisir la période **30 derniers jours**.
2. Saisir `terminal` dans le champ de recherche.
3. Choisir le tri **Plus récentes**.
4. Ouvrir le résultat correspondant.

### Ajouter de nouvelles captures

Enregistrer normalement les nouvelles captures dans le dossier d'origine, puis cliquer sur **Actualiser** dans la galerie. Aucun import manuel vers GitHub n'est nécessaire.

## 🛠️ Architecture technique

### Technologies

| Technologie | Rôle |
| --- | --- |
| HTML5 | Structure de l'interface. |
| CSS3 | Mise en page responsive, thèmes et grille d'images. |
| JavaScript natif | Lecture des fichiers, recherche, filtrage, tri et visionneuse. |
| File System Access API | Sélection et relecture d'un dossier dans les navigateurs compatibles. |
| File API et `webkitdirectory` | Solution alternative pour lire les fichiers d'un dossier sélectionné. |
| URL d'objet (`blob:`) | Affichage des images locales sans hébergement. |
| localStorage | Conservation des préférences d'interface. |
| GitHub Pages | Hébergement statique facultatif de l'application. |

### Structure du dépôt

```text
screenshot-gallery/
├── index.html    # Interface, styles et logique JavaScript
└── README.md     # Documentation du projet
```

L'ensemble de l'application est contenu dans un seul fichier HTML, sans bibliothèque JavaScript externe ni étape de compilation.

### Fonctionnement

```mermaid
flowchart TD
    A["Ouverture de la galerie"] --> B["Sélection d'un dossier local"]
    B --> C["Lecture des fichiers et sous-dossiers"]
    C --> D["Détection des images et lecture des métadonnées"]
    D --> E["Recherche, filtres et tri"]
    E --> F["Affichage des miniatures"]
    F --> G["Visionneuse intégrée"]
    H["Actualiser"] --> C
```

## 🔒 Confidentialité

Le projet est conçu pour fonctionner localement dans le navigateur.

- Les captures d'écran ne sont pas envoyées à GitHub Pages.
- L'application ne téléverse aucune image vers un serveur.
- Aucun compte utilisateur n'est requis.
- Aucune base de données distante n'est utilisée.
- Aucun service d'analyse d'audience n'est intégré à l'application.
- Le code de la galerie n'effectue pas de requêtes réseau et inclut une Content Security Policy interdisant les connexions réseau.
- La sélection du dossier est déclenchée par l'utilisateur et les fichiers sont accessibles uniquement dans les limites des permissions accordées au navigateur.
- L'application lit les images ; elle ne les modifie, ne les renomme et ne les supprime pas.

Seuls les réglages d'interface sont enregistrés via `localStorage`. Les fichiers d'origine restent sur l'ordinateur.

Si le site est hébergé sur GitHub Pages, la plateforme peut naturellement recevoir les requêtes habituelles nécessaires à l'affichage de la page, mais pas les images sélectionnées par la galerie.

## 🌐 Compatibilité et limites

### Navigateurs

Chrome ou Microsoft Edge récents sont recommandés pour profiter de la meilleure expérience de sélection et d'actualisation des dossiers.

Les autres navigateurs peuvent utiliser la sélection de dossier via l'élément de fichier HTML lorsque cette fonctionnalité est prise en charge. La disponibilité du plein écran et de l'accès au dossier peut varier.

L'interface s'adapte également aux petits écrans, bien que l'accès aux sous-dossiers et au réglage de la taille des miniatures soit principalement conçu pour un ordinateur.

### Formats d'images

La galerie reconnaît notamment les extensions suivantes :

```text
PNG, JPEG, JPG, JFIF, WebP, GIF, BMP, ICO,
SVG, AVIF, APNG, JXL, TIFF, HEIC, HEIF
```

La possibilité d'afficher une miniature dépend de la capacité du navigateur à décoder chaque format. Les formats non pris en charge peuvent apparaître avec la mention **Aperçu indisponible** ; le fichier original reste téléchargeable.

### Limitations actuelles

- Après un rechargement complet de la page, il faut sélectionner de nouveau le dossier.
- L'application ne détecte pas automatiquement les nouvelles captures sans actualisation.
- La date de modification peut différer de la date réelle de prise de la capture.
- La galerie n'effectue ni reconnaissance de texte, ni classification automatique du contenu des captures.
- Les fichiers ne sont pas synchronisés entre plusieurs appareils.
- Les très grandes collections peuvent consommer davantage de mémoire et nécessiter plus de temps pour leur première analyse.
- L'application n'a pas encore fait l'objet d'une validation complète sur tous les navigateurs et appareils.

## 🔮 Évolutions envisagées

Ces idées constituent une liste d'améliorations possibles et ne sont pas encore implémentées :

- [ ] Ajout de favoris.
- [ ] Création d'étiquettes et catégories personnalisées.
- [ ] Calendrier des captures avec sélection d'une journée.
- [ ] Reconnaissance locale du texte (OCR) pour rechercher dans le contenu des images.
- [ ] Détection des captures identiques ou similaires.
- [ ] Actualisation automatique lorsque le navigateur le permet.
- [ ] Mémorisation du dernier dossier, avec nouvelle autorisation si nécessaire.
- [ ] Comparaison de deux captures côte à côte.
- [ ] Export d'un inventaire des images au format CSV.
- [ ] Interface mobile améliorée pour la navigation par dossiers.

---

**Screenshot Gallery — retrouver ses captures d'écran sans les envoyer en ligne.**
