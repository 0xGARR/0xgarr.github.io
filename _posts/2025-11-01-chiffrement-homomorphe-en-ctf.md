---
layout: post
title: "Le chiffrement homomorphe en CTF"
date: 2025-11-01
categories: [CTF]
tags: [entropx, ctf, cryptographie]
description: "Comprendre comment le chiffrement homomorphe apparaît en CTF, à travers quelques exercices un peu « classiques » !"
image: /assets/img/entropx/n9-couverture.jpg
entropx:
  issue: 9
  period: "novembre 2025 – janvier 2026"
  rubrique: "L'art du CTF"
  page: 32
  url: "https://drive.google.com/file/d/1qCGk__67uGJjrJw8AAnFOSQMIJkR4Xpc/view"
---
**C'est quoi le chiffrement homomorphe et quelle est sa relation avec les compétitions CTFs ?**

Le chiffrement homomorphe fait partie de ces concepts cryptographiques qui semblent théoriques, presque trop propres pour être utilisés dans un CTF. Pourtant, c'est régulièrement un mécanisme central dans des challenges cryptographiques modernes. Le principe est simple : réaliser des opérations sur des données chiffrées sans jamais les déchiffrer. Pour un joueur de CTF, cela signifie souvent qu'on peut forcer l'algorithme à révéler des informations en manipulant les propriétés mathématiques du schéma.

Cet article présente un aperçu direct du chiffrement homomorphe et explique comment l'exploiter dans un contexte CTF.

Le chiffrement homomorphe correspond à une particularité des systèmes de cryptographie asymétrique. Il repose sur un algorithme disposant de capacités algébriques permettant d'appliquer des traitements sur des données déjà chiffrées, sans avoir à les dévoiler ni à accéder à la clé privée. Le chiffrement est homomorphique si l'on peut effectuer certaines opérations sur les données chiffrées, et que ces opérations se répercutent correctement sur les données en clair après déchiffrement.

Avant de passer aux défis concrets dans les compétitions CTF, il est important de comprendre les différents types de chiffrement homomorphe qui existent. Cela nous permettra de mieux saisir les défis associés à leur exploitation dans un cadre compétitif.

## Types de chiffrement homomorphe

### Chiffrement Homomorphe Partiel (PHE)

Ce type de chiffrement permet d'effectuer une seule opération : soit l'addition, soit la multiplication sur des données chiffrées. Il est utilisé notamment dans les statistiques privées ou les votes électroniques simples.

### Chiffrement quelque peu homomorphe (SHE)

Ce type de chiffrement constitue une étape intermédiaire entre les schémas partiellement homomorphes et les schémas entièrement homomorphes. Il autorise à la fois des opérations d'addition et de multiplication sur les données chiffrées, mais seulement dans une certaine limite. En effet, au fur et à mesure que l'on enchaîne les calculs, du “bruit” s'accumule dans le chiffrement, ce qui finit par rendre le résultat inexploitable.

Ce mécanisme est donc adapté à des traitements où le nombre d'opérations est connu à l'avance, comme des calculs statistiques simples ou des analyses basiques sur des données sensibles. Sa capacité à effectuer quelques opérations de manière sécurisée le rend utile, mais sa marge de manœuvre reste restreinte par rapport aux schémas pleinement homomorphes.

### Chiffrement Entièrement Homomorphe (FHE)

Le chiffrement totalement homomorphe représente la forme la plus avancée de chiffrement homomorphe. Il permet d'effectuer un nombre illimité d'additions, multiplications et combinaisons complexes directement sur des données chiffrées, sans jamais avoir besoin de les déchiffrer. C'est cette capacité illimitée qui le distingue des autres formes de chiffrement homomorphe.

Cette technologie ouvre la voie à des usages particulièrement ambitieux, notamment dans la blockchain, où l'on peut exécuter des calculs sophistiqués, des traitements lourds tout en préservant intégralement la confidentialité des informations.

On peut parler d'une avancée majeure : elle rend possible l'analyse de données sensibles, la gestion de transactions complexes ou encore l'exécution de contrats intelligents, le tout sans jamais révéler les données.

## iDASH Privacy & Security Workshop [1]

