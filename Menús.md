# Menú
Nada mas se abre el programa se ejecuta la función menu.
```c
int menu(int *cargar,int *replay)
```
Esta función ofrece 5 opciones:
- Puntuación
- Controles
- Nueva partida 
- Cargar partida
- Salir
Para elegir una opción se indican los valores char que espera. Al recibir un valor correcto un switch case ejecuta el código correspondiente.
1 Puntuación: Lee el fichero con las puntuaciones guardadas y lo muestra, luego vuelve a mostrar las opciones disponibles ya que no sale del menú.
2 Controles: Muestra todos los player inputs durante el juego y lo que hacen.
3 Nueva partida: Sale del menú poniendo la variable cargar a 0, haciendo que en la inicialización se queden todas las variables del juego acordea al comienzo de una partida.
4. Nueva partida: Sale del menú poniendo cargar a 1, haciendo que en la inicialización las variables del juego queden como las que hay guardadas en los ficheros de la carpeta Guardado.
5. Salir: Sale del menú dejando la variable replay a 0 haciendo que se cierre el programa.
# Menu de Pausa
Cuando se presiona la tecla de escape, se cierra la ventana del juego para mostrar este menú.
```c
if(evento.key.keysym.sym==SDLK_ESCAPE)
                 {
                    SDL_DestroyWindow(ventana);//se cierra la ventana
                    SDL_DestroyTexture(textura);
                    SDL_DestroyRenderer(render);

                    exit=pausa(matestado,pos,holdedpiece,cola,puntuacion);//menu de pausa

                    if(exit==0)//solo se reinicia la ventana si se va a seguir jugando
                    {
                        SDL_Init(SDL_INIT_EVERYTHING);
                        ventana = SDL_CreateWindow( "Tetrix.exe", SDL_WINDOWPOS_CENTERED, SDL_WINDOWPOS_CENTERED, 1920, 1080, SDL_WINDOW_SHOWN );
                        render= SDL_CreateRenderer( ventana, -1, SDL_RENDERER_ACCELERATED );
                        scene(render,ventana,textura,"sprites/Tetrix_Background.bmp");
                        canhold=0;
                        pos=hold(&holdedpiece,pos,&canhold,cola,render,textura);
                        newframe(matestado,matscreen,10,20,empty,pos,render);
                        rendercola(cola,4,render,textura);

                        past=now; // para evitar un salto repentino tras la pausa
                    }
                 }
```
Este menu tiene cuatro opciones:
- Continuar: Sale del menu y reanuda la partida.
- Guardar: Guarda las variables del juego en el estado en el que esten en ese momento. Se guardan en los ficheros de la carpeta de Guardado
- Puntuacion: Muestra las puntuaciones guardadas en el fichero de Highscores.txt
- Salir: Sale del menú poniendo la variable exit a 0, lo que provoca que se acabe la partida.
# Acabar la Partida
Cuando el jugador pierde se eje cuta el siguiente código:
```c
     SDL_DestroyWindow(ventana);//cierra la ventana
     SDL_DestroyTexture(textura);
     SDL_DestroyRenderer(render);
    
     i=0;
     while(i==0)//Guardar puntuación
     {
         printf("Desea guardar la puntuacion? (y) (n) \n Su puntuacion: %i \n",puntuacion);
         scanf("%c%c",&guardarpuntuacion,&guardarpuntuacion);//al dale al enterdetecta un segudo char y hace dos veces el ciclo
         if(guardarpuntuacion=='y')
         {
             appendscore(puntuacion);
             i=1;
         }
         if(guardarpuntuacion=='n')
         {
             i=1;
         }
     }
     while(exit==1&&i==1)//crear una partida nueva  o salir
        {
            printf("Nueva partida? y (si) n (no)\n");
            scanf("%c%c",&replayc,&replayc);
            if(replayc=='y')
            {
                i=0;
            }
            if(replayc=='n')
            {
                replay=0;
                i=0;
            }
     }
     if (replay!=0)//si se ha elegido partida nueva 
     {
         exit=0;//se vuelve a poner la variable salir a 0
     }
```
