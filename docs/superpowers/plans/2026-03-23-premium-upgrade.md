# Premium Upgrade — Pages Produit Atelier Solaro

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Transformer les pages produit Le Cannes et Le Croisette pour projeter une image premium cohérente, soignée et crédible.

**Architecture:** Chaque page produit est un fichier HTML autonome avec CSS inline (`<style>`). Les modifications portent sur le texte (accents, cohérence), le CSS (animations, pricing, footer), et le HTML (nouvelles sections, enrichissements). La landing page `03-landing-page.html` est aussi impactée pour la cohérence.

**Tech Stack:** HTML5, CSS3 (variables custom, keyframes, Intersection Observer), Vanilla JS

---

## Fichiers impactés

| Fichier | Rôle | Modifications |
|---|---|---|
| `le-cannes.html` | Page produit veste | Accents, prix, animations, zoom, cross-sell, footer, savoir-faire |
| `le-croisette.html` | Page produit pantalon | Accents, dates, prix, animations, zoom, cross-sell, footer, savoir-faire |
| `03-landing-page.html` | Landing page | Accents, cohérence "Confectionné en France", prix fondateur |

---

## Groupes de tâches parallélisables

Les tâches sont organisées en **3 équipes indépendantes** qui travaillent sur des fichiers différents, puis une **phase de merge** :

| Équipe | Fichier principal | Tâches |
|---|---|---|
| **Agent A — Le Cannes** | `le-cannes.html` | Tasks 1, 3, 4, 5, 6, 7, 8, 9, 10 |
| **Agent B — Le Croisette** | `le-croisette.html` | Tasks 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 |
| **Agent C — Landing** | `03-landing-page.html` | Tasks 1, 4 |

> **Note critique :** Les tâches 4-10 sont les mêmes patterns appliqués à chaque fichier. Chaque agent reçoit les specs complètes et les applique à son fichier.

---

## Task 1: Corriger tous les accents et l'orthographe [P0]

**Fichiers:**
- Modify: `le-cannes.html` (Agent A)
- Modify: `le-croisette.html` (Agent B)
- Modify: `03-landing-page.html` (Agent C)

**Contexte :** Toutes les pages contiennent du texte français sans accents. C'est la correction la plus critique pour la crédibilité premium.

- [ ] **Step 1: Identifier et corriger chaque occurrence dans le HTML (pas le CSS)**

Voici la liste exhaustive des corrections à appliquer dans les balises HTML (texte visible) :

```
Precommande → Précommande
precommande → précommande
Precommander → Précommander
precommander → précommander
ete → été  (dans le contexte "été 2026", pas dans les noms de variables)
Securise → Sécurisé
securise → sécurisé
Debite → Débité
debite → débité
Fabrique → Fabriqué
fabrique → fabriqué
annulee → annulée
veritables → véritables
Confectionne → Confectionné
confectionne → confectionné
Tisse → Tissé
tisse → tissé
Livraison estimee → Livraison estimée
demarrage → démarrage
Repassage → Repassage (OK)
Remboursement → Remboursement (OK)
integral → intégral
Retour gratuit → Retour gratuit (OK)
reception → réception
Lave → Lavé
lave → lavé
Defiler → Défiler
paraitre → paraître
Taille → Taillé (seulement dans "Taillé pour vivre")
Cote → Côte (dans "Côte d'Azur")
caractere → caractère
Matiere → Matière
matiere → matière
debit → débit
apres → après
l'expedition → l'expédition
a l'expedition → à l'expédition
a la wishlist → à la wishlist
Ajouter a → Ajouter à
Precommander a → Précommander à
structuree → structurée
epaule → épaule
portee → portée
Epaules → Épaules
Retour a → Retour à
Debite uniquement a → Débité uniquement à
```

**IMPORTANT :** Ne PAS modifier les noms de classes CSS, les attributs `id`, les noms de variables JS, les noms de fichiers images, les attributs `data-*`. Modifier UNIQUEMENT le texte visible entre les balises HTML et les attributs `alt`.

- [ ] **Step 2: Vérifier visuellement que le rendu est correct**

Ouvrir chaque fichier dans un navigateur et vérifier que les accents s'affichent correctement (l'encodage est UTF-8, donc aucun problème attendu).

- [ ] **Step 3: Commit**

```bash
git add le-cannes.html le-croisette.html 03-landing-page.html
git commit -m "fix: corriger tous les accents manquants sur les 3 pages"
```

---

## Task 2: Corriger les dates 2025 → 2026 sur Le Croisette [P0]