Avant d'aborder les CTF, il est intéressant de mentionner iDASH, une compétition internationale de recherche dédiée à la protection de la vie privée génomique. Organisée chaque année par l'Université de Californie à San Diego, iDASH rassemble des équipes du monde entier : laboratoires académiques, instituts de santé et entreprises spécialisées en cryptographie autour d'un objectif commun : repousser les limites du chiffrement homomorphe appliqué à des données médicales réelles.

Contrairement aux CTF traditionnels, qui consistent à identifier et exploiter des vulnérabilités volontaires, iDASH poursuit une démarche inverse. Son objectif n'est pas de casser un système, mais d'améliorer et d'optimiser l'utilisation du chiffrement homomorphe dans des cas d'usage extrêmement sensibles, en particulier l'analyse sécurisée de données ADN. Les participants doivent concevoir des systèmes capables de réaliser des opérations complexes comme la classification génomique, comparaison de variants, analyse statistique d'ADN sans jamais révéler la moindre donnée sensible, ni côté patient, ni côté serveur.

L'édition 2025[2], qui s'est déroulée le 16 novembre à Atlanta, a mis l'accent sur plusieurs thématiques majeures : l'entraînement et l'inférence de modèles d'IA homomorphes appliqués aux données génétiques, la comparaison sécurisée de séquences génomiques à grande échelle, le Private Set Intersection génomique. Cette compétition montre le potentiel immense du chiffrement homomorphe dans le monde réel.

## Faiblesses du chiffrement homomorphe

Le chiffrement homomorphe, malgré son potentiel impressionnant, reste une technologie difficile à manier au quotidien. Les calculs sont lourds, lents, et consomment énormément de mémoire, au point qu'une simple opération peut prendre des centaines de fois plus de temps que sur des données en clair. À cela s'ajoute un fonctionnement interne complexe : chaque calcul ajoute du bruit dans le ciphertext, et si ce bruit devient trop important, le déchiffrement échoue. Les développeurs doivent donc jongler entre performance, précision et paramètres cryptographiques souvent délicats à configurer. Le chiffrement homomorphe fonctionne très bien pour des additions ou multiplications, mais il se montre beaucoup moins naturel pour des comparaisons ou des conditions, ce qui oblige parfois à repenser entièrement les algorithmes. Enfin, les données doivent être encodées d'une certaine manière et les modèles d'IA doivent être simplifiés pour entrer dans ce cadre. En résumé, la technologie est puissante, mais encore lourde, coûteuse et exigeante, ce qui explique pourquoi elle se déploie lentement hors des laboratoires.

Et c'est justement cette complexité qui ouvre la porte à des scénarios dans les compétitions CTF où on s'appuie souvent sur les limitations du chiffrement homomorphe et en particulier du FHE, qui souffre fortement du bruit, des erreurs d'encodage et du dépassement de capacité pour créer des challenges où ces faiblesses sont volontairement simplifiées ou exagérées. Les organisateurs se servent de ces particularités pour imaginer des systèmes “mal construits”, que les participants doivent comprendre, contourner ou casser. Cela permet d'apprendre, en jouant, ce qu'un mauvais usage du chiffrement homomorphe peut provoquer, et pourquoi son implémentation réelle demande autant de rigueur.

## Retour sur un challenge *PHEnomenal* du BlueHens CTF 2021 [4]

Le challenge *PHEnomenal*, proposé par Kinille dans *Utility-KTeam*, illustre parfaitement comment les compétitions CTF tirent parti des propriétés particulières des schémas homomorphes partiels. Le titre lui-même, un jeu de mots avec *PHE* pour *Partially Homomorphic Encryption*, annonce déjà la mécanique. Ici, les créateurs se basent sur le schéma de Paillier, un chiffrement additivement homomorphe. L'énoncé fournit un *plaintext* *p*, son *ciphertext* *c*, le module *n*² utilisé pour les opérations, et un nombre *x* qui est simplement un multiple de *p*. L'objectif est de renvoyer le chiffrement de *x*, sans connaître la clé privée. Dans un contexte réel, Paillier ne serait jamais exposé de manière aussi directe, mais dans un CTF, l'homomorphisme devient une porte d'entrée volontaire.

