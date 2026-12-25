---
layout: post
title: "Car hacking"
date: 2026-02-01
categories: [CTF]
tags: [entropx, ctf, ot]
description: "Comment l'univers des CTF s'est progressivement ouvert aux domaines de l'informatique industrielle et de la sécurité automobile, et comment ces défis contribuent à former la prochaine génération d'experts en cybersécurité."
image: /assets/img/entropx/n10-couverture.jpg
entropx:
  issue: 10
  period: "février – mars 2026"
  rubrique: "L'art du CTF"
  page: 18
  url: "https://drive.google.com/file/d/1opkdIv-hf4kyro_ZqTp1Ct7Se-0yTtqV/view"
---
La plupart des enthousiastes de la cybersécurité pensent que les CTF sont seulement des challenges sans relation avec le monde réel ni avec les tâches quotidiennes d'un professionnel. Or, les CTF sont conçus pour préparer les participants à des situations réelles, comme la simulation d'un test d'intrusion (pentest) ou la détection et l'arrêt d'une attaque en se basant sur des CVE (*Common Vulnerabilities and Exposures*) ou des vulnérabilités récemment découvertes.

Existe-t-il des CTF qui abordent le car hacking ? La réponse est oui. Le plus connu est le Car Hacking Village CTF, organisé lors de DEF CON, la référence mondiale des conférences en cybersécurité.

## Le Car Hacking Village CTF

Ce CTF a pour objectif de donner aux participants une expérience réaliste du hacking automobile, en leur permettant d'interagir directement avec des technologies utilisées dans de véritables véhicules.

On le distingue des CTF classiques par l'utilisation de matériel réel ou simulé reproduisant l'architecture d'une voiture moderne. Par exemple, certaines épreuves utilisent des cartes électroniques spécialement conçues pour simuler un environnement automobile complet, incluant plusieurs réseaux CAN, des ECU et des composants embarqués.

<figure>
  <img src="/assets/img/entropx/n10-car-hacking-village.jpg" alt="Installation d'une Ford Focus au Car Hacking Village de DEF CON" loading="lazy">
  <figcaption>Figure 1 : Setup Ford Focus [4]</figcaption>
</figure>

Les challenges proposés couvrent plusieurs domaines essentiels de la sécurité automobile, notamment :

- le reverse engineering de firmware automobile ;
- l'analyse et l'exploitation du bus CAN, qui permet la communication entre les ECU ;
- l'exploitation de vulnérabilités logicielles embarquées (stack overflow, heap exploitation, etc.) ;
- la cryptographie appliquée aux systèmes embarqués ;
- l'analyse de protocoles radio et télémétriques ;
- et l'interaction directe avec des véhicules ou des simulateurs automobiles.

Dans certains challenges, les participants doivent analyser un firmware réel, extraire des informations sensibles, modifier des messages CAN ou exploiter une vulnérabilité pour contrôler une fonction simulée du véhicule, comme le démarrage du moteur ou l'affichage du tableau de bord. Des simulateurs appelés **CloudCar** ou des plateformes embarquées permettent de reproduire le comportement réel d'une voiture afin de tester des attaques dans un environnement sécurisé.

Le Car Hacking Village propose également des challenges sur des badges électroniques contenant plusieurs réseaux CAN et des microcontrôleurs, permettant aux participants de pratiquer le hacking embarqué sur du matériel concret.

L'objectif principal de ce CTF est de former et sensibiliser les chercheurs en cybersécurité aux vulnérabilités des véhicules modernes. Avec l'augmentation du nombre d'ECU et la connectivité croissante des véhicules, la cybersécurité automobile est devenue un enjeu critique. C'est une opportunité pour les participants d'acquérir des compétences directement applicables dans le domaine professionnel, notamment pour les tests d'intrusion automobile, la recherche de vulnérabilités ou la protection des systèmes embarqués.

Ainsi, le Car Hacking Village CTF représente un excellent exemple de CTF fortement connecté au monde réel, où les compétences acquises sont directement transférables à des scénarios réels de cybersécurité automobile.

Un autre exemple marquant qui démontre le lien direct entre les CTF et le monde réel est le célèbre concours Pwn2Own. Contrairement aux CTF classiques, Pwn2Own est une compétition de hacking où les participants doivent exploiter des vulnérabilités zero-day sur des systèmes réels, devant un public et des experts en cybersécurité.

## Pwn2Own

Organisé notamment lors de la conférence CanSecWest, Pwn2Own met en compétition les meilleurs chercheurs en sécurité du monde. L'objectif est simple : compromettre un système cible en utilisant une vulnérabilité inconnue du constructeur. Si l'attaque réussit, le participant gagne une récompense financière importante, et la vulnérabilité est ensuite corrigée par le constructeur.

L'une des catégories les plus impressionnantes de Pwn2Own concerne le hacking automobile, notamment les véhicules de la marque Tesla. Ces véhicules sont des cibles privilégiées en raison de leur forte dépendance aux logiciels, à la connectivité et aux systèmes embarqués complexes.

Lors de certaines éditions, les participants ont réussi à exploiter des vulnérabilités critiques permettant de compromettre des composants sensibles du véhicule. Par exemple, des chercheurs ont réussi à obtenir une exécution de code à distance sur le système embarqué de la Tesla, ce qui constitue une étape clé dans une chaîne d'attaque plus large.

