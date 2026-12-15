---
title: "Ejercicios de rendimiento del computador"
weight: 10
geekdocToC: 3
geekdocMath: true


---
# Ejercicios de rendimiento

### Problema 1
Un procesador P1 funciona a una frecuencia de 3 GHz y tiene un CPI de 1.5. ¿Cual es su rendimiento medido en instrucciones por segundo?
#### Solución
Debemos aplicar la expresión siguiente para una sola instrucción:
$$
t_{\text{CPU1}} =\frac{\text{instrucciones} \cdot \text{CPI}}{f_{\text{clk}}}= \frac{1 \cdot 1.5}{3 \times 10^{9}} = 0.5 \times 10^{-9}\text{s}
$$

Calculamos ahora el rendimiento como:
$$
R_{\text{P1}} = \frac{1}{t_{\text{CPU1}}} = \frac{1}{0.5 \times 10 ^{-9}} = 2 \times 10^{9} \, \text{instrucciones/s}
$$

### Problema 2
Un procesador P2 funciona a una frecuencia de 2.5GHz y tiene un CPI de 1.0. ¿Cual es su rendimiento medido en instrucciones por segundo?
#### Solución
$$
t_{\text{CPU2}} =\frac{\text{instrucciones} \cdot \text{CPI}}{f_{\text{clk}}}= \frac{1 \cdot 1}{2.5 \times 10^{9}} = 0.4 \times 10^{-9}\text{s}
$$

Rendimiento:
$$
R_{\text{P1}} = \frac{1}{t_{\text{CPU2}}} = \frac{1}{0.4 \times 10 ^{-9}} = 2.5 \times 10^{9} \, \text{intrucciones/s}
$$

### Problema 3
Un procesador P3 funciona a una frecuencia de 4Ghz y tiene un CPI de 2.2, realice:

- Calcular su rendimiento en instrucciones por segundo
- Comparar los procesadores P1, P2 y P3 de los problemas anteriores. ¿Cuál tiene mejor rendimiento?

#### Solución
Cálculo del rendimiento:
$$
t_{\text{CPU1}} =\frac{\text{instrucciones} \cdot \text{CPI}}{f_{\text{clk}}}= \frac{1 \cdot 2.2}{4 \times 10^{9}} = 0.55 \times 10^{-9}\text{s}
$$

$$
R_{\text{P3}} = \frac{1}{t_{\text{CPU1}}} = \frac{1}{0.55 \times 10 ^{-9}} = 1.88 \times 10^{9} \, \text{intrucciones/s}
$$

Para la comparación usaremos una expresión nueva *Mips: millones de instrucciones por segundo*, de esta forma:

- Procesador P1 = 2000 Mips
- Procesador P2 = 2500 Mips
- Procesador P3 = 1800 Mips

El procesador más rápido es el P2, con 2500 Mips

### Problema 4

Usando el procesador P3 que tiene una frecuencia de 4Ghz y un CPI de 2.2. Si éste tarda en ejecutar un programa en 10 segundos:

- ¿Cuántos ciclos de reloj ha tardado en ejecutar el programa?
- ¿Cuántas instrucciones ha ejecutado en total?

#### Solución
El tiempo de CPU es:
$$
t_{\text{CPU1}} =\frac{\text{Ciclos}}{f_{\text{clk}}}
$$
Así despejando los Ciclos
$$
\text{Ciclos} = t_{\text{CPU3}} \cdot f_{\text{clk}} = 10 \text{s} \cdot 4 \times 10^{9} \text{1/s} = 40 \times 10^{9}
$$

Las instrucciones se obtienen de:
$$
\text{Ciclos} = \text{I} \cdot \text{CPI}
\text{I} = \frac{\text{Ciclos}}{\text{CPI}} =\frac{40 \times 10^{9}}{2.2} = 18.2 \times 10^{9}
$$

En total el procesador P3 ha ejecutado $18.2 \times 10^{9}$ instrucciones.

### Problema  5
Usando el procesador P3 de los ejercicios 3 y 4. Se desea que la ejecución del programa del problema 4 se reduzca en un 30%, esto genera un incremento del 20% en el CPI. ¿Cuál debe ser la nueva frecuencia de reloj para conseguir esta reducción del tiempo de ejecución?

