## Introducción

La simulación de Monte Carlo fue creada para resolver integrales que no se pueden resolver por métodos analíticos. Posteriormente se utilizó para cualquier esquema que emplee números aleatorios, usando variables aleatorias con distribuciones de probabilidad conocidas. Este método es ideal para situaciones en las cuales algún valor o alguna distribución no se conoce y resulta complicado de determinar de manera analítica. De manera formal se define como sigue

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=y=\frac{1}{M}\sum_{i=1}^{N}&space;g_i" target="_blank"><img src="https://latex.codecogs.com/gif.latex?y=\frac{1}{M}\sum_{i=1}^{N}&space;g(x_i)" title="y=\frac{1}{M}\sum_{i=1}^{N} g_i" /></a>,
</p>

Donde ![f1] es el factor estimado en la <img src="https://latex.codecogs.com/gif.latex?i"/>-ésima iteración, <img src="https://latex.codecogs.com/gif.latex?x_i"/> es un número aleatorio con una distribución <img src="https://latex.codecogs.com/gif.latex?\sim&space;N(\mu,\sigma^2)"/> y ![f2] es el número de iteraciones o tamaño de la muestra, el método tiene un error absoluto de la estimación que decrece a razón de <img src="https://latex.codecogs.com/gif.latex?1/\sqrt(N)"/>  en virtud del teorema del límite central.
## Objetivo

## Experimentación
### Diseño

## Resultados
<p align="center">
<img src="https://github.com/dagoquevedo/parallelr/blob/master/P5/img/P5_A.png"/><br>
<b>Figura 1.</b> Diagrama de Voronoi con semillas esparcidas bajo una distribución Normal.
</p>

<p align="center">
<img src="https://github.com/dagoquevedo/parallelr/blob/master/P5/img/P5_B.png"/><br>
<b>Figura 2.</b> Diagrama de Voronoi con semillas esparcidas bajo una distribución Normal.
</p>

<p align="center">
<img src="https://github.com/dagoquevedo/parallelr/blob/master/P5/img/P5_C.gif"/><br>
<b>Figura 2.</b> Diagrama de Voronoi con semillas esparcidas bajo una distribución Normal.
</p>


## Conclusiones

#### Bibliografía
1. M. Berg, O. Cheong, M.V. Kreveld and M. Overmars. <i>Computational Geometry: Algorithms and Applications</i>. Springer, 3ra edición, 2008.
3. S.E. Schaeffer. Práctica 4: Diagramas de Voronoi, <i>R paralelo: simulación & análisis de datos</i>, http://elisa.dyndns-web.com/teaching/comp/par/p4.html.
4. R. Calaway, S. Weston, D. Tenenbaum. Foreach Parallel Adaptor for the 'parallel' Package. <i>R Package</i>, https://cran.r-project.org/web/packages/doParallel/doParallel.pdf.

[f1]: https://latex.codecogs.com/gif.latex?g
[f2]: https://latex.codecogs.com/gif.latex?M
