# Le Cannes — Page Produit & Section Le Look — Design Spec

## Objectif

Créer `le-cannes.html`, page produit dédiée à la veste **Le Cannes** (veste sartoriale en lin, 249€, 2 coloris avec photos). Ajouter simultanément une section **"Le Look"** (cross-sell en cartes côte à côte) à `le-cannes.html` ET à `le-croisette.html`. Remplacer la mention "Le Riviera" (pantalon) sur la landing par "Le Cannes" (veste).

## Contexte

**Architecture :** Fichiers HTML single-file (CSS + JS inline). Palette 7 couleurs. Pas de build system.

**Fichiers concernés :**
- Créer : `le-cannes.html`
- Modifier : `le-croisette.html` (ajout section Le Look)
- Modifier : `03-landing-page.html` (mise à jour Le Riviera → Le Cannes)

**Modèle existant :** `le-croisette.html` — à cloner et adapter pour `le-cannes.html`. Conserver toutes les classes CSS `.pdp-*` identiques sauf les nouvelles ajoutées pour `.pdp-look`.

---

## Produit : Le Cannes

| Attribut | Valeur |
|---|---|
| Nom | Le Cannes |
| Type | Veste sartoriale en lin |
| Sous-titre | Made in Italy |
| Prix public | 249€ |
| Prix barré | 299€ |
| Badge | −17% lancement |
| Précommande | Livraison été 2026 |
| Tailles | 44, 46, 48, 50, 52, 54 (EU) |
| Fondateurs | Premier lot — soyez parmi les fondateurs |

---

## Coloris

| Identifiant | Nom affiché | CSS class gallery | Couleur swatch/thumb |
|---|---|---|---|
| `sauge` | Gris Sauge | `color-sauge` | `#8A9480` (gris-vert) |
| `bleu` | Bleu Clair | `color-bleu` | `#7A9BB0` (bleu ciel) |

Ces hex sont des valeurs de présentation pour les pastilles et thumbnails uniquement — pas des variables palette. Acceptable car cohérent avec le pattern de Le Croisette (`.pdp-thumb-marine` = `var(--marine)`, `.pdp-thumb-sable` = `var(--creme)`).

**Coloris par défaut au chargement :** `sauge`

---

## Convention de nommage des images

```
images/cannes-sauge-full.webp           ← photo principale (vue de face complète)
images/cannes-sauge-detail-epaule.jpeg  ← détail épaule / revers
images/cannes-sauge-detail-boutons.jpeg ← détail boutons / devant
images/cannes-bleu-full.webp
images/cannes-bleu-detail-epaule.jpeg
images/cannes-bleu-detail-boutons.jpeg
```

*(3 photos par coloris, comme Le Croisette)*

---

## Structure de `le-cannes.html`

Sections dans l'ordre :

### 1. Nav sticky
Identique à `le-croisette.html` (classe `.pdp-nav`). Lien retour → `03-landing-page.html`.

### 2. Zone galerie + infos (`.pdp-main`)
Structure identique à Le Croisette (utiliser `.pdp-main`, pas `.pdp-layout`) :

**Galerie gauche** (`.pdp-gallery`) :
- Photo principale (`.pdp-gallery-main`, id `galleryMain`) avec `photoWrap` + `photoNav` (dots de navigation par photo)
- Bande thumbnails coloris (`.pdp-thumbs`) : 2 éléments `.pdp-thumb` (un par coloris)
- **Note :** il y a deux éléments distincts : (a) les thumbnails de coloris en bas de galerie, et (b) les dots de navigation par photo dans `photoNav`. Les deux doivent être présents comme sur Le Croisette.

**Panel infos droit** (`.pdp-info`, id `pdpInfo`) :
- Label précommande : "Precommande — Livraison été 2026"
- `<h1 class="pdp-product-name">` : Le Cannes
- `<p class="pdp-product-sub">` : Veste sartoriale en lin · Made in Italy
- Étoiles + "Premier lot — soyez parmi les fondateurs"
- Prix : `<span class="pdp-price-old">299€</span>` → `<span class="pdp-price-new">249€</span>` + `<span class="pdp-price-badge">−17% lancement</span>`
- Note prix : "Prix garanti pour les 50 premiers · Paiement uniquement à l'expédition"
- Sélecteur coloris (label + 2 swatches : Gris Sauge · Bleu Clair)
- Sélecteur taille (boutons : 44 46 48 50 52 54) + lien "Guide des tailles →" `#guide-tailles`
- Note taille : `<p class="pdp-size-note">Le mannequin porte du 48 · Taille normale</p>`
- CTA Précommander → `03-landing-page.html#precommande`
- Wishlist link

