# Landing de marque Atelier Solaro — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Restructurer `03-landing-page.html` d'une landing produit Croisette en landing de marque 2 produits (Le Riviera + Le Croisette) avec Manifeste, Origine et Territoire.

**Architecture:** Fichier HTML unique avec CSS et JS inline. Tout le CSS existant est conservé ; de nouvelles classes sont ajoutées. Les sections Stats Bar et Lookbook sont supprimées. 7 nouvelles sections ou sections refactorées en ordre : Hero → Manifeste → Origine → Collection → Matières → Territoire → Précommande.

**Tech Stack:** HTML5, CSS3 (variables CSS, grid, flexbox), JavaScript vanilla inline, Google Fonts (Cormorant Garamond + Jost).

**Spec:** `docs/superpowers/specs/2026-03-22-landing-marque-design.md`

**Vérification :** Pas de test runner — chaque tâche se termine par une vérification visuelle dans le navigateur (ouvrir `03-landing-page.html` en `file://` ou via un serveur local).

---

## File Map

| Fichier | Action | Responsabilité |
|---|---|---|
| `03-landing-page.html` | Modifier | Page entière — HTML + CSS + JS inline |

---

### Task 1: Supprimer les sections obsolètes et leur CSS

**Fichiers :**
- Modifier : `03-landing-page.html`

- [ ] **Step 1 : Supprimer le bloc `.stats-bar` dans le HTML**

  Localiser et supprimer le bloc complet (lignes ~1163–1185) :
  ```html
  <!-- ── STATS BAR ── -->
  <div class="stats-bar">
    ...
  </div>
  ```

- [ ] **Step 2 : Supprimer le CSS de `.stats-bar`**

  Localiser et supprimer le bloc CSS (lignes ~355–390) :
  ```css
  /* ── STATS BAR ── */
  .stats-bar { ... }
  .stat-item { ... }
  .stat-num { ... }
  .stat-label { ... }
  ```

- [ ] **Step 3 : Supprimer le bloc `#lookbook` dans le HTML**

  Localiser et supprimer le bloc complet (lignes ~1283–1329) :
  ```html
  <!-- ── LOOKBOOK ── -->
  <section class="lookbook" id="lookbook">
    ...
  </section>
  ```

- [ ] **Step 4 : Supprimer le CSS du lookbook**

  Localiser et supprimer :
  ```css
  /* ── LOOKBOOK ── */
  .lookbook { ... }
  .lookbook-grid { ... }
  .look-cell { ... }
  .look-cell-1 { ... }
  .look-inner { ... }
  .look-cell:hover .look-inner { ... }
  .look-tag { ... }
  .look-a { ... }
  .look-b { ... }
  .look-c { ... }
  .look-d { ... }
  .look-placeholder { ... }
  .look-placeholder-text { ... }
  ```

- [ ] **Step 5 : Vérifier dans le navigateur**

  Ouvrir `03-landing-page.html`. La page doit afficher : Nav → Hero → Produit → Matières → Précommande → Footer. Pas de stats bar, pas de lookbook. Pas d'erreur de layout.

---

### Task 2: Mettre à jour `<head>`, nav et footer

**Fichiers :**
- Modifier : `03-landing-page.html`

- [ ] **Step 1 : Mettre à jour le `<title>`**

  ```html
  <title>Atelier Solaro — L'élégance du sud · Cannes · Côte d'Azur</title>
  ```

- [ ] **Step 2 : Mettre à jour les liens de la nav**

  Remplacer le `<ul class="nav-links">` existant :
  ```html
  <ul class="nav-links">
    <li><a href="#collection">Collection</a></li>
    <li><a href="#matieres">Matières</a></li>
    <li><a href="#territoire">Territoire</a></li>
    <li><a href="#precommande" class="nav-cta">Précommander</a></li>
  </ul>
  ```

