---
layout: post
title: "Quand le hardware s'invite dans les CTF"
date: 2026-06-01
categories: [CTF]
tags: [entropx, ctf, hardware]
description: "L'automobile et la sécurité industrielle dans les compétitions de cybersécurité font partie d'une catégorie plus large : le hardware et les objets connectés. Peut-on réellement sécuriser parfaitement un système matériel ? La sécurité hardware est-elle une catégorie importante dans les compétitions CTF ?"
image: /assets/img/entropx/n12-couverture.jpg
entropx:
  issue: 12
  period: "juin – août 2026"
  rubrique: "L'art du CTF"
  page: 16
  url: "https://drive.google.com/file/d/11cyouZ_PO6p4a1EU6VHoU9cSQvxlManu/view"
---
Les challenges de sécurité matérielle sont de plus en plus présents dans les compétitions de cybersécurité. Ils peuvent aller d'une simple analyse de firmware, comme celui d'un ancien point d'accès, jusqu'à une analyse matérielle plus avancée nécessitant des outils de hacking spécialisés. En général, les challenges les plus communs concernent l'analyse de protocoles I2C/SPI ou radio, ce qui demande des connaissances en électronique.

De plus, l'intelligence artificielle ne peut pas toujours intervenir efficacement dans les challenges hardware les plus sophistiqués. Comme la sécurité matérielle reste parfois négligée alors qu'elle représente un besoin réel, la nécessité de proposer davantage de challenges de ce type devient de plus en plus importante.

## Hardwear.io

Parmi les conférences les plus connues dans le domaine de la sécurité matérielle, on retrouve **Hardwear.io**. Cette conférence est devenue une référence pour les chercheurs, ingénieurs, hackers et passionnés de hardware security. Contrairement aux conférences généralistes en cybersécurité, Hardwear.io se concentre principalement sur les attaques et les défenses liées aux systèmes embarqués, aux composants électroniques, aux firmwares, aux objets connectés et aux architectures matérielles.

<figure>
  <img src="/assets/img/entropx/n12-hardwear-io.jpg" alt="Public assistant à une conférence de Hardwear.io aux Pays-Bas en 2023, devant un écran affichant le logo hardwear.io" loading="lazy">
  <figcaption>Figure 1 : Édition 2023 au <a href="https://hardwear.io/past-events/netherlands-2023/#Gallery">Pays-Bas</a></figcaption>
</figure>

Dans le contexte des CTF, Hardwear.io est particulièrement intéressant, car il montre que la sécurité matérielle n'est pas seulement un sujet théorique. La prochaine édition se déroulera à Amsterdam du 16 au 20 novembre 2026. Les participants sont amenés à manipuler du matériel réel et à résoudre des challenges autour de plusieurs thématiques : RFID, radio, automobile, soudure et dessoudure, reverse engineering hardware, analyse de PCB, espionnage de communications embarquées et étude de puces utilisées dans les véhicules.

Ainsi, Hardwear.io illustre parfaitement l'importance grandissante du hardware dans les compétitions de cybersécurité. À travers ses conférences et ses challenges, l'événement rappelle qu'un système peut être vulnérable même lorsque son logiciel semble sécurisé, et que l'analyse matérielle devient une compétence essentielle pour comprendre la sécurité des systèmes modernes.

## CSAW : quand la cybersécurité rencontre le hardware

Parmi les événements les plus connus dans le monde des compétitions de cybersécurité, on retrouve **CSAW**, pour Cyber Security Awareness Week. Il s'agit d'un événement international qui regroupe plusieurs compétitions autour de différents domaines de la cybersécurité. Ce qui rend CSAW particulièrement intéressant pour ce sujet, c'est la place importante qu'il donne au hardware, aux systèmes embarqués, à la robotique et même à l'intelligence artificielle appliquée à la conception de puces.

