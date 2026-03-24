# Animación Frame por Frame en Blender
## Introducción
En la presente práctica se desarrolló una animación mediante la técnica frame por frame, la cual consiste en la creación de una secuencia de imágenes dibujadas individualmente que, al reproducirse de manera continua, generan la ilusión de movimiento. Esta técnica es una de las bases fundamentales de la animación tradicional.
## Objetivo
Comprender y aplicar los principios básicos de la animación cuadro por cuadro, logrando representar un movimiento fluido mediante la elaboración de una secuencia de frames.
## Desarrollo

Para la realización de la animación, se partió de una idea simple: un personaje realizando un movimiento (salto). Posteriormente, se descompuso la acción en diferentes etapas:

* **Anticipación:** el personaje se prepara para el movimiento
* **Acción:** ejecución del salto
* **Punto máximo:** momento más alto del movimiento
* **Descenso:** caída del personaje
* **Aterrizaje:** regreso al estado inicial

Se diseñaron varios cuadros (frames), en los cuales se realizaron pequeños cambios progresivos en la posición del personaje para generar continuidad visual.
<img width="1536" height="1024" alt="Boceto" src="https://github.com/user-attachments/assets/7930ac7d-55ef-4075-aebe-1df63c7d8c65" />


Además, se definió un timing adecuado, de 2 a 3 segundos entre cada frame, para la reproducción de los cuadros, permitiendo que la animación se perciba de manera fluida.

Una vez definido nuestro boceto y sus características, abrimos un nuevo proyecto en Blender 2D animation.Dentro de nuestra hoja de trabajo creamos un ***Gpencil*** y abrimos 4 capas:
* Fondo: Dibujaremos el fondo.
* FondoC: Le damos color al fondo.
* Personaje: En esta dibujaremos cada posición del personaje, cada posicion debe ser dibujda en el segundo deseade del **time line***.
* PersonajeC: En esta capa colorearemos al personaje en el frame correspondiente.
<img width="688" height="482" alt="framesline" src="https://github.com/user-attachments/assets/5284ddd0-5d94-4b41-a974-84debd2d6e98" />

No importa que los dibujos queden fuera de la hoja de trabajo, los acomoderos de la siguiente forma:
* Nos posicionamso en ***Edit Mode*** y en opcion *move*, esto nos permitira seleccionar cada pose y moverla a la posicion deseada (guiabdonos de la anterior posicion), para hacerlor debemos movernos en *time line* al freme que desemos editar, el proceso se repite para cada frame.

