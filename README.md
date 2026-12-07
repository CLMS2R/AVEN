# Le Clément de l'Avent de Calendrier 🎄

Calendrier de l'Avent en Vue.js 3 (un seul fichier `index.html`, sans compilation), hébergé sur GitHub Pages et relié à une base de données Supabase.

- **Musiques cachées** : les MP3 sont dans un stockage privé Supabase, les titres dans la base. Le serveur ne donne un jour (titre et lien temporaire vers le MP3) qu'à partir de sa date, à l'heure de Paris. Même en fouillant le site, il est impossible de les voir ou de les écouter à l'avance.
- **Lecteur vinyle** : le MP3 tourne sur une platine, avec la pochette YouTube de la chanson au centre du disque.
- **Gestion des musiques** : modifiez-les dans Supabase, sans toucher au code.
- **Suivi des visiteurs** : cases ouvertes (retrouvées d'une visite à l'autre), likes, temps d'écoute et statistiques.

## 1. Créer la base Supabase

1. Créez un compte et un projet gratuits sur [supabase.com](https://supabase.com).
2. Ouvrez **SQL Editor → New query**, collez le contenu de `supabase/schema.sql`, puis cliquez sur **Run**.
   Le script crée aussi l'espace de stockage privé **musiques**. Il peut être relancé sans risque, par exemple après une mise à jour.
3. Faites de même avec le fichier privé `musiques-prive.sql` pour remplir les 24 musiques.
   **Ne mettez jamais ce fichier sur GitHub** : il contient la liste en clair.
4. Ouvrez **Storage → musiques** et déposez-y vos 24 MP3, nommés exactement comme dans la colonne `fichier` (par défaut `01.mp3` à `24.mp3`). Des noms neutres ne trahissent rien. Chaque fichier doit faire moins de 50 Mo.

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


## Ce qui ne doit jamais aller sur GitHub

- **Les MP3** : ils vivent uniquement dans **Storage → musiques** sur Supabase. Dans le dépôt, n'importe qui pourrait les télécharger.
- **`musiques-prive.sql`** : il contient la liste en clair.

Le fichier `.gitignore` empêche `git add` de les prendre par erreur. Attention, il ne protège pas un dépôt fait par glisser-déposer sur le site GitHub : dans ce cas, ne déposez que `index.html` (et si vous voulez `README.md`, `.gitignore` et `supabase/`).

Si un MP3 ou la liste ont déjà été publiés, les supprimer ne suffit pas : ils restent visibles dans l'historique. Supprimez le dépôt (**Settings → General → Delete this repository**) et recréez-le avec les bons fichiers.

## Gérer les musiques

Dans Supabase, ouvrez **Table Editor → musiques**. Pour chaque jour :
- `titre` et `artiste` : ce qui s'affiche ;
- `fichier` : le nom du MP3 déposé dans **Storage → musiques** ;
- `youtube_id` : sert **uniquement à l'image** (la pochette sur le vinyle et le fond d'ambiance). Ce sont les 11 caractères après `v=` dans l'adresse d'une vidéo YouTube de la chanson. Aucune vidéo n'est lue.

Pour changer une musique, remplacez son MP3 dans le stockage (même nom) ou déposez-en un nouveau et mettez à jour `fichier`. Le changement est visible dès le prochain chargement de la page.

## Tester avant décembre

Dans **Table Editor → reglages**, mettez par exemple `10` dans la valeur de `jour_force` : le site se comporte comme si l'on était le 10 décembre, **pour tout le monde**. Videz la valeur (NULL) pour revenir à la vraie date avant d'ouvrir le calendrier au public.

## Voir les statistiques

Dans **Table Editor**, ouvrez les vues :
- `stats_globales` : visiteurs, visites, actifs sur 24 h, cases ouvertes, likes, minutes écoutées ;
- `stats_par_jour` : pour chaque musique, ouvertures, likes, nombre d'auditeurs et minutes écoutées.

Les détails bruts sont dans les tables `visiteurs`, `ouvertures`, `likes` et `ecoutes`. Les visiteurs sont anonymes : un identifiant aléatoire est gardé dans leur navigateur, donc une même personne sur deux appareils compte pour deux.

## Disposition des cases

L'objet `DISPOSITIONS` dans `index.html` indique pour chaque jour sa colonne, sa ligne, sa largeur et sa hauteur. Ensemble, les cases remplissent exactement le rectangle : 6×8 sur grand écran, 4×12 sur mobile.
