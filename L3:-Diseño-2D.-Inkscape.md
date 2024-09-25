En esta sesión de laboratorio veremos el formato SVG, 
que es utilizado para definir gráficos 2D vectoriales.
# Ejemplos Clase
Primero, vamos a ver algunos ejemplos sencillos para entender el formato de estos ficheros 
y para que sirven las etiquetas usadas en cada uno de ellos. Después haremos mas ejemplos distintos.
## Ejemplo 1
Este ejercicio consiste en definir un rectángulo, para dibujarlo se usan las etiqueta rect, 
con width y height especificamos la anchura y la altura del mismo. El documento se delimita mediante las etiqueta svg.

![Ejemplo 1](https://github.com/jmjimenez2020/Mecatronica-2024-2025/blob/5108450948943cc77b3a884d119911bec872a1f6/L3%20-%20Dise%C3%B1o%202D.%20Inkscape/Ejemplos/Ejemplo1.svg)
## Ejemplo 2
En este segundo ejercicio vamos a definir un rectángulo, pero esta vez queremos redondear las esquinas. Hacemos eso con el parámetro rx, que especifica el radio en pixeles, si fuera 0 no tendria redondeo. Cambiamos esta vez el color del relleno mediante la etiqueta fill.

![Ejemplo 2](https://github.com/jmjimenez2020/Mecatronica-2024-2025/blob/5108450948943cc77b3a884d119911bec872a1f6/L3%20-%20Dise%C3%B1o%202D.%20Inkscape/Ejemplos/Ejemplo2.svg)
## Ejemplo 3
Esta vez queremos crear un circulo, lo hacemos con la etiqueta circle, al cual le especificamos las coordenadas del centro del circulo cx y cy, y también el radio del mismo r.

![Ejemplo 3](https://github.com/jmjimenez2020/Mecatronica-2024-2025/blob/5108450948943cc77b3a884d119911bec872a1f6/L3%20-%20Dise%C3%B1o%202D.%20Inkscape/Ejemplos/Ejemplo3.svg)
## Ejemplo 4
Para dibujar elipses lo podemos hacer de la misma forma que con los circulos, aunque esta vez tenemos que definir el radio horizontal y el vertical además del centro de la misma.

![Ejemplo 4](https://github.com/jmjimenez2020/Mecatronica-2024-2025/blob/5108450948943cc77b3a884d119911bec872a1f6/L3%20-%20Dise%C3%B1o%202D.%20Inkscape/Ejemplos/Ejemplo4.svg)
## Ejemplo 5
Queremos definir un linea, esto lo hacemos con la etiqueta line, que tiene los parametros x1,y1 y x2,y2 que representan tanto el punto inicial como el final. Podemos cambiar el color del trazo con el atributo stroke.

![Ejemplo 5](https://github.com/jmjimenez2020/Mecatronica-2024-2025/blob/5108450948943cc77b3a884d119911bec872a1f6/L3%20-%20Dise%C3%B1o%202D.%20Inkscape/Ejemplos/Ejemplo5.svg)
## Ejemplo 6
También se pueden crear poligonos en SVG, mediante la etiqueta polygon. Con el parametro points indicamos los vertices del poligono, como pares de puntos de la forma (x,y) separados por un espacio x1,y1 x2,y2 x3,y3...

![Ejemplo 6](https://github.com/jmjimenez2020/Mecatronica-2024-2025/blob/5108450948943cc77b3a884d119911bec872a1f6/L3%20-%20Dise%C3%B1o%202D.%20Inkscape/Ejemplos/Ejemplo6.svg)
## Ejemplo 7
Podriamos querer dibujar una serie de puntos unidos con lineas, a esto lo conocemos como multilinea y lo hacemos usando la etiqueta polyline. Se hace de la misma forma que los poligonos, pero estos estan cerrados, empiezan y acaban en el mismo punto, mientras que la multilinea pueden empezar y acabar en puntos distintos.

![Ejemplo 7](https://github.com/jmjimenez2020/Mecatronica-2024-2025/blob/5108450948943cc77b3a884d119911bec872a1f6/L3%20-%20Dise%C3%B1o%202D.%20Inkscape/Ejemplos/Ejemplo7.svg)
## Ejemplo 8
Si queremos renderizar texto, utilizamos la etiqueta text. Definimos las coordenadas del texto y el contenido del mismo.

![Ejemplo 8](https://github.com/jmjimenez2020/Mecatronica-2024-2025/blob/5108450948943cc77b3a884d119911bec872a1f6/L3%20-%20Dise%C3%B1o%202D.%20Inkscape/Ejemplos/Ejemplo8.svg)
## Ejemplo 9
Para añadir varios objetos a una misma imagen simplemente debemos ir añadiendo cada uno de estos al fichero svg, cuidando que las coordenadas de estos sean diferentes para que no se superpongan.

![Ejemplo 9](https://github.com/jmjimenez2020/Mecatronica-2024-2025/blob/5108450948943cc77b3a884d119911bec872a1f6/L3%20-%20Dise%C3%B1o%202D.%20Inkscape/Ejemplos/Ejemplo9.svg)
## Ejemplo 10
Podriamos crear animaciones con la etiqueta animate, al que le especificamos:
 
* attributeName -> Nombre del objeto
* begin         -> Tiempo en el que comienza la animacion
* dur           -> Duracion de la animacion
* from          -> Valor de inicio del parametro
* to            -> Valor final del parametro
* repeatCount   -> Numero de veces que se repite la animacion

![Ejemplo 10](https://github.com/jmjimenez2020/Mecatronica-2024-2025/blob/5108450948943cc77b3a884d119911bec872a1f6/L3%20-%20Dise%C3%B1o%202D.%20Inkscape/Ejemplos/Ejemplo10.svg)
***
# Ejemplos w3school
Ademas de los ejemplos que hemos visto en clase, hay una serie de ejemplos que se ven en en tutorial del siguente enlace [w3school](https://www.w3schools.com/graphics/svg_intro.asp). En la carpeta del github podemos encontrar mas ejemplos de este tutorial, que van mas alla que los vistos en clase, algunos de ellos podrian ser:
***
# Tutorial Inkscape