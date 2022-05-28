# El Juego
El clásico juego de tetris consiste en una de 7 posibles distintos tipos de piezas formadas por 4 cuadrados, que caen por un espacio limitado. El jugador puede mover esta pieza hacia los lados y también es capaz de rotarla. Cuando la pieza ya no pueda seguir cayendo se queda atascada y aparece otra pieza. Si el jugador es capaz de colocar estas piezas de forma que llenen filas horizontales, conseguiran que las filas completas desaparezcan y que caiga de inmediato todos los cuadrados que tuviesen arriba. Si por el contrario no lo consigue y se llena el espacio hasta el techo, el jugador pierde.


## Como hacerlo?
La manera en la que esta este juego programado usa una matriz como el espacio limitador y una estructura con coordenadas para formar 4 cuadrados en esa matriz. Al ir cambiando las coordenadas de esa estructura cambia la posición y rotación de la pieza. Una vez no pueda seguir cayendo la pieza, sus cuadrados pasan a la matriz donde ocupan espacio, y se reutiliza la estructura para la nueva pieza.


## Estructura Pieza
Para hacer sencillos los movimientos, en especial el de rotación, se usa la estructura pieza.
```c
typedef struct //entiendo la pieza como una pieza formada por cuatro bloques
{
    int rposx[3], rposy[3]; //posiciones o coordenadas relativas 
    int posx, posy; //coordenadas absolutas
    int type; // tipo de pieza, para el color o letra que saldrá por pantalla.

} pieza;
```
Al definir un par de coordenadas o un cuadrado como referencia para el resto de coordenadas, la posición en el espacio/matriz se puede reducir a las coordenadas absolutas. Para hacer la pieza entera se suman las coordenadas absolutas a cada par de coordenadas relativas, de esta manera se consigen las coordenadas de todos los cuadrados que forman la pieza.
Esto simplifica la rotación como se muestra en la imagen:

![Screenshot (330)](https://user-images.githubusercontent.com/79970707/170804084-e45e4b23-9cb2-4bbd-be37-b6436542b941.png)

Si el bloque rojo es el bloque absoluto,este acaba siendo un pivote. Prestando atención al bloque verde se ve que para rotarlo 90 grados a la izquierda sus coordenadas sufren la transformación (x,y)->(y,-x), algo mucho mas sencillo que usando coordenadas totales en todos los bloques.

