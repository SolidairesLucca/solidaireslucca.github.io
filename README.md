# Solidaires Informatique Lucca

## Quick start

### Installer [hugo](https://gohugo.io/)
```
choco install hugo
```

### Initialiser le thème `beautifulhugo`
Le thème utilisé pour les pages SI ne s'installe pas automatiquement sur votre machine.
```
git submodule update --init --recursive
```

### Prévisualiser le site en local
```
hugo serve
```

Puis se rendre sur http://localhost:1313/. Magie ! 🪄

> [!TIP]
> Pour visualiser les articles de blog à paraître dans le futur :
> ```
> hugo serve -F
> ```

## Créer un article de blog

### Télécharger le repo
```
git clone https://github.com/SolidairesLucca/solidaireslucca.github.io
```

### Créer un fichier pour l'article

Créer un fichier `.md` dans `/content/posts`, en reprenant la structure des autres articles du blog.
La syntaxe se base sur du markdown classique.

> [!IMPORTANT]
> La date détermine à partir de quand l'article sera visible sur le blog.

``` markdown
---
title: "Titre de mon article : on en a gros !"
date: 2026-12-10T09:00:00+02:00
---

Tout ce qui est écrit avant la balise ci-dessous sera visible dans l'aperçu de l'article de blog.

<!--more-->

Le reste de l'article.
[...]

```

### Prévisualiser l'article

Se rendre sur http://localhost:1313/ : l'article devrait apparaître instantanément sur la page principale, qui est ordonnée par date.

### Publier l'article
Il faut ensuite simplement pousser les fichiers créés sur le repository GitHub.
```
git add *
git push
```