<figure>
  <img src="/assets/img/entropx/n12-csaw.jpg" alt="Participant tapant sur un ordinateur portable relié à une carte électronique lors de CSAW'19 Europe" loading="lazy">
  <figcaption>Figure 2 : <a href="https://www.flickr.com/photos/csaw_cybersecurity/49611032887/in/album-72157713334434038">CSAW'19</a> Europe Grenoble/Valence INP ESISAR.</figcaption>
</figure>

### Embedded Security Challenge : la plus ancienne compétition hardware

L'une des compétitions les plus importantes de CSAW dans ce domaine est l'Embedded Security Challenge, aussi appelé **ESC**. Lancée pour la première fois en **2008**, cette compétition est considérée comme la plus ancienne compétition de sécurité hardware au monde. Elle a une dimension à la fois éducative et orientée recherche, avec un objectif clair : apprendre à analyser, attaquer et défendre des systèmes embarqués dans un cadre contrôlé.

Au fil des années, l'ESC a abordé plusieurs sujets très proches du monde réel. Certaines éditions se sont intéressées à l'exfiltration de données depuis des objets connectés, au hacking du firmware d'un point d'accès Wi-Fi basé sur une architecture RISC-V, ou encore à des attaques par canaux auxiliaires acoustiques sur des imprimantes 3D. Cela montre que la sécurité hardware ne se limite pas uniquement aux composants électroniques : elle touche aussi les firmwares, les interfaces physiques, les capteurs et l'environnement dans lequel le système fonctionne.

L'édition 2025 s'est concentrée sur les **attaques par canaux auxiliaires** et les **attaques par injection de fautes**. Ces techniques sont importantes, car elles permettent parfois d'extraire des informations sensibles non pas en cassant directement un algorithme cryptographique, mais en observant ou en perturbant son exécution matérielle. La plateforme utilisée, le **ChipWhisperer Nano**, permet aux participants d'expérimenter ces attaques dans un environnement sécurisé, tout en réfléchissant aussi aux moyens de protection possibles.

### Hack My Robot : la cybersécurité appliquée à la robotique

Dans le même esprit, CSAW propose aussi le challenge **Hack My Robot**, notamment dans la région MENA. Cette compétition s'intéresse à la cybersécurité des environnements de construction de plus en plus digitalisés, avec un focus particulier sur la robotique. L'idée est simple : les robots, les capteurs et les systèmes de contrôle sont de plus en plus présents dans les environnements industriels, mais leur sécurité n'est pas toujours suffisamment étudiée.

<figure>
  <img src="/assets/img/entropx/n12-hack-my-robot.jpg" alt="Robots, dont un robot quadrupède, exposés devant la bannière du Hack My Robot Challenge de CSAW MENA" loading="lazy">
  <figcaption>Figure 3 : <a href="https://sites.google.com/nyu.edu/csaw-mena-hmr">Hack My Robot</a> MENA 2024</figcaption>
</figure>

Dans ce challenge, les participants doivent réfléchir à des scénarios permettant de compromettre les données ou les opérations d'un système robotique donné. Ce n'est donc pas seulement un exercice technique classique : il faut aussi comprendre le contexte réel d'utilisation du robot, les contraintes d'un chantier, les communications entre les différents éléments et les conséquences possibles d'une attaque sur un système physique.

Ce type de compétition est très intéressant, car il relie plusieurs domaines : la sécurité des systèmes embarqués, l'OT security, la robotique et la cybersécurité industrielle. Une faille sur un robot ou un système cyber-physique ne provoque pas uniquement une fuite de données. Elle peut aussi perturber une opération, modifier un comportement ou créer un risque dans l'environnement réel. Hack My Robot montre donc que le hardware et les systèmes physiques connectés prennent une place de plus en plus importante dans les CTF modernes.

### AI Hardware Attack : l'intelligence artificielle face à la sécurité des puces

CSAW explore aussi des sujets plus récents avec le challenge **AI Hardware Attack**. Cette compétition part d'une idée très actuelle : utiliser des outils d'intelligence artificielle, comme les LLM, pour intervenir dans la conception de matériel. Les participants doivent utiliser ces outils pour insérer ou exploiter des vulnérabilités hardware et des *hardware Trojans* dans des designs open source, comme des accélérateurs cryptographiques, des processeurs ou des blocs de communication.