**Fichiers:**
- Modify: `le-croisette.html` (Agent B uniquement)

- [ ] **Step 1: Remplacer toutes les dates 2025 par 2026**

Occurrences à corriger dans `le-croisette.html` :

| Ligne ~ | Ancien | Nouveau |
|---|---|---|
| `<meta name="description">` | `été 2025` | `été 2026` |
| `.pdp-preorder-label` | `Livraison ete 2025` → (déjà corrigé accents: `Livraison été 2025`) | `Livraison été 2026` |
| `.pdp-reas-title` | `Livraison ete 2025` | `Livraison été 2026` |
| `.pdp-acc-content` (Livraison) | `juin 2025` | `juin 2026` |
| `.pdp-acc-content` (Livraison) | `juillet–août 2025` | `juillet–août 2026` |
| `.pdp-footer-copy` | `© 2025 Atelier Solaro` | `© 2026 Atelier Solaro` |

- [ ] **Step 2: Commit**

```bash
git add le-croisette.html
git commit -m "fix: corriger dates 2025 → 2026 sur Le Croisette"
```

---

## Task 3: Harmoniser "Confectionné en France" vs "Made in Italy" [P0]

**Fichiers:**
- Modify: `le-cannes.html` (Agent A)
- Modify: `le-croisette.html` (Agent B)

> **Note :** `03-landing-page.html` dit déjà "Confectionné en France" partout — rien à changer dessus pour cette tâche.

**Contexte :** La landing affirme "Confectionné en France" et "Lin français". Les pages produit affichent "Made in Italy". La réalité : lin cultivé en France, tissé en Italie, confectionné en France. Il faut harmoniser les pages produit avec la landing.

- [ ] **Step 1: Mettre à jour le badge galerie**

Dans `le-cannes.html` et `le-croisette.html`, remplacer :
```html
<span class="gallery-badge">Made in Italy</span>
```
par :
```html
<span class="gallery-badge">Confectionné en France</span>
```

- [ ] **Step 2: Mettre à jour le sous-titre produit**

Dans `le-cannes.html`, remplacer :
```html
<p class="pdp-product-sub">Veste sartoriale en lin &middot; Made in Italy</p>
```
par :
```html
<p class="pdp-product-sub">Veste sartoriale en lin &middot; Confectionné en France</p>
```

Dans `le-croisette.html`, remplacer :
```html
<p class="pdp-product-sub">Pantalon sartorial en lin &middot; Made in Italy</p>
```
par :
```html
<p class="pdp-product-sub">Pantalon sartorial en lin &middot; Confectionné en France</p>
```

- [ ] **Step 3: Mettre à jour la meta description de le-cannes.html**

Remplacer `confectionnée en Italie` par `confectionnée en France` dans la balise `<meta name="description">`.

- [ ] **Step 4: Mettre à jour la section "Pourquoi" — remplacer "Made in Italy" par "Lin français, fait en France"**

Dans les deux pages produit, dans la section `.pdp-why`, remplacer l'item "Made in Italy" :

Titre : `Made in Italy` → `Fait en France`
Texte : adapter pour mentionner "Lin français tissé en Italie, confectionné en France."

- [ ] **Step 5: Mettre à jour les sections accordion "Composition"**

Dans `le-cannes.html` : `Tissé et confectionné en Italie` → `Lin français, tissé en Italie, confectionné en France`
Dans `le-croisette.html` : `Tissé en Italie` → `Lin français, tissé en Italie, confectionné en France`

- [ ] **Step 6: Mettre à jour la reassurance**

Dans les deux pages, `.pdp-reas-desc` : `Fabriqué sur commande en Italie` → `Fabriqué sur commande en France`

- [ ] **Step 7: Commit**

```bash
git add le-cannes.html le-croisette.html
git commit -m "fix: harmoniser 'Confectionné en France' sur les pages produit"
```

---

## Task 4: Repositionner le prix en "Prix Fondateur" [P1]

**Fichiers:**
- Modify: `le-cannes.html`
- Modify: `le-croisette.html`
- Modify: `03-landing-page.html`

**Contexte :** Le trio prix barré + prix réduit + badge "-17%" fait discount. On repositionne en "prix fondateur" plus premium.

- [ ] **Step 1: Remplacer le CSS du pricing dans chaque page produit**

Dans le `<style>` de `le-cannes.html` et `le-croisette.html`, **remplacer** la règle `.pdp-price-badge` existante (qui a `background: rgba(192,104,72,0.12); color: var(--terra);`) par le nouveau style doré, et **ajouter** `.pdp-price-future` :

