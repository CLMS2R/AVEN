# Le Clément de l'Avent de Calendrier 🎄

Calendrier de l'Avent en Vue.js 3 (un seul fichier `index.html`, sans compilation), hébergé sur GitHub Pages et relié à une base de données Supabase.

- **Musiques cachées** : les MP3 sont dans un stockage privé Supabase, les titres dans la base. Le serveur ne donne un jour (titre et lien temporaire vers le MP3) qu'à partir de sa date, à l'heure de Paris. Même en fouillant le site, il est impossible de les voir ou de les écouter à l'avance.
- **Lecteur vinyle** : le MP3 tourne sur une platine, avec la pochette YouTube de la chanson au centre du disque.
- **Gestion des musiques** : modifiez-les dans Supabase, sans toucher au code.
- **Comptes joueurs** : chacun choisit un pseudo et un code secret pour ouvrir les cases. Il retrouve ses cases et ses badges sur n'importe quel appareil.
- **16 badges secrets et un classement** : calculés par la base, ils sont impossibles à tricher. Un joueur ne découvre le nom et la condition d'un badge qu'en l'obtenant.
- **Mode administrateur** : ouvre toutes les cases pour tester la lecture des 24 musiques, permet de suivre les joueurs et d'écrire le proverbe de chaque jour.
- **Suivi** : cases ouvertes, likes, temps d'écoute et statistiques.

## 1. Créer la base Supabase

1. Créez un compte et un projet gratuits sur [supabase.com](https://supabase.com).
2. Ouvrez **SQL Editor → New query**, collez le contenu de `prive/schema.sql`, puis cliquez sur **Run**.
   Le script crée aussi l'espace de stockage privé **musiques**. Il peut être relancé sans risque, par exemple après une mise à jour.
3. Faites de même avec le fichier privé `musiques-prive.sql` pour remplir les 24 musiques.
   **Ne mettez jamais ce fichier sur GitHub** : il contient la liste en clair.
4. Ouvrez **Storage → musiques** et déposez-y vos 24 MP3, nommés exactement comme dans la colonne `fichier` (par défaut `01.mp3` à `24.mp3`). Des noms neutres ne trahissent rien. Chaque fichier doit faire moins de 50 Mo.
5. **Déployer la fonction serveur qui délivre les MP3** :
   - ouvrez **Edge Functions → Deploy a new function → Via Editor** ;
   - nommez-la exactement `lien-musique`, remplacez tout le code proposé par le contenu de `prive/lien-musique.ts`, puis cliquez sur **Deploy function** ;
   - dans les détails de la fonction, **désactivez « Verify JWT »** (sans cela, la page reçoit une erreur 401).

   Le stockage n'a aucune règle d'accès : personne ne peut lire un MP3 directement. Seule cette fonction, qui tourne côté serveur avec la clé secrète, délivre un lien d'écoute temporaire, et seulement si le joueur y a droit.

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

Déposez `index.html` (et si vous voulez ce README et le `.gitignore`, mais **jamais le dossier `prive/`**) à la racine du dépôt, puis **Settings → Pages → Deploy from a branch → main / (root)**.


## Ce qui ne doit jamais aller sur GitHub

- **Les MP3** : ils vivent uniquement dans **Storage → musiques** sur Supabase. Dans le dépôt, n'importe qui pourrait les télécharger.
- **`musiques-prive.sql`** : il contient la liste en clair.
- **Le dossier `prive/`** : `schema.sql` et `badges-secrets.md` révèlent les conditions des badges secrets.

Le fichier `.gitignore` empêche `git add` de les prendre par erreur. Attention, il ne protège pas un dépôt fait par glisser-déposer sur le site GitHub : dans ce cas, ne déposez que `index.html` (et si vous voulez `README.md` et `.gitignore`). Seul `index.html` est nécessaire au site.

Si un MP3 ou la liste ont déjà été publiés, les supprimer ne suffit pas : ils restent visibles dans l'historique. Supprimez le dépôt (**Settings → General → Delete this repository**) et recréez-le avec les bons fichiers.

## Gérer les musiques

Dans Supabase, ouvrez **Table Editor → musiques**. Pour chaque jour :
- `titre` et `artiste` : ce qui s'affiche ;
- `fichier` : le nom du MP3 déposé dans **Storage → musiques** ;
- `youtube_id` : sert **uniquement à l'image** (la pochette sur le vinyle et le fond d'ambiance). Ce sont les 11 caractères après `v=` dans l'adresse d'une vidéo YouTube de la chanson. Aucune vidéo n'est lue.