- [ ] **Step 3 : Mettre à jour la colonne footer "Le Croisette"**

  Remplacer la première `.footer-col` (après `.footer-brand`) :
  ```html
  <div class="footer-col">
    <div class="footer-col-title">Collection</div>
    <ul>
      <li><a href="#collection">La collection</a></li>
      <li><a href="#matieres">Matières</a></li>
      <li><a href="#territoire">Territoire</a></li>
      <li><a href="#precommande">Précommander</a></li>
    </ul>
  </div>
  ```

- [ ] **Step 4 : Mettre à jour le copyright**

  ```html
  <span class="footer-copy">&copy; 2026 Atelier Solaro &mdash; Tous droits réservés</span>
  ```

- [ ] **Step 5 : Vérifier dans le navigateur**

  Titre onglet = "Atelier Solaro — L'élégance du sud…". Les liens nav et footer pointent vers les nouvelles ancres. Les clics sur les liens nav ne scroll plus vers #lookbook.

---

### Task 3: Refactorer le Hero en version typographique de marque

**Fichiers :**
- Modifier : `03-landing-page.html`

- [ ] **Step 1 : Supprimer `.hero-silhouette`**

  Dans la section `<section class="hero">`, supprimer le bloc :
  ```html
  <!-- Silhouette deco -->
  <svg class="hero-silhouette" ...>...</svg>
  ```
  Supprimer aussi le CSS correspondant :
  ```css
  .hero-silhouette { ... }
  ```

- [ ] **Step 2 : Mettre à jour `.hero-eyebrow-text`**

  ```html
  <span class="hero-eyebrow-text">Atelier Solaro · Cannes · Côte d'Azur</span>
  ```

- [ ] **Step 3 : Mettre à jour `.hero-title`**

  ```html
  <h1 class="hero-title">
    L'élégance<br>
    <em>du sud.</em>
  </h1>
  ```

- [ ] **Step 4 : Remplacer `.hero-subtitle` et supprimer `.hero-desc`**

  Supprimer la balise `<p class="hero-subtitle">` existante.
  Supprimer la balise `<p class="hero-desc">` existante.
  Ajouter à la place :
  ```html
  <p class="hero-subtitle-jost">Lin français · Confectionné en France · Sur précommande</p>
  ```

- [ ] **Step 5 : Mettre à jour `.hero-actions`**

  ```html
  <div class="hero-actions">
    <a href="#collection" class="btn-primary">Voir la collection &mdash; Précommande ouverte</a>
  </div>
  ```

- [ ] **Step 6 : Mettre à jour le badge**

  ```html
  <div class="hero-badge">
    <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#C9A96E" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
      <rect x="3" y="4" width="18" height="18" rx="2"/>
      <line x1="16" y1="2" x2="16" y2="6"/>
      <line x1="8" y1="2" x2="8" y2="6"/>
      <line x1="3" y1="10" x2="21" y2="10"/>
    </svg>
    <span class="badge-label">Précommande<br>ouverte</span>
  </div>
  ```

- [ ] **Step 7 : Ajouter le CSS `.hero-subtitle-jost`**

  Dans le bloc `<style>`, après le bloc `/* ── HERO ── */`, ajouter :
  ```css
  .hero-subtitle-jost {
    font-family: var(--fu);
    font-weight: 300;
    font-size: clamp(0.9rem, 1.5vw, 1.1rem);
    color: var(--or);
    margin-bottom: 2rem;
    opacity: 0;
    animation: fadeUp 1s 0.85s forwards;
    letter-spacing: 0.05em;
  }
  ```

- [ ] **Step 8 : Vérifier dans le navigateur**

  Hero affiche : eyebrow "Atelier Solaro · Cannes · Côte d'Azur" — titre grand "L'élégance / *du sud.*" — ligne Jost "Lin français · Confectionné en France…" — CTA or. Pas de silhouette SVG, pas de texte Croisette.

---

### Task 4: Ajouter la section Manifeste

**Fichiers :**
- Modifier : `03-landing-page.html`

