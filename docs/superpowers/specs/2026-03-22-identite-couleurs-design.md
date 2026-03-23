# Identité Couleurs Atelier Solaro — Design Spec

## Objectif

Réduire la palette de 25 couleurs distinctes à 7, pour une identité plus premium et cohérente sur les deux pages (`03-landing-page.html` et `le-croisette.html`).

## Contexte

**État actuel :** 12 variables CSS + 13 couleurs hardcodées = 25 couleurs distinctes. Les variables `--sable`, `--lin`, `--sauge`, `--azur`, `--charbon` apparaissent de façon incohérente. Des HEX sont codées en dur dans les SVG, gradients et configurations JS.

**Fichiers concernés :**
- `03-landing-page.html`
- `le-croisette.html`

---

## Palette finale — 7 couleurs

| Variable | Hex | Rôle |
|---|---|---|
| `--marine-dk` | `#0F1C2A` | Fond sombre principal (hero, nav scrollée) |
| `--marine` | `#1A2E42` | Fond sombre secondaire (matières, footer, sections dark) |
| `--blanc` | `#F5F0E8` | Fond clair principal (sections de contenu) |
| `--creme` | `#EDE6D8` | Fond clair éditorial (sections texte/manifeste) |
| `--or` | `#C9A96E` | Accent primaire |
| `--or-pale` | `#E2C98A` | Hover states uniquement |
| `--terra` | `#C06848` | Accent secondaire (produits, coloris) |

---

## Règles d'usage

### Fonds de sections

| Section | Fond |
|---|---|
| Nav (scrollée) | `--marine-dk` |
| Hero | `--marine-dk` |
| Manifeste | `--creme` |
| Origine | `--blanc` |
| Collection | `--blanc` |
| Matières (landing) | `--marine` (était `--marine-dk`, changement intentionnel) |
| Territoire | `--creme` |
| Footer (les deux pages) | `--marine` |
| Guide des tailles (Croisette) | `--blanc` |
| Pourquoi Le Croisette | `--marine` |
| Social proof (Croisette) | `--marine-dk` |

### Couleur d'accent

- **Or `--or`** : tous les boutons CTA, prix, icônes SVG, `<em>` italiques sur fond sombre, labels de section (`.section-label`)
- **Or pâle `--or-pale`** : uniquement les états `:hover` des boutons
- **Terra `--terra`** : `<em>` italiques sur fond clair (noms de produits dans les titres), tags coloris produit, variantes coloris dans le JS

### Règle `<em>` sur fond sombre vs fond clair

Le sélecteur global `.section-title em { color: var(--terra); }` couvre les sections claires (blanc, crème). Il faut maintenir l'override pour les sections sombres :

```css
/* Dans les sections sombres : em en or */
.matieres .section-title em,
.pdp-why .section-title em { color: var(--or); }
```

### Texte

- Sur fond sombre (`--marine-dk`, `--marine`) : `--blanc` ou `rgba(245,240,232,0.X)` pour les textes secondaires
- Sur fond clair (`--blanc`, `--creme`) : `--marine` ou `rgba(26,46,66,0.X)` pour les textes secondaires

### SVG inline hardcodés

Les SVG inline dans le HTML (logos, icônes) peuvent conserver des attributs HEX dans `stroke=""` et `fill=""` **uniquement si la valeur est identique à une variable de la palette** :

- `#C9A96E` → acceptable (= `--or`)
- `#0F1C2A` → acceptable (= `--marine-dk`)
- `#1A2E42` → acceptable (= `--marine`)
- `#C06848` → acceptable (= `--terra`)

Toute autre valeur HEX dans un attribut SVG doit être remplacée par la couleur de palette la plus proche.

---

## Couleurs supprimées

### Variables CSS retirées du `:root`

| Variable supprimée | Hex | Remplacée par |
|---|---|---|
| `--sable` | `#D4C4A0` | `--creme` (fonds) ou `--blanc` |
| `--lin` | `#B8A880` | Supprimé (gradients à simplifier) |
| `--sauge` | `#7A8C6E` | `--or` (accents) |
| `--azur` | `#3E6E82` | `--or` (éléments mis en avant) ou supprimer le gradient |
| `--charbon` | `#1A1612` | `--marine` |

### Couleurs hardcodées à remplacer