```css
.pdp-price-badge {
  font-size: 0.55rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  background: rgba(201,169,110,0.08);
  color: var(--or);
  padding: 0.3rem 0.8rem;
  border: 1px solid rgba(201,169,110,0.25);
}

.pdp-price-future {
  font-size: 0.7rem;
  color: rgba(26,46,66,0.35);
  margin-top: 0.3rem;
  letter-spacing: 0.03em;
}
```

- [ ] **Step 2: Remplacer le HTML du pricing dans le-cannes.html**

Ancien :
```html
<div class="pdp-pricing">
  <span class="pdp-price-old">299&euro;</span>
  <span class="pdp-price-new">249&euro;</span>
  <span class="pdp-price-badge">&minus;17% lancement</span>
</div>
```

Nouveau :
```html
<div class="pdp-pricing">
  <span class="pdp-price-new">249&euro;</span>
  <span class="pdp-price-badge">Prix fondateur</span>
</div>
<p class="pdp-price-future">Prix collection : 299&euro;</p>
```

- [ ] **Step 3: Remplacer le HTML du pricing dans le-croisette.html**

Ancien :
```html
<div class="pdp-pricing">
  <span class="pdp-price-old">199&euro;</span>
  <span class="pdp-price-new">159&euro;</span>
  <span class="pdp-price-badge">&minus;20% lancement</span>
</div>
```

Nouveau :
```html
<div class="pdp-pricing">
  <span class="pdp-price-new">159&euro;</span>
  <span class="pdp-price-badge">Prix fondateur</span>
</div>
<p class="pdp-price-future">Prix collection : 199&euro;</p>
```

- [ ] **Step 4: Mettre à jour le pricing sur la landing page**

Dans `03-landing-page.html`, pour les deux produits dans `.collection-row-info` :

Le Cannes — remplacer :
```html
<div class="product-pricing">
  <span class="price-old">299&euro;</span>
  <span class="price-new">249&euro;</span>
  <span class="price-badge">&minus;17% lancement</span>
</div>
```
par :
```html
<div class="product-pricing">
  <span class="price-new">249&euro;</span>
  <span class="price-badge">Prix fondateur</span>
</div>
```

Le Croisette — même transformation avec 159 EUR.

- [ ] **Step 5: Mettre à jour les CTA de la nav et du mobile**

Dans `le-cannes.html` :
- `.pdp-nav-cta` : `Precommander a 249€` → `Précommander — Prix fondateur`
- `.mobile-cta-btn` : `Precommander →` → `Précommander →` (garder la flèche, pas de prix)

Dans `le-croisette.html` :
- `.pdp-nav-cta` : `Precommander a 159€` → `Précommander — Prix fondateur`
- `.mobile-cta-btn` : `Precommander →` → `Précommander →` (garder la flèche, pas de prix)

- [ ] **Step 6: Supprimer le CSS `.pdp-price-old` / `.price-old` devenu inutile**

Supprimer les règles CSS correspondantes dans les 3 fichiers pour nettoyer le code.

- [ ] **Step 7: Commit**

```bash
git add le-cannes.html le-croisette.html 03-landing-page.html
git commit -m "feat: repositionner le prix en 'Prix Fondateur' (premium)"
```

---

## Task 5: Ajouter les animations au scroll (Intersection Observer) [P1]

**Fichiers:**
- Modify: `le-cannes.html`
- Modify: `le-croisette.html`

- [ ] **Step 1: Ajouter le CSS des animations**

Dans le `<style>` de chaque page produit, ajouter :

```css
/* ── SCROLL ANIMATIONS ── */
.reveal {
  opacity: 0;
  transform: translateY(30px);
  transition: opacity 0.8s cubic-bezier(0.25, 0.46, 0.45, 0.94),
              transform 0.8s cubic-bezier(0.25, 0.46, 0.45, 0.94);
}

.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}

.reveal-delay-1 { transition-delay: 0.1s; }
.reveal-delay-2 { transition-delay: 0.2s; }
.reveal-delay-3 { transition-delay: 0.3s; }
.reveal-delay-4 { transition-delay: 0.4s; }
```

- [ ] **Step 2: Ajouter la classe `reveal` aux sections clés**

Ajouter `class="reveal"` (ou ajouter `reveal` aux classes existantes) sur :
- Chaque `.pdp-why-item` (avec `reveal-delay-1` à `reveal-delay-4`)
- Le `.pdp-look-header`
- Chaque `.pdp-look-card` (avec delays)
- Le `.pdp-sizes-inner`
- Le `.pdp-social-title`
- Le `.pdp-counter-wrap`
- Chaque `.pdp-testimonial` (avec delays)

