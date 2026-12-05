# Atelier Trombinoscope

Outil web pour composer le trombinoscope d'une promotion : vous déposez les photos, il les recadre sur le visage, lit le nom sur le chevalet et produit un PDF A4 (16 portraits par page, prénom et nom sous chaque photo, logo CESI répété sur chaque page).

Tout se passe dans le navigateur : aucune photo n'est envoyée sur un serveur, et l'outil fonctionne même sans connexion.

## Utilisation

1. Ouvrir la page (ou le fichier `index.html`).
2. Cliquer ou glisser-déposer les photos dans « Ajouter des photos ».
3. Vérifier l'aperçu : cliquer sur un nom pour le corriger, sur la pastille « ? » pour valider une lecture incertaine.
4. Régler au besoin le titre, le logo, l'ordre et le cadrage.
5. Cliquer sur « Enregistrer le PDF ».

## Fonctionnalités

- Grille A4 portrait avec 3, 4, 5 ou 6 photos par ligne (9, 16, 25 ou 36 portraits par page, 16 par défaut), autant de pages que nécessaire.
- Recadrage automatique à hauteur d'épaules, visage centré (réglable de « Serré » à « Large »).
- Lecture automatique du prénom et du NOM sur le chevalet (OCR), avec relecture d'une zone entourée à la main si besoin.
- Liste d'apprenants facultative pour corriger l'orthographe des lectures approximatives.
- Titre en haut de chaque page, logo CESI par défaut (remplaçable, à gauche ou à droite).
- Tri par nom de famille, prénom ou nom de fichier.
- Export du PDF, et d'un ZIP des photos renommées `prenom-nom.jpg` (avec ou sans accents).

## Sans lecture du chevalet

Décochez « Lire le nom sur le chevalet » si vos fichiers sont déjà nommés `prenom-nom.jpg`. Le premier tiret sépare le prénom du nom : `jean-baptiste-morel.jpg` donne donc « Jean » et « Baptiste Morel ». Pour un prénom composé, corrigez le nom directement dans l'aperçu ou utilisez la lecture du chevalet.

## Limites connues

- La détection de visage est faite pour de vraies photos. Quand aucun visage n'est trouvé, le cadrage est centré par défaut et un repère orange le signale.
- La lecture OCR peut perdre une majuscule accentuée (« Élodie » devient « Elodie ») : corrigez dans l'aperçu ou fournissez la liste des apprenants.

## Publication sur GitHub Pages

Le fichier HTML est autonome : polices, logo, génération du PDF, détection de visage et OCR (avec le français) sont embarqués, rien n'est chargé depuis un CDN.

1. Placer le fichier à la racine du dépôt sous le nom `index.html`.
2. *Settings → Pages* : « Deploy from a branch », branche `main`, dossier `/ (root)`.
3. Le site est disponible sur `https://<utilisateur>.github.io/<dépôt>/`.

## Technique

- Un seul fichier HTML, sans étape de build.
- PDF : jsPDF. Détection de visage : pico.js. OCR : Tesseract.js.
- Interface selon la charte graphique « Le Tour de France de CESI » (police Figtree).

## Auteur

Mickaël Murmann, CESI Strasbourg.
