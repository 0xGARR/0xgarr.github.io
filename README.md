# 0xgarr.github.io

Blog & portfolio de **Mohamed Adem BenHammadi** — cybersécurité et Cyber Threat Intelligence.

👉 https://0xgarr.github.io

## Où modifier quoi ?

| Je veux changer…                         | Fichier                        |
|------------------------------------------|--------------------------------|
| Mon nom, rôle, e-mail, LinkedIn, photo   | `_config.yml` (partie `author`) |
| Le texte d'accroche de l'accueil         | `_config.yml` (`hero_intro`)    |
| Ma présentation « Qui suis-je ? »        | `a-propos.html`                 |
| Mon parcours                             | `_data/parcours.yml`            |
| Mes compétences                          | `_data/competences.yml`         |
| Mes certifications                       | `_data/certifications.yml`      |
| Mes projets (featured: true = accueil)  | `_data/projets.yml`             |
| Mes distinctions / engagements           | `_data/distinctions.yml`, `_data/engagements.yml` |
| Les 3 domaines de l'accueil              | `_data/expertise.yml`           |
| La fiche « TLP:CLEAR » de l'accueil       | `_config.yml` (`brief`)         |
| Les couleurs                             | `assets/css/style.css` (`:root`)|

## Publier un nouvel article

Crée un fichier dans `_posts/` nommé `AAAA-MM-JJ-titre-de-l-article.md` :

```markdown
---
layout: post
title: "Titre de l'article"
date: 2026-12-01
categories: [cybersécurité, CTI]
tags: [cti, osint]
description: "Une ou deux phrases de résumé : affichées sous le titre et dans la liste des articles."
takeaways:            # optionnel : encadré « Points clés »
  - "Premier point clé"
  - "Deuxième point clé"
image: /assets/img/mon-image.jpg   # optionnel : image de couverture
cover_text: "Texte court"         # optionnel : texte sur la couverture générée (sans image)
---

Le texte de l'article en Markdown…
```