- [ ] **Step 3: Ajouter le JS Intersection Observer**

À la fin du `<script>` existant, ajouter :

```javascript
// ── Scroll reveal ──
const revealObserver = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
      revealObserver.unobserve(entry.target);
    }
  });
}, { threshold: 0.15 });

document.querySelectorAll('.reveal').forEach(el => revealObserver.observe(el));
```

- [ ] **Step 4: Commit**

```bash
git add le-cannes.html le-croisette.html
git commit -m "feat: ajouter animations au scroll (Intersection Observer)"
```

---

## Task 6: Enrichir la section cross-sell "Le Look" [P1]

**Fichiers:**
- Modify: `le-cannes.html`
- Modify: `le-croisette.html`

- [ ] **Step 1: Remplacer le fond uni par une image dans la carte du produit courant**

> **ATTENTION :** Le fichier `images/cannes-sauge-full.webp` est référencé dans `le-cannes.html` mais **n'existe pas sur le disque**. Pour Le Cannes, utiliser un fond dégradé en fallback. Pour Le Croisette, l'image `images/croisette-marine-terrasse.png` existe.

Dans `le-cannes.html`, la carte "Vous êtes ici" :
```html
<div class="pdp-look-card-img" style="background: var(--marine);">
  <span class="pdp-look-card-here">Vous &ecirc;tes ici</span>
</div>
```
Remplacer par (fallback dégradé car image manquante) :
```html
<div class="pdp-look-card-img" style="position:relative;overflow:hidden;background:linear-gradient(135deg, #8A9480 0%, #6B7A64 100%);">
  <span class="pdp-look-card-here" style="position:absolute;bottom:0.5rem;left:0.5rem;background:rgba(15,28,42,0.7);padding:0.2rem 0.6rem;backdrop-filter:blur(4px);">Vous &ecirc;tes ici</span>
</div>
```

Dans `le-croisette.html`, la carte "Vous êtes ici" (image existante) :
```html
<div class="pdp-look-card-img" style="background: var(--marine);">
  <span class="pdp-look-card-here">Vous &ecirc;tes ici</span>
</div>
```
Remplacer par :
```html
<div class="pdp-look-card-img" style="position:relative;overflow:hidden;">
  <img src="images/croisette-marine-terrasse.png" alt="Le Croisette" style="width:100%;height:100%;object-fit:cover;object-position:center 20%;">
  <span class="pdp-look-card-here" style="position:absolute;bottom:0.5rem;left:0.5rem;background:rgba(15,28,42,0.7);padding:0.2rem 0.6rem;backdrop-filter:blur(4px);">Vous &ecirc;tes ici</span>
</div>
```

- [ ] **Step 2: Ajouter une image dans la carte du produit lié**

Dans `le-cannes.html`, la carte "Le Croisette" :
```html
<div class="pdp-look-card-img" style="background: var(--creme);"></div>
```
Remplacer par :
```html
<div class="pdp-look-card-img" style="overflow:hidden;">
  <img src="images/croisette-marine-terrasse.png" alt="Le Croisette" style="width:100%;height:100%;object-fit:cover;object-position:center 20%;">
</div>
```

Dans `le-croisette.html`, la carte "Le Cannes" (image manquante, utiliser dégradé) :
```html
<div class="pdp-look-card-img" style="background: #8A9480;"></div>
```
Remplacer par :
```html
<div class="pdp-look-card-img" style="background:linear-gradient(135deg, #8A9480 0%, #6B7A64 100%);"></div>
```

- [ ] **Step 3: Ajouter le CSS et le HTML du prix du look complet**

Dans le `<style>` de chaque page, ajouter :

```css
.pdp-look-total {
  margin-top: 2rem;
  padding: 1.5rem 2rem;
  border: 1px solid rgba(201,169,110,0.2);
  display: inline-flex;
  align-items: baseline;
  gap: 1rem;
}

.pdp-look-total-price {
  font-family: var(--fd);
  font-size: 1.6rem;
  font-weight: 300;
  color: var(--or);
}

.pdp-look-total-label {
  font-size: 0.6rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: rgba(26,46,66,0.4);
}
```

Après la div `.pdp-look-cards`, ajouter dans les deux pages :

```html
<div class="pdp-look-total">
  <span class="pdp-look-total-price">408&euro;</span>
  <span class="pdp-look-total-label">L'ensemble &middot; Prix fondateur</span>
</div>
```

- [ ] **Step 4: Commit**

