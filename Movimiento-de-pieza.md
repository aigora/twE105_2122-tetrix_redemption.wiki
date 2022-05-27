# Generalidades
t

1.  Giro de la pieza

 * `int canrotate(int mat[][20],int fil,int col,pieza pis,char dir,int vasio)`

Comprueba que la pieza puede rotar en la dirección elegida.

Inicia calculando las posiciones de los bloques no centrales resultantes de una rotación hacia la derecha. Para el giro a la derecha el cambio es     
(x,y)->(-y,x)

Hace lo mismo con el giro a la izquierda. El cambio es (x,y)->(y,-x)

Por último comprueba que las coordenadas resultantes de una rotación en la dirección elegida están vacías y no superan los límites de la zona de juego. 
Si devuelve un 0 no puede girar, en caso contrario dará 1.


 * `pieza rot(pieza pis,char dir)`

Rota la pieza hacia la dirección elegida.

Guarda de coordenadas relativas.

Ejecuta el giro a la derecha o izquierda

 * `pieza giro(pieza pos, int matestado[][20], int fil, int col, char rotdir, int vasio)`

En caso de poder girar la pieza si esta se desplazará, hace ambas acciones.

Comprueba que la pieza pueda girar, en caso negativo comprueba hacia que dirección puede desplazarse, lo ejecuta y vuelve a comprobar si puede girar. 
En caso afirmativo mueve y gira la pieza.
