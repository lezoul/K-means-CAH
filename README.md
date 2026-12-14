# K-means & CAH – Atelier 8 (EDD)

**Auteurs :** Yacine Lezoul (n° étudiant 2748526) et Mouncif Bouchachi (n° étudiant 2753259)
**Cours :** Science des données appliquées, Collège La Cité – Professeur : Nacereddine Benzebouchi

Suite de l'atelier ACP sur le jeu de données `decathlon` (FactoMineR) : segmentation des 41 décathloniens par K-Means et CAH, comparaison des quatre approches et recommandations.

| Fichier | Contenu |
|---|---|
| `Atelier8_Kmeans_CAH_Decathlon.Rmd` | Code R Markdown du travail pratique |
| `Atelier8_Kmeans_CAH_Decathlon.html` | Rapport rendu (à ouvrir dans un navigateur) |
| `Atelier8_Kmeans_CAH_Decathlon.pdf` | Même rapport au format PDF |

## Reproduire

Testé avec R 4.3.3. Les données sont incluses dans FactoMineR, aucun fichier externe n'est nécessaire.

```r
install.packages(c("FactoMineR", "factoextra", "cluster", "mclust", "rmarkdown"))
rmarkdown::render("Atelier8_Kmeans_CAH_Decathlon.Rmd")
```

Les résultats sont reproductibles grâce à `set.seed(123)`.
