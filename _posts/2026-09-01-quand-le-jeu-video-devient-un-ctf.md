---
layout: post
title: "Quand le jeu vidéo devient un CTF"
date: 2026-09-01
categories: [CTF]
tags: [entropx, ctf]
description: "Quelle relation entre les jeux vidéo et les CTFs ? Les CTFs s'appuient sur des vulnérabilités, et ces vulnérabilités peuvent à leur tour donner naissance à de nombreux challenges. Mais quel est réellement le lien entre la sécurité des jeux vidéo et les CTFs ?"
image: /assets/img/entropx/n13-couverture.jpg
entropx:
  issue: 13
  period: "septembre – octobre 2026"
  rubrique: "L'art du CTF"
  page: 21
  url: "https://drive.google.com/file/d/1w0KRg7ngrK0uEv2rMKpZ4zFA9Sk0H5wQ/view"
---
## Qu'est-ce qu'un jeu vidéo ?

Les jeux vidéo sont, à la base, des logiciels et des fichiers exécutables qui peuvent présenter différentes vulnérabilités, comme n'importe quel autre logiciel. Du point de vue de la gestion des risques, les jeux qui se jouent en ligne ou en multijoueur sont particulièrement exposés. Ils peuvent notamment être ciblés par des joueurs qui cherchent à tricher ou à exploiter certaines failles afin d'obtenir un avantage sur les autres.

De plus, l'industrie du jeu vidéo impose aujourd'hui, pour de nombreux titres, l'achat d'une licence. Pour certains utilisateurs, cela représente une contrainte qui peut les pousser à télécharger des versions « crackées » des jeux. Attention cependant : méfiez-vous des jeux crackés ! C'est un sujet à part entière, et je vous déconseille fortement d'en installer.

Le cracking d'un jeu repose notamment sur des techniques de reverse engineering, qui consistent à analyser le fonctionnement interne d'un logiciel afin de comprendre sa logique et, dans certains cas, de modifier ou contourner certains mécanismes. C'est justement dans la catégorie Reverse Engineering des CTFs que l'on retrouve de nombreux challenges inspirés des jeux vidéo, ce qui nous permet de faire directement le lien entre jeu vidéo, hacking et CTF.

## Le reverse engineering

Dans cet article, je ne vais pas vous embêter avec des challenges de *game hacking* trop complexes : ils sont généralement assez sophistiqués et demandent déjà de bonnes connaissances en reverse engineering. Je vais plutôt vous laisser un repository GitHub [1] contenant de nombreux challenges de *game hacking* et de reverse engineering, accompagnés de leurs solutions. Vous pourrez ainsi essayer de les résoudre par vous-mêmes, puis comparer votre approche avec les *write-ups* disponibles.

De mon côté, je vais surtout vous présenter les principaux outils et concepts utilisés dans les CTFs pour résoudre des challenges de reverse engineering des jeux vidéos.

### Avant de commencer : où se trouve le flag ?

La première réflexion à avoir lorsqu'on aborde un challenge de reverse engineering, contrairement à un challenge de *binary exploitation*, est de se demander : **où se trouve réellement le flag ?**

Dans beaucoup de challenges de reverse, le fichier fourni contient directement tout ce dont nous avons besoin pour retrouver le flag. Autrement dit, le flag est déjà présent quelque part dans le binaire ou peut être reconstruit à partir de celui-ci. Le problème est qu'il est généralement **obfusqué, chiffré, encodé ou caché**, afin de nous empêcher de le récupérer simplement avec un outil comme `strings` ou une recherche classique.

C'est également ce qui rend le game hacking intéressant. Lorsqu'un jeu est installé localement sur notre machine et qu'une partie de sa logique est exécutée côté client, nous disposons du programme lui-même. Nous pouvons donc l'analyser pour comprendre son fonctionnement, observer ses données en mémoire et éventuellement identifier des mécanismes pouvant être détournés.

Bien évidemment, les jeux modernes sont loin d'être aussi simples : **obfuscation, anti-cheat, protections contre le debugging, virtualisation de code et mécanismes côté serveur** rendent cette analyse beaucoup plus difficile. Mais dans un CTF, c'est justement ce principe qui nous intéresse : **comprendre comment fonctionne le programme pour retrouver ce que son développeur a essayé de nous cacher.**

### Avant les outils : connaître sa cible

Avant de sortir notre boîte à outils, il faut d'abord comprendre **ce que nous sommes en train d'analyser**. Tous les jeux ne sont pas construits de la même manière. Ils peuvent être développés avec différents langages et moteurs comme C/C++, C#, Java, Unreal Engine, Unity... puis compilés pour différentes architectures, comme x86, x64 ou ARM.

La première étape consiste donc à identifier notre cible :

- Quelle est l'architecture du binaire ?
- Quel système d'exploitation cible-t-il ?
- Quel langage ou moteur a probablement été utilisé ?
- S'agit-il d'un binaire natif ou d'un programme utilisant une machine virtuelle ?
- Le fichier contient-il des symboles de debug ?
- Est-il packé ou obfusqué ?
- Quelles bibliothèques utilise-t-il ?