### 3. Section "Pourquoi Le Cannes" (`.pdp-why`)

Titre : `Pourquoi <em>Le Cannes</em>` (em en `var(--or)` sur fond sombre — même override que Le Croisette)

4 items sur grille 2×2, même structure que Le Croisette (`.pdp-why-grid`, `.pdp-why-item`, `.pdp-why-icon`, `.pdp-why-item-title`, `.pdp-why-item-text`). Chaque icône est un SVG inline avec `viewBox="0 0 48 48"`, `fill="none"`, `stroke="var(--or)"`, `stroke-width="1.2"`, `stroke-linecap="round"`, `stroke-linejoin="round"`.

Les 4 icônes ne sont pas réutilisables depuis Le Croisette (sujets différents). L'implémenteur doit créer des SVG paths simples évocateurs du sujet, en suivant strictement le même style de trait. Suggestions de paths :

| # | Titre | Texte | Suggestion SVG path |
|---|---|---|---|
| 1 | Lin 220g/m² | Lin lavé français, drapé naturel, respire tout l'été. | Lignes de tissu croisées (texture) : `<path d="M8 12 L40 12 M8 20 L40 20 M8 28 L40 28 M8 36 L40 36 M16 8 L16 40 M24 8 L24 40 M32 8 L32 40"/>` |
| 2 | Made in Italy | Confectionné par des tailleurs italiens. Aucun compromis. | Aiguille et fil : `<path d="M14 34 L34 14 M34 14 L30 10 M28 36 C28 36 36 30 36 24 C36 18 30 12 24 12"/>` |
| 3 | Revers peak | Coupe sartoriale structurée, revers en pointe, épaule nette. | Silhouette col cranté : `<path d="M24 8 L24 40 M24 8 L12 20 L18 24 L24 32 M24 8 L36 20 L30 24 L24 32"/>` |
| 4 | Boutons nacre | Boutons en nacre véritable, cousus à la main. | Bouton avec 4 trous : `<circle cx="24" cy="24" r="12"/><circle cx="20" cy="20" r="1.5"/><circle cx="28" cy="20" r="1.5"/><circle cx="20" cy="28" r="1.5"/><circle cx="28" cy="28" r="1.5"/>` |

### 4. Section "Le Look" (`.pdp-look`)
Voir section dédiée ci-dessous.

### 5. Guide des tailles (`.pdp-sizes-section`, id `guide-tailles`)

Même structure que Le Croisette. Le SVG illustratif représente un **buste masculin de face** (épaules, torse, pas de jambes). Il n'existe pas dans le codebase — l'implémenteur doit le créer. Style identique au SVG pantalon de Le Croisette : fond `var(--blanc)`, silhouette `stroke="var(--creme)"`, lignes de mesure `stroke="var(--or)"`, labels `fill="var(--or)"`, `font-family="var(--fu)"`.

SVG de référence (buste, à placer dans le conteneur `.pdp-sizes-illustration` — même classe que Le Croisette, CSS déjà défini) :

```svg
<svg viewBox="0 0 200 220" xmlns="http://www.w3.org/2000/svg" font-family="var(--fu)">
  <!-- Tête -->
  <ellipse cx="100" cy="30" rx="18" ry="22" stroke="var(--creme)" stroke-width="1.2" fill="none"/>
  <!-- Cou -->
  <path d="M88 50 L88 65 M112 50 L112 65" stroke="var(--creme)" stroke-width="1.2" fill="none"/>
  <!-- Épaules + torse -->
  <path d="M88 65 C70 65 40 72 30 85 L25 180 L175 180 L170 85 C160 72 130 65 112 65 Z"
        stroke="var(--creme)" stroke-width="1.2" fill="none"/>
  <!-- Revers veste -->
  <path d="M88 65 L95 100 L100 120 M112 65 L105 100 L100 120" stroke="var(--creme)" stroke-width="0.8" fill="none" stroke-dasharray="3 2"/>

  <!-- Ligne mesure ÉPAULES -->
  <line x1="30" y1="82" x2="170" y2="82" stroke="var(--or)" stroke-width="0.8" stroke-dasharray="3 2"/>
  <line x1="30" y1="76" x2="30" y2="88" stroke="var(--or)" stroke-width="0.8"/>
  <line x1="170" y1="76" x2="170" y2="88" stroke="var(--or)" stroke-width="0.8"/>
  <text x="100" y="78" font-size="7" fill="var(--or)" text-anchor="middle" font-family="var(--fu)">Épaules</text>

  <!-- Ligne mesure POITRINE -->
  <line x1="28" y1="115" x2="172" y2="115" stroke="var(--or)" stroke-width="0.8" stroke-dasharray="3 2"/>
  <line x1="28" y1="109" x2="28" y2="121" stroke="var(--or)" stroke-width="0.8"/>
  <line x1="172" y1="109" x2="172" y2="121" stroke="var(--or)" stroke-width="0.8"/>
  <text x="100" y="111" font-size="7" fill="var(--or)" text-anchor="middle" font-family="var(--fu)">Poitrine</text>
</svg>
```

