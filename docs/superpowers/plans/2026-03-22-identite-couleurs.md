# Identité Couleurs — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Réduire la palette de 25 couleurs à 7 sur `03-landing-page.html` et `le-croisette.html` pour une identité visuelle premium et cohérente.

**Architecture:** Deux fichiers HTML single-file avec CSS et JS inline. Toutes les modifications sont des recherche-remplacements ciblés dans le CSS, le HTML et le JS inline. Aucun build system.

**Tech Stack:** HTML5, CSS3 (variables CSS), JavaScript vanilla inline.

**Spec:** `docs/superpowers/specs/2026-03-22-identite-couleurs-design.md`

**Vérification :** Pas de test runner — chaque tâche se termine par une ouverture du fichier dans le navigateur en `file://` pour vérification visuelle.

---

## File Map

| Fichier | Action | Changements |
|---|---|---|
| `03-landing-page.html` | Modifier | 6 changements CSS + 1 vérification |
| `le-croisette.html` | Modifier | 9 changements CSS + 1 JS + 1 vérification |

---

### Task 1: Mettre à jour la palette de `03-landing-page.html`

**Fichiers :**
- Modifier : `03-landing-page.html`

---

- [ ] **Step 1 : Nettoyer le `:root` — supprimer les 5 variables**

  Localiser le bloc `:root` (lignes 12-27). Remplacer :

  ```css
  :root {
    --blanc:     #F5F0E8;
    --creme:     #EDE6D8;
    --sable:     #D4C4A0;
    --lin:       #B8A880;
    --or:        #C9A96E;
    --or-pale:   #E2C98A;
    --marine:    #1A2E42;
    --marine-dk: #0F1C2A;
    --terra:     #C06848;
    --sauge:     #7A8C6E;
    --azur:      #3E6E82;
    --charbon:   #1A1612;
    --fd:        'Cormorant Garamond', Georgia, serif;
    --fu:        'Jost', sans-serif;
  }
  ```

  Par :

  ```css
  :root {
    --blanc:     #F5F0E8;
    --creme:     #EDE6D8;
    --or:        #C9A96E;
    --or-pale:   #E2C98A;
    --marine:    #1A2E42;
    --marine-dk: #0F1C2A;
    --terra:     #C06848;
    --fd:        'Cormorant Garamond', Georgia, serif;
    --fu:        'Jost', sans-serif;
  }
  ```

---

- [ ] **Step 2 : Footer — remplacer `--charbon` par `--marine`**

  Chercher la règle CSS `footer {` (ligne ~810). Remplacer :

  ```css
    background: var(--charbon);
  ```

  Par :

  ```css
    background: var(--marine);
  ```

---

- [ ] **Step 3 : Section Matières — remplacer `--marine-dk` par `--marine`**

  Chercher `.matieres {` (ligne ~610). Remplacer :

  ```css
  .matieres {
    background: var(--marine-dk);
    padding: 8rem 3rem;
  }
  ```

  Par :

  ```css
  .matieres {
    background: var(--marine);
    padding: 8rem 3rem;
  }
  ```

---

- [ ] **Step 4 : Hero — remplacer le gradient azur**

  Chercher `rgba(62,110,130,0.12)` (ligne ~160). Remplacer :

  ```css
      radial-gradient(ellipse 40% 50% at 20% 90%, rgba(62,110,130,0.12) 0%, transparent 60%);
  ```

  Par :

  ```css
      radial-gradient(ellipse 40% 50% at 20% 90%, rgba(26,46,66,0.12) 0%, transparent 60%);
  ```

---

- [ ] **Step 5 : `.tissu-card-1` — remplacer le gradient sable**

  Chercher `.tissu-card-1 {` (ligne ~640). Remplacer :

  ```css
    background: linear-gradient(135deg, #D4C4A0 0%, #B8A880 50%, #C8B890 100%);
  ```

  Par :

  ```css
    background: var(--creme);
  ```

---

- [ ] **Step 6 : `.matiere-tag` — remplacer sauge par or**

  Chercher `.matiere-tag {` (ligne ~729). Remplacer :

  ```css
    color: var(--sauge);
    border: 1px solid rgba(122,140,110,0.3);
  ```

  Par :

  ```css
    color: var(--or);
    border: 1px solid rgba(201,169,110,0.3);
  ```

---

- [ ] **Step 7 : Vérifier que l'override `.matieres .section-title em` existe**

  Chercher dans le fichier la règle :

  ```css
  .matieres .section-title em { color: var(--or); }
  ```

  Si elle n'existe pas, l'ajouter juste après `.matieres { ... }`. Si elle existe déjà (ligne ~617), ne rien faire.