Ces informations vont déterminer les outils et les techniques que nous allons utiliser.

### Les outils

#### Le debugging

Le **debugging** consiste à exécuter un programme tout en ayant la possibilité d'observer et de contrôler son fonctionnement.

C'est particulièrement intéressant en reverse engineering, car regarder uniquement le code statique ne permet pas toujours de comprendre ce qui se passe réellement. Avec un debugger, on peut suivre l'exécution instruction par instruction, observer les registres du processeur, examiner la mémoire et comprendre comment les différentes fonctions interagissent. Des outils comme **GDB**, **x64dbg**, **WinDbg** ou **LLDB** sont couramment utilisés selon l'environnement. Dans le contexte d'un jeu vidéo, cela peut par exemple permettre d'observer ce qui se passe lorsque le joueur gagne des points, récupère un objet ou déclenche une action particulière.

#### Le désassemblage

Un ordinateur exécute des instructions machine. Pour un humain, ces instructions sont difficiles à analyser directement. Le **désassemblage** consiste à transformer les instructions machine en instructions **assembleur**, dans un format beaucoup plus lisible. Par exemple, au lieu de voir uniquement une suite d'octets, on peut obtenir des instructions telles que :

```nasm
mov eax, [rbp-04]
add eax, 01
cmp eax, 2A
```

Cela permet de commencer à comprendre la logique du programme : calculs, comparaisons, conditions, appels de fonctions, accès mémoire, etc. Des outils comme **IDA Pro**, **Ghidra** ou **Binary Ninja** permettent notamment de désassembler un programme et d'explorer sa structure.

#### Les breakpoints

Les **breakpoints**, ou points d'arrêt, sont probablement l'un des outils les plus importants lors d'une analyse dynamique. L'idée est simple : on indique au debugger un endroit précis où l'exécution doit s'arrêter.

On peut placer un breakpoint sur une instruction, une fonction ou parfois sur une adresse mémoire. Lorsque le programme atteint ce point, son exécution est suspendue et nous pouvons examiner son état.

On peut alors regarder : les valeurs des registres, la mémoire, la pile (*stack*), les paramètres d'une fonction, les valeurs retournées, les instructions exécutées juste avant et juste après.

Imaginons par exemple qu'un challenge contienne une fonction qui vérifie si notre entrée est correcte. En plaçant un breakpoint au niveau de cette fonction, nous pouvons observer **comment notre entrée est traitée** et quelles conditions doivent être satisfaites pour obtenir le flag.

<figure>
  <img src="/assets/img/entropx/n13-gdb-breakpoint.jpg" alt="Désassemblage d'une fonction main dans GDB, avec un breakpoint posé sur l'appel à strcmp" loading="lazy">
  <figcaption>Figure 1 : Break Point</figcaption>
</figure>

#### L'analyse mémoire

Le programme ne fait pas que lire du code : il manipule constamment des données en mémoire.

L'**analyse mémoire** permet donc de rechercher et de suivre des valeurs pendant l'exécution du programme.

Dans un jeu vidéo, cela peut être particulièrement intéressant pour comprendre où sont stockées certaines informations : score, nombre de vies, inventaire, coordonnées du joueur...

Dans un CTF, cette technique peut également permettre de retrouver une donnée intéressante ou de comprendre comment une valeur est calculée.

#### La décompilation : retrouver une représentation proche du code source

Le désassemblage nous donne de l'assembleur, mais celui-ci peut rapidement devenir difficile à lire lorsque le programme est volumineux. La **décompilation** tente alors de transformer le code machine en une représentation proche d'un langage de haut niveau, généralement du pseudo-C.

Des outils comme **Ghidra** ou **IDA Pro** permettent de générer ce type de représentation.

Il ne faut cependant pas croire que l'on récupère miraculeusement le code source originel. La compilation fait disparaître beaucoup d'informations et la décompilation produit une **reconstruction approximative** du fonctionnement du programme.

C'est justement au reverse engineer de faire le lien entre le pseudo-code, l'assembleur et le comportement réel du programme.

### Une enquête plus qu'un simple outil

Au final, le reverse engineering repose rarement sur **un seul outil magique**. C'est plutôt un travail d'enquête : on observe le binaire, on formule des hypothèses, on pose des breakpoints, on suit les données en mémoire, on analyse les fonctions et on recommence jusqu'à comprendre suffisamment le fonctionnement du programme.

Et c'est probablement ce qui rend les challenges de reverse aussi intéressants : **le programme ne vous dit jamais directement où se trouve le flag. À vous de le faire parler.**

## Cheat Engine : quand le jeu commence à tricher avec nous

Maintenant que nous avons parlé des outils de reverse engineering, revenons à notre sujet principal : **les jeux vidéo**. Et pour commencer, nous allons prendre l'un des outils les plus connus dans le monde du *game hacking* : **Cheat Engine**.

