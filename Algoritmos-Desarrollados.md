## BP game

El Bp game consiste en un juego contra la computadora en el cual se debe anotar dos tantos para ganar. Con el fin de ayudar al jugador y al mismo tiempo darle cierto comportamiento lógico a la computadora, para hacer el juego más interesante, se hace uso de dos algoritmos capaces de encontrar caminos con ciertas condiciones, los cuales son:

### PathFinding A *: Sugerir al usuario una buena ruta

Este algoritmo rápido, preciso y eficiente se basa en el análisis de condiciones como obstáculos, lejanía con la meta deseada y esfuerzo realizado en cada movimiento para implementar una solución. En este caso, llamamos heurístico al cálculo realizado para conocer la distancia con respecto a la meta deseada. Además, este algoritmo busca aproximarse a la respuesta correcta por medio de cálculos sucesivos que buscan "el mejor vecino", haciendo uso también de un valor para los movimientos horizontales y verticales, y otro para los que involucren diagonales. 

    int PathfindingA::calculateHeuristics(int di, int dj) {
        int heuristic = abs(this->goal[0]-di) + abs(this->goal[1]-dj);
        return heuristic;
    }

Haciendo uso de esos dos algoritmos se obtiene el valor para cada sector, en este caso una posición de una matriz adyacente, con el que es posible determinar una ruta específica, cercana a la mejor, por medio de listas enlazadas que interactúan entre sí para agregar o quitar valores que pueden formar parte del camino deseado. Este proceso se repite hasta que algún nodo encuentre la meta.

    bool PathfindingA::isGoalIn(LinkedList *list) {
        bool result = false;
        for (int i=0; i<list->length; i++){
            if (list->isIn(this->matrix_names[this->goal[0]][this->goal[1]])){
                result = true;
                break;
            }
        }
        return result;
    }

### Backtracking: Buscar un camino para el tiro de la computadora

Backtracking es un algoritmo similar a un árbol, en el que, de forma metódica, se toman decisiones sucesivas que buscan aproximarse a una respuesta específica. Cada decisión se evalúa y en caso de no encontrar algo favorable, se regresa al nodo padre con el fin de buscar mejores alternativas. En este caso se procura organizar los resultados en una matriz con la siguiente simbología:
1: Camino correcto
2: Meta
3: Posición inicial
4: Obstáculos
5: Posiciones visitadas no favorables

De forma que se facilitan las evaluaciones dentro del código y facilitar el recorrido en los caminos.

    bool BackTrackingSearch::closePath(int x, int y) {
        if ((matrix[y-1][x]==1 or matrix[y-1][x]==5 or matrix[y-1][x]==4 or matrix[y-1][x]==3)
            and (matrix[y+1][x] == 1 or matrix[y+1][x] == 5 or matrix[y+1][x] == 4 or matrix[y+1][x] == 3)
            and (matrix[y][x-1] == 1 or matrix[y][x-1] == 5 or matrix[y][x-1] == 4 or matrix[y][x-1] == 3)
            and (matrix[y][x+1] ==1 or matrix[y][x+1] ==5 or matrix[y][x+1] ==4 or matrix[y][x+1] ==3)){
                return true;
        } else{
            return false;
        }
    }

## Genetic Puzzle

Tal y como su nombre lo indica, genetic puzzle realiza una reconstrucción de un rompecabezas analizando la genética de las partes que lo componen. Debido a esto, las imágenes se dividen en n cantidad de partes que representan individuos que deben aproximarse, por medio de cruces generacionales, a su posición correcta.

### Algoritmo Genético

Por medio de un proceso de evolución sistemático, en el cual se considera la aleatoriedad de la propia genética real, se busca solucionar un problema por medio de la selección natural de ciertos rasgos poblacionales favorables (genomas). Conociendo esto, en este proyecto se realiza una implementación que busca generar esta solución por medio del apareamiento de dichos genomas.

    string Genetic::create_gnome() {
        int len = this->target.size();
        string gnome = "";
        for(int i = 0;i<len;i++)
            gnome += mutated_genes();
        return gnome;
    }
Además, se utiliza una función de fitness para aproximarse cada vez más al genoma deseado.


    int Genetic::cal_fitness(Individuo ind) {
        int len = this->target.size();
        int fitness = 0;
        for(int i = 0;i<len;i++)
        {
            if(ind.chromosome[i] != this->target[i])
                fitness++;
        }
        return fitness;
    }


