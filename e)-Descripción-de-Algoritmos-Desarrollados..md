### BackTracking

El metodo de backtrack recibe una matriz cuadrada de tamaño 20 que representa la cuadricula por donde pasaran los gladiadores. Los 1 en la matriz indican que la celda esta bloqueada y no se puede pasar por ahi.
La matriz se recorre analizando en primer lugar si se puede ir en diagonal (de arriba hacia abajo y de izquierda a derecha), si no es posible analiza la posicion a la derecha y si esta tambien esta bloqueada se movera hacia abajo; si ningun movimiento de estos es posible empezara a regresarse por el camino que lleva recorrido. Para esto se usan dos listas, una en la que se guardan todas las posiciones por las que ha pasado y otra en la que se guarda el camino directo desde el inicio hasta el final sin que se deba devolver, esto ultimo es para bloquear en la matriz las celdas que no conducen a la solucion y poder implementar el backtracking


### Astar

El metodo AstarSearch recibe una matriz cuadrada de tamaño 20, la posicion desde donde se empezara el recorrido y la posicion a donde se quiere llegar (esta funcion se llama en cada posicion del recorrido del gladiador ya que se colocan torres mientras este se acerca a la meta y debe estar actualizando el camino por donde puede pasar).
Lo que A * Search Algorithm hace es que en cada paso selecciona el nodo de acuerdo con un valor ' f ' que es un parámetro igual a la suma de otros dos parámetros - ' g ' y ' h '. En cada paso, selecciona el nodo / celda que tiene la ' f ' más baja y procesa ese nodo / celda.
g = el costo de movimiento para moverse desde el punto de inicio a un cuadrado dado en la cuadrícula, siguiendo el camino generado para llegar allí. 
h = el costo de movimiento estimado para moverse desde esa casilla en la cuadrícula al destino final. Esto se conoce a menudo como la heurística, que no es más que un tipo de suposición inteligente. Realmente no sabemos la distancia real hasta que encontramos el camino, porque todo tipo de cosas pueden estar en el camino (torres por ejemplo).