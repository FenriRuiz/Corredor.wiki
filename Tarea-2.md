# Clase Estado:
## Posición Actual del nodo : graph.node.posicionActual
## Nodos por recorrer : Array
## Identificador : MD5(posicion + nodos)

# Clase Espacio de Estados:
## Input: *.graphml
## Sucesores(estado): [(Accion, nuevoEstado, Coste),...]
###    > _acción: estoy en id origen y voy a id destino_
###    > _estadoNuevo: el estado(destino) en acción_
###    > _costeAccion: length de la arista_
## * esta(estado) : true or false si estado se encuentra en sucesores.nuevoEstado

# Clase Problema
## Input: JSON (graphml y EstadoInicial)
## Atributos: EspacioEstados y Estado Inicial (obtenidos del JSON)
## * esObjetivo(estado) : True or False si la lista de estados por recorrer es empty

# Clase Nodo del árbol de búsqueda
## Acceso al Padre (ultimo nodo visitado)
## * Estado: estadoActual
## * Coste: Longitud desde nodo inicial hasta el nodo actual
## * Accion: vengo de "Nodo Padre" y estoy en "Actual"
## * p: numero de nodos recorridos
## * f: ordenar frontera

# Clase Frontera
## Atributos: lista de nodos adyacentes
## * CreaFrontera() : constructor vacío con un criterio de ordenación
## * Insertar(nodoArbol)
### > Añade un nodoArbol a la frontera
## * Elimina() : return primer nodo y lo elimina
## * EsVacia() : true or false

