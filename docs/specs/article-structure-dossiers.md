# Spec : article « Specs, études, livrables : comment je range chacun de mes projets »

Statut : **brouillon** (à valider par Féliks).

## Objectif

Article de partage de pratique : décrire la structure de dossiers que Féliks crée dans tous ses projets, **avec ou sans code**, et expliquer à quoi sert chaque dossier.

- **Pour qui ?** Le public du blog : développeurs et non-développeurs qui travaillent avec des agents IA dans un dépôt Git.
- **Succès :** lecture en 4 minutes environ ; à la fin, le lecteur sait quels dossiers créer, ce qu'il met dans chacun, et lesquels il ne versionne pas.

## Propositions de titre

Le titre doit couvrir aussi bien un projet de code qu'un projet sans code, comme ce blog. **Retenu : le 2.**

1. « Avec ou sans code : la même structure de dossiers pour tous mes projets »
2. « Specs, études, livrables : comment je range chacun de mes projets »
3. « Une structure de dossiers pour tout projet, logiciel ou non »
4. « Ranger un projet pour qu'humains et agents IA s'y retrouvent »
5. « `docs`, `scratch`, `scripts` : l'ossature de tous mes projets »

## La structure décrite

```
mon-projet/
├── docs/
│   ├── specs/        ce qu'on veut faire, validé avant de produire
│   ├── etudes/       documents de réflexion intermédiaires
│   └── <livrables>/  ce qui est produit (ici : docs/_posts/)
├── scratch/          sources et exemples non commités
├── scripts/          utilitaires propres au projet
└── <le code, s'il y en a>
```

- **`docs/`** : tout ce qui n'est pas du code.
  - **`specs/`** : les spécifications, écrites et validées avant de produire.
  - **Livrables** : ce que le projet produit en plus du code, ou à la place du code. Dans ce blog, ce sont les articles, dans `docs/_posts/`.
  - **`etudes/`** : documents de réflexion intermédiaires (analyses, comparatifs, recherches de sources), qui servent soit à écrire une spec, soit à produire un livrable.
- **`scratch/`** : sources et exemples qu'on ne veut pas commiter, par exemple parce qu'ils contiennent des données sensibles ou personnelles. Le dossier est dans `.gitignore`.
- **`scripts/`** (facultatif) : utilitaires propres au projet, souvent des scripts Python, utiles ici mais dont le besoin ne justifie pas l'effort de les externaliser pour les réutiliser ailleurs.

## Hypothèses

1. Article en français, `docs/_posts/2026-12-15-specs-etudes-livrables.md`, `<!--more-->` après l'intro.
2. Tags `version-control` et `ia` (tags existants).
3. Liens vers [Chaque usage de l'IA est un mini projet software](/ia-mini-projet-software) (les specs) et [README et CONTRIBUTING](/readme-contributing) (la structure se décrit dans ces fichiers). Lien retour depuis l'article sur le mini projet software, à la fin de la section sur les specs.
4. Fil rouge : séparer ce qui est **validé** (specs), ce qui est **en réflexion** (études), ce qui est **produit** (livrables) et ce qui est **privé** (scratch). La même structure sert pour un logiciel et pour un projet sans code ; seuls les livrables changent.
5. Nomenclature en français pour `etudes/`, puisque tout le dépôt est en français. Le dossier s'écrit sans accent, pour éviter les soucis d'encodage des noms de fichiers entre systèmes ; l'article le dit en une phrase.
6. **Encart « In English »** : la même structure avec la nomenclature anglaise (`docs/specs/`, `docs/studies/`, `docs/<deliverables>/`, `scratch/`, `scripts/`), avec la note : « Pour les anglophones, ou si vous travaillez dans un environnement international. »
7. **Études :** ce dépôt n'en contient pas encore. L'article l'assume et donne l'exemple de l'article sur [Goodhart et Campbell](/goodhart-campbell) : la comparaison des sources, et le choix des rats de Hanoï plutôt que de l'« effet cobra », dont l'historicité n'est pas établie, a été faite directement dans la spec. Elle aurait pu, et dû, faire l'objet d'une étude dans `docs/etudes/`, dont la spec aurait repris la conclusion.
8. Exemple concret : ce dépôt, aligné sur la structure dans la même branche que l'article, avec un lien vers son arborescence sur GitHub. Préciser que `docs/` est aussi le dossier publié par GitHub Pages, et que `specs` et `etudes` en sont exclus dans `_config.yml`.
9. Aucun exemple tiré d'une mission ou d'un client. Pas d'image : le schéma en bloc de code suffit.

## Plan de l'article

1. Introduction : un projet accumule, à côté du code ou à la place du code, des specs, des notes, des fichiers de test, des petits scripts. Sans place définie, tout finit à la racine ou dans un dossier « divers ».
2. La structure en un coup d'œil (bloc de code).
   - Encart « In English ».
3. `docs/` : specs, études, livrables. Le chemin habituel : une étude nourrit une spec, la spec produit un livrable. L'exemple de l'étude qui manque pour Goodhart et Campbell.
4. `scratch/` : ce qui reste sur ma machine, et pourquoi le mettre dans `.gitignore` dès le premier jour.
5. `scripts/` : l'outillage propre au projet, et quand le sortir du projet.
6. Pourquoi c'est encore plus utile avec un agent IA : il sait où chercher le contexte et où ranger ce qu'il produit, à condition que la structure soit décrite dans le `README` ou le `CONTRIBUTING`.
7. À retenir.

## Alignement du dépôt (fait dans la branche)

- `specs/` déplacé dans `docs/specs/`.
- `docs/etudes/` créé (vide, avec un `.gitkeep`).
- `inputs/` renommé en `scratch/`, ignoré par Git.
- `script/` renommé en `scripts/`.
- `docs/_config.yml` : `exclude: [specs, etudes]`, pour ne pas publier les documents de travail.
- `README.md`, `CONTRIBUTING.md`, les anciennes specs et les deux articles qui citent le dossier des specs mis à jour.

## Sources

Article de pratique personnelle : pas de chiffre ni de citation prévus. Si une référence externe apparaît (par exemple sur `.gitignore` ou le dossier `docs/` de GitHub Pages), elle renverra à la documentation officielle.

## Limites

- Toujours : vérifier le build local, présenter la structure comme une pratique personnelle, pas comme une norme.
- Jamais : détail sur un client ou une mission, exemple de donnée sensible réelle.

## Critères de réussite

- Le build passe, la page existe, et ni `specs` ni `etudes` ne sont publiés dans `_site/`.
- Moins de 900 mots (`wc -w`), encart compris.
- Chaque dossier de la structure a son rôle expliqué en une ou deux phrases, et un exemple.
- Les liens internes fonctionnent.
