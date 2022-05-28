# Generalidades
Para activar cualquier tipo de movimiento hay que presionar una tecla cualquiera del teclado y luego el programa comprobará si la tecla presionada activa alguna función de movimiento.
```c
while(SDL_PollEvent(&evento))//procesamiento de evento
         {
             if (evento.type==SDL_KEYDOWN)//activacion si se presiona cualquier tecla
            {
                 if(evento.key.keysym.sym==SDLK_c || evento.key.keysym.sym==SDLK_k)//activacion si se presionan 'c' o'k'
                 {
                     pos=hold(&holdedpiece,pos,&canhold,cola,render,textura);//función del movimiento
```
Antes de hacer cualquier movimiento a lo loco se hacen las comprobaciones de que el movimiento deseado se puede efectuar. Para ello se comprueba que las coordenadas resultantes del movimiento estan libres. Ejemplo, con la comprobación de caer:
```c
int canfall(int matriz[][20],int fil,int col,pieza pise,int vasio) //comprobación de si la pieza puede caer
{
    int x[4],y[4],i; //normalmente se usan vectores para simplificar el código de las comprobaciones
    int comp=1; //comprobador se inicializa en 1

//obteniendo la posicion de los cuatro bloques si la pieza cayese
    x[0]=pise.posx;
    y[0]=pise.posy+1; // si la pieza cayese esta sería la nueva coordenada y
    for(i=1;i<4;i++) //se asignan todas las coordenadas
    {
        x[i]=pise.posx+pise.rposx[i-1];
        y[i]=pise.posy+pise.rposy[i-1]+1;
    }
    for(i=0;i<4;i++) //se comprueba que en todas las posiciones que tomaría la pieza si cayese hay vacio y no se sale de los limites del juego
    {
        if((matriz[x[i]][y[i]]!=vasio)||(y[i]>19))//con que uno de los 4 cuadrados esté en contacto con otra pieza o fuera de límites, cambian el comprobador 
            comp=0; //si el comprobador cambia es que ese movimiento no se podría hacer
    }
    return comp;
}
```
Una vez se ha comprobado que se puede hacer se entra a la función de movimiento.


## Movimiento lateral
Mover la pieza horizontalmente implica tan solo cambiar su cordenada x absoluta.

Primero se comprueba si el movimiento es posible dada la dirección dir con la función canmove.
```c
int canmove(int mat[][20],int fil,int col,pieza pis,int dir,int vasio)
```
Si devuelve 1, se pasa a hacer el movimiento sumando o restando 1 unidad a la x absoluta, dependiendo la dirección de la variable dir.
```c
pieza mov(pieza pis,char dir) 
```


## Caídas
Las caídas solo aumentan el valor de la coordenada y absoluta.
Para una caída sencilla solo le añadimos una unidad.
```c
int canfall(int matriz[][20],int fil,int col,pieza pise,int vasio)//función comprobación
pieza fall(pieza pis) //función de movimiento
```
Las piezas tienen que ir cayendo de manera automática. Para ello utilizamos la librería time.h.
```c
now=time(NULL); //actualiza la variable de tiempo a la hora actual hasta los segundos

         if(difftime(now,past)>=1)//si la diferencia entre las dos variables supera el segundo se ejecuta una caída sencilla
         {
             truefall(matestado,matscreen,empty,&exit,&old,&pos,cola,render,textura,&canhold,&puntuacion);//función de caída 
             past=now;//se guarda la última hora de caída
         }
```
truefall contiene las funciones canfall, fall y código extra para cuando la pieza no pueda caer.

Para una caída larga es más sencillo hacer una sola función, ya que se usa la comprobación para hallar hasta donde se va a trasladar la pieza. 
```c
pieza hardfall(pieza pis,int mat [][20],int vasio)
{
    int x[4],y[4],i,j,comp;


    x[0]=pis.posx; //se separan las x ya que no varían durante la caida
    for(i=1;i<4;i+=1)
    {
        x[i]=x[0]+pis.rposx[i-1];
    }

    comp=1;
    i=0;
    while(comp==1)//comprueba caídas sencillas en cadena hasta que el comprobador cambia
    {
        y[0]=pis.posy+i;//asignacion de i caídas sencillas
        for(j=1;j<4;j+=1)
        {
            y[j]=y[0]+pis.rposy[j-1];
        }
        for(j=0;j<4;j+=1)
        {
            if((mat[x[j]][y[j]]!=vasio)||y[j]>19)//comprobación
            {
                comp=0;
            }
        }

        i+=1;
    }
    pis.posy+=(i-2);//reajuste a la última posición posible

        return pis;
}
```


## Rotaciones

 ```c
int canrotate(int mat[][20],int fil,int col,pieza pis,char dir,int vasio)
```

Comprueba que la pieza puede rotar en la dirección elegida.

Inicia calculando las posiciones de los bloques no centrales resultantes de una rotación hacia la derecha. Para el giro a la derecha el cambio es     
(x,y)->(-y,x)

Hace lo mismo con el giro a la izquierda. El cambio es (x,y)->(y,-x)

Por último comprueba que las coordenadas resultantes de una rotación en la dirección elegida están vacías y no superan los límites de la zona de juego. 
Si devuelve un 0 no puede girar, en caso contrario dará 1.


 ```c
pieza rot(pieza pis,char dir)
```

Rota la pieza hacia la dirección elegida.

Guarda de coordenadas relativas.

Ejecuta el giro a la derecha o izquierda

 ```c
pieza giro(pieza pos, int matestado[][20], int fil, int col, char rotdir, int vasio)
```

En caso de poder girar la pieza si esta se desplazara horizontalmente, hace ambas acciones.

Es una combinación de las funciones de movimiento lateral y las de rotación,anteriormente mencionadas.

Comprueba que la pieza pueda girar, en caso negativo comprueba hacia que dirección puede desplazarse, lo simula y vuelve a comprobar si puede girar. 
En caso afirmativo mueve y gira la pieza.


## Hold
Aunque esta función no siempre mueve la pieza, para activarla sigue el mismo patrón general.
Lo que hace esta función es guardar la pieza que controla en es momento el jugador, si ya había una pieza guardada se intercambian las posiciones(se guarda la que estaba en juego y se juega la que estaba guardada). Cuenta con un comprobador para evitar un segundo cambio hasta que la pieza haya caido.
```c
pieza hold(pieza *hold,pieza curr,int *canhold,pieza cola[],SDL_Renderer *render, SDL_Texture *textura)
```