Tableau des correspondances (affiché sous le SVG, même style que Le Croisette) :

| Taille EU | Poitrine (cm) | Épaules (cm) |
|---|---|---|
| 44 | 86–90 | 43 |
| 46 | 90–94 | 44 |
| 48 | 94–98 | 45 |
| 50 | 98–102 | 46 |
| 52 | 102–106 | 47 |
| 54 | 106–110 | 48 |

### 6. Social proof (`.pdp-social`)

Même structure que `le-croisette.html`. CTA → `03-landing-page.html#precommande` à **249€**.

Remplacer les 3 testimonials pantalon par des testimonials veste :

| Citation | Auteur |
|---|---|
| "Le lin 220g c'est une autre texture. Ça tombe bien, ça ne froisse pas autant qu'on croit." | Thomas R., Lyon |
| "La coupe des revers est impeccable. On dirait une veste d'atelier napolitain." | Marc A., Paris |
| "Je l'ai portée tout le week-end à Saint-Tropez, avec un jean le jour et un pantalon le soir." | Julien F., Bordeaux |

### 7. Footer (`.pdp-footer`)
Identique à `le-croisette.html`.

---

## Section "Le Look" — Design (Option B)

Apparaît **après** "Pourquoi" et **avant** le guide des tailles, sur les deux pages.

### Structure HTML

```html
<section class="pdp-look">
  <div class="pdp-look-inner">
    <div class="pdp-look-header">
      <span class="pdp-look-label">L'ensemble</span>
      <h2 class="pdp-look-title">Porter <em>ensemble</em></h2>
    </div>
    <div class="pdp-look-cards">
      <!-- Carte produit courant (non-cliquable) -->
      <div class="pdp-look-card pdp-look-card--current">
        <div class="pdp-look-card-img" style="background: var(--marine);">
          <span class="pdp-look-card-here">Vous êtes ici</span>
        </div>
        <div class="pdp-look-card-body">
          <div class="pdp-look-card-name">Le Croisette</div>
          <div class="pdp-look-card-sub">Pantalon sartorial · Lin 330g</div>
          <div class="pdp-look-card-price">159€</div>
          <span class="pdp-look-card-link">—</span>
        </div>
      </div>
      <!-- Carte autre produit (cliquable) -->
      <div class="pdp-look-card" data-href="le-cannes.html">
        <div class="pdp-look-card-img" style="background: #8A9480;"></div>
        <div class="pdp-look-card-body">
          <div class="pdp-look-card-name">Le Cannes</div>
          <div class="pdp-look-card-sub">Veste sartoriale · Lin 220g</div>
          <div class="pdp-look-card-price">249€</div>
          <a class="pdp-look-card-link" href="le-cannes.html">Voir la page →</a>
        </div>
      </div>
    </div>
  </div>
</section>
```

### Contenu par page

**Sur `le-croisette.html` :** (HTML donné ci-dessus)
- Carte 1 (courant) : Le Croisette — fond `var(--marine)`, "Vous êtes ici"
- Carte 2 (lien) : Le Cannes — fond `#8A9480` (gris sauge), lien → `le-cannes.html`

**Sur `le-cannes.html` :** (version inversée — HTML ci-dessous)
- Carte 1 (courant) : Le Cannes — fond `var(--marine)`, "Vous êtes ici"
- Carte 2 (lien) : Le Croisette — fond `var(--creme)`, lien → `le-croisette.html`

