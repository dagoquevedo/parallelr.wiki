## Introducción

La **búsqueda local** es un método de optimización heurística que retorna un óptimo local, el cual inicia desde una solución inicial <img src="https://latex.codecogs.com/gif.latex?x" />, y durante cada iteración aplica una transformación a la solución concurrente <img src="https://latex.codecogs.com/gif.latex?x" /> generando un vecindario <img src="https://latex.codecogs.com/gif.latex?N(x)" />, el mejor elemento evaluado se denota como <img src="https://latex.codecogs.com/gif.latex?x'" />, si <img src="https://latex.codecogs.com/gif.latex?f(x')" /> mejora a <img src="https://latex.codecogs.com/gif.latex?f(x)" />, entonces <img src="https://latex.codecogs.com/gif.latex?x=x'" />. El método se detiene cual el número máximo de iteraciones es alcanzado. En esta práctica se implementarán métodos de de optimización heurística sencilla para encontrar máximos locales de funciones, tomando los ejemplos propuestos por Womersley [1].

## Objetivos

1. Desarrollar una búsqueda local para máximizar una función bidimensional, e implementar una visualización de cómo procede la búsqueda en una gráfica de proyección plana. La función a maximizar <img src="https://latex.codecogs.com/gif.latex?g(\boldsymbol{x})">, donde <img src="https://latex.codecogs.com/gif.latex?\boldsymbol{x}\in\mathbb{R}^2"/>, definida como:

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=g(\boldsymbol{x})&space;=&space;\left&space;(\sum_{2}^{i=1}(x_i&space;&plus;&space;0.5)^4-30x^2_i-20x_i&space;\right&space;)&space;/&space;100" target="_blank"><img src="https://latex.codecogs.com/gif.latex?g(\boldsymbol{x})&space;=&space;\left&space;(\sum_{2}^{i=1}(x_i&space;&plus;&space;0.5)^4-30x^2_i-20x_i&space;\right&space;)&space;/&space;100." title="g(\boldsymbol{x}) = \left (\sum_{2}^{i=1}(x_i + 0.5)^4-30x^2_i-20x_i \right ) / 100" /></a>
</p>

2. Implementar el algoritmo de búsqueda local de **recocido simulado** para máximizar la función <img src="https://latex.codecogs.com/gif.latex?g(\boldsymbol{x})"/> y realizar un diseño experimental para examinar los efectos del valor inicial de la temperatura <img src="https://latex.codecogs.com/gif.latex?T"> y el valor de reducción de la temperatura <img src="https://latex.codecogs.com/gif.latex?\xi"> en la calidad de la solución.

## Implementación y diseño experimental

1. El movimiento que se ha implementado para la búsqueda local de la maximización de <img src="https://latex.codecogs.com/gif.latex?g(\boldsymbol{x})"/>, consiste en realizar dos movimientos aleatorios <img src="https://latex.codecogs.com/gif.latex?\Delta&space;x"/> y <img src="https://latex.codecogs.com/gif.latex?\Delta&space;y"> cuyas combinaciones posibles generan cuatro movimientos para las coordenadas <img src="https://latex.codecogs.com/gif.latex?x"/> y <img src="https://latex.codecogs.com/gif.latex?y"/>.

2. Para el experimento de la ejecución del algoritmo de búsqueda **recocido simulado**, se establece ejecutarlo con distintos valores para el máximo de iteraciones, es decir <img src="https://latex.codecogs.com/gif.latex?t_{\max}\in\left&space;\{&space;10,10^2,10^3,10^4&space;\right&space;\}"/> y <img src="https://latex.codecogs.com/gif.latex?\xi\in\left&space;\{&space;0.545,0.995&space;\right&space;\}"/> con un incremento de 0.15. Establecemos que <img src="https://latex.codecogs.com/gif.latex?T=t_{\max}"/>.

### Condiciones computacionales
Instancia SO Linux (Ubuntu 16.04) 64-bits, con procesador Intel (R) Core (TM) i7-5600U CPU @ 2.60 GHz y 12 GB de memoria RAM con 2 núcleos y 4 procesadores lógicos. El <i>cluster</i> hizo uso de 3 núcleos. La aplicación se ha codificado en R, haciendo uso del paquete `doParallel` [\[7\]](#bibliograf%C3%ADa) que incluye la función `foreach`.

## Resultados
<img src="https://latex.codecogs.com/gif.latex?t_{\max}\in\left&space;\{&space;10,10^2,10^3,10^4&space;\right&space;\}"/>
<p align="center">
<img src="https://github.com/dagoquevedo/parallelr/blob/master/P7/img/P7_A_2.gif" width="75%" height="75%"/><br>
<b>Figura 1.</b> Superficie en tres dimensiones de la función <img src="https://latex.codecogs.com/gif.latex?g(\boldsymbol{x})">.
</p>

<p align="center">
<img src="https://github.com/dagoquevedo/parallelr/blob/master/P7/img/P7_A_1.gif" width="60%" height="60%"/><br>
<b>Figura 2.</b> Iteraciones de la búsqueda local para aproximar al máximo de la función <img src="https://latex.codecogs.com/gif.latex?g(\boldsymbol{x})">.
</p>


<p align="center">
<img src="https://github.com/dagoquevedo/parallelr/blob/master/P7/img/P7_B_1.gif" width="60%" height="60%"/><br>
<b>Figura 3.</b> Iteraciones del recocido simulado para aproximar al máximo de la función <img src="https://latex.codecogs.com/gif.latex?g(\boldsymbol{x})">.
</p>

<p align="center">
<img src="https://github.com/dagoquevedo/parallelr/blob/master/P7/img/P7_B_3.png" width="95%" height="95%"/><br>
<b>Figura 4.</b> Efectos de los parámetros <img src="https://latex.codecogs.com/gif.latex?T"> y <img src="https://latex.codecogs.com/gif.latex?\xi"> en el rendimiento del algoritmo de recocido simulado.
</p>


 