```bash
git add le-cannes.html le-croisette.html
git commit -m "feat: enrichir cross-sell Le Look avec images et prix ensemble"
```

---

## Task 7: Ajouter le zoom photo au survol [P2]

**Fichiers:**
- Modify: `le-cannes.html`
- Modify: `le-croisette.html`

- [ ] **Step 1: Ajouter le CSS du zoom**

Dans le `<style>` de chaque page, ajouter :

```css
/* ── ZOOM PHOTO ── */
.pdp-gallery-main {
  cursor: zoom-in;
}

.pdp-gallery-main.zoomed {
  cursor: zoom-out;
}

.pdp-gallery-main.zoomed .pdp-photo-wrap img {
  transform: scale(2);
  transition: transform 0.3s ease;
}

.pdp-photo-wrap img {
  transition: transform 0.3s ease;
  transform-origin: var(--zoom-x, center) var(--zoom-y, center);
}
```

- [ ] **Step 2: Ajouter le JS du zoom**

À la fin du `<script>`, ajouter :

```javascript
// ── Zoom photo ──
const galleryMain = document.getElementById('galleryMain');
galleryMain.addEventListener('click', function(e) {
  this.classList.toggle('zoomed');
});
galleryMain.addEventListener('mousemove', function(e) {
  if (!this.classList.contains('zoomed')) return;
  const rect = this.getBoundingClientRect();
  const x = ((e.clientX - rect.left) / rect.width) * 100;
  const y = ((e.clientY - rect.top) / rect.height) * 100;
  const img = this.querySelector('.pdp-photo-wrap.active img');
  if (img) {
    img.style.transformOrigin = x + '% ' + y + '%';
  }
});
```

- [ ] **Step 3: Commit**

```bash
git add le-cannes.html le-croisette.html
git commit -m "feat: ajouter zoom photo au survol sur la galerie produit"
```

---

## Task 8: Rendre les témoignages cohérents avec la précommande [P2]

**Fichiers:**
- Modify: `le-cannes.html`
- Modify: `le-croisette.html`

**Contexte :** Les témoignages actuels parlent du produit au passé ("je l'ai portée") alors que le produit est en précommande. On les remplace par des témoignages sur le concept, la matière, ou la marque.

- [ ] **Step 1: Remplacer les témoignages dans le-cannes.html**

```html
<div class="pdp-testimonial">
  <p class="pdp-testimonial-text">&laquo; J'ai touch&eacute; le lin 220g en showroom. C'est une autre texture, souple mais avec du corps. J'ai pr&eacute;command&eacute; imm&eacute;diatement. &raquo;</p>
  <span class="pdp-testimonial-author">&mdash; Thomas R., Lyon</span>
</div>
<div class="pdp-testimonial">
  <p class="pdp-testimonial-text">&laquo; Une marque qui fabrique en France, en pr&eacute;commande, sans surstock. C'est exactement ce que je cherchais. &raquo;</p>
  <span class="pdp-testimonial-author">&mdash; Marc A., Paris</span>
</div>
<div class="pdp-testimonial">
  <p class="pdp-testimonial-text">&laquo; Le revers en pointe, les boutons nacre, le lin fran&ccedil;ais. &Agrave; ce prix-l&agrave;, c'est une &eacute;vidence. &raquo;</p>
  <span class="pdp-testimonial-author">&mdash; Julien F., Bordeaux</span>
</div>
```

- [ ] **Step 2: Remplacer les témoignages dans le-croisette.html**

```html
<div class="pdp-testimonial">
  <p class="pdp-testimonial-text">&laquo; Un pantalon en lin 330g taille haute, c'est le genre de pi&egrave;ce qu'on ne trouve que chez les tailleurs italiens. L&agrave;, c'est fait en France, &agrave; un prix honn&ecirc;te. &raquo;</p>
  <span class="pdp-testimonial-author">&mdash; Antoine L., Nice</span>
</div>
<div class="pdp-testimonial">
  <p class="pdp-testimonial-text">&laquo; J'ai vu les &eacute;chantillons de tissu. Le grammage est s&eacute;rieux, c'est du vrai lin sartorial. Pr&eacute;command&eacute; en marine et sable. &raquo;</p>
  <span class="pdp-testimonial-author">&mdash; Pierre D., Marseille</span>
</div>
<div class="pdp-testimonial">
  <p class="pdp-testimonial-text">&laquo; Enfin une marque fran&ccedil;aise qui propose du sur-mesure accessible. Les d&eacute;tails de coupe sont impeccables. &raquo;</p>
  <span class="pdp-testimonial-author">&mdash; Nicolas M., Cannes</span>
</div>
```

