# Spectral Methods, SVD and PageRank Applied to the U.S. Airport Network

Supplementary material for the undergraduate thesis in Applied Mathematics by Carlos Metta, presented in June 2026 and awarded Mención Especial (honors). Advisor: Dr. Simón Lunagómez Coria.

These Jupyter notebooks generate most of the figures in the thesis. The work models the U.S. domestic flight network as a weighted, directed graph and uses PageRank, singular value decomposition (SVD) and spectral graph theory to extract structural features for each airport. Those features are then used to cluster airports and to predict flight delays.

The data files are available in [this Google Drive folder](https://drive.google.com/drive/folders/14lS0m4gXETjOUFZ4tuxoBN8e8fsF-Z19?usp=drive_link). The interactive airport map is available [here](https://carlosmetta.github.io/Tesis_Carlos_Metta/mapa_aeropuertos.html).

Notebook contents, code comments and plot labels are in Spanish.

## Repository structure

| File | Description |
|---|---|
| `Fundamentos teóricos.ipynb` | Introductory SVD example: projecting a small dataset onto two dimensions. |
| `PageRank.ipynb` | PageRank on a 5-node Markov chain and its convergence. |
| `Teoría espectral.ipynb` | Spectral clustering with the normalized Laplacian on a k-nearest-neighbors graph. |
| `Aplicaciones SVD.ipynb` | SVD of the adjacency matrix of a directed small-world graph. |
| `Metodología.ipynb` | Analysis of the 2009 airport network and the 2010 delay-prediction model. |
| `mapa_aeropuertos.html` | Interactive map of clusters, PageRank and routes. |
| `figures/` | Figures exported from the notebooks. |

## 1. Singular value decomposition

A small matrix $A \in \mathbb{R}^{5\times 4}$ (five people described by four attributes) is decomposed as $A = U\Sigma V^\top$. Keeping the first two singular values, $U_2\Sigma_2$ gives a planar representation that preserves most of the information.

<p align="center">
  <img src="figures/01_svd_ejemplo_proyeccion.png" width="480"><br>
  <em>Projection onto the first two SVD components.</em>
</p>

## 2. PageRank as a Markov chain

PageRank is simulated on a network of five pages $w_1,\dots,w_5$. Starting from a uniform distribution, the vector converges to the stationary distribution:

| Iteration | $w_1$ | $w_2$ | $w_3$ | $w_4$ | $w_5$ |
|:-:|:-:|:-:|:-:|:-:|:-:|
| 1 | 0.1667 | 0.1000 | 0.2000 | 0.1667 | 0.3667 |
| 10 | 0.2125 | 0.1087 | 0.2013 | 0.1752 | 0.3022 |
| 50 | 0.2162 | 0.1081 | 0.2027 | 0.1757 | 0.2973 |

The limit does not depend on the initial distribution: five different starting vectors converge to the same values.

<p align="center">
  <img src="figures/02_pagerank_convergencia.png" width="520"><br>
  <em>PageRank convergence for five initial distributions.</em>
</p>

## 3. Spectral graph theory

Three noisy concentric rings (300 points) are connected through a 5-nearest-neighbors graph, and spectral clustering is applied using the eigenvectors of the normalized Laplacian $\mathcal{L} = I - D^{-1/2}AD^{-1/2}$. Plain k-means fails on this configuration, while the spectral approach separates the three rings.

<table>
  <tr>
    <td align="center"><img src="figures/03_anillos_grafo_knn.png" width="300"><br><em>k-NN graph</em></td>
    <td align="center"><img src="figures/04_anillos_agrupamiento_espectral.png" width="300"><br><em>Spectral clustering in the original plane</em></td>
    <td align="center"><img src="figures/05_anillos_grafo_coloreado.png" width="300"><br><em>Graph colored by cluster</em></td>
  </tr>
</table>

The smallest Laplacian eigenvalues indicate the number of nearly disconnected components, and the corresponding eigenvectors separate the groups.

<table>
  <tr>
    <td align="center"><img src="figures/06_eigenvectores_3_8.png" width="420"><br><em>Eigenvectors 3 and 8</em></td>
    <td align="center"><img src="figures/07_eigenvalores_laplaciano.png" width="420"><br><em>Ten smallest Laplacian eigenvalues</em></td>
  </tr>
</table>

## 4. SVD applied to graphs

A directed Watts–Strogatz small-world graph ($n=30$, $k=4$, $p=0.2$) is generated and the SVD of its adjacency matrix is computed. The leading columns of $U\Sigma$ serve as a vector representation of each node.

<table>
  <tr>
    <td align="center"><img src="figures/08_grafo_mundo_pequeno.png" width="300"><br><em>Directed small-world graph</em></td>
    <td align="center"><img src="figures/09_matriz_adyacencia.png" width="300"><br><em>Adjacency matrix</em></td>
    <td align="center"><img src="figures/10_svd_dispersion_grafo.png" width="300"><br><em>Nodes in two singular components</em></td>
  </tr>
</table>

## 5. The U.S. airport network

Using 2009 domestic flights, an origin–destination frequency matrix is built across 290 airports and row-normalized into a stochastic matrix $P$.

### 5.1 PageRank

PageRank is computed with damping factor $\alpha = 0.85$:

$$G = \alpha P + (1-\alpha)\frac{1}{n}\mathbf{1}\mathbf{1}^\top$$

PageRank is closely related to the number of incoming flights but also reflects where those flights come from. Hubs such as ATL, ORD, DFW and DEN rank highest, and the distribution has a long tail.

<table>
  <tr>
    <td align="center"><img src="figures/11_pagerank_vs_vuelos.png" width="420"><br><em>PageRank vs. incoming flights</em></td>
    <td align="center"><img src="figures/12_red_aeropuertos.png" width="420"><br><em>Airport network, top 10% heaviest edges per node</em></td>
  </tr>
  <tr>
    <td align="center"><img src="figures/13_top30_pagerank.png" width="420"><br><em>Top 30 airports by PageRank</em></td>
    <td align="center"><img src="figures/14_distribucion_pagerank.png" width="420"><br><em>Sorted PageRank distribution</em></td>
  </tr>
</table>

### 5.2 Dimensionality reduction

SVD is applied to the stochastic matrix, keeping enough singular values to capture 95% of the variance, which gives 20 components per airport.

<table>
  <tr>
    <td align="center"><img src="figures/15_varianza_explicada.png" width="420"><br><em>Cumulative captured variance</em></td>
    <td align="center"><img src="figures/16_svd_componentes_1_2.png" width="420"><br><em>Airports in components 1 and 2</em></td>
  </tr>
</table>

### 5.3 Clustering

k-means is applied to the SVD representation. The elbow and silhouette methods lead to seven clusters.

<table>
  <tr>
    <td align="center"><img src="figures/17_codo_silueta.png" width="520"><br><em>Elbow and silhouette methods</em></td>
    <td align="center"><img src="figures/18_clusters_kmedias.png" width="380"><br><em>Airport clusters, k = 7</em></td>
  </tr>
</table>

Placed on a map, the clusters turn out to be largely geographic even though the SVD features contain no location data: they come only from flight patterns. Besides one large cluster containing the major hubs, there are regional groups in the Northwest, the Upper Midwest, the Great Lakes and Northeast, Texas, and the Southeast. Marker size is proportional to PageRank.

<p align="center">
  <a href="https://carlosmetta.github.io/Tesis_Carlos_Metta/mapa_aeropuertos.html"><img src="figures/19_mapa_clusters.jpg" width="900"></a><br>
  <em>Airport clusters, PageRank and flight connections. Click the image to open the interactive map.</em>
</p>

## 6. Flight delay prediction

Using 2010 flights, a Random Forest classifier (15 trees, balanced class weights, 75/25 train–test split) predicts whether a flight departs more than 15 minutes late. Network features (20 SVD components and PageRank), computed from 2009 data, are attached to both the origin and destination airports.

| Feature set | Accuracy | F1 |
|---|:-:|:-:|
| All features: SVD, PageRank, carrier, month, day of week | 0.644 | 0.685 |
| Carrier, month and day only | 0.580 | 0.633 |
| Origin and destination PageRank only | 0.553 | 0.609 |
| Network features only: SVD and PageRank | 0.553 | 0.609 |

Adding network features to the operational variables raises accuracy from 0.580 to 0.644. On their own, network features do not outperform the baseline, but they provide complementary information about each airport's position in the network.
