## GameCardUNO

Este juego consiste en un enfrentamiento entre 3 CPU y 1 jugador, de donde tienes que seleccionar una carta adecuada en la mesa y asi consecutivamente, el jugador que se quede sin cartas, es el ganador.

## Instrucciones

Cada jugador obtiene 7 cartas en su mesa, aparecerá una carta random en el mazo y los jugadores escogeran sus cartas por el color/número adecuado, en cada turno los jugadores tendrán que elegir sus cartas correctamente hasta vaciar sus cartas por completo.

## Cartas especiales:
- ROBA2: El siguiente jugador roba 2 cartas y pierde su turno.
- ROBA4: El siguiente jugador roba 4 cartas y pierde su turno.
- REVERSA: Cambia al sentido contrario de todos los turnos.
- SALTO: Anula el turno del siguiente jugador.
- COMODIN (CAMBIO_COLOR): El jugador eligirá un color distinto (rojo, amarllo, verde y azúl) y el siguiente tendrá que usar una carta del color indicado.

## Mejoras en la actualización 3.0 (10/04/2026)
- Mejoras en las cartas "REVERSA Y SALTO".
- Se implementó 3 CPU's más al combate
- Se añadio todas las reglas básicas del juego de cartas UNO.
- El código ha sido refactorizado.

## Diagrama UML (Versión 3):
![image alt](https://github.com/KogaminisYTMX05/GameCardUNO_new/blob/7cc8de1ebb82d7cd9a1a735e4ad93310886e3658/uml_diagram/uml_complete_3.png)

## Mejoras en la actualización 2.0 (17/03/2026)
* Implementación de comandos con restricción:
- Al añadir un valor negativo (ejemplo: -4) la jugada no se altera y no pierde turno.
- Al NO tener cartas jugables el usuario P1 puede robar cartas de forma manual al poner "NO", si hay cartas jugables, no es válido y no pierde turno.
- El jugador tiene que decir UNO cuando este tenga una sola carta, sanción al no decirlo: Robar 1 carta.
- Se implementó las cartas especiales (ROBA 2, ROBA 4, SALTO, REVERSA, COMODIN (cambio de color)).

## Diagrama UML (Versión 2):
![image alt](https://github.com/KogaminisYTMX05/GameCardUNO_new/blob/7cc8de1ebb82d7cd9a1a735e4ad93310886e3658/uml_diagram/uml_complete_2.png)

## Mejoras en la actualización 1.1 (09/03/2026)
* Implementación de comandos con restricción:
- Al añadir un valor negativo (ejemplo: -4) la jugada no se altera y no pierde turno.
- Al NO tener cartas jugables el usuario P1 puede robar cartas de forma manual al poner "NO", si hay cartas jugables, no es válido y no pierde turno.
- Esta versión NO cuenta con cartas especiales.

## Diagrama UML (Versión 1.1):
![image alt](https://github.com/KogaminisYTMX05/GameCardUNO_new/blob/7cc8de1ebb82d7cd9a1a735e4ad93310886e3658/uml_diagram/uml_complete_1.png)
