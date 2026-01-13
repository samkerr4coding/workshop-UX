# 🏗️ Les bases du HTML

## C'est quoi le HTML ?

**HTML** = **H**yper**T**ext **M**arkup **L**anguage

C'est le langage qui structure une page web. Imagine que c'est le **squelette** de ton site.

---

## Les balises HTML

Le HTML utilise des **balises** pour organiser le contenu.

Une balise s'écrit entre `< >` et a généralement une ouverture et une fermeture :

```html
<balise>Contenu ici</balise>
```

---

## Les balises essentielles

### Structure de base

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Titre de ma page</title>
  </head>
  <body>
    <!-- Le contenu visible va ici -->
  </body>
</html>
```

### Les titres (h1 à h6)

```html
<h1>Titre principal (le plus gros)</h1>
<h2>Sous-titre</h2>
<h3>Sous-sous-titre</h3>
```

### Les paragraphes

```html
<p>Ceci est un paragraphe de texte.</p>
```

### Les liens

```html
<a href="https://google.com">Clique ici pour aller sur Google</a>
```

### Les images

```html
<img src="photo.jpg" alt="Description de l'image">
```

### Les listes

```html
<!-- Liste à puces -->
<ul>
  <li>Premier élément</li>
  <li>Deuxième élément</li>
</ul>

<!-- Liste numérotée -->
<ol>
  <li>Étape 1</li>
  <li>Étape 2</li>
</ol>
```

### Les divisions (conteneurs)

```html
<div>
  <p>Ce paragraphe est dans une boîte</p>
</div>
```

---

## Astuce UX 💡

- Utilise **un seul `<h1>`** par page (le titre principal)
- Mets toujours un texte **`alt`** sur les images (pour l'accessibilité)
- Organise bien ton contenu avec des titres et paragraphes

---

## À retenir 📝

| Balise | Utilité |
|--------|---------|
| `<h1>` à `<h6>` | Titres |
| `<p>` | Paragraphe |
| `<a>` | Lien |
| `<img>` | Image |
| `<ul>` / `<ol>` | Listes |
| `<div>` | Conteneur |

Passe maintenant au cours suivant : **03-bases-css.md** →

