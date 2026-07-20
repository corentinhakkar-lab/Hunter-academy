# Hunter Academy — Vente IT B2B

Dashboard d'apprentissage du métier de **commercial IT B2B**, en **un seul fichier
HTML**. Aucune dépendance externe hors la police Google Fonts (l'app fonctionne
même hors ligne, la police retombe alors sur celle du système). Cible : Corentin,
ADV Compufirst by Xefi — devenir excellent, du produit jusqu'à la posture de vente.

## Contenu

**6 domaines · 25 modules · 181 cartes · ~4 580 XP**

| Domaine | Modules |
|---|---|
| **Vente IT** | Les 4 leviers · Méthode SPIN · Matrice cross-sell · Le devis complet (cas PME) · Financement & leasing |
| **Posture & Vente pure** | Découverte & écoute active · SONCAS · CAP · Objections (CRAC) · Conclure · Prospection & RDV · Négociation · Mental & posture |
| **Données & Logiciel** | Licences (CAL) · RAID · Sauvegarde 3-2-1 · Virtualisation · Le récurrent (M365, cloud) |
| **Matériel & Infra** | Réseau · Serveurs · PC & CPU client · PCIe · WiFi |
| **Énergie** | Onduleurs (dimensionnement) |
| **Métier & ADV** | Le métier d'ADV (devis → commande → facturation, litiges, SAV) |

- **Drill** — révision espacée (boîtes de Leitner) : l'XP tombe quand une carte
  est acquise sans réfléchir, puis elle revient au bon moment.
- **Terrain** — le fil rouge (chaîne de protection serveur), les 4 phrases et
  les 3 questions qui font la crédibilité, les checklists de découverte, les
  réserves permanentes.
- **Outils** — calculateurs RAID · onduleur (7 étapes, effet Peukert) · coût de
  la remise · achat vs leasing · décodeur de référence (ProLiant / Dell / Lenovo
  / Xeon / EPYC) · constructeur de devis anti-oubli.
- **Rapports** — indicateurs personnels : délai de devis (< 24 h), taux de
  transformation, panier moyen.

Progression XP / rangs **D → B → A → S**. Les seuils se recalculent tout seuls
au prorata du contenu : ajouter des cartes ne dérègle pas la courbe.

## Étiquetage de fiabilité

Chaque affirmation porte son niveau de confiance, pour ne jamais avancer un
chiffre non vérifié à un client :

- 🟢 **Sourcé** — normes IEEE/IETF, doc Microsoft/Intel/HPE/Eaton, concepts
  documentés (BATNA, biais d'ancrage).
- 🟡 **Consensus de praticien** — méthodes de vente reconnues (SONCAS, CAP, CRAC),
  usages de terrain.
- 🟠 **Analyse raisonnée** — raisonnements, pas des études.
- 🔴 **Revendiqué, non vérifiable** — formules attribuées, à présenter comme telles.

## Données

Tout est stocké **dans le navigateur** (`localStorage`, clé `sl_academy_v1`).
Rien ne part sur le réseau. Export / import JSON + réinitialisation dans l'onglet
*Rapports*.

⚠️ Vider les données du site efface la progression. Exporter avant de changer de
machine ou de navigateur.

## Déploiement (GitHub Pages)

Déposer le contenu de ce dossier **à la racine** du dépôt, puis :
*Settings → Pages → Source: Deploy from a branch → main / (root)*.

```
index.html                 l'application
manifest.webmanifest       mode application (PWA)
icon-180.png               écran d'accueil iPhone
icon-192.png  icon-512.png icônes Android / PWA
icon-512-maskable.png      icône Android adaptative (zone de sécurité)
favicon-32.png             onglet du navigateur
.nojekyll                  désactive Jekyll sur GitHub Pages
```

### Ajouter à l'écran d'accueil de l'iPhone

Ouvrir l'URL dans **Safari** (obligatoire — Chrome iOS ne sait pas le faire),
puis *Partager → Sur l'écran d'accueil*. L'icône est un **anneau de progression
orange ouvert en bas surmonté d'un double chevron « rank up »**, sur fond
brun-noir chaud. L'app s'ouvre alors en plein écran, sans barre de navigation.

## Notes techniques

- Les icônes sont générées par script (`System.Drawing` / GDI+, dégradé et arc
  dessinés vectoriellement puis cuits dans le PNG) : rendu identique partout,
  aucune dépendance à la police ou au thème du téléphone.
- Le fichier `Hunter Academy.html` à la racine du dossier de travail est la copie
  portable (identique à `index.html`, sans les fichiers externes).
- Source du contenu : `hunter_academy_contenu.md` (v1.0, 17/07/2026), enrichie
  ensuite (vente pure, WiFi, EPYC, récurrent, financement, métier ADV).