- [ ] **Step 1 : Ajouter le CSS Manifeste**

  Dans `<style>`, ajouter après le bloc Hero :
  ```css
  /* ── MANIFESTE ── */
  .manifeste {
    padding: 8rem 3rem;
    background: var(--creme);
  }

  .manifeste-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1.5rem;
    margin-top: 4rem;
  }

  @media(max-width:700px){ .manifeste-grid{ grid-template-columns:1fr; } }

  .manifeste-card {
    background: var(--blanc);
    border: 1px solid rgba(26,46,66,0.08);
    padding: 2.5rem;
  }

  .manifeste-card .matiere-num  { color: var(--or); opacity: 0.6; }
  .manifeste-card .matiere-name { color: var(--marine); }
  .manifeste-card .matiere-desc { color: rgba(26,46,66,0.5); }
  ```

- [ ] **Step 2 : Ajouter le HTML Manifeste après la section Hero**

  Insérer après `</section><!-- fin hero -->` et avant les autres sections :
  ```html
  <!-- ── MANIFESTE ── -->
  <section class="manifeste" id="manifeste">
    <span class="section-label">Notre engagement</span>
    <h2 class="section-title">Pas du luxe.<br>Pas du fast-fashion.</h2>

    <div class="manifeste-grid">
      <div class="manifeste-card">
        <span class="matiere-num">01</span>
        <div class="matiere-name">Né à Cannes</div>
        <p class="matiere-desc">Côte d'Azur · Atelier indépendant depuis le premier jour.</p>
      </div>
      <div class="manifeste-card">
        <span class="matiere-num">02</span>
        <div class="matiere-name">Lin français</div>
        <p class="matiere-desc">Cultivé en Normandie et Picardie. Tracé du champ au vêtement.</p>
      </div>
      <div class="manifeste-card">
        <span class="matiere-num">03</span>
        <div class="matiere-name">Confectionné en France</div>
        <p class="matiere-desc">Façonné à la main dans nos ateliers. Chaque pièce numérotée.</p>
      </div>
      <div class="manifeste-card">
        <span class="matiere-num">04</span>
        <div class="matiere-name">Sur précommande</div>
        <p class="matiere-desc">On fabrique ce qui est commandé. Zéro surstock, zéro gâchis.</p>
      </div>
    </div>
  </section>
  ```

- [ ] **Step 3 : Vérifier dans le navigateur**

  Section crème avec 4 cartes blanches en 2×2. Numéros or. Titres marine. Descriptions gris. Layout responsive en 1 colonne sous 700px.

---

### Task 5: Ajouter la section Origine

**Fichiers :**
- Modifier : `03-landing-page.html`

- [ ] **Step 1 : Ajouter le CSS Origine**

  Dans `<style>`, après le bloc Manifeste :
  ```css
  /* ── ORIGINE ── */
  .origine {
    padding: 8rem 3rem;
    background: var(--blanc);
  }

  .origine-steps {
    display: flex;
    gap: 4rem;
    margin-top: 4rem;
  }

  @media(max-width:800px){ .origine-steps{ flex-direction:column; gap:2.5rem; } }

  .origine-step { flex: 1; }

  .origine-num {
    font-family: var(--fd);
    font-style: italic;
    font-weight: 300;
    font-size: clamp(3rem, 6vw, 5rem);
    color: var(--or);
    line-height: 1;
    display: block;
    margin-bottom: 1rem;
  }

  .origine-step-title {
    font-family: var(--fd);
    font-weight: 300;
    font-size: 1.4rem;
    color: var(--marine);
    margin-bottom: 0.6rem;
  }

  .origine-step-sub {
    font-size: 0.75rem;
    line-height: 2;
    color: rgba(26,46,66,0.4);
  }
  ```

- [ ] **Step 2 : Ajouter le HTML Origine après la section Manifeste**

  ```html
  <!-- ── ORIGINE ── -->
  <section class="origine" id="origine">
    <span class="section-label">La matière</span>
    <h2 class="section-title">L'histoire <em>du lin.</em></h2>

    <div class="origine-steps">
      <div class="origine-step">
        <span class="origine-num">01</span>
        <div class="origine-step-title">Cultivé</div>
        <p class="origine-step-sub">Normandie · Picardie<br>Lin français</p>
      </div>
      <div class="origine-step">
        <span class="origine-num">02</span>
        <div class="origine-step-title">Tissé</div>
        <p class="origine-step-sub">Lombardie · Vénétie<br>Ateliers italiens</p>
      </div>
      <div class="origine-step">
        <span class="origine-num">03</span>
        <div class="origine-step-title">Confectionné</div>
        <p class="origine-step-sub">À la main · France<br>Sur précommande</p>
      </div>
    </div>
  </section>
  ```

