# Music Universe — Document de cadrage

Groupe 19 — Leon et Merieme, M2 Data Science, Université Lyon 1 (2026-2027).

## 1. Problématique et besoin

Comment pourrait-on permettre aux utilisateurs de Spotify de mieux comprendre l'évolution de leurs goûts musicaux au fil du temps ? On écoute parfois les mêmes artistes pendant plusieurs années, alors que d'autres correspondent plutôt à une période précise de notre vie. Les classements de Spotify donnent une idée de nos préférences, mais on aimerait pouvoir revenir sur une période librement choisie et comprendre comment elles ont changé. Notre idée est donc de représenter les écoutes dans le temps, en distinguant les artistes qu'on écoute régulièrement de ceux qu'on écoute beaucoup pendant une courte période.

## 2. Public cible et tâches

On s'adresse principalement aux utilisateurs de Spotify qui ont un historique d'écoute et souhaitent mieux comprendre leurs habitudes, sans avoir besoin de connaissances particulières en analyse de données.

On veut permettre trois tâches :

1. **Repérer les artistes qu'on écoute régulièrement.** En regardant les mois où un artiste est présent, on peut distinguer une préférence durable d'un artiste qui arrive en tête uniquement grâce à quelques grosses périodes d'écoute.
2. **Identifier les phases musicales et comparer les périodes.** On peut chercher à quel moment un artiste devient plus ou moins présent, ou comparer plusieurs mois ou années. C'est important pour comprendre l'évolution des goûts plutôt que de se limiter à un classement global.
3. **Explorer un artiste en détail.** En sélectionnant une ligne de la heatmap, on pourrait retrouver son temps d'écoute, ses mois actifs et ses morceaux les plus écoutés. Cela permet de comprendre ce qui explique une tendance observée sur la vue globale.

Ces trois tâches sont liées : on commence par observer l'ensemble, puis on se concentre sur une période ou un artiste.

## 3. Sources de données