```html
<section class="pdp-look">
  <div class="pdp-look-inner">
    <div class="pdp-look-header">
      <span class="pdp-look-label">L'ensemble</span>
      <h2 class="pdp-look-title">Porter <em>ensemble</em></h2>
    </div>
    <div class="pdp-look-cards">
      <!-- Carte courant : Le Cannes -->
      <div class="pdp-look-card pdp-look-card--current">
        <div class="pdp-look-card-img" style="background: var(--marine);">
          <span class="pdp-look-card-here">Vous êtes ici</span>
        </div>
        <div class="pdp-look-card-body">
          <div class="pdp-look-card-name">Le Cannes</div>
          <div class="pdp-look-card-sub">Veste sartoriale · Lin 220g</div>
          <div class="pdp-look-card-price">249€</div>
          <span class="pdp-look-card-link">—</span>
        </div>
      </div>
      <!-- Carte lien : Le Croisette -->
      <div class="pdp-look-card" data-href="le-croisette.html">
        <div class="pdp-look-card-img" style="background: var(--creme);"></div>
        <div class="pdp-look-card-body">
          <div class="pdp-look-card-name">Le Croisette</div>
          <div class="pdp-look-card-sub">Pantalon sartorial · Lin 330g</div>
          <div class="pdp-look-card-price">159€</div>
          <a class="pdp-look-card-link" href="le-croisette.html">Voir la page →</a>
        </div>
      </div>
    </div>
  </div>
</section>
```

### JavaScript — navigation au clic

Ajouter dans le bloc `<script>` :

```js
// Le Look — navigation au clic sur carte autre produit
document.querySelectorAll('.pdp-look-card[data-href]').forEach(card => {
  card.addEventListener('click', () => {
    window.location.href = card.dataset.href;
  });
});
```

### CSS complet

```css
.pdp-look {
  background: var(--blanc);
  padding: 6rem 3rem;
}
.pdp-look-inner {
  max-width: 900px;
  margin: 0 auto;
}
.pdp-look-header {
  margin-bottom: 2.5rem;
}
.pdp-look-label {
  display: block;
  font-family: var(--fu);
  font-size: 0.7rem;
  letter-spacing: 0.22em;
  text-transform: uppercase;
  color: var(--or);
  margin-bottom: 0.5rem;
}
.pdp-look-title {
  font-family: var(--fd);
  font-size: 2.8rem;
  font-weight: 300;
  color: var(--marine);
  line-height: 1.1;
}
.pdp-look-title em { color: var(--terra); font-style: italic; }
.pdp-look-cards {
  display: flex;
  gap: 1.5rem;
  max-width: 600px;
}
.pdp-look-card {
  flex: 1;
  border: 1px solid rgba(26,46,66,0.1);
  border-radius: 3px;
  overflow: hidden;
  transition: box-shadow 0.2s;
}
.pdp-look-card[data-href] {
  cursor: pointer;
}
.pdp-look-card[data-href]:hover {
  box-shadow: 0 6px 20px rgba(26,46,66,0.12);
}
.pdp-look-card--current {
  cursor: default;
  opacity: 0.85;
}
.pdp-look-card-img {
  height: 200px;
  display: flex;
  align-items: center;
  justify-content: center;
}
.pdp-look-card-here {
  font-family: var(--fu);
  font-size: 0.6rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: rgba(245,240,232,0.5);
}
.pdp-look-card-body {
  padding: 1.2rem;
  background: var(--blanc);
}
.pdp-look-card-name {
  font-family: var(--fd);
  font-size: 1.4rem;
  font-weight: 300;
  color: var(--marine);
}
.pdp-look-card-sub {
  font-family: var(--fu);
  font-size: 0.65rem;
  color: rgba(26,46,66,0.45);
  letter-spacing: 0.06em;
  margin-top: 0.2rem;
}
.pdp-look-card-price {
  font-family: var(--fu);
  font-size: 0.8rem;
  color: var(--or);
  margin-top: 0.5rem;
}
.pdp-look-card-link {
  display: block;
  font-family: var(--fu);
  font-size: 0.6rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: rgba(26,46,66,0.4);
  margin-top: 0.4rem;
  text-decoration: underline;
}

/* Mobile */
@media (max-width: 600px) {
  .pdp-look { padding: 4rem 1.5rem; }
  .pdp-look-cards { flex-direction: column; max-width: 100%; }
  .pdp-look-card-img { height: 140px; }
}
```