Ce challenge est particulièrement original, car il ne traite pas seulement de l'attaque d'un système déjà existant. Il s'intéresse aussi à la phase de conception. Autrement dit, il pose une question très importante : que se passe-t-il si l'intelligence artificielle est utilisée pour introduire des faiblesses dans une puce avant même sa fabrication ou son intégration dans un produit ? Cela ouvre un nouveau débat sur la confiance dans les outils utilisés pour concevoir le hardware.

Les challenges peuvent par exemple porter sur l'insertion d'un Trojan difficile à détecter, la modification de mécanismes de vérification pour laisser passer un module vulnérable, ou encore la modification d'un design afin de le rendre plus exposé aux attaques par canaux auxiliaires. Le point important est que les participants doivent documenter l'utilisation des outils d'IA, notamment les échanges avec les modèles utilisés. Cela donne à la compétition une dimension à la fois technique, expérimentale et réflexive.

### Un sujet aussi présent dans la recherche

Ces compétitions montrent que la sécurité hardware n'est pas seulement un sujet de CTF. C'est aussi un vrai domaine de recherche. Les attaques par canaux auxiliaires, l'injection de fautes, les Trojans matériels, la sécurité des systèmes embarqués ou encore l'utilisation de l'IA dans la conception de puces sont aujourd'hui étudiés dans plusieurs laboratoires et conférences scientifiques.

Ce lien entre compétition et recherche est justement ce qui rend CSAW intéressant. Les challenges ne sont pas là uniquement pour divertir les participants : ils permettent aussi de sensibiliser, de former et parfois même d'explorer des problèmes encore ouverts. En participant à ce type de compétition, les étudiants découvrent des attaques réalistes, comprennent les limites des protections actuelles et développent une vision plus complète de la cybersécurité, où le logiciel, le matériel et le monde physique sont fortement liés.

## Les outils ne font pas le hacker

Lorsqu'on parle de CTF, certaines compétitions permettent aux hackers éthiques et aux pentesteurs d'apporter leur propre matériel afin d'effectuer des tests sur des systèmes réels. Il peut s'agir d'objets connectés, de drones, de caméras de surveillance, de points d'accès ou d'autres équipements électroniques. Ces tests doivent évidemment être réalisés dans un environnement autorisé, par exemple dans le cadre d'une compétition, d'un programme de bug bounty ou d'une évaluation de sécurité.

En naviguant sur Internet, on peut trouver de nombreux gadgets utilisés par les professionnels de la cybersécurité pour simuler des attaques physiques ou analyser des communications. Nous allons toutefois nous intéresser uniquement à trois des outils les plus connus.

Certaines personnes pensent que posséder un HackRF One ou un Flipper Zero suffit pour devenir hacker et compromettre n'importe quel objet connecté. La réponse est non. Un outil ne remplace ni les connaissances ni la méthodologie. Avant de tester un système, il faut comprendre ce que l'on cherche à analyser, connaître son architecture, identifier les protocoles utilisés et, bien entendu, disposer d'une autorisation dans le cadre d'une évaluation de sécurité.

Le pentest hardware n'est donc pas une tâche facile. Il nécessite des connaissances dans plusieurs domaines, notamment l'électronique, les systèmes embarqués, les réseaux, les communications radio, le reverse engineering et la cryptographie. C'est aussi l'une des raisons pour lesquelles les pentesteurs spécialisés dans le hardware sont moins nombreux.

### Flipper Zero

<figure>
  <img src="/assets/img/entropx/n12-flipper-zero.jpg" alt="Le Flipper Zero, un boîtier portable blanc et orange doté d'un petit écran" loading="lazy">
  <figcaption>Figure 4 : Flipper Zero</figcaption>
</figure>