Grâce à la propriété clé de Paillier — `E(p × f) = E(p)^f mod n²` — on peut obtenir le chiffrement de *x* en élevant simplement le *ciphertext* de *p* à la bonne puissance, le facteur étant `f = x/p`. Aucune attaque, aucune factorisation, aucun déchiffrement : la solution repose uniquement sur la compréhension du comportement mathématique du chiffrement. Ce genre de challenge montre bien comment un système cryptographique parfaitement sécurisé peut devenir « résoluble » si l'on fournit des éléments structurels permettant de détourner sa logique, non pas en la cassant, mais en l'utilisant exactement comme prévu.

Dans les faits, ce type d'exercice enseigne quelque chose de fondamental : la cryptographie n'est pas seulement une question de casser des algorithmes, mais aussi de comprendre comment leurs propriétés peuvent être manipulées lorsque le contexte s'y prête.

Un autre exemple emblématique d'utilisation du chiffrement homomorphe dans les CTF est le challenge *FHE* de PlaidCTF 2017. Ce challenge met en scène un schéma entièrement homomorphe simplifié, volontairement affaibli pour permettre son exploitation. Dans un vrai système FHE, le chiffrement permet d'effectuer un nombre illimité d'opérations sur des données chiffrées, mais au prix d'un mécanisme complexe : le bruit. À chaque opération, un certain bruit s'accumule dans le *ciphertext*, et si ce bruit dépasse un seuil critique, le déchiffrement devient impossible. Les systèmes FHE modernes utilisent une technique appelée *bootstrapping* pour réduire ce bruit, mais celle-ci est coûteuse et rarement mise en scène dans un CTF.

## Retour sur un challenge FHE de PCTF2017 [3]

Le challenge FHE de PCTF2017 repose précisément sur cette notion de bruit, mais dans une version simplifiée qui rend la vulnérabilité accessible. Le serveur met à disposition une oracle de déchiffrement sur laquelle les participants peuvent soumettre des ciphertexts manipulés. Le bruit introduit une différence observable dans la réponse du serveur selon que le déchiffrement soit encore valide ou qu'il échoue. Cette fuite temporelle et logique permet finalement d'inférer de l'information sur les données secrètes. En envoyant des ciphertexts modifiés de manière contrôlée, on peut exploiter les effets du bruit pour reconstruire progressivement le message secret.

Ce challenge démontre une nouvelle fois une idée fondamentale : dans un contexte réel, un schéma FHE correctement implémenté est extrêmement robuste, mais dans un CTF, les organisateurs simplifient de manière volontaire les mécanismes ici, le bruit et le déchiffrement pour rendre visibles des faiblesses structurelles normalement cachées derrière des couches de sécurité. En jouant sur ces simplifications, les participants apprennent à comprendre les limites théoriques des schémas FHE, à manipuler les ciphertexts, et à exploiter les comportements internes du chiffrement. Cela montre bien pourquoi le chiffrement homomorphe, et en particulier le FHE, reste un thème aussi riche et apprécié dans les compétitions : il permet de transformer un concept cryptographique très avancé en un puzzle mathématique interactif, où l'on doit exploiter les propriétés internes du schéma plutôt que le casser frontalement.

## Conclusion

Le chiffrement homomorphe, bien que complexe à mettre en œuvre, ouvre des possibilités fascinantes pour la protection des données sensibles et pour l'évolution des technologies de sécurité. Dans les CTF, il représente un défi intellectuel majeur, où la compréhension profonde des propriétés mathématiques permet aux participants de résoudre des problèmes de manière innovante. À mesure que cette technologie progresse, des compétitions comme iDASH montrent comment elle peut être appliquée à des domaines cruciaux comme la biotechnologie et la protection de la vie privée, et comment des équipes du monde entier travaillent à repousser les limites de cette avancée cryptographique.

## Sources (et pour aller plus loin)

1. IDASH PRIVACY & SECURITY WORKSHOP 2025 - secure genome analysis competition : <https://www.humangenomeprivacy.org/2025/about.html>
2. Docs & Data Challenge iDASH 2025 : <https://drive.google.com/file/d/1qJnQp_N2dyB5uuHcKdhmkzC9vIA9nGbg/view>
3. PlaidCTF 2017 - FHE, original writeup : <https://duksctf.github.io/2017/04/24/PCTF2017-FHE.html>
4. Phenomenal - BlueHens CTF writeup : <https://ctftime.org/writeup/27171>
5. Craig Gentry Thesis : <https://crypto.stanford.edu/craig/craig-thesis.pdf>
