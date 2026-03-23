# Landing de marque Atelier Solaro — Design Spec
Date : 2026-03-22

## Contexte

La page `03-landing-page.html` est actuellement une landing produit centrée sur Le Croisette uniquement. Elle doit être restructurée en **landing de marque** présentant les deux produits de la collection et le manifeste de la marque.

**Approche retenue :** Restructuration complète du HTML en conservant tout le CSS existant (variables, typographies, classes utilitaires). De nouvelles classes CSS seront ajoutées pour les nouvelles sections — les classes existantes ne sont pas modifiées sauf exception notée explicitement.

---

## `<head>` et méta

- `<title>` : `Atelier Solaro — L'élégance du sud · Cannes · Côte d'Azur`
- Polices Google Fonts : inchangées (Cormorant Garamond + Jost)

---

## Structure générale

```
Nav → Hero → Manifeste → Origine → Collection → Matières → Territoire → Précommande → Footer
```

**Sections supprimées de la page actuelle :**
- `.stats-bar` — spécifique au Croisette, supprimée
- `#lookbook` — supprimée

---

## Sections

### Nav
- Identique à l'existant
- Liens mis à jour : Collection (`#collection`) · Matières (`#matieres`) · Territoire (`#territoire`) · Précommander (`#precommande`) — CTA or
- Comportement scroll : classe `.scrolled` (inchangé)

### Hero — Typographique pur
- `id="hero"`
- Fond : `--marine-dk`
- Décoration : deux cercles `.hero-circle` + `.hero-circle-2` en filigrane or (inchangés)
- `.hero-light` (radial gradient) : inchangé
- **Supprimer** le `<svg class="hero-silhouette">` (silhouette pantalon spécifique au Croisette)
- **Pas de photo**
- Contenu `.hero-content` aligné bas-gauche :
  - `.hero-eyebrow` : `Atelier Solaro · Cannes · Côte d'Azur`
  - `.hero-title` : `L'élégance<br><em>du sud.</em>`
  - Sous-titre : `<p class="hero-subtitle-jost">Lin français · Confectionné en France · Sur précommande</p>`
    → **Nouvelle classe** `.hero-subtitle-jost` (Jost 300, `clamp(0.9rem, 1.5vw, 1.1rem)`, `--or`, pas de font-family Cormorant)
    → Animation : `opacity: 0; animation: fadeUp 1s 0.85s forwards` (même stagger que `.hero-subtitle`)
    → **Ne pas réutiliser** `.hero-subtitle` (qui est en Cormorant italic)
  - **Supprimer** `.hero-desc`
  - `.hero-actions` : CTA primaire `Voir la collection →` ancre `#collection`
- Badge `.hero-badge` haut-droite : icône calendrier existante + texte `Précommande<br>ouverte`
- Scroll indicator `.hero-scroll` bas-droite : inchangé

### Manifeste
- `id="manifeste"`
- Fond : `--creme`
- `.section-label` : `Notre engagement`
- `.section-title` : `Pas du luxe. Pas du fast-fashion.`
- Grille 4 cartes `.manifeste-grid` : `grid-template-columns: 1fr 1fr` (mobile `max-width:700px` : 1 colonne), `gap: 1.5rem`, `margin-top: 4rem`
- Chaque carte `.manifeste-card` : fond `--blanc`, `border: 1px solid rgba(26,46,66,0.08)`, `padding: 2.5rem`
- Structure carte : `.matiere-num` (numéro) + `.matiere-name` (titre) + `.matiere-desc` (phrase)
- **Override CSS requis** — les classes `.matiere-num`, `.matiere-name` et `.matiere-desc` sont définies pour fond sombre dans la section Matières. Dans `.manifeste-card` (fond `--blanc`), les overrides suivants sont nécessaires :
  ```css
  .manifeste-card .matiere-num  { color: var(--or); opacity: 0.6; }
  .manifeste-card .matiere-name { color: var(--marine); }
  .manifeste-card .matiere-desc { color: rgba(26,46,66,0.5); }
  ```
- Contenu :
  1. `01` · **Né à Cannes** · Côte d'Azur · Atelier indépendant depuis le premier jour.
  2. `02` · **Lin français** · Cultivé en Normandie et Picardie. Tracé du champ au vêtement.
  3. `03` · **Confectionné en France** · Façonné à la main dans nos ateliers. Chaque pièce numérotée.
  4. `04` · **Sur précommande** · On fabrique ce qui est commandé. Zéro surstock, zéro gâchis.

