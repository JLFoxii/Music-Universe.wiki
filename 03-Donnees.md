# 3. Esquisse des données

On a séparé les données en trois catégories : celles qu'on peut récupérer, celles qu'on aimerait avoir et celles qu'on peut calculer ou simuler.

| Données accessibles via l'export Spotify | Données souhaitées | Données calculables ou simulables |
| --- | --- | --- |
| Nom du morceau | Genre musical | Temps d'écoute total |
| Nom de l'artiste | Date de sortie | Nombre d'écoutes |
| Date d'écoute | Popularité du morceau | Classement des artistes |
| Heure d'écoute | Pays de l'artiste | Diversité musicale |
| Durée d'écoute | Pochette de l'album | Régularité d'écoute |
| Nom de l'album (selon l'export) | | Nouveaux artistes |
| Historique des écoutes | | Historique fictif pour les tests |

![Notre tableau manuscrit](https://raw.githubusercontent.com/JLFoxii/Music-Universe/main/cadrage/03-donnees/donnees.jpg)

## Pour l'idée 8

On a surtout besoin de la date, de l'artiste et de la durée d'écoute. À partir de ces trois informations, on peut regrouper les écoutes par artiste et par mois, calculer le temps d'écoute et le nombre de mois actifs.

Le nom du morceau permet aussi d'afficher les morceaux les plus écoutés dans une fiche artiste.

On prévoit de récupérer un historique suffisamment complet et de le convertir si nécessaire en CSV. Les champs exacts restent à vérifier à partir des exports réels. En attendant, on peut utiliser des données fictives pour tester la visualisation.

Pour éviter de publier des informations personnelles, on ne mettra pas les exports bruts sur le dépôt public.

---

[Retour au sommaire](Home)