- [ ] **Step 3 : Vérifier dans le navigateur**

  Section blanche avec 3 étapes horizontales. Grands numéros or. Titres Cormorant. Sous-textes gris. Pas de flèches entre les étapes. Passe en colonne sur mobile.

---

### Task 6: Restructurer la section Collection (2 produits en alternance)

**Fichiers :**
- Modifier : `03-landing-page.html`

- [ ] **Step 1 : Ajouter le CSS Collection**

  Dans `<style>`, après le bloc Origine :
  ```css
  /* ── COLLECTION ── */
  .collection {
    background: var(--blanc);
    padding-top: 2rem;
  }

  .collection-header {
    padding: 4rem 3rem 2rem;
  }

  .collection-rows {
    display: flex;
    flex-direction: column;
  }

  .collection-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    min-height: 500px;
  }

  @media(max-width:800px){
    .collection-row{ grid-template-columns:1fr; }
    .collection-row .collection-row-image { order:-1; min-height:300px; }
  }

  .collection-row-image {
    display: flex;
    align-items: center;
    justify-content: center;
    overflow: hidden;
  }

  .collection-row-image img {
    width: 100%;
    height: 100%;
    object-fit: cover;
  }

  .collection-row-info {
    padding: 4rem 3.5rem;
    display: flex;
    flex-direction: column;
    justify-content: center;
  }

  .collection-quote {
    font-family: var(--fd);
    font-style: italic;
    font-weight: 300;
    font-size: 1.4rem;
    color: rgba(26,46,66,0.5);
    max-width: 280px;
    text-align: center;
    line-height: 1.7;
    margin-bottom: 1rem;
  }

  .collection-quote-attr {
    font-size: 0.55rem;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--or);
  }
  ```

- [ ] **Step 2 : Remplacer la section `#produit` par la section `#collection`**

  Supprimer tout le bloc `<section class="product-hero" id="produit">...</section>` et son CSS (`.product-hero`, `.product-showcase`, `.product-showcase-visual`, `.product-showcase-svg`, `.product-showcase-info`, `.product-showcase-name`, `.product-showcase-sub`, `.product-showcase-desc`).

  À la place, insérer après la section Origine :
  ```html
  <!-- ── COLLECTION ── -->
  <section class="collection" id="collection">
    <div class="collection-header">
      <span class="section-label">Collection</span>
      <h2 class="section-title">La <em>collection.</em></h2>
    </div>

    <div class="collection-rows">

      <!-- Le Riviera — image gauche, texte droite -->
      <div class="collection-row">
        <div class="collection-row-image" style="background:var(--creme); flex-direction:column; gap:0.6rem;">
          <p class="collection-quote">&ldquo;Un lin qui n&rsquo;essaie pas de se faire remarquer.&rdquo;</p>
          <span class="collection-quote-attr">Le Riviera &middot; 200g</span>
        </div>
        <div class="collection-row-info" style="background:var(--blanc);">
          <div class="product-showcase-name">Le Riviera</div>
          <span class="product-showcase-sub">Lin lavé 200g &middot; Coupe large</span>
          <p class="product-showcase-desc">Lin lavé 200g, souple et fluide. Coupe large à la taille, tombée décontractée. Le pantalon qu'on enfile sans réfléchir et qu'on ne quitte plus de tout l'été.</p>
          <div class="product-pricing">
            <span class="price-old">99&euro;</span>
            <span class="price-new">79&euro;</span>
            <span class="price-badge">&minus;20% préco</span>
          </div>
          <a href="#precommande" class="btn-precommande">Précommander maintenant</a>
          <div class="product-badges">
            <span class="product-badge-item">Lin 200g/m&sup2;</span>
            <span class="product-badge-item">Livraison été 2026</span>
          </div>
        </div>
      </div>

      <!-- Le Croisette — texte gauche, image droite -->
      <div class="collection-row">
        <div class="collection-row-info" style="background:var(--creme);">
          <div class="product-showcase-name">Le Croisette</div>
          <span class="product-showcase-sub">Lin 330g &middot; Coupe sartoriale</span>
          <p class="product-showcase-desc">Lin 330g tissé en Italie. Taille haute, une pince, tombée droite avec un léger fuseau à la cheville. La pièce qui structure la silhouette sans effort.</p>
          <div class="product-pricing">
            <span class="price-old">199&euro;</span>
            <span class="price-new">159&euro;</span>
            <span class="price-badge">&minus;20% préco</span>
          </div>
          <a href="#precommande" class="btn-precommande">Précommander maintenant</a>
          <div class="product-badges">
            <span class="product-badge-item">Lin 330g/m&sup2;</span>
            <span class="product-badge-item">Confectionné en France</span>
            <span class="product-badge-item">Livraison été 2026</span>
          </div>
          <a href="le-croisette.html" class="product-link">Voir tous les détails <span>&rarr;</span></a>
        </div>
        <div class="collection-row-image">
          <img src="images/croisette-marine-full.webp" alt="Le Croisette — Marine Profond" style="object-position:center 15%;">
        </div>
      </div>

    </div>
  </section>
  ```

