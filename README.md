# Hunter Academy — Vente IT B2B

Tableau de bord d'apprentissage de la vente informatique B2B, en une seule page HTML : pas de build, pas de dépendance, pas de serveur. Seules les polices viennent de Google Fonts ; hors ligne, la page utilise les polices du système.

## Contenu

4 domaines · 12 modules · 86 cartes · 2 420 XP

- **Tableau** : rang D → B → A → S, XP par domaine, prochain module conseillé.
- **Modules** : cartes question / réponse avec recherche, « acquise » et « à revoir ».
- **Révision** : tirage des cartes par domaine ou « à revoir ».
- **Calculs** : capacité utile RAID, dimensionnement onduleur, autonomie batterie (fourchette Peukert −15 à −25 %).
- **Fil rouge** : checklist onduleur, les 4 phrases et les 3 questions clés.
- **Réserves** : ce qu'on n'affirme jamais à un client sans vérification, et les points relevés dans le contenu source.

Rangs : B à 20 %, A à 50 %, S à 80 % du total, soit 484, 1 210 et 1 936 XP sur 2 420.
Le total vient de : 2 200 (cartes) + 60 (checklist onduleur) + 4 × 40 (phrases).

Chaque carte porte une pastille qui indique la nature de l'information : sourcé, pratique de terrain, analyse, ou à revérifier.

## Données

La progression est enregistrée dans le navigateur (`localStorage`, clé `hunter-academy-v1`).
Pour la transférer sur un autre appareil, ouvrir l'onglet Réserves, cliquer « Copier ma progression », puis coller la sauvegarde sur l'autre appareil et cliquer « Restaurer ».

Chaque onglet a son propre lien : `#dash`, `#mods`, `#rev`, `#calc`, `#fil`, `#res`.

## Mise en ligne (GitHub Pages)

1. Envoyer tous les fichiers à la racine du dépôt.
2. Settings → Pages → Deploy from a branch → `main` / `(root)`.
3. Adresse : `https://corentinhakkar-lab.github.io/Hunter-academy/`.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | L'application |
| `manifest.webmanifest` | Installation sur l'écran d'accueil |
| `sw.js` | Fonctionnement hors ligne (réseau d'abord, cache en secours) |
| `icon-*.png`, `favicon-32.png` | Icônes |
| `.nojekyll` | Désactive Jekyll sur GitHub Pages |
