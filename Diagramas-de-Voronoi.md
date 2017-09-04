## Introducción

Los diagramas de Voronoi [\[1,2\]](#bibliograf%C3%ADa) se encuentran entre las más importantes estructuras en geometría computacional, este codifica la información de proximidad entre elementos. Sea <img src="https://latex.codecogs.com/gif.latex?P=\{p_1,\dots,p_n\}"/> un conjunto de puntos en el plano (o en cualquier espacio <img src="https://latex.codecogs.com/gif.latex?d"/>-dimensional), los cuales llamaremos celda. Definimos como <img src="https://latex.codecogs.com/gif.latex?\mathcal{V}(p_i)"/>, la celda de Voronoi para <img src="https://latex.codecogs.com/gif.latex?p_i"/>, como el conjunto de puntos <img src="https://latex.codecogs.com/gif.latex?k"/> en el plano que están más cerca de <img src="https://latex.codecogs.com/gif.latex?p_i"/> que de cualquier otro sitio. Es decir la celda de Voronoi se define

<p align="center">
<img src="https://latex.codecogs.com/gif.latex?\mathcal{V}(p_i)&space;=&space;\{k:&space;\left&space;\|&space;p_i&space;-&space;k&space;\right&space;\|&space;<&space;\left&space;\|&space;p_j&space;-&space;k&space;\right&space;\|,&space;\forall&space;j\neq&space;i&space;\}" title="\mathcal{V}(p_i) = \{k: \left \| p_i - k \right \| < \left \| p_j - k \right \|, \forall j\neq i \}" />,
</p>

donde <img src="https://latex.codecogs.com/gif.latex?\left \| p_i - k \right \|"/> denota la distancia euclídea entre los puntos <img src="https://latex.codecogs.com/gif.latex?p_i"/> y <img src="https://latex.codecogs.com/gif.latex?k"/>. Si bien el diagrama de Voronoi puede definirse sobre cualquier métrica y en cualquier dimensión, en esta práctica nos enfocaremos en el caso planar y Euclidiano, donde se representará la zona por una matriz <img src="https://latex.codecogs.com/gif.latex?n\times n"/>  y las coordenadas serán entonces números enteros en <img src="https://latex.codecogs.com/gif.latex?\[1,n\]"/>.

## Objetivo

El objetivo principal de esta práctica es el análisis sistemático del efecto que el número de semillas y el tamaño de la zona tienen en la distribución de los largos de las grietas. Adicional a lo anterior:

1. Esparcir las semillas o los <img src="https://latex.codecogs.com/gif.latex?k"/> centroides con otra distribución probabilística y examinar el efecto que tiene cada una durante la asignación de las celdas.

2. Hacer crecer las celdas dinámicamente alrededor de semillas que aparecen en distintos momentos y examinar los cambios producidos en el fenómeno de propagación de grietas.

## Experimentación
### Diseño
Se establecen los siguientes experimentos y condiciones de diseño para satisfacer los objetivos a analizar en esta práctica

* Para analizar el efecto del número de semillas <img src="https://latex.codecogs.com/gif.latex?k"/> y el tamaño de la zona dada por <img src="https://latex.codecogs.com/gif.latex?n"/>, se establece entonces tamaños de <img src="https://latex.codecogs.com/gif.latex?n=\[50,200]"/> discretizado a 50 unidades y <img src="https://latex.codecogs.com/gif.latex?n=\[4,12]"/> con discretizado  4 unidades. El experimento es entonces una serie de ejecuciones con las posibles combinaciones de las discretizaciones de <img src="https://latex.codecogs.com/gif.latex?n"/> y <img src="https://latex.codecogs.com/gif.latex?k"/> cómo parámetros.

* Se utilizan tres distribuciones para esparcir las <img src="https://latex.codecogs.com/gif.latex?k"/> semillas en el plano cartesiano: (a), Distribución de Poisson con un <img src="https://latex.codecogs.com/gif.latex?\lambda=n/2"/>. (b) Distribución de Binomial con un tamaño <img src="https://latex.codecogs.com/gif.latex?l=n/2"/>, y una probabilidad <img src="https://latex.codecogs.com/gif.latex?x=50\%"/>


### Condiciones computacionales
Se hace uso de una instancia SO Linux (Ubuntu 16.04) 64-bits, con procesador Intel (R) Core (TM) i7-5600U CPU @ 2.60 GHz y 12 GB de memoria RAM con 2 núcleos y 4 procesadores lógicos. La aplicación se ha codificado en R, haciendo uso del paquete `doParallel` [\[4\]](#bibliograf%C3%ADa) que incluye la función `foreach`.


#### Bibliografía
1. M. Berg, O. Cheong, M.V. Kreveld and M. Overmars. <i>Computational Geometry: Algorithms and Applications</i>. Springer, 3ra edición, 2008.
2. E.A. Rodríguez Tello. Diagramas de Voronoi, <i>Notas de clase</i>, Cinvestav, 2013. http://www.tamps.cinvestav.mx/~ertello/gc/sesion16.pdf