- [ ] **Step 3 : Vérifier dans le navigateur**

  Section Collection : titre + 2 blocs en alternance. Riviera : case crème avec citation à gauche, infos blanches à droite (79€). Croisette : infos crème à gauche, vraie photo à droite (159€). Layout correct, badges présents.

---

### Task 7: Mettre à jour la section Matières

**Fichiers :**
- Modifier : `03-landing-page.html`

- [ ] **Step 1 : Ajouter le CSS des stats Matières**

  Dans `<style>`, dans le bloc `/* ── MATIERES ── */` existant, ajouter après les règles existantes :
  ```css
  .matieres-stats {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1.5rem;
    margin-bottom: 3rem;
  }

  .matieres-stat { }

  .matieres-stat-num {
    font-family: var(--fd);
    font-size: 1.8rem;
    font-weight: 300;
    color: var(--or);
    line-height: 1;
    display: block;
  }

  .matieres-stat-label {
    font-size: 0.6rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: rgba(245,240,232,0.35);
    display: block;
    margin-top: 0.2rem;
  }
  ```

- [ ] **Step 2 : Remplacer le contenu de la colonne droite dans `.matieres-grid`**

  Dans la section `#matieres`, localiser `<div class="matieres-content">` et remplacer son contenu (les 3 `.matiere-item` existants) par :
  ```html
  <div class="matieres-stats">
    <div class="matieres-stat">
      <span class="matieres-stat-num">200g/m&sup2;</span>
      <span class="matieres-stat-label">Lin lavé</span>
    </div>
    <div class="matieres-stat">
      <span class="matieres-stat-num">330g/m&sup2;</span>
      <span class="matieres-stat-label">Lin sartorial</span>
    </div>
    <div class="matieres-stat">
      <span class="matieres-stat-num">Normandie / Picardie</span>
      <span class="matieres-stat-label">Origine française</span>
    </div>
    <div class="matieres-stat">
      <span class="matieres-stat-num">Confectionné en France</span>
      <span class="matieres-stat-label">Fabrication</span>
    </div>
  </div>

  <div class="matiere-item">
    <span class="matiere-num">01</span>
    <div>
      <div class="matiere-name">200g lavé</div>
      <p class="matiere-desc">Souple, fluide, légèrement froissé par nature. Il respire et tombe sans rigidité.</p>
      <span class="matiere-tag">Lin lavé</span>
    </div>
  </div>
  <div class="matiere-item">
    <span class="matiere-num">02</span>
    <div>
      <div class="matiere-name">330g sartorial</div>
      <p class="matiere-desc">Dense, avec du corps. Il tient la coupe, structure la silhouette, vieillit bien.</p>
      <span class="matiere-tag">Lin structuré</span>
      <div class="matiere-highlight">
        <p>Le même grammage que les grandes maisons italiennes. Deux fois moins cher.</p>
      </div>
    </div>
  </div>
  ```

