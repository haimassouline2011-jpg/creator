# Creator

Jeu en ligne 3D (Godot) : chaque joueur a un compte, un personnage et une maison dans des villes du monde partagées (Hong Kong, Paris, Tel Aviv, Rome, Jérusalem…). On y construit, on gagne des pixels (la monnaie), on conduit, on se bat, on fait du commerce et on rencontre d'autres joueurs. De vrais commerçants y ont leur boutique (le premier : Neon Israël).

- **Version publiée : 2.35** (voir `version.json`, notes en fr/en/he).
- **Jouer en ligne (web, iPhone)** : https://haimassouline2011-jpg.github.io/creator/
- **Historique détaillé des versions** : [CHANGELOG.md](CHANGELOG.md) (de Prototype 9 à 1.91). À lire seulement si besoin.
- **Liste des demandes d'Alain** : [demandes.md](demandes.md).

## Contenu de ce dépôt

Ce dépôt contient la **version compilée** et le site, pas le code source Godot.

| Élément | Rôle |
|---|---|
| `index.html`, `index.js`, `*.wasm`, `index.audio.worklet.js` | Jeu web exporté par Godot (moteur, données, personnages) |
| `telecharger/` | Android (`.apk`), PC (`-pc.zip`), Mac (`-mac.zip`) |
| `site/` | Site du jeu : `index.html` (présentation), `espace.html` (espace joueur, mot de passe), `commercants.html`, images et vidéos |
| `version.json` | Numéro de version, code et notes de mise à jour en 3 langues |

## Technique (code source, hors de ce dépôt)

- **Moteur** : Godot 4.3, GDScript. Ouvrir `project.godot`, F5 pour jouer.
- **En ligne** : Supabase. Comptes via Auth en REST (`account.gd`), joueurs en temps réel via Realtime / WebSocket Phoenix (`net.gd`), classements, clans, invitations… via des fonctions RPC. Les scripts SQL sont dans `supabase/` (`tout-en-une-fois.sql` contient tout et peut être relancé).
- **Langues** : français, anglais, hébreu (de droite à gauche) dans `lang.gd` ; voix des habitants aussi en chinois et en italien (`voix.gd`).
- **Build** : `build.sh <version>` produit Android, PC, Mac et web.
- **Sons, icônes, visages** : générés par des scripts Python (`gen_sons.py`, `gen_icones.py`, `gen_visages.py`…), pas de fichiers achetés.
- **Tests** : faux serveurs locaux (`mock_*.py` + `run_*.sh`), car supabase.co n'est pas joignable depuis l'environnement de travail de Claude.

## Modules principaux

- **Cœur** : `main.gd` (monde, conduite, vol, nage, lumière du jour), `net.gd`, `account.gd`, `lang.gd`, `layout.gd` (boutons déplaçables), `tile_menu.gd`, `guide.gd`
- **Villes et lieux** : `hongkong.gd`, `paris.gd`, `telaviv.gd`, `rome.gd`, `jerusalem.gd`, `neocite.gd`, `lieux.gd` (casino, NOX, Arena et commissariat dans chaque ville), `airport.gd`, `hotels.gd`, `hospital.gd`, `alcatraz.gd`, `stade.gd`, `circuit.gd`
- **Joueur** : `appearance.gd`, `persos.gd`, `profil.gd`, `inventory.gd`, `levels.gd`, `sante.gd`, `pets.gd`, `emotes.gd`
- **Économie** : `market.gd`, `boutiques.gd`, `commercants.gd`, `realestate.gd`, `dealer.gd`, `premium.gd`, `casino.gd`
- **Combat** : `combat.gd`, `weapons.gd`, `police.gd`, `zombies.gd`, `aliens.gd`, `boss.gd`, `royale.gd`, `explosifs.gd`
- **Social** : `phone.gd`, `chat.gd`, `voice.gd`, `clan.gd`, `invitation.gd`, `voisins.gd`, `classements.gd`
- **Vie du monde** : `meteo.gd`, `missions.gd`, `evenements.gd`, `civils.gd`, `foule.gd`, `npcs.gd`, `sounds.gd`, `minimap.gd`, `sky.gdshader`

## À ne pas oublier

- `project.godot` doit garder `rendering/limits/spatial_indexer/threaded_cull_minimum_instances=65536`, sinon la version web n'affiche plus rien au-delà de 1 000 objets.
- Après un changement côté serveur, il faut lancer le SQL correspondant dans Supabase (ou `tout-en-une-fois.sql`).
- Récompenses : jamais de Pixart.
- Les panneaux des villes sont écrits dans la langue de la ville et en français, sans traduction automatique.
- Police chinoise `fonts/hk-chinois.ttf` : c'est un sous-ensemble. Pour ajouter un mot, il faut la refaire.
- Pas de marques ni de musiques protégées dans le jeu (musiques libres ou générées).
