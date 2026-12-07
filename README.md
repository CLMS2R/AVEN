# Le Clément de l'Avent de Calendrier 🎄

Calendrier de l'Avent en Vue.js 3 (un seul fichier `index.html`, sans compilation), hébergé sur GitHub Pages et relié à une base de données Supabase.

- **Musiques cachées** : elles sont rangées dans la base, pas dans le code. Le serveur ne donne un jour qu'à partir de sa date (heure de Paris). Même en fouillant le site, il est impossible de les voir à l'avance.
- **Gestion des musiques** : modifiez-les dans Supabase, sans toucher au code.
- **Suivi des visiteurs** : cases ouvertes (retrouvées d'une visite à l'autre), likes, temps d'écoute et statistiques.

## 1. Créer la base Supabase

1. Créez un compte et un projet gratuits sur [supabase.com](https://supabase.com).
2. Ouvrez **SQL Editor → New query**, collez le contenu de `supabase/schema.sql`, puis cliquez sur **Run**.
3. Faites de même avec le fichier privé `musiques-prive.sql` pour remplir les 24 musiques.
   **Ne mettez jamais ce fichier sur GitHub** : il contient la liste en clair.

## 2. Relier le site à la base

1. Dans Supabase, ouvrez **Project Settings → API Keys** et copiez :
   - l'URL du projet (`https://xxxx.supabase.co`, aussi visible dans **Data API**) ;
   - la clé **publishable** (`sb_publishable_…`) ou, à défaut, l'ancienne clé **anon**.
2. En haut du script de `index.html`, renseignez :
   ```js
   const SUPABASE_URL = 'https://xxxx.supabase.co';
   const SUPABASE_CLE = 'sb_publishable_…';
   ```
   Cette clé est faite pour être publique : le site ne peut rien faire d'autre qu'appeler les quatre fonctions prévues (`calendrier`, `ouvrir`, `aimer`, `ecouter`). Les tables elles-mêmes lui sont fermées.
   ⚠️ N'utilisez **jamais** la clé *secret* ni l'ancienne clé *service_role* dans la page.

## 3. Publier sur GitHub Pages

Déposez `index.html` (et si vous voulez ce README et le dossier `supabase/`) à la racine du dépôt, puis **Settings → Pages → Deploy from a branch → main / (root)**.

> Si vous ouvrez `index.html` en double-cliquant dessus (adresse en `file://`), YouTube refuse de lire les vidéos dans la page. Pour tester sur votre ordinateur : `python3 -m http.server` dans le dossier, puis `http://localhost:8000`.

## Gérer les musiques

Dans Supabase, ouvrez **Table Editor → musiques** et modifiez directement le titre, l'artiste ou `youtube_id` (les 11 caractères après `v=` dans l'adresse YouTube). Le changement est visible dès le prochain chargement de la page.

## Tester avant décembre

Dans **Table Editor → reglages**, mettez par exemple `10` dans la valeur de `jour_force` : le site se comporte comme si l'on était le 10 décembre, **pour tout le monde**. Videz la valeur (NULL) pour revenir à la vraie date avant d'ouvrir le calendrier au public.

## Voir les statistiques

Dans **Table Editor**, ouvrez les vues :
- `stats_globales` : visiteurs, visites, actifs sur 24 h, cases ouvertes, likes, minutes écoutées ;
- `stats_par_jour` : pour chaque musique, ouvertures, likes, nombre d'auditeurs et minutes écoutées.

Les détails bruts sont dans les tables `visiteurs`, `ouvertures`, `likes` et `ecoutes`. Les visiteurs sont anonymes : un identifiant aléatoire est gardé dans leur navigateur, donc une même personne sur deux appareils compte pour deux.

## Disposition des cases

L'objet `DISPOSITIONS` dans `index.html` indique pour chaque jour sa colonne, sa ligne, sa largeur et sa hauteur. Ensemble, les cases remplissent exactement le rectangle : 6×8 sur grand écran, 4×12 sur mobile.