---

- [ ] **Step 8 : Vérifier dans le navigateur**

  Ouvrir `03-landing-page.html` en `file://`. Vérifier visuellement :
  - La palette ne contient plus de tons sable/vert/azur hors-charte
  - Section Matières sur fond marine (plus claire qu'avant)
  - Footer marine (légèrement plus clair qu'avant)
  - Tags `.matiere-tag` en or (pas en vert sauge)
  - Aucune régression visuelle sur les autres sections

---

- [ ] **Step 9 : Commit**

  ```bash
  git add "03-landing-page.html"
  git commit -m "style: palette landing réduite à 7 couleurs"
  ```

---

### Task 2: Mettre à jour la palette de `le-croisette.html`

**Fichiers :**
- Modifier : `le-croisette.html`

---

- [ ] **Step 1 : Nettoyer le `:root` — supprimer les 5 variables**

  Localiser le bloc `:root` (lignes 13-28). Remplacer :

  ```css
  :root {
    --blanc:     #F5F0E8;
    --creme:     #EDE6D8;
    --sable:     #D4C4A0;
    --lin:       #B8A880;
    --or:        #C9A96E;
    --or-pale:   #E2C98A;
    --marine:    #1A2E42;
    --marine-dk: #0F1C2A;
    --terra:     #C06848;
    --sauge:     #7A8C6E;
    --azur:      #3E6E82;
    --charbon:   #1A1612;
    --fd: 'Cormorant Garamond', Georgia, serif;
    --fu: 'Jost', sans-serif;
  }
  ```

  Par :

  ```css
  :root {
    --blanc:     #F5F0E8;
    --creme:     #EDE6D8;
    --or:        #C9A96E;
    --or-pale:   #E2C98A;
    --marine:    #1A2E42;
    --marine-dk: #0F1C2A;
    --terra:     #C06848;
    --fd: 'Cormorant Garamond', Georgia, serif;
    --fu: 'Jost', sans-serif;
  }
  ```

---

- [ ] **Step 2 : Gallery backgrounds — remplacer les HEX hardcodées**

  Chercher le bloc des gallery colors (ligne ~142). Remplacer :

  ```css
  .pdp-gallery-main.color-marine {
    background: #EDEAE5;
  }
  .pdp-gallery-main.color-sable {
    background: #F0ECE6;
  }
  .pdp-gallery-main.color-terracotta {
    background: linear-gradient(160deg, #C87058 0%, #A04830 60%, #7A3020 100%);
  }
  ```

  Par :

  ```css
  .pdp-gallery-main.color-marine {
    background: var(--blanc);
  }
  .pdp-gallery-main.color-sable {
    background: var(--blanc);
  }
  .pdp-gallery-main.color-terracotta {
    background: var(--terra);
  }
  ```

---

- [ ] **Step 3 : Thumbnails CSS — normaliser les fonds**

  Chercher les 3 règles thumbnail (ligne ~280). Remplacer :

  ```css
  .pdp-thumb-marine { background: linear-gradient(135deg, var(--marine) 0%, var(--charbon) 100%); }
  .pdp-thumb-sable  { background: linear-gradient(135deg, #E0D4BE 0%, #A89878 100%); }
  .pdp-thumb-terra  { background: linear-gradient(135deg, #C87058 0%, #7A3020 100%); }
  ```

  Par :

  ```css
  .pdp-thumb-marine { background: var(--marine); }
  .pdp-thumb-sable  { background: var(--creme); }
  .pdp-thumb-terra  { background: var(--terra); }
  ```

---

- [ ] **Step 4 : `.swatch-sable` — remplacer `--sable` par `--creme`**

  Chercher `.swatch-sable` (ligne ~432). Remplacer :

  ```css
  .swatch-sable  { background: var(--sable); }
  ```

  Par :

  ```css
  .swatch-sable  { background: var(--creme); }
  ```

---

- [ ] **Step 5 : SVG guide des tailles — remplacer `--sable` et `--azur`**

  Dans le SVG du guide des tailles (lignes ~1337-1355), effectuer deux remplacements :

  **a) Silhouette du corps (`--sable` → `--creme`) :**
  ```
  stroke="var(--sable)"
  ```
  → (replace_all)
  ```
  stroke="var(--creme)"
  ```

  **b) Lignes de mesure (`--azur` → `--or`) :**
  ```
  stroke="var(--azur)"
  ```
  → (replace_all)
  ```
  stroke="var(--or)"
  ```

  Et :
  ```
  fill="var(--azur)"
  ```
  → (replace_all)
  ```
  fill="var(--or)"
  ```

