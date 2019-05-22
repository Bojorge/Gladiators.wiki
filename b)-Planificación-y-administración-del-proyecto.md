
### I. Lista de features e historias de usuario identificados de la especificación.

```
Historias de Usuario:

- Jugador
1. Como usuario quiero tomar torres y colocarlas en la zona de intimidación.
2. Como usuario quiero ver las características de las torres.
3. Como usuario quiero ser notificado cuando el juego termine.

- Servidor
4. Como usuario quiero que genere una población de gladiadores y torres.
5. Como usuario quiero que genere individuos con atributos aleatorios para cada población.
6. Como usuario quiero que se envíen las poblaciones de torres y gladiadores mediante una interfaz REST API al cliente.
7. Como usuario quiero que se le aplique una función fitness a ambas poblaciones.

- Cliente
8. Como usuario quiero recibir las poblaciones enviadas por el servidor.
9. Como usuario quiero que se muestre la interfaz gráfica del juego.
10. Como usuario quiero que se envié la población de gladiadores a través de la zona de intimidación.
11. Como usuario quiero que se genere una estadística del ranking de los individuos con mejor desempeño en la zona de intimidación y se envié al servidor.
12. Como usuario quiero que en la zona de intimidación los gladiadores puedan evadir las torres y sigan el camino hacia el coliseo.
13. Como usuario quiero que las torres ataquen, por medio de flechas, al gladiador según el alcance que estas posean.

```
### II. Distribución de historias de usuario por criticalidad y secuencia.
#### I. Historias de usuario por Criticalidad.
```
- Alta:

Jugador:
1. Como usuario quiero tomar torres y colocarlas en la zona de intimidación.

Servidor: 
4. Como usuario quiero que genere una población de gladiadores y torres.
5. Como usuario quiero que genere individuos con atributos aleatorios para cada población.
7. Como usuario quiero que se le aplique una función fitness a ambas poblaciones.

Cliente:
9. Como usuario quiero que se muestre la interfaz gráfica del juego.
10. Como usuario quiero que se envié la población de gladiadores a través de la zona de intimidación.
11. Como usuario quiero que se genere una estadística del ranking de los individuos con mejor desempeño en la zona de intimidación y se envié al servidor.
12. Como usuario quiero que en la zona de intimidación los gladiadores puedan evadir las torres y sigan el camino hacia el coliseo.


-Media:

Jugador:
2. Como usuario quiero ver las características de las torres.

Servidor: 
6. Como usuario quiero que se envíen las poblaciones de torres y gladiadores mediante una interfaz REST API al cliente.

Cliente:
8. Como usuario quiero recibir las poblaciones enviadas por el servidor.
13. Como usuario quiero que las torres ataquen, por medio de flechas, al gladiador según el alcance que estas posean.

-Baja:

Jugador:
3. Como usuario quiero ser notificado cuando el juego termine.

``` 
![]
(https://github.com/Bojorge/Gladiators/blob/master/Tablas%20de%20historias%20de%20usuario/Estudio%20de%20Criticalidad.png)


#### II. Análisis de secuencia de usos.
```

-Muy a menudo:

Jugador:
1. Como usuario quiero tomar torres y colocarlas en la zona de intimidación.

Cliente:
9. Como usuario quiero que se muestre la interfaz gráfica del juego.
12. Como usuario quiero que en la zona de intimidación los gladiadores puedan evadir las torres y sigan el camino hacia el coliseo.
13. Como usuario quiero que las torres ataquen, por medio de flechas, al gladiador según el alcance que estas posean.

-A menudo:

Servidor:
4. Como usuario quiero que genere una población de gladiadores y torres.
5. Como usuario quiero que genere individuos con atributos aleatorios para cada población.
6. Como usuario quiero que se envíen las poblaciones de torres y gladiadores mediante una interfaz REST API al cliente.
7. Como usuario quiero que se le aplique una función fitness a ambas poblaciones.

Cliente:
8. Como usuario quiero recibir las poblaciones enviadas por el servidor.
10. Como usuario quiero que se envié la población de gladiadores a través de la zona de intimidación.
11. Como usuario quiero que se genere una estadística del ranking de los individuos con mejor desempeño en la zona de intimidación y se envié al servidor.

-Rara vez:

Jugador:
2. Como usuario quiero ver las características de las torres.
3. Como usuario quiero ser notificado cuando el juego termine.

```
![]
(https://github.com/Bojorge/Gladiators/blob/master/Tablas%20de%20historias%20de%20usuario/Estudio%20de%20secuencia%20de%20uso.png)


### III. Minimal System Spam.

![]
(https://github.com/Bojorge/Gladiators/blob/master/Tablas%20de%20historias%20de%20usuario/Minimal%20system%20span.png)


### IV. Plan de iteraciones en forma de desarrollo incremental.
```

```
### V. Descomposición de cada user story en tareas.
```

i. jugador
 * Accionar torres con el mouse
 * Permitir tomar una torre con un click el mouse
 * Permitir soltar la torre en la cuadricula con un click de mouse

ii. servidor
 * Creación de una población de gladiadores
 * Asignación de atributos a cada gladiador
 * Creación de una población de torres
 * Asignación de atributos a cada torre
 * Envió de poblaciones al cliente
 * Recibir información del juego por parte del cliente
 * Analizar las estadísticas del juego
 * Realizar la función  de cruces genéticos aparir de las estadísticas analizadas
 * Creación de nuevas poblaciones con los nuevos individuos producto de los cruces genéticos 
 * Manejo de datos y comunicación mediante JSON

iii. Cliente
 * Solicitar y recibir las poblaciones enviadas por el servidor 
 * Despejar la interfaz gráfica al jugador
 * Mostrar gráficamente cada uno de los gladiadores de la población y ponerlas en la zona de intimidación
 * Mostrar gráficamente una torre y colocarla según asigne el jugador la posición
 * Hacer que el gladiador se mueva por la zona de intimidación
 * Implementar las funciones de pathfinding a cada uno de los gladiadores
 * Accionar las torres para que realicen los disparos una ves que los gladiadores entren en la zona de ataque de 
   la torre
 * Mostrar gráficamente las características de las torres y los gladiadores.
 * Recolectar información del comportamiento de los gladiadores en el juego.
 * Envió de la información obtenida al servidor
 * Manejo de datos y comunicación mediante JSON