### Origine
- `id="origine"`
- Fond : `--blanc`
- `.section-label` : `La matière`
- `.section-title` : `L'histoire du lin.`
- `.origine-steps` : `display: flex`, `gap: 4rem`, `margin-top: 4rem` (mobile `flex-direction: column; gap: 2.5rem`)
- Chaque étape `.origine-step` : `flex: 1`
- Structure step : `.origine-num` (grand Cormorant italic or, `font-size: clamp(3rem,6vw,5rem)`) + `.origine-step-title` (Cormorant 300, `1.4rem`) + `.origine-step-sub` (Jost 300, `0.75rem`, `--marine` 40% opacité, line-height 2)
- **Pas de flèches** ou séparateurs entre les étapes
- Contenu :
  - `01` · **Cultivé** · Normandie · Picardie · Lin français
  - `02` · **Tissé** · Lombardie · Vénétie · Ateliers italiens
  - `03` · **Confectionné** · À la main · France · Sur précommande

### Collection
- `id="collection"`
- Fond global : `--blanc` (la section elle-même)
- `.section-label` : `Collection`
- `.section-title` : `La collection.`
- `.collection-rows` : `display: flex; flex-direction: column` (pas de gap entre les blocs, séparation visuelle par les fonds)

**Couleurs par colonne :**

| Bloc | Colonne gauche | Colonne droite |
|---|---|---|
| Le Riviera | `--creme` (citation) | `--blanc` (texte) |
| Le Croisette | `--creme` (texte) | Photo (fond implicite) |

Chaque `.collection-row` : `display: grid; grid-template-columns: 1fr 1fr; min-height: 500px`
Mobile (`max-width:800px`) : `grid-template-columns: 1fr` — l'image apparaît **en premier** (premier enfant DOM) pour les deux blocs, le texte en dessous.

**Bloc 1 — Le Riviera** :
- `.collection-row-image` (gauche) : `background: var(--creme)` — `<div>` uniquement, **pas de `<img>`** — centré verticalement :
  ```
  <p class="collection-quote">"Un lin qui n'essaie pas de se faire remarquer."</p>
  <span class="collection-quote-attr">Le Riviera · 200g</span>
  ```
  `.collection-quote` : Cormorant italic, `1.4rem`, `--marine` 50%, `max-width: 280px`, `text-align: center`
  `.collection-quote-attr` : Jost 300, `0.55rem`, letterspacing `0.25em`, uppercase, `--or`
- `.collection-row-info` (droite) : **remplace `.product-showcase-info`** — ne pas cumuler les deux classes. `background: var(--blanc)`, `padding: 4rem 3.5rem`, `display: flex; flex-direction: column; justify-content: center`
  - `.product-showcase-name` : `Le Riviera`
  - `.product-showcase-sub` : `Lin lavé 200g · Coupe large`
  - `.product-showcase-desc` : *Lin lavé 200g, souple et fluide. Coupe large à la taille, tombée décontractée. Le pantalon qu'on enfile sans réfléchir et qu'on ne quitte plus de tout l'été.*
  - `.product-pricing` : `.price-old` `99€` · `.price-new` `79€` · `.price-badge` `-20% préco`
  - `.btn-precommande` : `Précommander maintenant` → `href="#precommande"`
  - `.product-badges` : `Lin 200g/m²` · `Livraison été 2026`

**Bloc 2 — Le Croisette** (ordre inversé : texte gauche, image droite) :
- `.collection-row-info` (gauche) : **remplace `.product-showcase-info`**. `background: var(--creme)`, `padding: 4rem 3.5rem`, `display: flex; flex-direction: column; justify-content: center`
  - `.product-showcase-name` : `Le Croisette`
  - `.product-showcase-sub` : `Lin 330g · Coupe sartoriale`
  - `.product-showcase-desc` : *Lin 330g tissé en Italie. Taille haute, une pince, tombée droite avec un léger fuseau à la cheville. La pièce qui structure la silhouette sans effort.*
  - `.product-pricing` : `.price-old` `199€` · `.price-new` `159€` · `.price-badge` `-20% préco`
  - `.btn-precommande` : `Précommander maintenant` → `href="#precommande"`
  - `.product-badges` : `Lin 330g/m²` · `Confectionné en France` · `Livraison été 2026`
  - `.product-link` : `Voir tous les détails →` → `href="le-croisette.html"`
