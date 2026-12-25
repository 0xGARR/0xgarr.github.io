---
layout: post
title: "Un mois sous haute tension pour la cybersécurité"
date: 2026-11-01
categories: [Actu Cyber]
tags: [entropx, veille]
description: "L'intelligence artificielle occupe une place grandissante dans le paysage cyber et la sécurité prouvée prend tout son sens : plusieurs événements récents rappellent qu'entre les propriétés théoriquement attendues d'un système et son comportement réel, l'écart peut être considérable."
image: /assets/img/entropx/n14-couverture.jpg
entropx:
  issue: 14
  period: "novembre – décembre 2026"
  rubrique: "Actu Cyber"
  page: 9
  url: "https://drive.google.com/file/d/1-KTksMjHyHGhHMLu5Lno8pCXIGQb0BBO/view"
---
## PHP2Shell

Le 21 octobre 2026, deux vulnérabilités critiques affectant PHP ont été rendues publiques sous le nom de PHP2Shell : CVE-2026-109618 et CVE-2026-109619. Toutes deux affichent un score CVSS 4.0 de 9,2 et permettent, dans les conditions d'exploitation concernées, une exécution de code à distance sans authentification. D'ailleurs, depuis cet événement, on voit apparaître de plus en plus de noms en « 2Shell » dans les articles et les actualités cyber. Serait-ce la nouvelle tendance du moment ?

Mais derrière ce nom qui fait parler, la situation est bien moins amusante. Selon les équipes de renseignement sur les menaces d'Amazon, les premières tentatives d'exploitation auraient commencé dès le 17 octobre, soit plusieurs jours avant la publication officielle des vulnérabilités. Autrement dit, certains attaquants étaient déjà à l'œuvre alors que le reste du monde ne savait même pas encore ce qui se préparait. De quoi provoquer une certaine panique dans les équipes de sécurité, contraintes de réagir dans l'urgence face à une menace qu'elles n'avaient pas encore eu le temps d'analyser.

La première vulnérabilité repose sur un problème lié à une situation d'épuisement de mémoire (out-of-memory), tandis que la seconde exploite un mécanisme de type use-after-free, permettant d'utiliser une zone mémoire après sa libération. Le danger ne se limite cependant pas aux serveurs hébergeant directement des applications PHP. Plusieurs produits de sécurité et équipements réseau reposent également sur des composants utilisant ce langage. Des interfaces exposées sur Internet, notamment celles de certains pare-feu, ont ainsi été concernées.

Début novembre, des tentatives d'exploitation actives ont continué d'être signalées, avec des attaques combinant PHP2Shell et d'autres vulnérabilités d'élévation de privilèges afin d'obtenir un accès plus étendu aux systèmes compromis.

Cette affaire illustre une réalité souvent sous-estimée : la sécurité d'une infrastructure ne dépend pas uniquement de la robustesse de ses applications, mais également de celle de tous les composants logiciels qui les font fonctionner. Un système peut disposer de mécanismes de défense avancés et rester exposé à cause d'une vulnérabilité dans une dépendance qu'il utilise indirectement.

Et le plus inquiétant dans tout cela ? Nous sommes à une époque où l'intelligence artificielle accélère aussi bien la recherche de vulnérabilités que les capacités d'exploitation. Les équipes de sécurité doivent désormais composer avec une fenêtre de réaction toujours plus courte. PHP2Shell n'est peut-être qu'un aperçu de ce qui nous attend.

## eMudhra : quand la confiance cryptographique vacille

Autre événement marquant : l'incident touchant eMudhra, une entreprise spécialisée dans les services d'identité numérique et les certificats électroniques. Et cette fois, ce n'est pas une vulnérabilité classique dans une application web ou un serveur qui est en cause, mais quelque chose de beaucoup plus fondamental : la confiance sur laquelle repose une partie du Web.

Le 17 octobre, un chercheur indépendant connu sous le nom de Wayne a signalé une faiblesse cryptographique affectant huit autorités de certification intermédiaires (CA) d'eMudhra. Le problème provenait de clés privées générées avec une quantité insuffisante d'aléa, autrement dit une entropie beaucoup trop faible.

Pour comprendre la gravité de la situation, il faut rappeler rapidement comment fonctionne cette chaîne de confiance. Lorsqu'on visite un site en HTTPS, le navigateur vérifie notamment son certificat TLS, qui permet de confirmer l'identité du serveur et d'établir une connexion chiffrée. Ce certificat est signé par une autorité de certification, elle-même rattachée à une autorité racine déjà reconnue comme fiable par le navigateur. C'est ce mécanisme qui permet, en principe, de faire confiance à un site sans avoir à vérifier manuellement son identité.