- [ ] **Step 3: Commit**

```bash
git add le-cannes.html le-croisette.html
git commit -m "fix: rendre les témoignages cohérents avec le modèle précommande"
```

---

## Task 9: Enrichir le footer des pages produit [P2]

**Fichiers:**
- Modify: `le-cannes.html`
- Modify: `le-croisette.html`

**Contexte :** Le footer actuel est minimal (logo + 3 liens). On l'aligne sur le footer complet de la landing page.

- [ ] **Step 1: Remplacer le CSS du footer**

Remplacer les styles `.pdp-footer*` par le système de la landing :

```css
.pdp-footer {
  background: var(--marine);
  padding: 5rem 3rem 3rem;
}

.pdp-footer-top {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr 1fr;
  gap: 3rem;
  padding-bottom: 4rem;
  border-bottom: 1px solid rgba(255,255,255,0.05);
  margin-bottom: 2rem;
  max-width: 1100px;
  margin-left: auto;
  margin-right: auto;
}

@media(max-width:800px){ .pdp-footer-top{ grid-template-columns:1fr 1fr; } }

.pdp-footer-brand-wrap {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  margin-bottom: 1.2rem;
}

.pdp-footer-tagline-full {
  font-family: var(--fd);
  font-style: italic;
  font-size: 0.9rem;
  color: rgba(245,240,232,0.25);
  margin-bottom: 1.5rem;
  line-height: 1.6;
}

.pdp-footer-social {
  display: flex;
  gap: 0.8rem;
}

.pdp-footer-social-link {
  width: 32px; height: 32px;
  border: 1px solid rgba(255,255,255,0.1);
  display: flex;
  align-items: center;
  justify-content: center;
  text-decoration: none;
  transition: border-color 0.3s;
}

.pdp-footer-social-link:hover { border-color: var(--or); }
.pdp-footer-social-link svg { width: 14px; height: 14px; }

.pdp-footer-col-title {
  font-size: 0.55rem;
  letter-spacing: 0.35em;
  text-transform: uppercase;
  color: var(--or);
  margin-bottom: 1.5rem;
}

.pdp-footer-col ul { list-style: none; }
.pdp-footer-col li { margin-bottom: 0.7rem; }

.pdp-footer-col a {
  font-size: 0.8rem;
  color: rgba(245,240,232,0.3);
  text-decoration: none;
  transition: color 0.3s;
  letter-spacing: 0.05em;
}

.pdp-footer-col a:hover { color: rgba(245,240,232,0.7); }

.pdp-footer-bottom {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 1rem;
  max-width: 1100px;
  margin: 0 auto;
}

.pdp-footer-copy {
  font-size: 0.65rem;
  letter-spacing: 0.1em;
  color: rgba(245,240,232,0.15);
}

.pdp-footer-made {
  font-size: 0.65rem;
  letter-spacing: 0.1em;
  color: rgba(245,240,232,0.15);
}

.pdp-footer-made span { color: var(--or); }

.pdp-footer-wordmark {
  font-family: var(--fd);
  font-weight: 300;
  font-size: 0.9rem;
  letter-spacing: 0.15em;
  color: var(--blanc);
  text-transform: uppercase;
}
```

- [ ] **Step 2: Remplacer le HTML du footer**

Remplacer le `<footer>` actuel dans les deux pages par :

```html
<footer class="pdp-footer">
  <div class="pdp-footer-top">
    <div>
      <div class="pdp-footer-brand-wrap">
        <img src="images/logo-solaro.png" alt="Atelier Solaro" class="footer-logo-img">
        <span class="pdp-footer-wordmark">Atelier Solaro</span>
      </div>
      <p class="pdp-footer-tagline-full">&ldquo;Taill&eacute; pour vivre,<br>pas pour para&icirc;tre.&rdquo;</p>
      <div class="pdp-footer-social">
        <a href="#" class="pdp-footer-social-link">
          <svg viewBox="0 0 24 24" fill="none" stroke="rgba(245,240,232,0.4)" stroke-width="1.5"><rect x="2" y="2" width="20" height="20" rx="5"/><circle cx="12" cy="12" r="4"/><circle cx="17.5" cy="6.5" r="1" fill="rgba(245,240,232,0.4)" stroke="none"/></svg>
        </a>
      </div>
    </div>

    <div class="pdp-footer-col">
      <div class="pdp-footer-col-title">Collection</div>
      <ul>
        <li><a href="le-cannes.html">Le Cannes</a></li>
        <li><a href="le-croisette.html">Le Croisette</a></li>
        <li><a href="03-landing-page.html#matieres">Mati&egrave;res</a></li>
      </ul>
    </div>

    <div class="pdp-footer-col">
      <div class="pdp-footer-col-title">Atelier</div>
      <ul>
        <li><a href="03-landing-page.html">Notre histoire</a></li>
        <li><a href="#">Fabrication</a></li>
        <li><a href="#">Presse</a></li>
      </ul>
    </div>

    <div class="pdp-footer-col">
      <div class="pdp-footer-col-title">Service</div>
      <ul>
        <li><a href="#guide-tailles">Guide des tailles</a></li>
        <li><a href="#">Livraison &amp; retours</a></li>
        <li><a href="#">Contact</a></li>
      </ul>
    </div>
  </div>

  <div class="pdp-footer-bottom">
    <span class="pdp-footer-copy">&copy; 2026 Atelier Solaro &mdash; Tous droits r&eacute;serv&eacute;s</span>
    <span class="pdp-footer-made">Cannes &middot; <span>C&ocirc;te d'Azur</span></span>
  </div>
</footer>
```

