
Como se indica en el diagrama de flujo, lo primero q se ve al iniciar el programa es el menú principal, donde el usuario veras las 3 opciones que puede elegir. Las opciones son jugar, instrucciones y salir

En el programa se ha utilizado 1 librería, [Escape.h](https://github.com/aigora/twE105_2122-el_mate_del_loco/blob/master/Codigo/Escape.h)  para organizar las distintas pruebas y funcionalidades.

Para la gran mayoria de mensajes que imprime el juego en pantalla se han utilizado ficheros para tener una manera mas eficiente y sencilla de actualizar los textos ademas de una lectura de codigo mas sencilla.

# Menu principal

En la siguiente imagen se muestra lo que el usuario ve al ejecutar el programa.

<img width="748" alt="Captura de Pantalla 2022-05-27 a las 23 21 57" src="https://user-images.githubusercontent.com/79969541/170790961-82529b3e-25de-46b6-86ee-88109aa2e44e.png">


# Pruebas

### 1.Mesa
En esta prueba al jugador se le muestran tres opciones entre las que tendra que elegir, en una de ellas hallará una clave de gran importancia para el juego, en otra no encontrara nada y en la tercera encontrara una brujula  que le sumara 30 puntos

EL codigo que implementa esta prueba es el siguiente

![image](https://user-images.githubusercontent.com/79969759/170783566-d2786345-0147-4657-93a4-93bab13142cd.png)


### 2.Ahorcado
Esta prueba consiste en el clasico juego del ahorcado en la cual el jugador tendra 8 intentos para averiguar la palabra, penalizando los fallos con 5 puntos cada uno. Una vez alcanzados los 8 fallos, se dara por perdida la prueba

En esta imagen vemos la parte del codigo que imprimira cuando acierte el jugador las letras

![image](https://user-images.githubusercontent.com/79969759/170783218-7bd89b74-d068-4e01-b1f2-cef1ca790020.png)


### 3.Caja fuerte
En esta prueba sencillamente el juego le va a pedir al usuario una clave, y le ofrecera dos opciones; volver a la habitacion para buscar esa clave en el caso de que no la haya encontrado o podra ingresar la clave si la sabe o quiere aventurarse a adivinarla, el usuario tendra 3 intentos. Si el jugador fallara tres veces habra perdido el juego indistintamente de los puntos que haya obtenido

![image](https://user-images.githubusercontent.com/79969759/170782983-09cb308b-cf3c-4f8d-8f0f-dceca3fafdbe.png)

![image](https://user-images.githubusercontent.com/79969759/170783148-aaa82f0d-dfa0-4275-870d-80f12c06e0a6.png)


### 4.Test pirata

Esta prueba consta de un sencillo test de 10 preguntas sobre piratas del caribe. Cada pregunta consta de tres posibles respuestas con una unica opcion valida. Cada acierto sera premiado con 5 puntos y los fallos no restarán


Fichero con las preguntas:

![image](https://user-images.githubusercontent.com/79969759/170781418-9bf7de1c-618f-4224-a369-7741c435bef2.png)

Fichero de las opciones
![image](https://user-images.githubusercontent.com/79969759/170781518-33b4ec99-1090-4d74-9c5d-778b0cc8e1a8.png)


### 5.Test calculo

Esta prueba consta de un sencillo test de 5 preguntas sobre diferentes ecuaciones u operaciones matematicas.El jugador debera ingrsar la solucion por teclado, obviamente solo existe una solución valida. Cada acierto sera premiado con 5 puntos y los fallos no restarán

Fichero de las preguntas de calculo:


![image](https://user-images.githubusercontent.com/79969759/170781090-0bb306e4-4575-4fb3-b4e3-4b0e5b570520.png)


### 6.Baul

En esta prueba al jugador se le da a elegir entre el ron y el agua, en caso de elgir la primera opcion obtendra 30 puntos, y el jugador no podra volver a realizar esta prueba evitando asi el fraude. En cambio si elige la opcion del agua se le restaran 5 puntos.

En este trozo de codigo vemos como implemeta las dos opciones

![image](https://user-images.githubusercontent.com/79969759/170782012-70d09a13-89e9-4732-80da-ab0751acb93e.png)


### 7.Random
Esta prueba consiste en adivinar en 10 intentos un numero comprendido entre 1 y 30, cada error restara 5 puntos

En la siguiente imagen se ve que implementamos para esta prueba la funcion `Rand`

![image](https://user-images.githubusercontent.com/79969759/170782630-cfefc15b-9892-47a2-b01e-c1f0c10812f7.png)