---

- [ ] **Step 6 : Vérifier `.pdp-why-title em` est bien en or**

  Chercher `.pdp-why-title em` dans le CSS. Confirmer que la règle est :

  ```css
  .pdp-why-title em { font-style: italic; color: var(--or); }
  ```

  Si c'est encore `color: var(--terra)`, remplacer par `color: var(--or)`. Si c'est déjà `color: var(--or)` — ne rien faire.

---

- [ ] **Step 7 : SVG pantalon HTML — remplacer `#2A4A6E` dans la ceinture**

  Chercher dans le HTML (ligne ~1071) :

  ```html
          <rect id="pantalon-ceinture" x="42" y="0" width="116" height="18" rx="2" fill="#2A4A6E"/>
  ```

  Remplacer par :

  ```html
          <rect id="pantalon-ceinture" x="42" y="0" width="116" height="18" rx="2" fill="#1A2E42"/>
  ```

---

- [ ] **Step 8 : JS `colors` object — normaliser les 4 valeurs HEX**

  Chercher dans le bloc `const colors = {` (ligne ~1437). Effectuer 4 remplacements :

  **a) Ceinture marine :**
  ```js
      ceinture: '#2A4A6E',
  ```
  → (dans marine uniquement)
  ```js
      ceinture: '#1A2E42',
  ```

  **b) Fill sable :**
  ```js
      fill: '#C4B498',
  ```
  →
  ```js
      fill: '#EDE6D8',
  ```

  **c) Ceinture sable :**
  ```js
      ceinture: '#D4C4A8',
  ```
  →
  ```js
      ceinture: '#EDE6D8',
  ```

  **d) Fill terracotta :**
  ```js
      fill: '#A85040',
  ```
  →
  ```js
      fill: '#C06848',
  ```

---

- [ ] **Step 9 : `.pdp-social::before` — remplacer le gradient azur**

  Chercher `rgba(62,110,130,0.1)` (ligne ~790). Remplacer :

  ```css
      radial-gradient(ellipse 60% 50% at 20% 80%, rgba(62,110,130,0.1) 0%, transparent 60%),
  ```

  Par :

  ```css
      radial-gradient(ellipse 60% 50% at 20% 80%, rgba(26,46,66,0.1) 0%, transparent 60%),
  ```

---

- [ ] **Step 10 : Vérifier dans le navigateur**

  Ouvrir `le-croisette.html` en `file://`. Vérifier :
  - Galerie photo : fond blanc neutre sur marine et sable, fond terracotta (#C06848) sur coloris terra
  - Thumbnails : tons cohérents (marine foncé, crème, terracotta)
  - Pastille swatch sable : fond crème visible
  - Guide des tailles : silhouette en crème, lignes de mesure hanches en or
  - Section "Pourquoi Le Croisette" : titre avec em en or (pas terra) sur fond marine
  - Changer de coloris (marine → sable → terracotta) : les SVG du pantalon basculent correctement
  - Aucune régression visuelle

---

- [ ] **Step 11 : Commit**

  ```bash
  git add "le-croisette.html"
  git commit -m "style: palette Croisette réduite à 7 couleurs"
  ```

---

### Task 3: Vérification finale cross-pages

**Fichiers :**
- Lire : `03-landing-page.html`, `le-croisette.html`

- [ ] **Step 1 : Vérifier les `:root` des deux fichiers**

  Dans chaque fichier, confirmer que le `:root` ne contient que ces 9 déclarations (7 couleurs + 2 polices) :
  - `--blanc`, `--creme`, `--or`, `--or-pale`, `--marine`, `--marine-dk`, `--terra`, `--fd`, `--fu`
  - Aucune référence à `--sable`, `--lin`, `--sauge`, `--azur`, `--charbon`

- [ ] **Step 2 : Rechercher les couleurs supprimées dans le CSS**

  Dans chaque fichier, faire une recherche textuelle de `var(--sable)`, `var(--lin)`, `var(--sauge)`, `var(--azur)`, `var(--charbon)`. Résultat attendu : aucune occurrence.

- [ ] **Step 3 : Vérifier la cohérence visuelle des deux pages**

  Ouvrir les deux pages et naviguer entre elles via les liens (landing → `le-croisette.html` → retour). La palette doit être perçue comme identique sur les deux pages.

- [ ] **Step 4 : Commit final si ajustements**

  Si des corrections mineures ont été faites :
  ```bash
  git add "03-landing-page.html" "le-croisette.html"
  git commit -m "style: corrections finales palette Atelier Solaro"
  ```
