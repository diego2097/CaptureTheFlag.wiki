
# Capture the flag 

## Autores 

- Cristian David Lopez Arevalo - [cdavidd](https://github.com/cdavidd)
- Daniel Mauricio Cifuentes Ramirez - [dcifuentesR](https://github.com/dcifuentesR) 
- Diego Alejandro Corredor Tolosa - [diego2097](https://github.com/diego2097)

## Resumen 
Juego de plataformas basado en capturar la bandera, varios jugadores compiten por llegar antes que los demás a esta, utilizando su habilidad y destreza manejando los poderes encontrados en el mapa para su beneficio.

## Descripción 

Juego multijugador web, de plataformas,  donde cada jugador debe competir por capturar la bandera del mapa. En el mapa se encontraran poderes distribuidos aleatoriamente que cada jugador puede obtener para así afectar el rendimiento de los demás o beneficiarse de estos para así mejorar sus probabilidades de conseguir la bandera, cada jugador tendra 100 puntos de vida donde al morir reaparecerán después de 3 segundos, tambien tendra un contador de puntos que ira aumentando dependiendo de cuanto tiempo dure con la bandera, cada partida contara con maximo 5 jugadores y minimo 2. Este juego se desarrollara en java para el backend, html5 y javascript para el frontend y maven para gestionar el proyecto.

## Controles
### Movimiento del jugador:
- Salto: w
- Izquierda: a
- Derecha: d

### Mira:
- Apuntar: Mouse
- Disparo: click derecho

## Poderes
### Contra el enemigo
- disparo: Todos tienen el este poder el cual inflige 20 puntos de daño.
- Gancho: Cuando un cazador utiliza este poder lanza un gancho que atrapa a otro jugador y lo atrae a su posición e inflige 40 puntos de daño.
- Destrucción: Este poder derriba una plataforma seleccionada.
- Congelar: Este poder congela a un jugador por 2 segundos e inflige 30 puntos de daño.
- Invertir: Este poder invierte los controles de movimiento del jugador por 3 segundos.
- Empujar: Este poder empuja al jugador/es que estén en el área de efecto.
- Headshot: Este poder mata de un tiro al enemigo.

### Beneficio
Estos poderes se encuentran en forma de frasco en el mapa dando los siguientes beneficios:
- Cura: Cura al personaje 20 puntos de vida.
- Velocidad: Este poder aumenta la velocidad del jugador en un 50%.
- SuperSalto: Este poder duplica la capacidad de salto del jugador.

## Imágenes

### Diagrama de clases

 ![alt text](https://github.com/diego2097/CaptureTheFlag/blob/master/pictures/Diagrama%20de%20clases.PNG)

### Diagrama de componentes

 ![alt text](https://github.com/diego2097/CaptureTheFlag/blob/master/pictures/Component-Diagram.png)

### Diagrama de base de datos

 ![alt text](https://github.com/diego2097/CaptureTheFlag/blob/master/pictures/DataBase.png)

### Modelo del juego

![alt text](https://github.com/diego2097/CaptureTheFlag/blob/master/pictures/fondo-negro-2.jpg)
## Historias de usuario 
- [taiga](https://tree.taiga.io/project/dcifuentesr-capture-the-flag-arsw-2019-2/backlog)


## Licencia
- GNU General Public License v3.0
