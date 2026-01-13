# 🎨 Les bases du CSS

## C'est quoi le CSS ?

**CSS** = **C**ascading **S**tyle **S**heets

Si le HTML est le squelette, le CSS est la **peau et les vêtements** de ton site !

C'est le CSS qui gère :
- 🎨 Les couleurs
- 📝 Les polices de texte
- 📐 La taille des éléments
- 📍 La position des éléments

---

## Comment écrire du CSS ?

### Syntaxe de base

```css
selecteur {
  propriété: valeur;
}
```

### Exemple concret

```css
h1 {
  color: blue;
  font-size: 32px;
}
```

Cela veut dire : "Tous les titres h1 seront bleus et auront une taille de 32 pixels"

---

## Les propriétés essentielles

### Les couleurs

```css
/* Couleur du texte */
color: red;
color: #FF5733;        /* Code hexadécimal */
color: rgb(255, 87, 51); /* RGB */

/* Couleur de fond */
background-color: yellow;
```

### Le texte

```css
font-size: 16px;           /* Taille */
font-family: Arial;        /* Police */
font-weight: bold;         /* Gras */
text-align: center;        /* Alignement */
```

### Les dimensions

```css
width: 200px;      /* Largeur */
height: 100px;     /* Hauteur */
```

### Les marges et espacements

```css
margin: 10px;      /* Espace extérieur */
padding: 20px;     /* Espace intérieur */
```

### Les bordures

```css
border: 2px solid black;          /* Bordure simple */
border-radius: 10px;              /* Coins arrondis */
```

---

## Comment lier CSS et HTML ?

### Méthode 1 : Dans le fichier HTML (balise style)

```html
<head>
  <style>
    h1 {
      color: blue;
    }
  </style>
</head>
```

### Méthode 2 : Fichier CSS séparé (recommandé ✅)

```html
<head>
  <link rel="stylesheet" href="style.css">
</head>
```

---

## Les sélecteurs

```css
/* Par balise */
p { color: black; }

/* Par classe (avec un point) */
.important { color: red; }

/* Par identifiant (avec un dièse) */
#titre-principal { font-size: 40px; }
```

En HTML :
```html
<p class="important">Ce texte est important</p>
<h1 id="titre-principal">Mon titre</h1>
```

---

## Astuce UX 💡

- Utilise des couleurs **contrastées** (texte foncé sur fond clair)
- Choisis maximum **2-3 couleurs** principales
- Garde une **cohérence** sur toutes les pages

---

## À retenir 📝

| Propriété | Effet |
|-----------|-------|
| `color` | Couleur du texte |
| `background-color` | Couleur de fond |
| `font-size` | Taille du texte |
| `margin` | Espace extérieur |
| `padding` | Espace intérieur |
| `border` | Bordure |

Tu es prêt pour les exemples ! Va dans le dossier **02-exemples** →

