# Résumé – Module 14 : K-means & CAH (EDD)

## 1. Le clustering en bref

- **Apprentissage non supervisé** : pas d'étiquette, l'algorithme découvre lui-même des groupes (clusters).
- Objectif : **cohésion** (points d'un même groupe proches) et **séparation** (groupes éloignés).
  « Mettre ensemble ce qui se ressemble, séparer ce qui diffère. »
- 4 familles d'algorithmes :

| Famille | Exemples | Idée |
|---|---|---|
| Partitionnement | K-means, K-medoids (PAM) | K groupes disjoints ; PAM utilise des points réels (medoids), plus robuste aux outliers |
| Hiérarchique | CAH (ascendante), CDH (descendante) | Arbre de partitions emboîtées (dendrogramme) |
| Densité | DBSCAN, HDBSCAN | Zones denses, formes arbitraires, détecte les outliers |
| Modèle | GMM (algorithme EM), SOM | Mélange de lois (gaussiennes), réseaux de neurones |

## 2. K-means

**Objectif** : minimiser l'inertie intra-classe **WCSS** (Within-Cluster Sum of Squares) = somme des distances au carré entre chaque point et le centroïde de son groupe.

**Algorithme**
1. Choisir **K** (fixé à l'avance).
2. Initialiser K centroïdes au hasard.
3. Affecter chaque point au centroïde le plus proche : `i* = argmin d(x, cᵢ)`, distance euclidienne `d(x,c) = √Σ(xⱼ − cⱼ)²`.
4. Recalculer chaque centroïde = **moyenne** des points du groupe.
5. Répéter 3–4 jusqu'à stabilité des centroïdes / affectations, ou nombre max d'itérations.

**À retenir**
- Rapide, simple, scalable.
- **Sensible à l'initialisation** : résultat et nombre d'itérations dépendent des centres de départ ; risque de **minimum local** → `nstart` (plusieurs départs) et `set.seed()` (reproductibilité).
- Ne trouve que des groupes **sphériques/convexes**, sensible aux échelles → **standardiser** avec `scale()`.

**Exercice type (cours)** : 6 points, centres initiaux (1,1) et (2,3). On calcule la matrice des distances, on affecte, on recalcule les centres (moyennes), on recommence. On s'arrête quand les groupes ne changent plus (ici à l'itération i+2 : A = {P1,P2,P3,P5}, B = {P4,P6}).

**Variantes**

| Variante | Problème résolu | R |
|---|---|---|
| K-means++ | Mauvaise initialisation | `ClusterR::KMeans_rcpp(data, clusters = k, initializer = "kmeans++")` |
| MiniBatch K-means | Big data | `ClusterR::MiniBatchKmeans(data, clusters = k, batch_size = 1024)` |
| Fuzzy C-means | Appartenance floue (degré 0–1) | `e1071::cmeans(data, centers = 2, m = 2)` ou `cluster::fanny()` |
| Kernel K-means | Groupes non linéaires (anneaux, croissants) | `kernlab::kkmeans(data, centers = 3, kernel = "rbfdot")` |

**Code R essentiel**
```r
X_scaled <- scale(iris[, 1:4])            # standardiser
set.seed(42)
km <- kmeans(X_scaled, centers = 3, nstart = 10)
km$cluster        # affectation de chaque individu
km$centers        # centroïdes (à interpréter = profilage)
km$size           # effectifs
km$tot.withinss   # inertie intra (WCSS)
km$betweenss / km$totss   # part d'inertie expliquée
```

**Visualiser après ACP**
```r
pca <- prcomp(X_scaled)
plot(pca$x[, 1:2], col = km$cluster, pch = 19)
centres <- predict(pca, newdata = km$centers)[, 1:2]
points(centres, pch = 4, cex = 2, lwd = 3)
```

**Profilage** : comparer les moyennes (`km$centers` ou `aggregate(df, list(km$cluster), mean)`) pour donner un **nom métier** à chaque groupe (ex. Iris : petits pétales → Setosa).

## 3. Choisir K

**Méthode du coude (Elbow)** : tracer WCSS en fonction de K ; K optimal = là où la baisse ralentit.
```r
wcss <- sapply(1:10, function(k) kmeans(X_scaled, k, nstart = 10)$tot.withinss)
plot(1:10, wcss, type = "b")
```

**Silhouette** : pour chaque point, `s(i) = (b(i) − a(i)) / max(a(i), b(i))`
- `a(i)` = distance moyenne aux points de **son** groupe (cohésion)
- `b(i)` = distance moyenne aux points du **groupe voisin le plus proche** (séparation)
- ≈ 1 : bien classé ; ≈ 0 : à la frontière ; < 0 : probablement mal classé.
- On choisit le K qui **maximise la silhouette moyenne** (non définie pour K = 1).
```r
library(cluster)
sil <- silhouette(km$cluster, dist(X_scaled))
mean(sil[, 3])                     # silhouette moyenne (3e colonne)
library(factoextra)
fviz_nbclust(X_scaled, kmeans, method = "silhouette")   # aussi "wss", "gap_stat"
k_best <- k_range[which.max(scores)]                    # R indexe à partir de 1
```

## 4. CAH – Classification Ascendante Hiérarchique

**Principe (bottom-up)**
1. Chaque individu = 1 cluster (N clusters).
2. Calculer les distances entre toutes les paires.
3. Fusionner les deux clusters les plus proches (N − 1 clusters).
4. Mettre à jour les distances selon le **critère d'agrégation**.
5. Répéter jusqu'à un seul cluster. On mémorise les fusions et leurs hauteurs → **dendrogramme**.

**Distance entre points** : euclidienne (`dist(x)`), Manhattan `|x₁−y₁| + |x₂−y₂|` (`dist(x, method = "manhattan")`), Gower pour données mixtes (`cluster::daisy(x, metric = "gower")`).

**Critères d'agrégation (distance entre groupes)**

| Critère | Définition | `hclust(method=)` |
|---|---|---|
| Simple (single, MIN) | distance minimale entre un point de A et un de B | `"single"` |
| Complet (complete, MAX) | distance maximale | `"complete"` |
| Moyen (average) | moyenne de toutes les distances | `"average"` |
| Centroïde | distance entre centres | `"centroid"` |
| **Ward** | fusion qui augmente le moins l'inertie intra | **`"ward.D2"`** (recommandé) |

**Lire le dendrogramme** : axe vertical = hauteur de fusion (dissimilarité). Repérer le **plus grand saut vertical**, couper au milieu ; le nombre de branches coupées = nombre de classes. Valider avec la silhouette.
Avantage sur K-means : **pas besoin de fixer K au départ**.

**Exercice type (cours)** : 5 étudiants, distance de Manhattan, lien simple. À chaque étape on fusionne la paire de distance minimale, puis `d(A, X) = min(d(I1, X), d(I3, X))`. Fusions : {I1,I3} à 5, {I2,I4} à 6, A+B à 6, puis I5 à 10.

**Code R essentiel**
```r
d   <- dist(X_scaled, method = "euclidean")
cah <- hclust(d, method = "ward.D2")
plot(cah); rect.hclust(cah, k = 2)
grps <- cutree(cah, k = 2)                 # extraire les groupes
fviz_dend(cah, k = 2, rect = TRUE)         # factoextra
cah$merge; cah$height; cah$order           # historique des fusions
sil_scores <- sapply(2:10, function(k) mean(silhouette(cutree(cah, k), d)[, 3]))
```

## 5. Comparer des partitions (atelier)

- `table(p1, p2)` : tableau croisé des affectations.
- `mclust::adjustedRandIndex(p1, p2)` : 1 = partitions identiques, ≈ 0 = accord dû au hasard.
- Calculer la silhouette **dans l'espace qui a servi à construire** la partition.
- Clustering sur coordonnées d'ACP (`PCA(...)$ind$coord[, 1:q]`) : on garde les axes principaux et on enlève le bruit des derniers axes ; avec tous les axes, les distances sont identiques aux variables standardisées.

## 6. Pièges classiques à l'examen

- Oublier `scale()` → la variable la plus dispersée domine.
- Inclure des variables illustratives (score total, rang, étiquette) dans les distances.
- Oublier `set.seed()` / `nstart`.
- Confondre `ward.D` et `ward.D2`.
- Silhouette élevée ≠ forcément groupes utiles métier.
