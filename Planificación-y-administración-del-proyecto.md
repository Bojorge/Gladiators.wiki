
### I. Lista de features e historias de usuario identificados de la especificación.

```
Historias de Usuario:

- Jugador
Como usuario quiero tomar torres y colocarlas en la zona de intimidación
Como usuario quiero ver las caracteristicas de las torres
Como usuario quiero ser notificado cuando el juego termine

- Servidor
Como usuario quiero que genere una población de gladiadores y torres.
Como usuario quiero que genere individuos con atributos aleatorios para cada población
Como usuario quiero que se envíen las poblaciones de torres y gladiadores mediante una interfaz REST API al cliente
Como usuario quiero que se le aplique una función fitness a ambas poblaciones 

- Cliente
Como usuario quiero recibir las poblaciones enviadas por el servidor
Como usuario quiero que se muestre la interfaz gráfica del juego
Como usuario quiero que se envié la población de gladiadores a través de la zona de intimidación
Como usuario quiero que se genere una estadística del ranking de los individuos con mejor desempeño en la zona de intimidación y se envié al servidor
Como usuario quiero que en la zona de intimidacion los gladiadores puedan evadir las torres y sigan el camino hacia el coliseo
Como usuario quiero que las torres ataquen, por medio de flechas, al gladiador según el alcance que estas posean