#### Solución
De la expresión de $t_{\text{CPU}}$, puede despejarse la frecuencia de reloj:
$$
t_{\text{CPU}} = \frac{\text{I} \cdot \text{CPI}_3}{f_{\text{clk}} }
$$
De los datos del problema podemos obtener $\text{CPI}^{'}$, $t_{\text{CPU3}^{'}}$ como:
Los CPI se aumentarán en un 20%, esto sería:
$$
\text{CPI}^{'} = 1,2\text{CPI} = 2.64
$$
Reducción del 30% del tiempo de ejecución del problema original:
$$
t_{\text{CPU3}^{'}} = 0.7 t_\text{CPU3} = 0.7\cdot 10 = 7
$$

Usaremos la misma cantidad de instrucciones del problema original $18.2 \times 10^{9}$ para calcular la nueva frecuencia de reloj
$$
f_{\text{clk}}^{'} = 6.8 \text{GHz}
$$
El procesador debería cambiar la frecuencia de 4 GHz a 6.8 GHz


### Problema 6
Las instrucciones de una arquitectura de un procesador se pueden agrupar en 4 clases (A, B, C y D). Diferentes fabricantes han implementado estas instrucciones en los procesadores P1 y P2 (Los mismos de los problemas 1 y 2). Cada clase tiene un CPI según esta tabla:

| Procesador | A | B | C | D |
|:-----:|:---:|:---:|:---:|:---:|
| 1 | 1 | 2 | 3 | 3 |
| 2 | 2 | 2 | 2 | 2 |

Por ejemplo, el P1 ejecuta las instrucciones de la clase A en 1 ciclo de reloj, mientras que el P2 se tarda 2 ciclos para estas mismas instrucciones.

Se desea ejecutar un *benchmark* de un millón de instrucciones. De todas ellas el 10% son del tipo A, 20% del tipo B, el 50% del tipo C, y el 20% del tipo D.

- ¿Cuántos ciclos tarda en ejecutar el programa *benchmark* el P1?
- ¿Cuánto tiempo tarda el P1 en ejecutar el programa?
- ¿Cuántos ciclos tarda el P2?
- ¿Cuántos tiempo tarda el P2?
- ¿En qué medida algún procesador es más rápido que otro?
- Calcule los CPI de cada procesador

#### Solución

Si $N$ es el número de instrucciones total del *benchmark*, la relación porcentual de las instrucciones según la implementación puede expresarse como:
$$
\text{TIPO}_A = 0.1 \cdot N \\
\text{TIPO}_B = 0.2 \cdot N \\
\text{TIPO}_C = 0.5 \cdot N \\
\text{TIPO}_D = 0.2 \cdot N \\
$$

Para calcular el número de ciclos que tarda en ejecutarse en el P1, hacemos:

$$
\text{CICLOS}_{P1}  = (0.1 \cdot N)\cdot 1 + (0.2 \cdot N) \cdot 2 + (0.5 \cdot N) \cdot 3 + (0.5 \cdot N) \cdot 3 \\
\text{CICLOS}_{P1}  = 2.6 \cdot N
$$

P1 tarda 2.6 millones de ciclos

Para calcular el tiempo de ejecución:

$$
t_{\text{CPU2}} = \frac{\text{Ciclos}}{f_{\text{clk}}} = \frac{2.6 \times 10^{6}}{2.5 \times 10^{9}} = 1.04 \text{ms}
$$

Aplicamos el mismo procedimiento para el procesador P2

$$
\text{CICLOS}_{P1}=(0.1 \cdot N) \cdot2 + (0.2 \cdot N) \cdot 2 + (0.5 \cdot N) \cdot 2 + (0.5 \cdot N) \cdot 2 \\
\text{CICLOS}_{P1}=2 \cdot N
$$

 P2·tarda·2·millones·de·ciclos

 Para·calcular·el·tiempo·de·ejecución:

$$
t_{\text{CPU2}} = \frac{\text{Ciclos}}{f_{\text{clk}}} = \frac{2 \times 10^{6}}{3 \times 10^{9}} = 0.67 \text{ms}
$$

El procesador más rápido es que el tarda menos en terminar el *benchmark*. En este caso P2; para saber en qué medida:

$$
n = \frac{R_2}{R_1} = \frac{t_{CPU1}}{t_{CPU2}} = 1.56
$$
El P2 es $1.56$ veces más rápido que el P1

Los CPI pueden obtenerse como:

$$
\text{CPI1} = \frac{\text{CICLOS}_{\text{P1}}}{\text{instrucciones}} = \frac{2.6 \cdot N}{N} = 2.6 
$$
$$
\text{CPI2} = \frac{\text{CICLOS}_{\text{P2}}}{\text{instrucciones}} = \frac{2 \cdot N}{N} = 2
$$

Esto debe entender como en promedio ejecutan $2.6$ ciclos y $2$ ciclos.
