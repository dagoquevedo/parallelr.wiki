## Introducción

La simulación de Monte Carlo fue creada para resolver integrales que no se pueden resolver por métodos analíticos. Posteriormente se utilizó para cualquier esquema que emplee números aleatorios, usando variables aleatorias con distribuciones de probabilidad conocidas [\[1\]](#bibliograf%C3%ADa). Este método es ideal para situaciones en las cuales algún valor o alguna distribución no se conoce y resulta complicado de determinar de manera analítica [\[2\]](#bibliograf%C3%ADa). De manera formal se define como sigue

<p align="center">
<img src="https://latex.codecogs.com/gif.latex?y=\frac{1}{M}\sum_{i=1}^{N}&space;g(x_i),">
</p>

donde ![f1] es la función que computa el factor estimado en la <img src="https://latex.codecogs.com/gif.latex?i"/>-ésima iteración, <img src="https://latex.codecogs.com/gif.latex?x_i"/> es un número aleatorio con una distribución <img src="https://latex.codecogs.com/gif.latex?\sim&space;N(\mu,\sigma^2)"/> y ![f2] es el tamaño de la muestra o número total de estimaciones independientes, el método tiene un error absoluto de la estimación que decrece a razón de <img src="https://latex.codecogs.com/gif.latex?1/\sqrt(N)"/> por el teorema del límite central.
## Objetivo

El objetivo general de esta práctica es analizar el efecto que tiene el tamaño de la muestra sobre la calidad de los resultados y el tiempo de procesamiento. En específico, desglosamos las actividades en los siguientes objetivos:

1. Examinar el efecto del tamaño de la muestra en la precisión del estimado de la siguiente integral y realizar una comparacion del resultado obtenido con el valor resuelto por Wolfram Alpha, así como el tiempo de ejecución.
<p align = "center">
<img src="https://latex.codecogs.com/gif.latex?\int_{7}^{3}\frac{1}{\exp(x)&plus;\exp(-x)}dx\approx&space;0.048834."/>
</p>

2. Implementar la estimación del valor de <img src="https://latex.codecogs.com/gif.latex?\pi"/> propuesta por Kurt [\[3\]](#bibliograf%C3%ADa) con paralelismo y realizar una comparación del resultado obtenido con el valor resuelto por Wolfram Alph, que es aproximadamente 

<p align = "center">
<img src="https://latex.codecogs.com/gif.latex?\pi&space;\approx&space;3.1415926">
</p>

3. Se tiene la base histórica de la infección por vector del virus Zika correspondiente al estado de Oaxaca, con observaciones de las primeras 34 semanas del año 2016 [\[6\]](#bibliograf%C3%ADa). Se deberá implementar la técnica propuesta por Kurt [\[3\]](#bibliograf%C3%ADa) para pronosticar las siguientes semanas. Calcular la precisión para los estimados obtenido y realizar una comparación de los valores reportados en los boletines posteriores.

## Experimentación
### Diseño

### Condiciones computacionales
Se hace uso de una instancia SO Linux (Ubuntu 16.04) 64-bits, con procesador Intel (R) Core (TM) i7-5600U CPU @ 2.60 GHz y 12 GB de memoria RAM con 2 núcleos y 4 procesadores lógicos, durante la experimentación el <i>cluster</i> hizo uso de 3 núcleos. La aplicación se ha codificado en R, haciendo uso del paquete `doParallel` [\[4\]](#bibliograf%C3%ADa) que incluye la función `foreach` y el paquete `forecast` [\[5\]](#bibliograf%C3%ADa) para el uso del modelo Arima.

## Resultados
<p align="center">
<img src="https://github.com/dagoquevedo/parallelr/blob/master/P5/img/P5_A.png"/><br>
<b>Figura 1.</b> Tiempo de ejecución y desviación del resultado en la estimación de una integral.
</p>

<p align="center">
<img src="https://github.com/dagoquevedo/parallelr/blob/master/P5/img/P5_B.png"/><br>
<b>Figura 2.</b> Tiempo de ejecución y desviación del resultado en la estimación del valor de <img src="https://latex.codecogs.com/gif.latex?\pi"/>.
</p>

<p align="center">
<img src="https://github.com/dagoquevedo/parallelr/blob/master/P5/img/P5_C.gif"/><br>
<b>Figura 3.</b> Resultado y evaluación de la asertividad en el pronóstico del virus por vector Zika.
</p>


## Conclusiones

#### Bibliografía
1. P. E. Kloeden, E. Platen. <i>Numerical Solution of Stochastic Differential Equations</i>, Springer, Berlin, 1992.
2. S.E. Schaeffer. Práctica 4: Método de Monte-carlo, <i>R paralelo: simulación & análisis de datos</i>, [\[url\]](http://elisa.dyndns-web.com/teaching/comp/par/p5.html).
3. W. Kurt. 6 Neat Tricks with Monte Carlo Simulations, <i>Count Bayesie</i>, [\[url\]](https://www.countbayesie.com/blog/2015/3/3/6-amazing-trick-with-monte-carlo-simulations).
4. R. Calaway, S. Weston, D. Tenenbaum. Foreach Parallel Adaptor for the 'parallel' Package, <i>R Package</i>, [\[url\]](https://cran.r-project.org/web/packages/doParallel/doParallel.pdf).
5. R. Hyndman, M. O'Hara-Wild, C. Bergmeir, <i>et al.</i>. Package ‘forecast’, <i>R Package</i>, [\[url\]](https://cran.r-project.org/web/packages/forecast/forecast.pdf).
6. Boletín Epidemiológico, Secretaría de Salud - Dirección General de Epidemiología, 2016, [\[url\]](https://www.gob.mx/salud/acciones-y-programas/boletinepidemiologico-sistema-nacional-de-vigilancia-epidemiologica-sistema-unico-de-informacion-90794).


[f1]: https://latex.codecogs.com/gif.latex?g
[f2]: https://latex.codecogs.com/gif.latex?M
