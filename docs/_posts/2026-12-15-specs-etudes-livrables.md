---
layout: post
title: "Specs, études, livrables : comment je range chacun de mes projets"
description: "La structure de dossiers que je crée dans tous mes projets, avec ou sans code, et ce que je mets dans chacun."
tags: [version-control, ia]
---
Un projet ne contient jamais que du code. À côté, ou à la place quand il n'y en a pas, s'accumulent des specs, des notes de recherche, des fichiers d'exemple, de petits scripts. Sans place définie, tout finit à la racine ou dans un dossier « divers ». J'utilise donc la même structure dans tous mes projets, qu'il s'agisse d'un logiciel ou, comme ce blog, d'une suite d'articles.

<!--more-->

## La structure en un coup d'œil

```
mon-projet/
├── docs/
│   ├── specs/        ce qu'on veut faire, validé avant de produire
│   ├── etudes/       documents de réflexion intermédiaires
│   └── <livrables>/  ce que le projet produit
├── scratch/          sources et exemples jamais commités
├── scripts/          utilitaires propres au projet
└── <le code, s'il y en a>
```

Chaque dossier répond à une question simple : est-ce **validé**, **en réflexion**, **produit** ou **privé** ? D'un projet à l'autre, seuls les livrables changent.

J'écris `etudes` sans accent : un nom de dossier accentué peut poser des soucis d'encodage entre systèmes.

> **In English**
>
> Pour les anglophones, ou si vous travaillez dans un environnement international, voici la même structure avec une nomenclature anglaise :
>
> ```
> my-project/
> ├── docs/
> │   ├── specs/
> │   ├── studies/
> │   └── <deliverables>/
> ├── scratch/
> ├── scripts/
> └── <the code, if any>
> ```

## `docs/` : tout ce qui n'est pas du code

* **`specs/`** : les spécifications (objectif, public, plan, critères de réussite), écrites et validées **avant** de produire. C'est la première étape de la méthode décrite dans [Chaque usage de l'IA est un mini projet software](/ia-mini-projet-software).
* **Les livrables** : ce que le projet produit en plus du code, ou à la place. Un rapport, une présentation, une documentation utilisateur. Pour ce blog, ce sont les articles, dans `docs/_posts/`.
* **`etudes/`** : les documents de réflexion intermédiaires. Une analyse, un comparatif d'outils, une recherche de sources. Une étude sert soit à écrire une spec, soit directement à produire un livrable.

Le chemin habituel est donc : une **étude** éclaire une décision, la **spec** la fixe, le **livrable** l'applique.

J'avoue que le dossier `etudes/` de ce blog est encore vide, alors qu'il aurait dû servir. Pour l'article sur [les lois de Goodhart et de Campbell](/goodhart-campbell), j'ai comparé plusieurs sources et préféré l'exemple des rats de Hanoï à celui de l'« effet cobra », dont la réalité historique n'est pas établie. Ce travail a été fait directement dans la spec, qui n'en garde que la conclusion. Une étude aurait conservé le raisonnement et les sources écartées, et la spec n'aurait eu qu'à y renvoyer.

## `scratch/` : ce qui reste sur ma machine

Certains fichiers sont utiles pour travailler mais ne doivent pas être partagés : un export contenant des données personnelles, un document de travail confidentiel, un fichier d'exemple trop volumineux. Ils vont dans `scratch/`, que j'ajoute au fichier `.gitignore` **dès le premier jour**. Git ignore alors tout ce qu'il contient, et rien n'est commité par erreur.

La règle : ce qui est dans `scratch/` peut disparaître sans que le projet en souffre.

## `scripts/` : l'outillage du projet

Ce dossier est facultatif. Il contient les utilitaires propres au projet, souvent de petits scripts Python : convertir un fichier, vérifier des liens, préparer des données. Ils sont utiles ici, mais pas assez génériques pour justifier l'effort d'en faire un outil réutilisable ailleurs.

Le jour où je recopie le même script dans un deuxième projet, c'est le signal qu'il mérite d'être sorti et partagé.

## Ce blog comme exemple

Le [dépôt de ce blog](https://github.com/feliks-plawczyk/feliks-plawczyk.github.io) suit cette structure. Une particularité : GitHub Pages publie le site depuis le dossier `docs/`. Pour que les specs et les études n'y apparaissent pas, elles sont exclues dans la configuration de Jekyll, le moteur qui génère le site.

## Pourquoi c'est encore plus utile avec un agent IA

Un agent IA qui arrive dans un dépôt ne sait rien de vos habitudes. Avec cette structure, il sait **où lire** le contexte (les specs et les études), **où écrire** ce qu'il produit (les livrables, ou une nouvelle étude), et **ce qu'il ne doit jamais commiter** (`scratch/`).

À une condition : que la structure soit décrite dans le `README` ou le `CONTRIBUTING` (voir [README et CONTRIBUTING : deux fichiers à créer dès le premier jour](/readme-contributing)). Quelques lignes suffisent.

## À retenir

* Une même structure pour tous les projets, avec ou sans code : seuls les livrables changent.
* `docs/` regroupe ce qui est validé (**specs**), en réflexion (**études**) et produit (**livrables**).
* `scratch/` garde les fichiers privés hors de Git, grâce au `.gitignore` posé dès le départ.
* `scripts/` accueille l'outillage propre au projet, jusqu'à ce qu'il mérite d'en sortir.
* Décrite dans le `README` ou le `CONTRIBUTING`, la structure guide aussi bien les humains que les agents IA.

## Sources

* [Configuring a publishing source for your GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site), documentation GitHub (en anglais) : publication depuis le dossier `/docs`.
* [Configuration Options](https://jekyllrb.com/docs/configuration/options/), documentation Jekyll (en anglais) : l'option `exclude`.
* [gitignore](https://git-scm.com/docs/gitignore), documentation Git (en anglais).