- [ ] **Step 3 : Vérifier dans le navigateur**

  Section Matières sombre : photos détail à gauche. Droite : 4 stats en grille (200g / 330g / Normandie / France), puis 2 items (200g lavé, 330g sartorial). Textes lisibles sur fond sombre.

---

### Task 8: Ajouter la section Territoire

**Fichiers :**
- Modifier : `03-landing-page.html`

- [ ] **Step 1 : Ajouter le CSS Territoire**

  Dans `<style>`, après le bloc `/* ── MATIERES ── */` :
  ```css
  /* ── TERRITOIRE ── */
  .territoire {
    padding: 10rem 3rem;
    background: var(--creme);
    text-align: center;
  }

  .territoire-quote {
    font-family: var(--fd);
    font-style: italic;
    font-weight: 300;
    font-size: clamp(2rem, 4vw, 3.5rem);
    color: var(--marine);
    max-width: 700px;
    margin: 0 auto 3rem;
    line-height: 1.2;
  }

  .territoire-valeurs {
    font-size: 0.6rem;
    letter-spacing: 0.3em;
    text-transform: uppercase;
    color: rgba(26,46,66,0.5);
  }
  ```

- [ ] **Step 2 : Ajouter le HTML Territoire entre Matières et Précommande**

  Insérer après `</section><!-- fin matieres -->` et avant `<!-- ── PRECOMMANDE ── -->` :
  ```html
  <!-- ── TERRITOIRE ── -->
  <section class="territoire" id="territoire">
    <p class="territoire-quote">&ldquo;Taillé pour vivre,<br>pas pour paraître.&rdquo;</p>
    <p class="territoire-valeurs">Né à Cannes &middot; Lin français</p>
  </section>
  ```

- [ ] **Step 3 : Vérifier dans le navigateur**

  Section crème, grande citation Cormorant italic centré, 2 valeurs dessous en petites caps. Respiration généreuse.

---

### Task 9: Mettre à jour la section Précommande (formulaire + JS)

**Fichiers :**
- Modifier : `03-landing-page.html`

- [ ] **Step 1 : Mettre à jour le titre et le sous-titre**

  Dans `<section class="precommande">`, remplacer :
  ```html
  <h2 class="precommande-title">Securisez votre<br><em>Croisette.</em></h2>
  <p class="precommande-sub">Precommandez maintenant a prix de lancement. Fabrique uniquement sur commande. Livraison ete 2025.</p>
  ```
  Par :
  ```html
  <h2 class="precommande-title">Sécurisez votre<br><em>pièce.</em></h2>
  <p class="precommande-sub">Précommandez maintenant à prix de lancement. Fabriqué uniquement sur commande. Livraison été 2026.</p>
  ```

- [ ] **Step 2 : Remplacer le formulaire par le layout 2 lignes**

  Remplacer tout le `<div class="precommande-form">` existant par :
  ```html
  <div class="precommande-form" style="flex-wrap:wrap; max-width:520px; margin:0 auto 0.5rem;">
    <input class="precommande-input" type="email" id="emailInput"
           placeholder="votre@email.fr"
           style="width:100%; border-right:1px solid rgba(26,46,66,0.15);">
    <select class="precommande-select" id="modeleSelect" style="flex:1; min-width:140px;">
      <option value="" disabled selected>Choisir un modèle</option>
      <option value="riviera">Le Riviera &mdash; 79&euro;</option>
      <option value="croisette">Le Croisette &mdash; 159&euro;</option>
    </select>
    <select class="precommande-select" id="tailleSelect" style="flex:1; min-width:140px;">
      <option value="" disabled selected>Taille</option>
      <option value="38">38 FR</option>
      <option value="40">40 FR</option>
      <option value="42">42 FR</option>
      <option value="44">44 FR</option>
      <option value="46">46 FR</option>
      <option value="48">48 FR</option>
    </select>
    <button class="precommande-btn" onclick="handleSubmit()">Précommander</button>
  </div>
  ```