Tesla participe régulièrement à cette compétition en fournissant ses véhicules comme cibles, notamment la Tesla Model 3. Lors de plusieurs éditions, des chercheurs ont réussi à compromettre des composants critiques du véhicule, en particulier le système d'infodivertissement et les unités de contrôle embarquées (ECU).

<figure>
  <img src="/assets/img/entropx/n10-pwn2own.jpg" alt="Des chercheurs devant une Tesla Model 3 lors de Pwn2Own" loading="lazy">
  <figcaption>Figure 2 : 15e édition de Pwn2Own [5] (capture de la vidéo)</figcaption>
</figure>

Pwn2Own démontre ainsi une réalité essentielle : les compétences développées dans les CTF ne sont pas théoriques. Elles sont exactement les mêmes que celles utilisées par les chercheurs en sécurité pour auditer et protéger des systèmes réels, y compris des véhicules connectés. Dans un monde où les voitures sont devenues de véritables systèmes informatiques sur roues, ces compétitions jouent un rôle clé dans l'amélioration de leur sécurité.

## StealthCup OT

Une déclinaison particulièrement intéressante de cette compétition est le StealthCup OT, organisé par l'AIT Austrian Institute of Technology. Contrairement aux CTF classiques centrés sur les systèmes informatiques traditionnels, le StealthCup OT se concentre sur la sécurité des environnements industriels, aussi appelés OT (*Operational Technology*).

Les systèmes OT sont utilisés pour contrôler des infrastructures critiques telles que :

- les systèmes de transport ferroviaire ;
- les usines industrielles ;
- les systèmes de production automatisés ;
- les infrastructures énergétiques ;
- les réseaux électriques.

Ces systèmes reposent sur des automates industriels (PLC), des capteurs et des protocoles spécifiques comme Modbus, OPC UA ou CAN. Contrairement aux systèmes IT classiques, ils sont souvent conçus pour la disponibilité et la fiabilité, et non pour la sécurité, ce qui en fait des cibles sensibles.

Dans le StealthCup OT, les participants doivent compromettre une infrastructure industrielle simulée, tout en évitant d'être détectés par des systèmes de surveillance. Le scénario reproduit un environnement réaliste, avec des automates industriels simulés, des réseaux industriels segmentés, des systèmes de supervision (SCADA) et des solutions de détection d'intrusion industrielles.

<figure>
  <img src="/assets/img/entropx/n10-stealthcup.png" alt="Architecture de l'infrastructure du StealthCup OT 2025, du réseau d'entreprise jusqu'aux équipements de terrain" loading="lazy">
  <figcaption>Figure 3 : Infrastructure de l'édition 2025</figcaption>
</figure>

Ce type de CTF met en avant une réalité critique de la cybersécurité industrielle : dans une attaque réelle, l'objectif n'est pas seulement de compromettre un système, mais de rester furtif afin de maintenir un accès persistant. Ce scénario reflète fidèlement les attaques modernes contre les infrastructures critiques, où les attaquants peuvent rester présents pendant des semaines ou des mois sans être détectés.

Le StealthCup OT représente ainsi une évolution majeure des CTF, en rapprochant encore davantage les challenges des conditions réelles rencontrées dans la protection des infrastructures industrielles et des systèmes embarqués. Il permet aux participants de développer des compétences essentielles pour les domaines du pentest industriel, du red teaming et de la protection des systèmes critiques.

En conclusion, le monde des CTF va bien au-delà des challenges « classiques » sur des binaires ou des sites web. Il existe aujourd'hui de nombreuses compétitions spécialisées, qu'il s'agisse du Car Hacking Village pour la cybersécurité automobile, du StealthCup OT pour les environnements industriels et OT, ou encore de CTF orientés IoT et systèmes embarqués. Ces compétitions reproduisent des scénarios réalistes et permettent aux participants de développer des compétences directement applicables dans le monde professionnel.

Pour ceux qui souhaitent débuter dans ces domaines, il est essentiel de comprendre les protocoles spécifiques à chaque environnement : CAN bus et ECU pour l'automobile, Modbus ou OPC UA pour l'OT, et MQTT ou CoAP pour l'IoT. Une bonne connaissance des architectures matérielles et des systèmes embarqués est également indispensable. En maîtrisant ces bases, les débutants peuvent progressivement participer à des challenges plus avancés et explorer les multiples facettes de la cybersécurité spécialisée.

## Sources (et pour aller plus loin)

1. Car Hacking Village : <https://www.carhackingvillage.com/>
2. DEF CON Forums, DEF CON 29 : <https://forum.defcon.org/node/236495>
3. Call for Challenges 2026 : <https://www.carhackingvillage.com/cfc>
4. Welcome Thrillhouse, retour sur le CTF du Car Hacking Village de DEF CON 27 : <https://blog.welcomethrill.house/2019/08/def-con-27-our-car-hacking-ctf.html>
5. Pwn2Own, exploit Tesla : <https://x.com/thezdi/status/1527440926867501056>
6. Pwn2Own, Zero Day Initiative : <https://www.trendmicro.com/en_us/zero-day-initiative/pwn2own.html>
7. S4x15 ICS Competition (pour aller plus loin) : <https://web.archive.org/web/20150922052958/http://www.digitalbond.com/s4/s4x15-week/s4x15-ics-village/>
8. StealthCup OT : <https://stealth.ait.ac.at>
9. Dépôt officiel du StealthCup : <https://github.com/ait-cs-IaaS/StealthCup2025/>