- `.collection-row-image` (droite) : `<img src="images/croisette-marine-full.webp">`, `width:100%; height:100%; object-fit:cover; object-position:center 15%`

### Matières
- `id="matieres"`
- Fond : `--marine-dk`
- `.section-label` : `Matière & fabrication`
- `.section-title` (couleur `--blanc`) : `Un lin qui a du caractère.`
- `.matieres-grid` : 2 colonnes, `gap: 6rem` (existant réutilisé tel quel)
- **Colonne visuelle gauche uniquement** : réutiliser le markup des lignes 1239–1248 de l'HTML actuel (les deux images empilées + légende overlay) — inchangé. Cette instruction concerne uniquement la colonne image gauche, pas la colonne contenu droite.
- **Colonne droite** : remplacer les 3 `.matiere-item` par :
  - Stats 4 cases : `.matieres-stats` — `display: grid; grid-template-columns: 1fr 1fr; gap: 1.5rem; margin-bottom: 3rem`
    - Chaque `.matieres-stat` : `.matieres-stat-num` + `.matieres-stat-label` (**nouvelles classes**, pas `.stat-num`/`.stat-label` qui restent attachées à la `.stats-bar` supprimée)
    - `.matieres-stat-num` : `font-family: var(--fd); font-size: 1.8rem; font-weight: 300; color: var(--or); line-height: 1;`
    - `.matieres-stat-label` : `font-size: 0.6rem; letter-spacing: 0.2em; text-transform: uppercase; color: rgba(245,240,232,0.35);`
    - `200g/m²` · Lin lavé
    - `330g/m²` · Lin sartorial
    - `Normandie / Picardie` · Origine française
    - `Confectionné en France` · Fabrication
  - 2 `.matiere-item` :
    - `01` · **200g lavé** · *Souple, fluide, légèrement froissé par nature. Il respire et tombe sans rigidité.*
    - `02` · **330g sartorial** · *Dense, avec du corps. Il tient la coupe, structure la silhouette, vieillit bien.*

### Territoire
- `id="territoire"`
- Fond : `--creme`
- Centré, `padding: 10rem 3rem`
- Citation : Cormorant italic, `clamp(2rem, 4vw, 3.5rem)`, `--marine`, `text-align: center`, `max-width: 700px`, `margin: 0 auto 3rem`
  *"Taillé pour vivre, pas pour paraître."*
- 2 valeurs : Jost 300, `0.6rem`, letterspacing `0.3em`, uppercase, `color: rgba(26,46,66,0.5)`, séparées par ` · `, `text-align: center`
  **Né à Cannes · Lin français**

### Précommande
- `id="precommande"`
- Fond : `--blanc`
- `.precommande-bg` : inchangé
- Icône SVG Solaro : inchangée
- `.precommande-title` : `Sécurisez votre<br><em>pièce.</em>`
- `.precommande-sub` : `Précommandez maintenant à prix de lancement. Fabriqué uniquement sur commande. Livraison été 2026.`
- **Formulaire — layout 2 lignes :**
  - Ligne 1 : input email (`.precommande-input`, `width: 100%`) — seul sur sa ligne
  - Ligne 2 : `select#modeleSelect` (`.precommande-select`) + `select#tailleSelect` (`.precommande-select`) + button (`.precommande-btn`)
  - Implémentation : `.precommande-form` en `flex-wrap: wrap`. L'input email reçoit **inline style** `style="width:100%; border-right:1px solid rgba(26,46,66,0.15)"` pour annuler `border-right: none` de la classe — ne pas modifier la règle CSS `.precommande-input`. Les deux selects gardent leur `border-right: none` existant (ils sont adjacents entre eux et au bouton). Les deux selects ont `flex: 1; min-width: 140px`.
  - Options `#modeleSelect` : `<option value="" disabled selected>Choisir un modèle</option>` + `Le Riviera — 79€` + `Le Croisette — 159€`
  - Options `#tailleSelect` : `38 FR` `40 FR` `42 FR` `44 FR` `46 FR` `48 FR`