---

## Modifications `le-croisette.html`

**Une seule modification :** insérer la section `.pdp-look` (HTML ci-dessus, version Le Croisette) entre la fermeture de `</section>` de `.pdp-why` et l'ouverture de `<section class="pdp-sizes-section"` (ligne ~1296 dans le fichier actuel).

Ajouter le JS de navigation au clic dans le bloc `<script>` existant.

---

## Modifications `03-landing-page.html`

Dans la section Collection, mettre à jour l'entrée "Le Riviera". Le panneau gauche reste **citation uniquement** (pas d'image — cohérent avec le traitement actuel du Riviera).

| Champ | Ancienne valeur | Nouvelle valeur |
|---|---|---|
| Commentaire HTML | `<!-- Le Riviera — image gauche, texte droite -->` | `<!-- Le Cannes — citation gauche, texte droite -->` |
| `collection-quote` | "Un lin qui n'essaie pas de se faire remarquer." | "La veste qu'on n'enlève pas." |
| `collection-quote-attr` | Le Riviera · 200g | Le Cannes · 220g |
| `product-showcase-name` | Le Riviera | Le Cannes |
| `product-showcase-sub` | Lin lavé 200g · Coupe large | Veste sartoriale · Lin 220g |
| `product-showcase-desc` | Lin lavé 200g, souple... | Veste structurée en lin 220g tissé en Italie. Revers en pointe, boutons nacre. Le blazer qu'on porte de la terrasse au dîner. |
| `pdp-price-old` | (absent) | 299€ |
| Prix affiché | 79€ | 249€ |
| `price-badge` | (absent) | −17% lancement |
| Lien CTA | `href="#"` | `href="le-cannes.html"` |

---

## JavaScript `le-cannes.html`

Objet `colors` (pas de SVG pantalon — uniquement galerie photo) :

```js
const colors = {
  sauge: {
    name: 'Gris Sauge',
    galleryClass: 'color-sauge',
    photos: [
      { src: 'images/cannes-sauge-full.webp', alt: 'Vue complète' },
      { src: 'images/cannes-sauge-detail-epaule.jpeg', alt: 'Détail épaule' },
      { src: 'images/cannes-sauge-detail-boutons.jpeg', alt: 'Détail boutons' }
    ]
  },
  bleu: {
    name: 'Bleu Clair',
    galleryClass: 'color-bleu',
    photos: [
      { src: 'images/cannes-bleu-full.webp', alt: 'Vue complète' },
      { src: 'images/cannes-bleu-detail-epaule.jpeg', alt: 'Détail épaule' },
      { src: 'images/cannes-bleu-detail-boutons.jpeg', alt: 'Détail boutons' }
    ]
  }
};
```

**Pas de `svgWrap` ni de logique SVG pantalon.** La fonction `setColor(color)` gère uniquement `photoWrap` + `photoNav` (même pattern que le branch `c.photos` de Le Croisette, qui est toujours vrai ici).

Ajouter le JS de navigation Le Look (voir section ci-dessus).

---

## CSS gallery backgrounds

```css
.pdp-gallery-main.color-sauge { background: var(--blanc); }
.pdp-gallery-main.color-bleu  { background: var(--blanc); }
```

Swatches :
```css
.swatch-sauge { background: #8A9480; }
.swatch-bleu  { background: #7A9BB0; }
```

Thumbnails :
```css
.pdp-thumb-sauge { background: #8A9480; }
.pdp-thumb-bleu  { background: #7A9BB0; }
```

---

## Critères de succès

- `le-cannes.html` s'ouvre en `file://` sans erreur JS
- Changer de coloris (Gris Sauge ↔ Bleu Clair) : galerie photos et label coloris changent correctement
- Section Le Look visible sur les deux pages : cliquer sur la carte "autre produit" navigue vers la bonne page
- `03-landing-page.html` : bloc Le Cannes affiché (veste, 249€, lien → `le-cannes.html`)
- Palette 7 couleurs respectée sur toute la page (hex `#8A9480` / `#7A9BB0` autorisés pour swatches/thumbnails uniquement)
- Guide des tailles affiche le SVG buste avec lignes de mesure poitrine/épaules
- Aucune erreur console sur les deux pages modifiées
