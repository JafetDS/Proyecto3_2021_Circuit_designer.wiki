__## **- Dijkstra:**
Este es un algoritmo el cual calcula la ruta más corta de un nodo a otro, esta ruta es la que posee el menor costo dentro del grafo. Para realizar esto se escoge un nodo inicial y un nodo a llegar, a partir del nodo inicial se compara el valor de ambos nodos adyacentes, escogiendo el que posea el menor costo de los 2, a partir de esto se cambia el nodo inicial por el en que se encuentra el algoritmo en ese entonces y se repite el proceso, manteniendo el valor del costo anterior y sumando los nuevos costos por el movimiento, todo esto hasta llegar al nodo deseado.


## **- Lectura de Netlist File:** 
Se utiliza el metodo askopenfile() de la clase filedialog en tkinter para escoger un archivo exclusivamente de tipo .cir . Eso debido a que ese es el tipo que utiliza LTSpice para los archivos Netlist. A este se le aplica el comando readlines() para convertirlo en un iterable. Una vez convertido en un iterable se procede a leer cada fila, la cuales tienen el formato: "nombre conector_a conector_b valor coordenada_x coordenada_y". Se utilizan esos datos para crear un grafo en un diccionario, el cual se traduce en un objeto grafo. Los datos de nombre y valor son utilizados para graficar los elementos electrónicos correctamente en la ventana del diseñador de circuitos


## **- Algoritmos de Ordenamiento:** 

En el proyecto se utilizaron 2 algoritmos de ordenamiento **Insertsot** y **Quiqsort**, el primero para ordenar las resistencias en orden descendente y el segundo para ordenarlos de manera ascendente.

`
    def insertsort(lista):
        for i in range(1,len(lista)):
            pos = i
            while pos > 0 and lista[pos-1] > lista[i]:
                 pos -= 1
            lista = lista[:pos] + [lista[i]] + lista[pos:i] + lista[i+1:]
         return lista
`

`

    def qsaux(lista):
        if len(lista)==1 or len(lista)==0:
            return lista
        else:
            pivote = lista[-1]
            menores = [x for x in lista[:-1] if x < pivote]
            mayores = [x for x in lista[:-1] if x >= pivote]
            return qsaux(menores) + [pivote] + qsaux(mayores)

`