- [ ] **Step 3 : Mettre à jour la note sous le formulaire**

  ```html
  <p class="precommande-note">Paiement sécurisé &middot; Remboursement garanti si la collection est annulée &middot; Livraison été 2026</p>
  ```

- [ ] **Step 4 : Mettre à jour le message de succès**

  Remplacer dans `.success-msg` :
  ```html
  <span class="success-text">Votre pièce est réservée.</span>
  <span class="success-sub">Vous recevrez un email de confirmation avec les détails de votre précommande.</span>
  ```

- [ ] **Step 5 : Mettre à jour la réassurance "Livraison été 2025"**

  Remplacer le texte dans `.reassurance` :
  ```html
  <span class="reassurance-text">Livraison été 2026</span>
  ```

- [ ] **Step 6 : Mettre à jour `handleSubmit()` pour valider 3 champs**

  Remplacer la fonction existante :
  ```js
  function handleSubmit() {
    const email = document.getElementById('emailInput').value;
    const modele = document.getElementById('modeleSelect').value;
    const taille = document.getElementById('tailleSelect').value;

    document.getElementById('emailInput').style.borderColor = '';
    document.getElementById('modeleSelect').style.borderColor = '';
    document.getElementById('tailleSelect').style.borderColor = '';

    if (!email || !email.includes('@')) {
      document.getElementById('emailInput').style.borderColor = '#C06848';
      return;
    }
    if (!modele) {
      document.getElementById('modeleSelect').style.borderColor = '#C06848';
      return;
    }
    if (!taille) {
      document.getElementById('tailleSelect').style.borderColor = '#C06848';
      return;
    }

    document.getElementById('precommandeFormWrap').style.display = 'none';
    document.getElementById('successMsg').classList.add('show');
  }
  ```

- [ ] **Step 7 : Vérifier dans le navigateur**

  Section Précommande : titre "Sécurisez votre *pièce.*". Formulaire 2 lignes (email seul en haut, 2 selects + bouton dessous). Soumettre avec champs vides → bordure rouge sur le bon champ. Soumettre complet → message succès "Votre pièce est réservée."

---

### Task 10: Vérification finale complète

**Fichiers :**
- Lire : `03-landing-page.html`

- [ ] **Step 1 : Vérifier l'ordre des sections**

  Ouvrir dans le navigateur. Scroll du haut en bas et vérifier l'ordre :
  Nav → Hero → Manifeste → Origine → Collection → Matières → Territoire → Précommande → Footer

- [ ] **Step 2 : Vérifier les ancres de navigation**

  Cliquer chaque lien de la nav (Collection, Matières, Territoire, Précommander). Chacun doit scroller vers la bonne section.

- [ ] **Step 3 : Vérifier le Hero**

  - Fond marine sombre ✓
  - Titre "L'élégance du sud" ✓
  - Sous-titre "Lin français · Confectionné en France · Sur précommande" en Jost (pas italic) ✓
  - Pas de silhouette SVG ✓
  - Badge "Précommande ouverte" ✓

- [ ] **Step 4 : Vérifier la Collection**

  - Le Riviera : case citation crème à gauche, infos blanches à droite, prix 79€ ✓
  - Le Croisette : infos crème à gauche, photo marine à droite, prix 159€ ✓
  - Les deux CTA Précommander scrollent vers #precommande ✓
  - Lien "Voir tous les détails" du Croisette vers le-croisette.html ✓

- [ ] **Step 5 : Vérifier mobile (redimensionner à < 800px)**

  - Collection : 1 colonne, image en premier ✓
  - Manifeste : 2 colonnes → 1 colonne sous 700px ✓
  - Origine : steps en colonne ✓

- [ ] **Step 6 : Vérifier l'absence de contenu obsolète**

  - Aucune mention "Le Croisette" dans le titre ou le hero ✓
  - Aucune mention "été 2025" ✓
  - Aucune mention "Made in Italy" dans les badges ou la charte ✓
  - Pas de stats bar visible ✓
  - Pas de lookbook visible ✓