Le Flipper Zero est un outil portable conçu pour explorer et tester plusieurs technologies utilisées par les systèmes électroniques. Il peut notamment interagir avec certaines communications radio sub-GHz, des systèmes RFID et NFC, des signaux infrarouges ainsi que des interfaces matérielles. Il est surtout utile pour apprendre, identifier des protocoles et effectuer des tests sur des équipements compatibles. Il ne permet cependant pas de pirater automatiquement tous les objets connectés.

### HackRF One

<figure>
  <img src="/assets/img/entropx/n12-hackrf-one.jpg" alt="Le HackRF One de Great Scott Gadgets, un boîtier noir muni d'un connecteur d'antenne" loading="lazy">
  <figcaption>Figure 5 : HackRF One</figcaption>
</figure>

Le HackRF One est un périphérique de radio logicielle, ou SDR, capable de recevoir et de transmettre des signaux radio sur une large plage de fréquences. Il peut être utilisé pour étudier le fonctionnement de communications sans fil, observer des signaux et développer des projets de recherche en radiofréquence. Son utilisation demande une bonne compréhension du traitement du signal, des fréquences et des protocoles radio.

### USB Rubber Ducky

<figure>
  <img src="/assets/img/entropx/n12-rubber-ducky.jpg" alt="Une clé USB Rubber Ducky orange et noire ornée d'un canard, à côté du texte « Beware of the Ducky! »" loading="lazy">
  <figcaption>Figure 6 : USB Rubber Ducky</figcaption>
</figure>

L'USB Rubber Ducky ressemble à une clé USB classique, mais il est reconnu par l'ordinateur comme un clavier. Il peut exécuter rapidement une suite de frappes préprogrammées afin de tester la réaction d'un système face à une injection de commandes par périphérique USB. Il est notamment utilisé lors d'audits autorisés pour sensibiliser aux risques liés aux périphériques inconnus et vérifier les mesures de protection mises en place.

Ces trois outils peuvent être très utiles dans un laboratoire, un CTF ou une mission de pentest autorisée. Cependant, leur efficacité dépend avant tout des connaissances de la personne qui les utilise. Posséder du matériel ne suffit pas : il faut savoir observer, rechercher, comprendre et adapter sa méthode au système étudié.

## Les challenges CTF hardware sont-ils toujours physiques ?

On pourrait penser que les challenges hardware en CTF nécessitent toujours une présence sur site, avec du matériel réel à brancher, des cartes électroniques à analyser ou des systèmes physiques à attaquer directement. Pourtant, ce n'est pas toujours le cas. Certains challenges hardware peuvent très bien être proposés en ligne, à condition que les organisateurs fournissent les bons fichiers, les bons dumps ou une interface distante permettant d'interagir avec le système.

Un bon exemple est la catégorie **Hardware** du **HTB Cyber Apocalypse CTF 2024**, une compétition organisée entièrement en ligne. Dans cette édition, les participants ont pu résoudre plusieurs challenges liés au hardware sans être physiquement présents devant le matériel. Cela montre que la sécurité matérielle peut aussi être abordée à distance, notamment à travers l'analyse de firmwares, de systèmes de fichiers, de services exposés ou de composants simulés.

Par exemple, dans le challenge **Maze**, les participants recevaient une archive contenant ce qui ressemblait au système de fichiers d'une imprimante. L'objectif était d'explorer cette arborescence, de comprendre l'organisation des dossiers et d'identifier les fichiers intéressants. Ce type de challenge montre qu'un périphérique banal, comme une imprimante, peut contenir des informations sensibles, notamment dans des dossiers liés aux tâches enregistrées, à l'interface web ou aux fichiers internes du système.

Le challenge **BunnyPass**, quant à lui, était orienté vers l'exploitation d'un service utilisé dans un environnement de production fictif. Les participants devaient analyser une instance RabbitMQ exposée et comprendre comment une mauvaise configuration ou l'utilisation d'identifiants par défaut pouvait permettre d'accéder à des messages sensibles. Même si ce challenge ne nécessite pas de manipuler une carte électronique, il reste lié à un scénario hardware/industriel, car il s'inscrit dans le contexte d'une usine produisant des équipements, des capteurs et des composants.

