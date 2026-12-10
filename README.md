# K-means & CAH – Atelier 8 (EDD)

Suite de l'atelier ACP sur le jeu de données `decathlon` (FactoMineR) : segmentation des 41 décathloniens par K-Means et CAH, comparaison des quatre approches et recommandations.

| Fichier | Contenu |
|---|---|
| `Atelier8_Kmeans_CAH_Decathlon.Rmd` | Code R Markdown du travail pratique |
| `Atelier8_Kmeans_CAH_Decathlon.html` | Rapport rendu (à ouvrir dans un navigateur) |
| `Resume_cours_Kmeans_CAH.md` | Résumé du Module 14 : notions et code R à connaître |

## Reproduire

```r
install.packages(c("FactoMineR", "factoextra", "cluster", "mclust", "rmarkdown"))
rmarkdown::render("Atelier8_Kmeans_CAH_Decathlon.Rmd")
```
