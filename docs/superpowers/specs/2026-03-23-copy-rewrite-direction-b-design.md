# Copy Rewrite — Direction B "L'évidence"

## Goal

Réécrire le copy de la landing page `03-landing-page.html` pour l'aligner sur la cible (hommes 25-35 ans, old money, été) en adoptant la direction B : ton laconique, minimal, chaque mot compte.

## Target Audience

- Hommes 25-35 ans, style old money / quiet luxury
- Budget réfléchi (100-300€/pièce), achètent peu mais bien
- Pas de références générationnelles (pas de Delon/JFK/McQueen)
- Angle : intemporalité, classe, "deviens ta propre icône"
- Pas d'angle écolo/fast fashion — focus craft et durabilité dans le temps

## Direction

**"L'évidence"** — Ultra-épuré. Peu de mots, chacun compte. Quiet luxury dans le copy aussi. Pas de coaching, pas de storytelling excessif. Le produit et la matière parlent.

## Applies to

- `03-landing-page.html`

## Sections inchangées

- Matières (titre + contenu)
- Territoire (citation + valeurs)
- Footer (tagline + structure)
- Manifeste cartes 01, 02, 04

---

## Changes

### 1. Hero — Sous-titre

**Avant :**
```
Lin français · Confectionné en France · Sur précommande
```

**Après :**
```
Lin français. Fait en France. Été 2026.
```

**Rationale :** Les middots deviennent des points — plus sec, plus affirmé. "Sur précommande" remplacé par "Été 2026" — la date est plus concrète, la précommande est déjà visible dans le badge.

### 2. Hero — CTA

**Avant :**
```html
<a href="#collection" class="btn-primary">Voir la collection &mdash; Précommande ouverte</a>
```

**Après :**
```html
<a href="#collection" class="btn-primary">Découvrir la collection &rarr;</a>
```

**Rationale :** Plus court. La précommande est déjà dans le badge + le sous-titre, pas besoin de la répéter dans le CTA.

### 3. Manifeste — Carte 03

**Avant :**
```
Titre : Intemporel > tendance
Description : Alain Delon, Steve McQueen, JFK. Leur style n'a pas pris une ride.
```

**Après :**
```
Titre : Intemporel > tendance  (inchangé)
Description : Les modes passent. L'allure reste.
```

**Rationale :** Les références Delon/McQueen/JFK ne parlent pas à un 28 ans (gap générationnel). 6 mots, même message, universel.

### 4. Collection — Titre de section

**Avant :**
```html
<h2 class="section-title">La <em>collection.</em></h2>
```

**Après :**
```html
<h2 class="section-title">Deux <em>pièces.</em></h2>
```

**Rationale :** Plus direct, dit exactement ce qu'il y a. Ton B.

### 5. Collection — Le Cannes sous-titre

**Avant :**
```
Le costume complet · Veste + Pantalon
```

**Après :**
```
Le costume complet
```

**Rationale :** Épuré. "Veste + Pantalon" est redondant avec "costume complet".

### 6. Collection — Le Cannes description

**Avant :**
```
L'ensemble complet en lin italien. Veste structurée 220g, revers en pointe, boutons nacre. Pantalon taille haute 330g, une pince, tombée droite. Deux pièces qui fonctionnent ensemble ou séparément.
```

**Après :**
```
Veste et pantalon en lin italien. Ensemble ou séparément. Il structure la silhouette, il dure.
```

**Rationale :** Les specs techniques (grammage, revers, boutons) restent dans la liste `<ul>` en dessous — pas besoin de les dupliquer dans la description. La description donne le ressenti.

### 7. Collection — Le Croisette sous-titre

**Avant :**
```
Le pantalon seul · La base du style
```

**Après :**
```
Le pantalon
```

**Rationale :** Même logique d'épuration.

### 8. Collection — Le Croisette description

**Avant :**
```
Pantalon taille haute en lin italien 330g. Une pince, tombée droite, léger fuseau à la cheville. La pièce qui structure ta silhouette sans effort.
```

**Après :**
```
Lin italien 330g, taille haute, une pince. La base. Le reste suit.
```

**Rationale :** Deux phrases courtes. Les specs détaillées sont dans la liste en dessous.

### 9. Origine — Titre de section

**Avant :**
```html
<h2 class="section-title">L'histoire <em>du lin.</em></h2>
```

**Après :**
```html
<h2 class="section-title">Du champ <em>au vêtement.</em></h2>
```

**Rationale :** "L'histoire du lin" est scolaire. "Du champ au vêtement" est concret, évoque la traçabilité sans faire documentaire.

---

## Summary of all text changes

| Location | Avant | Après |
|----------|-------|-------|
| Hero sous-titre | Lin français · Confectionné en France · Sur précommande | Lin français. Fait en France. Été 2026. |
| Hero CTA | Voir la collection — Précommande ouverte | Découvrir la collection → |
| Manifeste 03 desc | Alain Delon, Steve McQueen, JFK. Leur style n'a pas pris une ride. | Les modes passent. L'allure reste. |
| Collection titre | La *collection.* | Deux *pièces.* |
| Le Cannes sous-titre | Le costume complet · Veste + Pantalon | Le costume complet |
| Le Cannes desc | L'ensemble complet en lin italien... (4 phrases) | Veste et pantalon en lin italien. Ensemble ou séparément. Il structure la silhouette, il dure. |
| Le Croisette sous-titre | Le pantalon seul · La base du style | Le pantalon |
| Le Croisette desc | Pantalon taille haute en lin italien 330g... (3 phrases) | Lin italien 330g, taille haute, une pince. La base. Le reste suit. |
| Origine titre | L'histoire *du lin.* | Du champ *au vêtement.* |

## Files Modified

- `03-landing-page.html` — 9 text replacements, no structural/CSS changes
