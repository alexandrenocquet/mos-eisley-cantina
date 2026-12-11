# Mémo HTML + Tailwind

> À garder ouvert à côté de `index.html`. Objectif : comprendre la **logique**, pas tout retenir par cœur.

---

## 1. HTML : des boîtes rangées dans des boîtes

```html
<!doctype html>
<html lang="fr">                ← la maison entière
  <head>                        ← les « papiers » (invisibles)
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Titre de l'onglet</title>
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
  </head>
  <body>                        ← tout ce qu'on VOIT
    <header> … </header>        ← l'entrée : logo + menu
    <main>                      ← le contenu principal (1 seul par page)
      <section id="…"> … </section>   ← une « pièce » = un thème
      <section id="…"> … </section>
    </main>
    <footer> … </footer>        ← le bas de page
  </body>
</html>
```

### Quelle balise choisir ?

| Balise | Quand l'utiliser |
|---|---|
| `header`, `nav`, `main`, `section`, `footer` | Boîte **qui a un sens** (sémantique) : aide Google et les lecteurs d'écran |
| `h1` → `h6` | Titres, du plus important (1 seul `h1` par page) au moins important |
| `p` | Un paragraphe de texte |
| `a` | Un lien (`href="#menu"` = va à la section `id="menu"`) |
| `button` | Une action (envoyer, ouvrir…) |
| `img` | Une image (toujours avec `alt="description"`) |
| `ul` / `li` | Une liste / un élément de liste |
| `div` | Boîte **sans sens**, juste pour **ranger / mettre en page** |
| `span` | Petite boîte **dans une ligne** de texte |

### Règles pour délimiter
- Chaque `<x>` ouvert se ferme par `</x>` (sauf `img`, `meta`, `br`…).
- **L'indentation** montre ce qui est **dans** quoi : un enfant est décalé d'un cran vers la droite.
- Dans VS Code : clique sur une balise → sa jumelle s'allume. `Option + Shift + F` remet l'indentation propre.

---

## 2. Tailwind : 1 classe = 1 règle CSS, écrite dans `class="…"`

### Les 7 familles — toujours dans cet ordre

| # | Question à me poser | Classes typiques |
|---|---|---|
| 1 | **Comment je range mes enfants ?** | `flex` `flex-col` `flex-row` `grid` `grid-cols-2` `items-center` `justify-between` `gap-4` |
| 2 | **Quelle taille ?** | `w-full` `max-w-6xl` `h-12` `size-8` `min-h-screen` |
| 3 | **Quel espace ?** | `p-4` `px-6` `py-4` (dedans) · `m-4` `mx-auto` `mt-8` (dehors) |
| 4 | **Quel texte ?** | `text-sm` `text-4xl` `font-semibold` `font-black` `tracking-tight` `text-center` |
| 5 | **Quelles couleurs ?** | `bg-slate-950` `text-slate-100` `border-white/10` (`/10` = 10 % d'opacité) |
| 6 | **Quelle finition ?** | `rounded-lg` `border` `border-b` `shadow-lg` `ring-1` |
| 7 | **Et si… ?** | `hover:` `focus-visible:` `md:` `lg:` |

### Clés de décodage
- **Lettres** : `p` = padding (dedans) · `m` = margin (dehors) · `x` = gauche + droite · `y` = haut + bas · `t` `b` `l` `r` = haut, bas, gauche, droite.
- **Chiffres** : 1 unité = **4 px** → `p-2` = 8 px · `p-4` = 16 px · `px-6` = 24 px · `gap-3` = 12 px.
- **Couleurs** : `couleur-intensité` → `slate-100` (très clair) … `slate-950` (très foncé).
- **Préfixes d'écran (mobile d'abord)** : sans préfixe = **tous les écrans** · `md:` = **à partir de 768 px** · `lg:` = à partir de 1024 px.
  → `flex-col md:flex-row` = empilé sur mobile, en ligne sur ordinateur.
- **Préfixes d'état** : `hover:` = au survol · `focus-visible:` = quand on arrive dessus au clavier (accessibilité).

### Où mettre la classe ?
- Je veux **ranger les enfants** (côte à côte, centrés, espacés) → sur le **parent** (`flex`, `gap`, `justify-…`, `items-…`).
- Je veux changer **l'élément lui-même** (couleur, taille, arrondi) → sur **l'élément**.

### Recettes qui reviennent tout le temps
| Je veux… | J'écris |
|---|---|
| Centrer un bloc et limiter sa largeur | `mx-auto max-w-6xl px-6` |
| Logo à gauche, menu à droite | `flex items-center justify-between` |
| Empiler sur mobile, aligner sur ordi | `flex flex-col md:flex-row` |
| 2 colonnes sur ordi, 1 sur mobile | `grid gap-8 md:grid-cols-2` |
| Centrer un contenu dans une boîte | `grid place-items-center` |
| Un bouton | `rounded-lg bg-violet-600 px-4 py-2 font-semibold text-white hover:bg-violet-500` |

---

## 3. Ma méthode pour apprendre à réécrire seul

1. **Dessiner** sur papier les boîtes emboîtées, avec leur nom (2 min).
2. **Écrire le squelette vide**, sans classes → vérifier que le texte s'affiche.
3. **Ajouter les classes une famille à la fois** (1 → 7) → sauvegarder → rafraîchir → **observer l'effet**.
4. **Bloqué ?** → [tailwindcss.com/docs](https://tailwindcss.com/docs), `Cmd + K`, taper ce que je veux faire **en anglais** (« center », « padding », « rounded »). Extension VS Code **Tailwind CSS IntelliSense** : survoler une classe affiche son CSS.
5. **Test de la page blanche** : le lendemain, refaire le bloc **sans regarder**. Ce que je n'arrive pas à refaire = ce qu'il me reste à apprendre.
6. **Expliquer à voix haute** chaque boîte (« cette div centre le contenu et limite sa largeur »). Si je sais l'expliquer, je sais le refaire — et le jury me le demandera.