- [ ] **Step 3: Commit**

```bash
git add le-cannes.html le-croisette.html
git commit -m "feat: enrichir le footer des pages produit (aligné sur la landing)"
```

---

## Task 10: Ajouter une section "Savoir-faire" narrative [P3]

**Fichiers:**
- Modify: `le-cannes.html`
- Modify: `le-croisette.html`

**Contexte :** Ajouter une section éditoriale entre "Pourquoi Le Cannes/Croisette" et "Le Look" pour renforcer le storytelling premium.

- [ ] **Step 1: Ajouter le CSS**

```css
/* ── SAVOIR-FAIRE ── */
.pdp-craft {
  background: var(--creme);
  padding: 6rem 3rem;
}

.pdp-craft-inner {
  max-width: 1000px;
  margin: 0 auto;
}

.pdp-craft-header {
  margin-bottom: 4rem;
}

.pdp-craft-label {
  font-size: 0.6rem;
  letter-spacing: 0.35em;
  text-transform: uppercase;
  color: var(--or);
  display: block;
  margin-bottom: 0.8rem;
}

.pdp-craft-title {
  font-family: var(--fd);
  font-size: clamp(2rem, 4vw, 2.8rem);
  font-weight: 300;
  color: var(--marine);
  line-height: 1.1;
}

.pdp-craft-title em { font-style: italic; color: var(--terra); }

.pdp-craft-grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 2rem;
}

@media(max-width:800px) { .pdp-craft-grid { grid-template-columns: 1fr; } }

.pdp-craft-card {
  position: relative;
  overflow: hidden;
}

.pdp-craft-card-img {
  width: 100%;
  height: 280px;
  object-fit: cover;
  display: block;
}

.pdp-craft-card-overlay {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  padding: 1.5rem;
  background: linear-gradient(to top, rgba(15,28,42,0.85) 0%, transparent 100%);
}

.pdp-craft-card-num {
  font-family: var(--fd);
  font-style: italic;
  font-size: 1.8rem;
  color: var(--or);
  opacity: 0.6;
  display: block;
  margin-bottom: 0.3rem;
}

.pdp-craft-card-title {
  font-family: var(--fd);
  font-size: 1.1rem;
  font-weight: 300;
  color: var(--blanc);
  margin-bottom: 0.3rem;
}

.pdp-craft-card-text {
  font-size: 0.7rem;
  line-height: 1.7;
  color: rgba(245,240,232,0.5);
}
```

- [ ] **Step 2: Ajouter le HTML — Le Cannes**

Insérer **après** la section `.pdp-why` et **avant** la section `.pdp-look` dans `le-cannes.html` :

