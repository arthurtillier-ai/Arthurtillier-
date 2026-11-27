# DESIGN.md — arthurtillier.com

## Direction
Portfolio d'un director et DOP spécialisé outdoor et alpin.
Chaque choix renforce la crédibilité du travail — pas la décore.

## Références retenues
- **baptistesjostrom.com** — structure éditoriale, projets listés avec client + année
- **fredrousseau.fr** — image en premier, crédits visibles, copy réduit au minimum
- **clustrfilms.com** — ton opiniâtre, phrases courtes et spécifiques

---

## Couleurs

| Rôle          | Variable CSS     | Valeur       |
|---------------|------------------|--------------|
| Fond          | `--bg`           | `#080808`    |
| Fond alt      | `--bg-alt`       | `#0d0d0d`    |
| Texte         | `--text`         | `#D4CFC7`    |
| Muted         | `--muted`        | `#5E5E5A`    |
| Accent        | `--accent`       | `#F46310`    |
| Ligne         | `--line`         | `rgba(255,255,255,0.06)` |

**Règle :** aucune couleur écrite en dur en dehors des variables CSS.
L'orange (`--accent`) n'apparaît que sur `.hero-name em` et `.cta-title em`.
Zéro dégradé violet / bleu / rose.

---

## Typographie

Police unique : **Poppins** via Google Fonts. Deux graisses autorisées.

| Rôle               | Taille                           | Graisse |
|--------------------|----------------------------------|---------|
| Titre hero         | `clamp(5rem, 11vw, 11rem)`       | 300     |
| Titre de section   | `clamp(2.8rem, 5.5vw, 5.5rem)`   | 300     |
| Intro / body large | `clamp(1.1rem, 1.5vw, 1.4rem)`   | 300     |
| Corps              | `clamp(0.88rem, 1vw, 1rem)`      | 300     |
| Label / metadata   | `0.62–0.68rem`                   | 400     |

**Règles :**
- Pas de graisse au-delà de 400.
- Pas de police secondaire.
- L'italique est réservé aux sélecteurs `.hero-name em` et `.cta-title em`.
- Pas d'italique décoratif dans le corps de texte.

---

## Formes

- **Rayon d'arrondi : 0** — boutons, cartes, champs, images. Aucune exception.
- Grille d'espacement : multiples de `--pad: clamp(1.5rem, 5vw, 5rem)`.
- Bouton principal : fond `--accent`, texte `#080808`, 0 arrondi.
- Bouton secondaire : pas de fond, bordure `1px solid --line`, texte `--muted`.

---

## Icônes

Aucun jeu d'icônes tiers. Flèches typographiques `→` et `↗` ou SVG inline minimaliste, tracé 1px. Zéro emoji dans l'interface.

---

## Mouvement

**Autorisé :**
- Apparition au scroll : `opacity` + `translateY(22px)` → 0, durée 0.9s
- Hover sur les éléments interactifs : `color` et `transform`, 0.3s max
- Grain 16mm animé (global.css)
- Transition de page : slide vertical, 0.55s max

**Interdit :**
- Parallaxe, rebond, effet de ressort
- Curseur personnalisé ou animé
- Transitions > 0.6s
- Animations qui se répètent sans fin (hors grain)

Toujours respecter `prefers-reduced-motion`.

---

## Ton des textes

- **Langue :** anglais (site international, clients FR + international)
- **Personne :** troisième personne sur about / bio ; première personne sur CTA uniquement
- **Phrases courtes.** Maximum 2 virgules par phrase.
- **Zéro tiret long (—).** Utiliser un point ou une nouvelle phrase.
- **Mots et formules interdits :**
  `cinematic eye`, `seamless`, `passionate about`, `dedicated to`,
  `bring your vision to life`, `leverage`, `empower`, `genuine`,
  `storytelling` (comme verbe ou abstraction), `leading brands`,
  `innovative`, `unique`, `holistic`
- **Preuves uniquement :** clients nommés, lieux réels, rôles précis.
  Zéro superlatif sans chiffre à côté.
- **Titres :** compris en 3 secondes par quelqu'un qui ne connaît pas Arthur.
  Pas de jeu de mots si la clarté en souffre.