Pour changer une musique, remplacez son MP3 dans le stockage (même nom) ou déposez-en un nouveau et mettez à jour `fichier`. Le changement est visible dès le prochain chargement de la page.

## Tester avant décembre

Dans **Table Editor → reglages**, mettez par exemple `10` dans la valeur de `jour_force` : le site se comporte comme si l'on était le 10 décembre, **pour tout le monde**. Videz la valeur (NULL) pour revenir à la vraie date avant d'ouvrir le calendrier au public.

## Comptes joueurs

- À la première visite, une fenêtre demande de **créer un compte** (pseudo de 3 à 20 caractères et code secret d'au moins 4 caractères) ou de **se connecter**. Sans compte, aucune musique n'est envoyée par la base.
- Les codes secrets sont stockés chiffrés (bcrypt) : même vous ne pouvez pas les lire.
- Après 5 codes faux de suite, le compte est bloqué 10 minutes.
- Les cases ouvertes avant l'inscription sur le même appareil sont conservées.

**Un joueur a oublié son code ?** Dans **SQL Editor**, exécutez (en remplaçant le pseudo et le nouveau code) :

```sql
update visiteurs
   set code_hash = extensions.crypt('nouveau-code', extensions.gen_salt('bf', 8)),
       echecs = 0, bloque_jusqua = null
 where lower(pseudo) = lower('Pseudo');
```

## La 24ᵉ case et la Radio 2 l'Avent

- **Ouverture de la case 24** : une célébration plein écran (étoile dorée, « Joyeux Noël ! », pluie de confettis, traîneau qui traverse le ciel). La musique démarre en même temps, et un clic ou la touche Échap passe l'animation.
- **Pendant la 24ᵉ musique** : une guirlande lumineuse clignote autour du lecteur, la neige tombe dans le lecteur et sur la page, l'étiquette du vinyle scintille et le titre se pare d'or. En lecteur réduit, la guirlande court en haut de l'écran.
- **📻 Radio 2 l'Avent** (bouton en haut de page) : un menu propose **🎲 Toutes mes découvertes** (cases ouvertes) ou **♥ Mes coups de cœur** (seulement les musiques aimées), dans un ordre aléatoire. Pendant l'écoute, le bouton ♥ du lecteur passe d'un mode à l'autre sans couper la chanson si elle fait partie de la nouvelle sélection. Un morceau dont on retire le ♥ sort de la radio coups de cœur. Les morceaux s'enchaînent tout seuls, le lecteur affiche « À suivre », le bouton 🔀 remélange, et ⏮ ⏭ naviguent dans la liste. À la fin, la radio remélange et continue, avec les nouvelles découvertes et sans répéter le dernier morceau. Cliquer sur une case du calendrier quitte la radio.

## Styles de pseudo et classement

- **Chaque badge débloque un style** pour écrire son pseudo (givre, néon, or massif, arc-en-ciel animé, couronne…). Le joueur le choisit dans sa vitrine, onglet **Mon style**, parmi ceux qu'il a débloqués. Le style s'affiche en haut de la page, dans le classement et dans le suivi admin. Le serveur vérifie qu'il possède bien le badge correspondant : si un badge lui est retiré, son style redevient classique.
- **Le classement** (bouton **🏆 Classement** en haut de page) range les joueurs par nombre de badges. Les ex æquo partagent le même rang, et à égalité, le premier arrivé à ce score passe devant. Il affiche le top 20, ainsi que le rang du joueur même s'il est plus bas.

## Mode administrateur

Il sert à tester la lecture des 24 musiques avant leur date, et à voir la condition de chaque badge. Un administrateur est un joueur comme un autre (pseudo + code secret), dont vous avez coché la case dans la base.

1. **Créer le compte** : inscrivez-vous sur le site avec votre pseudo, comme n'importe quel joueur.
2. **Le déclarer administrateur** : dans Supabase, ouvrez **Table Editor → visiteurs**, trouvez la ligne de votre pseudo et cochez la colonne `admin` (valeur `true`). Vous pouvez en cocher plusieurs. Ou, dans **SQL Editor** :
   ```sql
   update visiteurs set admin = true where lower(pseudo) = lower('VotrePseudo');
   ```
3. **L'utiliser** : rechargez la page. Votre pastille affiche **🔧 admin**, et un lien **🔧 Administration** apparaît en bas de la page. Son interrupteur **Ouvrir toutes les cases** déverrouille les 24 cases, pour vous seulement.

Pour retirer le statut, décochez `admin` (valeur `false`). Seul vous, depuis Supabase, pouvez changer cette colonne : un joueur n'a aucun moyen de se l'attribuer.

En mode test, **aucune récompense ne peut être obtenue** : rien n'est enregistré (cases, écoutes, visites), aucun badge n'est attribué, ni pendant le test ni après, et les likes sont désactivés. Le mode test est mémorisé côté serveur : il reste actif après un rechargement, jusqu'à ce que vous le désactiviez. La vitrine affiche aussi la condition de chaque badge.

La fenêtre **🔧 Administration** a quatre onglets :
- **Mode test** : l'interrupteur « Ouvrir toutes les cases » ;
- **Joueurs** : un résumé (joueurs, cases ouvertes, likes, badges), une recherche par pseudo et une fiche par joueur. Chaque fiche montre ses dates d'inscription et de dernière visite, son temps d'écoute, sa **progression** sur les 24 cases (ouvertes le jour même, en retard, pas encore ouvertes), ses **musiques aimées** et ses **badges** avec leur date ;
- **Musiques aimées** : chaque chanson aimée, avec le nombre de ♥ et les pseudos des joueurs qui l'ont aimée.
- **Proverbes** : un champ par jour pour écrire le proverbe de la case, avec sa date. Le proverbe s'affiche dans le lecteur, sous le titre, signé « — Clément, le 3 mars 2007 ». La date doit être comprise entre le 13/08/1999 et aujourd'hui. Laissée vide, elle est tirée au hasard dans cette plage, et le bouton 🎲 en propose une autre. Vider le texte efface le proverbe. Comme les musiques, un proverbe reste invisible pour les joueurs tant que son jour n'est pas arrivé.

Ces données ne sont envoyées qu'aux comptes cochés `admin` : la fonction `admin_joueurs` refuse tous les autres.

## Badges

Les 17 badges sont secrets : un joueur ne voit que « Badge secret » tant qu'il ne l'a pas obtenu. Leurs conditions sont listées dans `prive/badges-secrets.md`, et vous les voyez aussi dans la vitrine en mode administrateur.

## Voir les statistiques

Dans **Table Editor**, ouvrez les vues :
- `stats_globales` : visiteurs, visites, actifs sur 24 h, cases ouvertes, likes, minutes écoutées ;
- `stats_par_jour` : pour chaque musique, ouvertures, likes, nombre d'auditeurs, écoutes complètes et minutes écoutées ;
- `stats_joueurs` : chaque joueur, avec ses visites, cases, badges et minutes d'écoute ;
- `stats_badges` : combien de joueurs ont obtenu chaque badge.

Les détails bruts sont dans les tables `visiteurs`, `ouvertures`, `likes`, `ecoutes` et `badges_obtenus`.

## Disposition des cases

L'objet `DISPOSITIONS` dans `index.html` indique pour chaque jour sa colonne, sa ligne, sa largeur et sa hauteur. Ensemble, les cases remplissent exactement le rectangle : 6×8 sur grand écran, 4×12 sur mobile.