Un autre exemple intéressant est le challenge **Rids**. Le scénario présentait une mémoire flash trouvée dans un verrou RFID, avec une puce de type **W25Q128**. Même si le participant ne manipulait pas directement la puce, il devait comprendre son fonctionnement, notamment le rôle de la mémoire SPI, des commandes JEDEC et des instructions permettant de lire les données. Ce challenge montre bien qu'avant d'utiliser un outil, il faut d'abord comprendre l'architecture du composant, sa documentation et sa manière de communiquer.

C'est un point très important dans les challenges hardware : l'outil ne fait pas tout. Avant d'utiliser un analyseur logique, un lecteur SPI, un fer à souder ou même un simple script Python, il faut d'abord passer par une phase de reconnaissance. Il faut identifier le composant, chercher ses caractéristiques, lire sa documentation technique, comprendre les protocoles utilisés et analyser le circuit ou le firmware disponible. Cette étape demande de la patience et de la méthode.

Les challenges hardware peuvent donc prendre plusieurs formes. Certains sont proches du reverse engineering, lorsqu'il faut analyser un firmware ou un système de fichiers extrait d'un appareil. D'autres ressemblent davantage à de l'OSINT technique, lorsqu'il faut rechercher la documentation d'une puce, comprendre une référence inscrite sur un composant ou retrouver le fonctionnement d'un protocole. Il existe aussi des challenges plus pratiques, où il faut interagir avec un vrai circuit, capturer des signaux, souder, dessouder ou injecter des fautes.

Cependant, la création de challenges hardware avancés nécessite souvent du matériel du côté des organisateurs. Pour proposer un challenge réaliste, il faut parfois préparer un circuit, effectuer des captures, configurer une plateforme distante ou fournir des dumps issus d'un vrai composant. C'est pour cela que les compétitions sur site restent très importantes dans ce domaine. Elles permettent aux participants de manipuler directement le matériel et d'apprendre des gestes qu'on ne peut pas toujours reproduire en ligne.

Personnellement, mes premiers challenges hardware se sont faits sur des simulateurs, avant de passer progressivement à des challenges avec du vrai matériel. Cette progression est assez naturelle : les simulateurs permettent de comprendre les bases sans avoir besoin d'équipement coûteux, tandis que le matériel réel permet ensuite de découvrir les contraintes physiques, les erreurs de manipulation, les signaux parasites et les limites des outils.

Finalement, les challenges CTF hardware ne sont pas toujours physiques, mais ils gardent toujours un lien fort avec le monde matériel. Même lorsqu'ils sont proposés en ligne, ils obligent les participants à réfléchir comme s'ils avaient un vrai composant devant eux : comprendre l'architecture, analyser les échanges, lire la documentation et chercher le point faible du système. C'est justement ce mélange entre théorie, recherche et pratique qui rend cette catégorie aussi intéressante.

## Sources (et pour aller plus loin)

1. Hardwear.io : <https://hardwear.io/nl-2026/>
2. CSAW AI Hardware Attack Competition : <https://www.csaw.io/ai-hardware-attack-challenge>
3. ESC : <https://www.csaw.io/esc>
4. HackMyRobot : <https://www.csaw.io/hack-my-robot>
5. HTB CyberApocalypse Writeup : <https://medium.com/@beso1/htb-hardware-ctf-access-writeup-dec643f9d767>
6. The Hardware Hacking Handbook : <https://github.com/Rishabh-creator601/Books/blob/master/ethical_hacking_/The%20Hardware%20Hacking%20Handbook.pdf>
7. Ham Radio for Dummies : <https://www.n5dux.com/ham/files/pdf/Ham%20Radio%20for%20Dummies.pdf>
8. DIGISPARK ;) : <https://github.com/MTK911/Attiny85>