Si vous ne connaissez pas Cheat Engine, rassurez-vous : son nom est plutôt explicite. L'objectif est de modifier certains paramètres d'un programme pendant son exécution. Et oui, cela peut rapidement devenir très amusant lorsqu'on découvre qu'on peut transformer ses quelques pièces virtuelles en une fortune digne d'un milliardaire.

<figure>
  <img src="/assets/img/entropx/n13-cheat-engine.jpg" alt="Fenêtre principale de Cheat Engine 5.4 avec la liste des adresses trouvées et les options de scan mémoire" loading="lazy">
  <figcaption>Figure 2 : Cheat Engine</figcaption>
</figure>

Mais derrière son utilisation parfois associée à la triche, Cheat Engine est surtout un excellent outil pour **comprendre la mémoire d'un programme**.

### Mais comment ça fonctionne ?

Prenons un jeu très simple. Imaginons que notre personnage possède **100 points de vie**. Cette valeur doit bien être stockée quelque part en mémoire pour que le programme puisse l'utiliser. Notre objectif va donc être de retrouver l'adresse mémoire qui contient cette valeur.

On lance Cheat Engine, on attache le programme du jeu, puis on recherche la valeur actuelle, ici 100.

On retourne ensuite dans le jeu, on prend quelques dégâts et notre personnage passe, par exemple, à 73.

On demande alors à Cheat Engine de rechercher uniquement les adresses qui contiennent maintenant `73`. On répète éventuellement l'opération jusqu'à réduire suffisamment le nombre de résultats.

Et finalement, bingo : nous avons trouvé une adresse qui correspond à notre valeur.

On peut alors observer son évolution en temps réel.

*100 HP → 73 HP → 42 HP → Cheat Engine → 9999 HP*

Le boss n'avait probablement pas prévu ça.

### Et quel est le rapport avec le reverse engineering ?

C'est justement là que les choses deviennent intéressantes.

Cheat Engine nous permet d'observer directement le comportement d'un programme pendant son exécution. Nous pouvons rechercher des valeurs, observer leur évolution, suivre certaines adresses mémoire et, avec des fonctionnalités plus avancées, analyser les instructions qui modifient ces valeurs.

Cela permet de faire le lien entre plusieurs concepts que nous avons déjà vus :

- **Mémoire :** où le programme stocke-t-il ses données ?
- **Debugging :** que se passe-t-il lorsque le programme exécute une instruction particulière ?
- **Breakpoints :** peut-on arrêter l'exécution à un endroit précis ?
- **Assembleur :** quelles instructions modifient notre valeur ?
- **Reverse engineering :** comment cette valeur est-elle réellement utilisée par le programme ?

Cheat Engine constitue donc une excellente porte d'entrée vers le *game hacking*. On commence avec une question très simple :

*« Où est stocké mon nombre de vies ? »*

Et quelques heures plus tard, on se retrouve à regarder de l'assembleur et à se demander pourquoi on a décidé de faire des études en cybersécurité.

### Et dans les CTFs ?

Le principe de Cheat Engine peut parfaitement être transposé dans un challenge de CTF. Un challenge peut par exemple fournir un petit jeu ou un programme dans lequel une valeur intéressante est stockée en mémoire. Le participant doit alors analyser le programme, retrouver cette valeur ou comprendre comment elle est manipulée afin de progresser dans le challenge.

Ce type de challenge est particulièrement intéressant pour les débutants, car il permet de comprendre concrètement la relation entre **jeu vidéo, mémoire, debugging et reverse engineering** sans devoir commencer directement par l'analyse d'un binaire de plusieurs mégaoctets.

Pour commencer, on peut notamment chercher des challenges de type *game hacking*, *memory hacking* ou *Cheat Engine* accompagnés de leurs *write-ups*. L'objectif n'est pas forcément de trouver un challenge ultracomplexe, mais plutôt de comprendre le principe : **le jeu nous donne une information, cette information existe quelque part en mémoire, et notre travail consiste à comprendre où et pourquoi.**

Et contrairement au joueur classique qui cherche à gagner la partie, le reverse engineer cherche surtout à comprendre pourquoi le jeu accepte qu'il gagne.

**Bienvenue dans le game hacking.**

## Sources (et pour aller plus loin)

1. CTF game hacking challenges repo : <https://github.com/mrT4ntr4/CTF-Game-Challenges>
2. Reverse Engineering — CTF Newbies : <https://infosecwriteups.com/reverse-engineering-ctf-newbies-part-1-cbd0aa47a90d>
3. Game Hacking Academy : <https://gamehacking.academy>
4. Thèse de recherche sur le jeu DOFUS : <https://upcommons.upc.edu/server/api/core/bitstreams/d299528c-7df9-4fa8-a6ec-e1d66e08873b/content>
5. Defcon GAME HACKING VILLAGE : <https://www.gamehacking.gg/dc34>
6. Easy Game hacking challenge writeup : <https://medium.com/@simonlauridsen/the-game-tryhackme-ctf-f0cba84c9007>
