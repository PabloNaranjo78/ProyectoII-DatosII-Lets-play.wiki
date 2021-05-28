## La lista enlazada como salida general

Para estandarizar las salidas de datos en todo el código y, a su vez, con el fin de solucionar las búsquedas en Pathfinding A*, se utiliza una lista enlazada simple con algunas funciones personalizadas para almacenar y operar distintos datos. Esta lista contiene todas las funciones básicas de agregación, eliminación, búsqueda por index y muestra de elementos en pantalla. 

    void LinkedList::addValue(int id) {
        this->length++;
        if (this->head == NULL){
            this->head = new Node(id);
        }else{
            Node * tmp = this->head;
            while (tmp->next != NULL){
                tmp = tmp->next;
            }
            tmp->next = new Node(id);
        }
        cout << "Node added" << endl;
    }


El nodo es bastante simple, ya que únicamente contiene un identificador y la posibilidad de añadir un nodo padre (especificado como una posición relativa, para efectos de la matriz de Pathfinding A*).

    class Node {
    public:
        Node * next;
        int id;
        int parent;
        /**
         * Constructor de la clase
         * @param id identificador del nodo
         */
        Node(int id);
    };

## Pila de fines específicos para Backtracking

Con el fin de apilar resultados y eliminar estos cuando los caminos no son los deseados, se utiliza un pila simple en backtracking, con funciones completamente dedicadas a la aplicación de este algoritmo. De esta forma, se define un híbrido entre lista enlazada y pila que permite las operaciones básicas de una lista-pila, como lo son el push (agregación) y el pop (eliminación).


    LLNode* BTLinkedList::getLastElement() {
        LLNode *temp = thisData;
        thisData = thisData->prev;
        return thisData;
    }

Su nodo se basa en almacenar las matrices que contienen los posibles caminos que serán recorridos o descartados en la solución del algoritmo.

    void LLNode::setData(int _data[9][9],string _movement,int mov) {
        memcpy(data,_data,sizeof(int)*9*9);
        movement = _movement;
        posMove = mov;
    }