## Introducción






Los **sistema multiagente** (MAS, por sus siglas en inglés de <i>multi-agent system</i>) es un sistema compuesto de múltiples agentes con estados internos que interaccionan entre ellos, donde un **agente** se define como entidad capaz de actuar de manera independiente, de percibir y reaccionar a las condiciones de un entorno, satisfaciendo los objetivos de diseño y sujeto a un conjunto de reglas. La **figura 1** muestra el diagrama de un sistema multiagente reactivo con estado interno.

<p align="center">
<img src="https://github.com/dagoquevedo/parallelr/blob/master/test/P6_4.png"/><br>
<b>Figura 1.</b> Sistema multiagente reactivo con estado interno.
</p>

En esta práctica se implementará un sistema multiagente con aplicaciones en la epidemiología. Los agentes podrán estar en uno de tres estados: **S**usceptibles, **I**nfectados o **R**ecuperados (conocido como el modelo SIR), el cual es definido por un número de agentes dado por <img src="https://latex.codecogs.com/gif.latex?n">, una probabilidad de infección inicial <img src="https://latex.codecogs.com/gif.latex?p_i">, una probabilidad de vacunación o inmunización de los individuos <img src="https://latex.codecogs.com/gif.latex?p_v">; se asume que la infección produce inmunidad en los recuperados, por lo cual solamente los susceptibles podrán ser infectados. La probabilidad de contagio será en nuestro caso proporcional a la distancia euclideana entre dos agentes d(i,j)d(i,j) de la siguiente manera:
 