| Source | Intérêt | Limites |
| --- | --- | --- |
| [Export des données personnelles Spotify](https://support.spotify.com/ee-en/article/understanding-your-data/) — historique étendu de préférence | Date/heure, artiste, morceau et durée d'écoute. C'est la source principale pour construire la heatmap. | Les exports sont fournis en JSON et leur contenu dépend du type d'export. Il faut vérifier la période réellement couverte et les champs disponibles. Les écoutes ne donnent pas directement une mesure de l'appréciation. |
| [Spotify Data Analysis — Jashpatil27](https://github.com/Jashpatil27/Spotify-Data-analysis) | Le dépôt contient un CSV nettoyé à partir d’un historique Spotify et constitue une piste de jeu de données de secours. | Il s’agit des écoutes d’une autre personne et non des nôtres. Il faut vérifier les colonnes, la couverture temporelle et les conditions de réutilisation avant de l’utiliser. |
| [Spotify Web API](https://developer.spotify.com/documentation/web-api) — enrichissement éventuel | Pourrait permettre d'ajouter des informations sur les morceaux ou les artistes, selon les champs et accès disponibles. | Nécessite un accès à l'API ; les métadonnées et les droits d'accès ne sont pas garantis. On ne rend pas le projet dépendant de cette source. |

Notre tableau de données initial :

![Tableau des données](https://raw.githubusercontent.com/JLFoxii/Music-Universe/main/cadrage/03-donnees/donnees.jpg)

On prévoit de partir d'un export réel, de vérifier les champs, de retirer les entrées non musicales et de convertir les durées en minutes. L'unité de départ est une écoute. Pour la heatmap, on regroupe les écoutes par artiste et par mois : chaque case représente la somme des durées écoutées. On peut aussi calculer le nombre de mois actifs, le temps total et les morceaux les plus écoutés. On fera attention à ne pas confondre une période non couverte par l'export avec un mois sans écoute.

Si on arrive à récupérer des métadonnées supplémentaires, on pourra faire un rapprochement avec les identifiants Spotify des morceaux lorsqu'ils existent dans l'export. Ce n'est pas nécessaire pour la première version. Si l'historique étendu n'est pas disponible, on commencera avec l'export standard sur la période disponible ; on pourra aussi étudier le CSV public identifié sur Grist si ses conditions de réutilisation le permettent. À défaut, un petit jeu fictif clairement indiqué permettra de développer et tester la visualisation. On ne présentera pas des données fictives comme de vraies écoutes. Les exports personnels bruts ne seront pas publiés sur le dépôt.

## 4. Travaux connexes et inspirations

On reprend les projets qui nous avaient intéressés pendant la recherche du sujet, ainsi que les références renseignées sur Grist.

### Spotify Data Visualization Project — Centrale Lyon (2021)

[Visualisation](https://theo-malka.github.io/) · [Code source](https://github.com/Julien-Verdun/SpotifyDataVisualizationProject)

Ce projet de trois étudiants propose plusieurs vues sur les écoutes Spotify, notamment un historique mensuel et une représentation des morceaux écoutés et recommandés à partir de leurs caractéristiques.

Ce qui nous intéresse, c'est le fait de combiner une vue sur le temps d'écoute et une exploration des morceaux. En revanche, la partie recommandations et les groupes de morceaux ne répondent pas directement à notre question sur la régularité des artistes. On voudrait pouvoir suivre le même artiste sur plusieurs mois sans devoir passer d'un graphique à un autre.

### Musical Wayfinder — University of Washington (2019)

[Projet](https://cse512-19s.github.io/FP-Musical-Wayfinder/) · [Visualisation](https://cse512-19s.github.io/FP-Musical-Wayfinder/example/)

La visualisation permet d'explorer une bibliothèque Spotify à travers plusieurs vues liées : morceaux, genres et période d'ajout. On peut notamment sélectionner une période et retrouver les éléments associés dans les autres vues.

On trouve le lien entre les graphiques intéressant, surtout le filtrage temporel. Une limite par rapport à notre sujet est que la date d'ajout à une bibliothèque ne correspond pas à une écoute réelle : on peut sauvegarder un morceau sans beaucoup l'écouter. On veut plutôt partir du temps réellement passé à écouter et garder une vue temporelle facilement lisible.

### Spotify Listening Dashboard

[Projet et démonstration](https://github.com/dmousouroulis/spotify-listening-dashboard)

Ce projet utilise l'historique étendu Spotify et propose plusieurs tableaux de bord Tableau sur les tendances d'écoute, les artistes, les morceaux passés et les sessions. Le dépôt présente une démonstration sur dix ans d'historique.

Son point fort est d'utiliser les événements d'écoute réels et de permettre de regarder différents aspects des habitudes. Pour notre projet, on veut éviter de multiplier les tableaux de bord : on préfère une vue principale centrée sur la régularité et l'évolution des artistes, complétée par un détail au clic.

### mystats.music — When you listen

[Démo des habitudes d'écoute](https://mystats.music/stats-preview/habits)

On avait également renseigné ce projet dans la feuille de suivi. Il montre notamment une heatmap jour × heure et des statistiques par mois. La démo utilise un historique fictif, ce qui permet de tester l'interface sans exposer de données personnelles. On retient la lecture rapide par couleur et l'idée de laisser l'utilisateur explorer ses propres données. En revanche, la vue sur les habitudes horaires ne montre pas directement si un même artiste revient régulièrement au fil des mois : c'est ce qu'on souhaite mettre au centre de notre heatmap.

## 5. Organisation du binôme

On est deux, donc on prévoit de travailler tous les deux sur les données, le design, le développement D3 et la documentation. On se répartira les premières tâches pour avancer en parallèle, puis on relira et intégrera le travail de l'autre. Le dépôt GitHub et son Wiki serviront à garder une trace de l'avancement, et Discord pour échanger et convenir des créneaux. On pourra aussi utiliser les issues GitHub pour noter les tâches restantes et les problèmes.

### Planning prévisionnel

Les séances hors cours ci-dessous sont des propositions à confirmer ensemble selon nos disponibilités ; les échéances et séances de cours indiquées sont celles du projet.

| Date | Séance / objectif | Répartition proposée |
| --- | --- | --- |
| 15/12 | Séance de retours : cadrage et choix de conception | Tous les deux : reprendre les retours du professeur, vérifier la faisabilité de l'idée 8 et préciser les tâches. |
| 16–17/12 | Séance hors cours : données et première maquette | Leon commence la préparation et la vérification des exports ; Merieme commence la maquette de la heatmap et ses interactions. Puis on échange et on relit ensemble. |
| 18/12 | Échéance peer-review | Tous les deux : examiner le cadrage du groupe attribué, discuter des points forts et des améliorations, préparer un retour commun. |
| 22–23/12 | Séance hors cours : premier prototype D3 | Leon commence la heatmap et les échelles ; Merieme commence les filtres et la fiche artiste. On teste les deux parties ensemble et chacun contribue au code. |
| 29–30/12 | Séance hors cours : intégration | Tous les deux : intégrer les données, relier les interactions et régler les problèmes de lisibilité ; revoir la conception si nécessaire. |
| 04–05/01 | Séance hors cours : vérification avant retours | Merieme commence les tests de navigation et de lecture ; Leon commence les contrôles de calcul et de données. On corrige les problèmes ensemble. |
| 06/01 | Séance de retours en cours | Tous les deux : présenter le prototype, prendre en compte les retours et définir les dernières corrections. |
| 08–12/01 | Deux séances hors cours à fixer : finition et hébergement | Tous les deux : corriger, simplifier, tester le site public, compléter la documentation et préparer la démonstration. |
| 14/01 | Répétition de la soutenance | Tous les deux : se répartir les prises de parole, tester la démonstration et respecter les six minutes de présentation. |
| 15/01 | Soutenance | Présentation commune de la visualisation dans le navigateur. |
| 16–22/01 | Corrections finales et rendu (22/01, 23h59) | Tous les deux : dernières corrections, vérification de l'hébergement, du code, du Wiki et du README final. |

## 6. Esquisses initiales

On a commencé par dix pistes : courbes d'artistes, calendrier musical, diversité, aires empilées, classement, découvertes, profils annuels, heatmap, comparaison de périodes et chronologie musicale. On a ensuite retenu **l'esquisse 8 du brainstorming : préférences durables et passagères**.

![Esquisse 8 retenue](https://raw.githubusercontent.com/JLFoxii/Music-Universe/main/cadrage/02-brainstorming/08-preferences-durables.jpg)

L'idée est de mettre les artistes en lignes et les mois en colonnes, avec une couleur plus ou moins intense selon le temps d'écoute. Une même ligne avec des cases colorées sur plusieurs mois permet de repérer une écoute régulière ; une concentration sur quelques mois peut indiquer une phase. On prévoit de pouvoir sélectionner une période ou un artiste pour aller plus loin.

On a chacun réalisé une feuille de Crazy 8s pour approfondir cette idée. La variante avec une heatmap interactive et une fiche artiste est une piste privilégiée pour la suite, à confirmer en binôme lors du raffinement.

| Leon | Merieme |
| --- | --- |
| ![Crazy 8s de Leon](https://raw.githubusercontent.com/JLFoxii/Music-Universe/main/cadrage/04-crazy-8s/leon.jpg) | ![Crazy 8s de Merieme](https://raw.githubusercontent.com/JLFoxii/Music-Universe/main/cadrage/04-crazy-8s/merieme.jpg) |

Les exemples chiffrés des esquisses sont illustratifs. On prévoit de réaliser la visualisation en HTML, CSS et D3.js, avec des données préparées en CSV ou JSON et un hébergement GitHub Pages.

Pour retrouver le détail du travail : [les questions](01-Contexte-et-questions), [les dix esquisses](02-Brainstorming), [les données](03-Donnees) et [les Crazy 8s](04-Crazy-8s).
