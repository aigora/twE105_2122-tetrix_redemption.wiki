# Fondo
Para cargar el fondo se usa la función scene.
```c
void scene(SDL_Renderer *Render,SDL_Window *Ventana,SDL_Texture *Textura,char path[])//Para pintar fondos y escenarios
{
      SDL_SetRenderDrawColor( Render, 0xFF, 0xFF, 0xFF, 0xFF ); //Se pone el color del render en blanco


        SDL_Surface *SupCarg = SDL_LoadBMP(path); //Se carga el fondo
            if( SupCarg == NULL ) //Se comprueba si se ha guardado bien el fondo
            {
                printf( "No se pudo cargar la imagen: %s SDL Error: %s\n", path, SDL_GetError() );
            }
            else
            {
                Textura = SDL_CreateTextureFromSurface( Render, SupCarg ); //Se aplica el fondo sobre la textura
                if(  Textura == NULL ) //Se compueba si la textura ha cogido el fondo
                {
                    printf( "No se pudo cargar crear la textura SDL Error: %s\n", SDL_GetError() );
                }
                SDL_FreeSurface( SupCarg );


                    SDL_RenderCopy( Render, Textura, NULL, NULL ); //Se coloca la textura sobre el render
                    SDL_RenderPresent( Render ); //Se actualiza el Render
            }
}
```


# Pieza y Previsualización
Se usa una función para pintar la pieza y otra para la previsualización, esta última se la llama dentro de la anterior 
```c
void pintapiece(pieza curr,pieza old,int mat[][20],int vasio,SDL_Renderer *render) //Saca la pieza con la que se está jugando por pantalla
{
    int i,x1,y1,x[4],y[4];
    SDL_Rect filrect;
    filrect.w=50;
    filrect.h=50;

    piecepreview(old,mat,vasio,255,1,render);//borrado de la antigua preavisualización
    piecepreview(curr,mat,vasio,128,0,render);//nueva previsualización

    SDL_SetRenderDrawColor(render,0,0,0,255);//se escoje el negro para borrar la antigua posición de la pieza

    x[0]=old.posx;//asignado de antigua posición
    y[0]=old.posy;
    for(i=1;i<4;i+=1)
    {
        x[i]=(old.posx+old.rposx[i-1]);
        y[i]=(old.posy+old.rposy[i-1]);
    }


    for(i=0;i<4;i+=1)//borrado de antigua pieza
    {
        x1=710+50*(x[i]);
        y1=40+50*(y[i]);

        filrect.x=x1;
        filrect.y=y1;
        SDL_RenderFillRect(render,&filrect);
        SDL_RenderPresent(render);

    }

    x[0]=curr.posx; //asignación de la nueva posición
    y[0]=curr.posy;
    for(i=1;i<4;i+=1)
    {
        x[i]=curr.posx+curr.rposx[i-1];
        y[i]=curr.posy+curr.rposy[i-1];
    }

    if(curr.type=='i') //elección del color según el tipo de pieza
    {
        SDL_SetRenderDrawColor(render,51,255,255,255);
    }
    if(curr.type=='c')
    {
         SDL_SetRenderDrawColor(render,255,255,0,255);
    }

    for(i=0;i<4;i+=1)//dibujando la nueva pieza
    {
        x1=710+50*(x[i]);
        y1=40+50*(y[i]);

        filrect.x=x1;
        filrect.y=y1;
        SDL_RenderFillRect(render,&filrect);
        SDL_RenderPresent(render);

    }
}
```
```c
void piecepreview(pieza pis,int mat[][20],int vasio,int alfa,int old,SDL_Renderer *render)
```
Esta función tiene una lógica parecida a la de la caída larga, para hallar la posición del previsualizador. La variable alfa se usa para controlar la opacidad de la pieza. La variable old controla si se esta utilizando para borrar o pintar la previsuallización.


# Matriz Espacio y Estado del Juego
Para actualizar el estado del juego que esta definido dentro de la matriz matestado se utiliza la función newframe. Como esta función actualiza una matriz de 10 por 20, esta haciendo 200 renders, esto realentiza el programa por lo que solo se hará cuando sea necesario, que es cuando una pieza tiene que pasar a matestado. Todo esta contemplado dentro de la función truefall.
```c
void truefall(int matestado[][20],int matscreen[][20],int vasio,int *exit,pieza *old,pieza *pos,pieza cola[],SDL_Renderer *render,SDL_Texture *textura,int *canhold,int *p)
{
    if(canfall(matestado,10,20,*pos,vasio)==1) // hacer la pieza caer si puede
                         {
                             *pos=fall(*pos);
                         }
                         else if (canfall(matestado,10,20,*pos,vasio)==0) // si no puede caer la pieza
                         {
                             piece2mat(matestado,*pos);  //la pieza pasa a la matriz de estado
                             *pos=nextpiece(cola,4,render,textura); //se genera una nueva pieza
                             linea(matestado,10,20,vasio,p);  //se quitan las lineas que haya podido crear la nueva pieza
                             newframe(matestado,matscreen,10,20,vasio,*pos,render);//pasa matestado y pos a matscreen, y renderiza matscreen
                             *exit=endgame(matestado,10,vasio);//se comprueba que la pieza no ha podido acabar la partida
                             *old=*pos;
                             *canhold=1; //reset de hold
                         }
}
```


# Cola y Hold
El código gráfico de la cola esta en una función a parte, pero el del hold está integrado en la misma función. Ambos son muy parecidos y usan el tipo de pieza para determinar que sprite usar. Con el sprite seleccionado se define la posición y luego se muestra por pantalla.
```c
void rendercola(pieza cola[], int tam, SDL_Renderer *render,SDL_Texture *textura)
{
    int i;
    SDL_Rect cl;
    cl.w=80;
    cl.h=80;
    cl.x=1300;


    SDL_SetRenderDrawColor( render, 0xFF, 0xFF, 0xFF, 0xFF );

    for(i=0;i<tam;i++)
    {
        if(cola[i].type=='i')
        {
        char camino[50]=("sprites/i.bmp");
        SDL_Surface *SupCarg = SDL_LoadBMP(camino);

        cl.y=200+100*i;
        textura=SDL_CreateTextureFromSurface(render,SupCarg);
        SDL_RenderCopy(render,textura,NULL,&cl);
        SDL_RenderPresent(render);
        }
        if(cola[i].type=='c')
        {
        char camino[50]=("sprites/c.bmp");
        SDL_Surface *SupCarg = SDL_LoadBMP(camino);

        cl.y=200+100*i;
        textura=SDL_CreateTextureFromSurface(render,SupCarg);
        SDL_RenderCopy(render,textura,NULL,&cl);
        SDL_RenderPresent(render);
        }
    }
}
```