Or, dans le cas d'eMudhra, les clés privées de huit autorités intermédiaires étaient particulièrement faibles. Plus surprenant encore, les analyses publiées par Cloudflare ont révélé que les nombres utilisés pour ces clés étaient de simples valeurs comme 4, 56, 66, 115, 155, 156, 230 et 237. Pour des clés reposant sur ECDSA avec une courbe P-384, dont les secrets doivent être extrêmement difficiles à deviner, on est très loin du niveau d'imprévisibilité attendu !

Techniquement, le problème remonte à une cérémonie de génération de clés organisée en avril 2025. Selon les explications d'eMudhra, une erreur dans un script a provoqué une mauvaise opération de *key wrapping / unwrapping*, générant un second ensemble de clés faibles en parallèle des clés initiales. Et le plus étonnant, c'est que cette opération avait été réalisée sur des HSM certifiés FIPS 140-2 niveau 3. Autrement dit, le problème ne venait pas de l'absence de matériel cryptographique sécurisé, mais bien d'une erreur dans la procédure utilisée.

Les conséquences potentielles étaient particulièrement importantes. En retrouvant les clés privées, un attaquant pouvait théoriquement se faire passer pour n'importe quel site Internet en générant de faux certificats TLS signés par les autorités concernées. Cela aurait pu faciliter des attaques de type MITM, permettant notamment d'intercepter ou de manipuler des communications pourtant protégées par HTTPS.

Mais ce qui semble particulièrement intéressant dans cette affaire, c'est que les clés avaient été générées en 2025, intégrées aux chaînes de confiance des navigateurs, puis avaient même passé deux cycles d'audit indépendants avant que le problème ne soit découvert. Comment une erreur aussi fondamentale a-t-elle pu passer autant de contrôles ?

C'est finalement tout le paradoxe de la sécurité : on peut utiliser des algorithmes cryptographiques réputés solides, du matériel certifié et des procédures d'audit, mais une simple erreur d'implémentation peut suffire à fragiliser toute une chaîne de confiance. Et dans un écosystème où des milliards de connexions reposent quotidiennement sur TLS, ce genre d'erreur rappelle que la sécurité ne se décrète pas. Elle se vérifie, jusque dans les détails les plus insignifiants.

## Google DeepMind

À l'opposé de ces incidents, une annonce de Google DeepMind publiée le 10 novembre 2026 apporte une illustration particulièrement intéressante du thème de cette édition.

Les chercheurs ont présenté AlphaProof Code, un framework reposant sur plusieurs agents d'intelligence artificielle capables de contribuer à la spécification et à la vérification formelle de logiciels.

Leur expérimentation a porté sur libsignal, l'implémentation de référence du protocole de messagerie Signal. L'objectif était de vérifier certaines propriétés de sécurité directement au niveau du code machine, et non uniquement au niveau théorique du protocole.

Le système a notamment travaillé sur les mécanismes PQXDH et Triple Ratchet, associés à des garanties telles que la confidentialité persistante (forward secrecy), l'authentification et la sécurité après compromission (post-compromise security).

Pour cela, les agents ont généré environ 6,5 millions de lignes de preuves formelles vérifiées à l'aide de Lean, un assistant de preuve dont le noyau contrôle mathématiquement la validité des démonstrations.

Cette avancée est importante : elle montre comment l'IA peut contribuer à rendre la vérification formelle de logiciels complexes plus accessible. Il ne s'agit pas pour autant de déclarer Signal invulnérable, mais de démontrer certaines propriétés précises de son implémentation, dans un cadre défini.

L'IA ne sert donc plus uniquement à rechercher les failles : elle peut également participer à la démonstration de propriétés de sécurité.

## Artex AI

Mais les progrès de l'intelligence artificielle ne profitent pas uniquement aux défenseurs.

En novembre, plusieurs chercheurs ont révélé l'exposition sur Internet de centaines d'instances d'ARTEX, un framework open source de tests d'intrusion autonomes basé sur des agents d'intelligence artificielle.

Conçu pour automatiser différentes étapes d'une opération offensive, de la reconnaissance à l'exploitation et potentiellement à l'exfiltration de données, ARTEX a été associé à plusieurs campagnes malveillantes.

Le 6 novembre, des chercheurs de Censys ont notamment identifié plus de 800 instances accessibles depuis Internet sans authentification. Le 15 novembre, le FBI a également publié une alerte concernant l'utilisation de cet outil par différents acteurs malveillants. Selon cette alerte, certaines opérations auraient permis de passer du ciblage initial à l'obtention de privilèges élevés en moins de trois heures.

Ce qui rend cette évolution préoccupante n'est pas uniquement la sophistication de l'outil, mais la réduction du niveau d'expertise nécessaire pour mener des opérations complexes à grande échelle.

La question de la sécurité prouvée se pose alors sous un autre angle : comment démontrer la résilience d'un système face à des attaques de plus en plus rapides, automatisées et capables d'enchaîner plusieurs techniques sans intervention humaine constante ?