```html
<section class="pdp-craft">
  <div class="pdp-craft-inner">
    <div class="pdp-craft-header">
      <span class="pdp-craft-label">Savoir-faire</span>
      <h2 class="pdp-craft-title">Trois &eacute;tapes, <em>z&eacute;ro compromis.</em></h2>
    </div>
    <div class="pdp-craft-grid">
      <div class="pdp-craft-card reveal">
        <img class="pdp-craft-card-img" src="images/tissu-lin.png" alt="Lin fran&ccedil;ais">
        <div class="pdp-craft-card-overlay">
          <span class="pdp-craft-card-num">01</span>
          <div class="pdp-craft-card-title">Lin fran&ccedil;ais</div>
          <p class="pdp-craft-card-text">Cultiv&eacute; en Normandie et Picardie. Trac&eacute; du champ au v&ecirc;tement.</p>
        </div>
      </div>
      <div class="pdp-craft-card reveal reveal-delay-1">
        <img class="pdp-craft-card-img" src="images/detail-couture.png" alt="Confection fran&ccedil;aise">
        <div class="pdp-craft-card-overlay">
          <span class="pdp-craft-card-num">02</span>
          <div class="pdp-craft-card-title">Confectionn&eacute; en France</div>
          <p class="pdp-craft-card-text">Chaque pi&egrave;ce est fa&ccedil;onn&eacute;e &agrave; la main. Boutons nacre cousus un &agrave; un.</p>
        </div>
      </div>
      <div class="pdp-craft-card reveal reveal-delay-2">
        <img class="pdp-craft-card-img" src="images/mise-en-scene-portrait.png" alt="Pi&egrave;ce num&eacute;rot&eacute;e">
        <div class="pdp-craft-card-overlay">
          <span class="pdp-craft-card-num">03</span>
          <div class="pdp-craft-card-title">Pi&egrave;ce num&eacute;rot&eacute;e</div>
          <p class="pdp-craft-card-text">Chaque veste porte son num&eacute;ro. Fabriqu&eacute;e sur commande, z&eacute;ro surstock.</p>
        </div>
      </div>
    </div>
  </div>
</section>
```

- [ ] **Step 3: Ajouter le HTML — Le Croisette**

Même structure, adaptée au pantalon. Insérer après `.pdp-why` et avant `.pdp-look` dans `le-croisette.html` :

```html
<section class="pdp-craft">
  <div class="pdp-craft-inner">
    <div class="pdp-craft-header">
      <span class="pdp-craft-label">Savoir-faire</span>
      <h2 class="pdp-craft-title">Trois &eacute;tapes, <em>z&eacute;ro compromis.</em></h2>
    </div>
    <div class="pdp-craft-grid">
      <div class="pdp-craft-card reveal">
        <img class="pdp-craft-card-img" src="images/tissu-lin.png" alt="Lin fran&ccedil;ais 330g">
        <div class="pdp-craft-card-overlay">
          <span class="pdp-craft-card-num">01</span>
          <div class="pdp-craft-card-title">Lin 330g/m&sup2;</div>
          <p class="pdp-craft-card-text">Le m&ecirc;me grammage que les grandes maisons sartoriales. Dense, structur&eacute;, noble.</p>
        </div>
      </div>
      <div class="pdp-craft-card reveal reveal-delay-1">
        <img class="pdp-craft-card-img" src="images/croisette-marine-detail-ceinture.png" alt="D&eacute;tails de coupe">
        <div class="pdp-craft-card-overlay">
          <span class="pdp-craft-card-num">02</span>
          <div class="pdp-craft-card-title">Coupe sartoriale</div>
          <p class="pdp-craft-card-text">Taille haute, une pince, pattes de serrage. Chaque d&eacute;tail pens&eacute; pour la silhouette.</p>
        </div>
      </div>
      <div class="pdp-craft-card reveal reveal-delay-2">
        <img class="pdp-craft-card-img" src="images/mise-en-scene-portrait.png" alt="Fabriqu&eacute; en France">
        <div class="pdp-craft-card-overlay">
          <span class="pdp-craft-card-num">03</span>
          <div class="pdp-craft-card-title">Sur pr&eacute;commande</div>
          <p class="pdp-craft-card-text">Fabriqu&eacute; uniquement sur commande. Z&eacute;ro gaspillage, prix fondateur garanti.</p>
        </div>
      </div>
    </div>
  </div>
</section>
```

- [ ] **Step 4: Commit**

```bash
git add le-cannes.html le-croisette.html
git commit -m "feat: ajouter section Savoir-faire narrative sur les pages produit"
```

---

## Ordre d'exécution recommandé

```
Phase 1 — Corrections texte (parallélisable par fichier) :
  Agent A (le-cannes.html)   : Task 1 → Task 3 → Task 4
  Agent B (le-croisette.html): Task 1 → Task 2 → Task 3 → Task 4
  Agent C (03-landing-page.html): Task 1 → Task 4

Phase 2 — Enrichissements UX (parallélisable par fichier) :
  Agent A (le-cannes.html)   : Task 5 → Task 6 → Task 7
  Agent B (le-croisette.html): Task 5 → Task 6 → Task 7

Phase 3 — Contenu & structure (parallélisable par fichier) :
  Agent A (le-cannes.html)   : Task 8 → Task 9 → Task 10
  Agent B (le-croisette.html): Task 8 → Task 9 → Task 10
```