- **JS `handleSubmit()`** : valider 3 champs dans cet ordre — `emailInput` → `modeleSelect` → `tailleSelect` — même pattern que l'existant (bordure `#C06848` si invalide, early return). Pseudo-code :
  ```js
  if (!email || !email.includes('@')) { emailInput.style.borderColor='#C06848'; return; }
  if (!modele) { modeleSelect.style.borderColor='#C06848'; return; }
  if (!taille) { tailleSelect.style.borderColor='#C06848'; return; }
  // afficher success
  ```
- Message succès `.success-text` : `Votre pièce est réservée.` (remplace "Votre Croisette est réservé.")
- 3 réassurances (`.reassurance`) : Paiement sécurisé · Livraison été 2026 · Remboursement garanti si annulation

### Footer
- Fond `--charbon`, structure existante conservée
- Colonne "Le Croisette" → renommer en "Collection", liens mis à jour :
  - La collection → `#collection`
  - Matières → `#matieres`
  - Territoire → `#territoire`
  - Précommander → `#precommande`
- Colonnes "Atelier" et "Service" inchangées
- `.footer-tagline` : *"Taillé pour vivre, pas pour paraître."* (inchangé)
- `.footer-copy` : `© 2026 Atelier Solaro — Tous droits réservés`
- `.footer-made` : `Cannes · <span>Côte d'Azur</span>` (inchangé)

---

## Contraintes techniques

- Fichier unique `03-landing-page.html` — tout CSS et JS inline
- Polices : Cormorant Garamond + Jost — déjà chargées, inchangées
- Variables CSS existantes : inchangées
- **Nouvelles classes CSS ajoutées** : `.hero-subtitle-jost`, `.manifeste-grid`, `.manifeste-card`, `.origine-steps`, `.origine-step`, `.origine-num`, `.origine-step-title`, `.origine-step-sub`, `.collection-rows`, `.collection-row`, `.collection-row-image`, `.collection-row-info`, `.collection-quote`, `.collection-quote-attr`, `.matieres-stats`, `.matieres-stat`, `.matieres-stat-num`, `.matieres-stat-label`
- Responsive : breakpoints existants (`max-width: 900px`, `800px`) + `max-width: 700px` pour `.manifeste-grid`
- Animations : `fadeUp`, `fadeIn`, `slowSpin` réutilisées sur les nouvelles sections
- Formulaire : JS inline, validation 3 champs, affichage `.success-msg` au submit

---

## Clarification — Chaîne de production

Le lin est **cultivé** en Normandie/Picardie (France) → **tissé** en Lombardie/Vénétie (Italie) → **confectionné** en France. La mention "Confectionné en France" reflète fidèlement cette réalité dans les badges et la charte. La section Origine détaille les 3 étapes sans contradiction.

---

## Ce qui change vs l'existant

| Existant | Nouveau |
|---|---|
| `<title>` Le Croisette | `<title>` Atelier Solaro — L'élégance du sud |
| Hero produit "Le Croisette" | Hero marque "L'élégance du sud" — typo pur |
| `.hero-silhouette` SVG | Supprimé |
| `.hero-subtitle` (Cormorant) | `.hero-subtitle-jost` (Jost) |
| `.hero-desc` | Supprimé |
| Stats bar `.stats-bar` | Supprimée |
| Pas de Manifeste | Section Manifeste 4 piliers |
| Pas d'Origine | Section Origine 3 étapes sans flèches |
| 1 produit (Croisette) | 2 produits alternance pleine largeur |
| Matières Croisette uniquement | Matières 2 grammages + 4 stats |
| Lookbook `#lookbook` | Supprimé |
| Pas de Territoire | Section Territoire + citation + 2 valeurs |
| Form : taille seule | Form : modèle + taille (2 lignes) |
| `handleSubmit()` : 2 champs | `handleSubmit()` : 3 champs |
| Success : "Votre Croisette est réservé." | "Votre pièce est réservée." |
| "Made in Italy" / "Livraison été 2025" | "Confectionné en France" / "été 2026" |
| Footer nav : Le Croisette · Lookbook | Footer nav : Collection · Territoire |
| Copyright 2025 | Copyright 2026 |

---

## Fichiers concernés

- **Modifié :** `03-landing-page.html`
- **Images réutilisées :** `images/croisette-marine-full.webp`, `images/croisette-marine-detail-face.jpeg`, `images/croisette-sable-detail-dos.jpeg`
- **Lien conservé :** `le-croisette.html`
- **Images non utilisées dans cette page :** `croisette-sable-full.webp`, `croisette-sable-detail-face.jpeg`