## Microsoft : une panne mondiale qui rappelle notre dépendance au cloud

Le 12 novembre, Microsoft a également été confronté à une panne mondiale affectant notamment Outlook, Exchange Online, Teams, Copilot et plusieurs autres services Microsoft 365.

La perturbation a duré plus de 24 heures et a affecté des organisations dans de nombreux secteurs, des entreprises aux établissements de santé, en passant par les administrations.

Dans son premier rapport publié le 16 novembre, Microsoft a identifié plusieurs facteurs ayant contribué à l'incident : un défaut logiciel présent depuis plusieurs mois, des problèmes de connectivité interne et une capacité insuffisante de certains serveurs face à la situation.

L'entreprise n'a pas attribué cette panne à une cyberattaque.

Cet incident rappelle néanmoins une dimension essentielle de la sécurité : la disponibilité. Un service peut respecter ses exigences de confidentialité et d'intégrité tout en devenant inutilisable à la suite d'une défaillance technique.

Plus inquiétant encore, les cybercriminels ont rapidement exploité le contexte de cette panne. Dès le 13 novembre, Microsoft Threat Intelligence a observé une campagne de phishing utilisant de fausses notifications de maintenance Microsoft 365 pour inciter les utilisateurs à cliquer sur des liens malveillants.

La panne n'était donc pas une attaque, mais elle est devenue un prétexte exploité par des attaquants. Un exemple supplémentaire de la manière dont les événements techniques peuvent rapidement se transformer en opportunités pour les cybercriminels.

## Java4Shell : à peine le temps de souffler

Et comme si ce mois n'avait pas déjà été suffisamment chargé, une nouvelle vulnérabilité vient attirer l'attention des équipes de sécurité au moment même où ces lignes sont écrites.

Le 17 novembre, des informations concernant une vulnérabilité critique affectant OpenJDK 17 ont commencé à circuler sous le nom de Java4Shell, associée à l'identifiant CVE-2026-114938. Les premières informations évoquent une vulnérabilité de corruption mémoire pouvant conduire à une exécution de code à distance sans authentification, avec un score annoncé de 9,2 en CVSS 4.0. [Le score CVSS (Common Vulnerability Scoring System) est une note standardisée de 0 à 10 qui mesure la gravité d'une vulnérabilité informatique (10 correspondant à la criticité maximale). Géré par l'organisation FIRST, il permet aux équipes de cybersécurité d'évaluer et de prioriser la correction des failles]

Les détails techniques restent toutefois préliminaires et doivent encore être confirmés par les avis officiels. Cette découverte intervient alors qu'Oracle publie justement son cycle de correctifs de novembre, comprenant onze correctifs de sécurité pour Java SE.

Au moment de la rédaction de cet article, une nouvelle alerte vient donc déjà s'ajouter à la liste. Et c'est peut-être là le meilleur résumé de ces dernières semaines : dans un domaine où les menaces, les technologies et les capacités offensives évoluent constamment, la sécurité ne peut pas être considérée comme un état définitivement acquis.

## Sources (et pour aller plus loin)

1. Amazon Threat Intelligence PHP2Shell : <https://aws.amazon.com/blogs/security/amazon-threat-intelligence-identifies-php2shell-exploitation-prior-to-public-disclosure-in-madpot/>
2. Analyse de PHP2Shell : <https://securitylabs.datadoghq.com/articles/php2shell-critical-vulnerabilities-in-php/>
3. Cloudflare eMudhra certificates : <https://blog.cloudflare.com/emudhra-certificate-compromise/>
4. Cloudflare suivi du patch : <https://blog.cloudflare.com/emudhra-patching/>
5. Google DeepMind : <https://deepmind.google/blog/introducing-alphaproof-code/>
6. Google DeepMind 2 : <https://deepmind.google/documents/36/Formal_Verification_of_Signal_4.pdf>
7. FBI Alerte concernant l'utilisation malveillante d'ARTEX : <https://www.ic3.gov/CSA/2026/261113.pdf>
8. Censys Analyse des instances ARTEX exposées sur Internet : <https://dev.to/gabrielanhaia/censys-found-1465-exposed-artex-ai-attack-consoles-a-page-title-gave-them-away-l9p>
9. Microsoft : <https://www.microsoft.com/en-us/security/blog/2026/11/16/high-volume-phishing-campaign-uses-microsoft-365-outage-lures-target-multiple-industry-sectors-2/>
10. Microsoft incident : <https://www.it-connect.fr/panne-microsoft-365-rapport-post-incident-bug-windows/>
11. Red Hat – CVE-2026-114938 : <https://access.redhat.com/security/vulnerabilities/RHSB-2026-018>
12. OpenJDK : <https://openjdk.org/groups/vulnerability/advisories/2026-11-17>
13. CERT-EU : <https://www.cert.europa.eu/publications/security-advisories/2026-021/>