| Hex hardcodée | Localisation | Remplacée par |
|---|---|---|
| `rgba(62,110,130,0.12)` | `.hero-light` gradient landing | `rgba(26,46,66,0.12)` (marine) |
| `rgba(62,110,130,0.1)` | `.pdp-social::before` gradient Croisette | `rgba(26,46,66,0.1)` (marine) |
| `rgba(122,140,110,0.3)` | `.matiere-tag` border landing | `rgba(201,169,110,0.3)` (or) |
| `#C8B890` | Gradient tissu landing | Supprimer (fond `--creme`) |
| `#E0D4BE`, `#A89878` | Thumbnail sable Croisette | `--creme` |
| `#C87058`, `#A04830`, `#7A3020` | Gradient terra Croisette | `--terra` (fond uniforme) |
| `#EDEAE5`, `#F0ECE6` | Gallery backgrounds Croisette | `--blanc` |
| `#2A4A6E` | Ceinture SVG marine (HTML + JS) | `#1A2E42` (= `--marine`) |
| `#C4B498` | Fill sable SVG JS | `#EDE6D8` (= `--creme`) |
| `#D4C4A8` | Ceinture sable JS (`colors.sable.ceinture`) | `#EDE6D8` (= `--creme`) |
| `#A85040` | Fill terra SVG JS | `#C06848` (= `--terra`) |

---

## Changements concrets par fichier

### `03-landing-page.html`

1. **`:root`** : Supprimer `--sable`, `--lin`, `--sauge`, `--azur`, `--charbon`
2. **Footer** : `background: var(--charbon)` → `background: var(--marine)`
3. **Section Matières** : `background: var(--marine-dk)` → `background: var(--marine)`
4. **`.hero-light` gradient** : Remplacer `rgba(62,110,130,0.12)` → `rgba(26,46,66,0.12)`
5. **Gradient tissu card** (si présent) : Supprimer le gradient `#D4C4A0 → #B8A880 → #C8B890`, remplacer le fond par `--creme`
6. **`.matiere-tag` border** : `rgba(122,140,110,0.3)` → `rgba(201,169,110,0.3)`
7. **Override `.matieres .section-title em`** : Vérifier que la règle `color: var(--or)` est bien présente pour les em dans les sections sombres

### `le-croisette.html`

1. **`:root`** : Supprimer `--sable`, `--lin`, `--sauge`, `--azur`, `--charbon`
2. **Gallery backgrounds** : `#EDEAE5` et `#F0ECE6` → `var(--blanc)` (`#F5F0E8`)
3. **Thumbnail sable** : gradient `#E0D4BE → #A89878` → `var(--creme)` (fond uniforme)
4. **Thumbnail marine** : gradient `var(--marine) → var(--charbon)` → `var(--marine-dk)` → `var(--marine)` (fond uniforme, `--charbon` supprimé)
5. **Thumbnail terra** : gradient `#C87058 → #7A3020` → `var(--terra)` (fond uniforme)
6. **`.swatch-sable`** : `background: var(--sable)` → `background: var(--creme)`
7. **SVG guide des tailles — silhouette** : `stroke="var(--sable)"` → `stroke="var(--creme)"`
8. **SVG guide des tailles — mesures** : `stroke="var(--azur)"` / `fill="var(--azur)"` → `stroke="var(--or)"` / `fill="var(--or)"`
9. **JS `colors.marine.ceinture`** : `#2A4A6E` → `#1A2E42`
10. **JS `colors.sable.fill`** : `#C4B498` → `#EDE6D8`
11. **JS `colors.sable.ceinture`** : `#D4C4A8` → `#EDE6D8`
12. **JS `colors.terracotta.fill`** : `#A85040` → `#C06848`
13. **`.pdp-social::before` gradient** : `rgba(62,110,130,0.1)` → `rgba(26,46,66,0.1)`
14. **Section "Pourquoi Le Croisette"** : déjà `--marine` ✓
15. **Footer** : déjà `--marine` ✓

---

## Ce qui ne change pas

- La typographie (Cormorant Garamond + Jost) — inchangée
- La structure des sections — inchangée
- Les noms de variantes coloris dans le JS (`marine`, `sable`, `terracotta`) — seules les valeurs HEX sont normalisées
- Les images produit — inchangées
- Les SVG logos/icônes dont les HEX correspondent exactement à une variable de palette — tolérés

---

## Critères de succès

- Le `:root` de chaque fichier ne contient plus que 7 variables de couleur (`--marine-dk`, `--marine`, `--blanc`, `--creme`, `--or`, `--or-pale`, `--terra`)
- Aucune couleur HEX hardcodée hors palette (exception : HEX strictement identiques à une variable de palette dans les attributs SVG)
- Toutes les sections respectent les règles d'usage du tableau ci-dessus
- Visuellement : aucune régression, le site paraît plus cohérent et premium
