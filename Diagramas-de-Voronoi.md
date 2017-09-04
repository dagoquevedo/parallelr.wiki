## Introducción

Los diagramas de Voronoi [\[1,2\]](#bibliograf%C3%ADa) se encuentran entre las más importantes estructuras en geometría computacional, este codifica la información de proximidad entre elementos. Sea <img src="https://latex.codecogs.com/gif.latex?P=\{p_1,\dots,p_n\}"/> un conjunto de puntos en el plano (o en cualquier espacio <img src="https://latex.codecogs.com/gif.latex?d"/>-dimensional), los cuales llamaremos celda. Definimos como <img src="https://latex.codecogs.com/gif.latex?\mathcal{V}(p_i)"/>, la celda de Voronoi para <img src="https://latex.codecogs.com/gif.latex?p_i"/>, como el conjunto de puntos <img src="https://latex.codecogs.com/gif.latex?k"/> en el plano que están más cerca de <img src="https://latex.codecogs.com/gif.latex?p_i"/> que de cualquier otro sitio. Es decir la celda de Voronoi se define

<p align="center">
<img src="https://latex.codecogs.com/gif.latex?\mathcal{V}(p_i)&space;=&space;\{k:&space;\left&space;\|&space;p_i&space;-&space;k&space;\right&space;\|&space;<&space;\left&space;\|&space;p_j&space;-&space;k&space;\right&space;\|,&space;\forall&space;j\neq&space;i&space;\}" title="\mathcal{V}(p_i) = \{k: \left \| p_i - k \right \| < \left \| p_j - k \right \|, \forall j\neq i \}" />,
</p>

donde <img src="https://latex.codecogs.com/gif.latex?\left \| p_i - k \right \|"/> denota la distancia euclídea entre los puntos <img src="https://latex.codecogs.com/gif.latex?p_i"/> y <img src="https://latex.codecogs.com/gif.latex?k"/>. Si bien el diagrama de Voronoi puede definirse sobre cualquier métrica y en cualquier dimensión, en esta práctica nos enfocaremos en el caso planar y Euclidiano, donde se representará la zona por una matriz <img src="https://latex.codecogs.com/gif.latex?n\times n"/>  y las coordenadas serán entonces números enteros en <img src="https://latex.codecogs.com/gif.latex?\[1,n\]"/>.

#### Bibliografía
1. M. Berg, O. Cheong, M.V. Kreveld and M. Overmars. <i>Computational Geometry: Algorithms and Applications<i>. Springer, 3ra edición, 2008.
2. 