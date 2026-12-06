# Le Clément de l'Avent de Calendrier 🎄

Calendrier de l'Avent en Vue.js 3 (un seul fichier `index.html`, sans compilation). Les 24 cases, de tailles variées, forment un rectangle : 6×8 sur grand écran, 4×12 sur mobile. Chaque case s'ouvre à partir de son jour de décembre et lance sa musique dans le lecteur intégré à la page.

## Publier sur GitHub Pages

1. Créez un dépôt GitHub et déposez `index.html` à sa racine.
2. Dans **Settings → Pages**, choisissez *Deploy from a branch*, la branche `main` et le dossier `/ (root)`.
3. Le site sera disponible sur `https://<votre-pseudo>.github.io/<nom-du-depot>/`.

> ⚠️ Si vous ouvrez `index.html` en double-cliquant dessus (adresse en `file://`), YouTube refuse de lire les vidéos dans la page. Pour tester sur votre ordinateur, lancez `python3 -m http.server` dans le dossier, puis ouvrez `http://localhost:8000`.

## Le lecteur

- Lecture/pause, barre de progression, volume, jour précédent et jour suivant.
- Le bouton ▾ (ou la touche Échap) réduit le lecteur en bas de l'écran : la musique continue pendant qu'on regarde le calendrier.
- La case en cours de lecture affiche un petit égaliseur animé.

## Personnaliser

- **Musiques** : modifiez le tableau `MUSIQUES` (une ligne par jour ; `id` = la partie après `v=` dans l'URL YouTube). Choisissez des vidéos dont l'intégration est autorisée.
- **Disposition des cases** : l'objet `DISPOSITIONS` indique pour chaque jour sa colonne, sa ligne, sa largeur et sa hauteur.
- **Tester un autre jour** : ajoutez `?jour=15` à l'URL pour simuler le 15 décembre.
