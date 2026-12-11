# FIXES.md — Erreurs repérées dans `index.html` (étape 2a : structure de l'en-tête)

> Ce fichier liste mes erreurs, **pourquoi** ce sont des erreurs, et **la règle à retenir**.
> La correction n'est pas donnée : c'est à moi de l'écrire dans `index.html`.
> ✅ Je coche chaque case quand j'ai corrigé et vérifié.

---

## 1. Une balise fermante en trop (ligne 16) — 🔴 bloque Prettier

- [ ] Corrigé

**Ce que j'ai écrit :**
```html
<a href="Features" ...>Features</a>></a>
```

**Pourquoi c'est une erreur :** j'ouvre **un** lien `<a>` mais je le ferme **deux** fois. Il y a aussi un `>` perdu entre les deux, qui s'affiche comme du texte dans la page. Une balise fermante sans balise ouvrante rend le HTML illisible pour **Prettier** (l'outil qui met en forme mon code), et il abandonne avec une erreur du type `Unexpected closing tag "a"`.

**Origine probable :** VS Code ferme automatiquement la balise quand je tape `<a>`, et j'ai retapé `</a>` par réflexe.

**📌 Règle à retenir :** chaque balise ouverte est fermée **une seule fois**. Après avoir tapé une balise, je regarde si VS Code l'a déjà fermée pour moi.

---

## 2. `header` et `nav` inversés — 🟠 structure contraire à la consigne

- [ ] Corrigé

**Ce que j'ai écrit :**
```
nav
 └ header
    └ logo + liste
```

**Pourquoi c'est une erreur :** la consigne demande « un `<header>` **avec** un `<nav aria-label="Primary">` **à l'intérieur** ».
- `<header>` = la **bande en haut de la page**. C'est elle qui recevra le fond, la bordure et le `sticky` (rester collée en haut).
- `<nav>` = **le groupe de liens de navigation**, qui fait **partie** de cette bande.

Une bande de page ne peut pas se trouver à l'intérieur d'un groupe de liens : c'est le contenant qui doit être à l'extérieur.

**Bonus déjà appris :** ma première version faisait **se croiser** les balises (`<nav><header>…</nav></header>`). Ce n'est plus le cas, bravo. Il faut seulement mettre les deux boîtes dans le bon sens.

**📌 Règle à retenir :** la balise la plus **générale** est à l'extérieur, la plus **précise** à l'intérieur. La dernière boîte ouverte est la première fermée.

---

## 3. Il manque le lien « Reserve a booth » — 🟠 consigne incomplète

- [ ] Corrigé

**Ce que j'ai écrit :** 4 éléments dans la liste (Features, Menu, Live Music, Sign in).

**Pourquoi c'est une erreur :** la consigne demande 4 liens **puis** un bouton violet « Reserve a booth ». Le menu compte donc **5 éléments**.

**Rappel lien ou bouton :** « Reserve a booth » **emmène** vers la réservation. C'est donc un **lien `<a>`**, auquel on donnera l'apparence d'un bouton avec Tailwind. Un `<button>` sert à déclencher une **action** sur place, comme envoyer un formulaire.

**📌 Règle à retenir :** avant de passer à l'étape suivante, je relis la consigne et je compte les éléments demandés.

---

## 4. `text-white-400` et `hover:text-white-200` n'existent pas — 🟡 classes sans effet

- [ ] Corrigé

**Ce que j'ai écrit :**
```html
class="... text-white-400 hover:text-white-200"
```

**Pourquoi c'est une erreur :** dans la palette Tailwind, les couleurs comme `slate`, `violet` ou `amber` ont des **nuances** numérotées de `-50` (très clair) à `-950` (très foncé). Le **blanc** (`white`) et le **noir** (`black`) n'en ont pas : ce sont des couleurs uniques. Tailwind **ignore sans prévenir** une classe qu'il ne connaît pas. Il n'y a aucune erreur visible, la classe ne fait simplement rien.

**Piste :** pour un texte « blanc un peu atténué » qui devient « blanc vif » au survol, cherche une nuance claire de **slate** (la couleur grise de la page) pour l'état normal, et `white` pour le survol.

**📌 Règle à retenir :** `white` et `black` n'ont pas de numéro. En cas de doute sur une classe, je vérifie dans la doc : https://tailwindcss.com/docs/colors

---

## 5. Des `href` qui pointent vers des pages inexistantes — 🟡 liens cassés

- [ ] Corrigé

**Ce que j'ai écrit :**
```html
<a href="Features">  <a href="Live Music">  <a href="Sign in">
```

**Pourquoi c'est une erreur :** `href` est **l'adresse** où mène le lien, pas son texte. `href="Live Music"` demande au navigateur d'ouvrir un fichier nommé `Live Music`, qui n'existe pas. En plus, une adresse ne doit pas contenir d'espace. En cliquant, j'obtiendrais une page d'erreur.

**Piste :** pour un lien qui ne mène encore nulle part, on utilise une valeur « vide ». Je l'utilise **déjà** pour le lien du logo.

**📌 Règle à retenir :** `href` = **où** on va ; le texte entre `<a>` et `</a>` = **ce qu'on lit**. Ce sont deux choses différentes.

---

## 6. Indentation désordonnée — 🟢 lisibilité

- [ ] Corrigé

**Ce que j'ai écrit :** des niveaux mal alignés (`<nav>` plus décalé que `<header>`, `</header>` et `</nav>` collés à gauche).

**Pourquoi c'est un problème :** le navigateur s'en moque, mais **moi** (et le jury, et mes coéquipiers) j'ai besoin de voir la hiérarchie d'un coup d'œil. Une mauvaise indentation cache les erreurs d'imbrication comme les n°1 et n°2.

**Piste :** une fois les erreurs 1 et 2 corrigées, il suffit de **sauvegarder** pour que Prettier réindente tout seul. S'il n'y arrive pas, c'est qu'il reste une erreur de structure : c'est un bon test.

**📌 Règle à retenir :** chaque niveau d'imbrication = 2 espaces de plus. Si Prettier réindente proprement, la structure est valide.

---

## 💬 Conseil général

J'ai commencé à ajouter des **classes de style** (`text-3xl`, `font-bold`…) avant que la structure soit terminée. C'est mieux de séparer les deux temps :
1. **Structure HTML** (les boîtes et leur ordre) : étape 2a ;
2. **Style Tailwind** (couleurs, tailles, `flex`, `md:`) : étape 2b.

Corriger une structure couverte de classes est beaucoup plus difficile à relire.

---

## ✅ Comment vérifier que tout est bon

1. Je sauvegarde : **Prettier réindente sans erreur**.
2. J'actualise Chrome : je vois « M Mos Eisley Cantina », puis **une liste de 5 liens**, et **aucun `>` perdu** dans le texte.
3. En cliquant sur un lien, **je reste sur la page**, sans page d'erreur.
