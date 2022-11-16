## Questão 1: No contexto geral, qual a importância de cada tipo de estrutura de dados citada na apresentação no dia a dia dos programadores? Cite exemplos. 

**Resposta:** As estruturas de dados são muito utilizadas para o funcionamento eficiente e eficaz de diversos softwares, pois permitem a administração de uma grande quantidade de informações, como também assumem a função de organizar, relacionar e distribuir os diferentes tipos de dados em um determinado software.

Nesse sentido, cada tipo de estrutura de dados é usado para especificar e executar operações distintas, em vários níveis de complexidade, mas sempre com a finalidade de resolver um problema específico da maneira mais eficiente possível. 
Dessa forma, eles estão presentes em funções como inserir ou excluir um item; localizar na web um elemento específico; classificar itens em uma ordem escolhida ou ainda percorrer itens da estrutura para visualização total e etc.

## Questão 2: Responda cada Interview Question do vídeo com códigos (disponíveis no seu repositório) na linguagem da sua escolha. 

 
### Array:

```python
def findMissing(arr, N):
   
    temp = [0] * (N+1)
 
    for i in range(0, N):
        temp[arr[i] - 1] = 1
 
    for i in range(0, N+1):
        if(temp[i] == 0):
            ans = i + 1
 
    print(ans)
 
if __name__ == '__main__':
    arr = [1, 2, 3, 5]
    N = len(arr)
 
    # Function call
    findMissing(arr, N)
```

### Linked Lists: 

```python
class Node(object):
    """
    This is a Node class.
    """

    def __init__(self, value):
        self.value = value
        self.next = None


class LinkedList(object):

    def __init__(self, head=None):
        self.head = head

    def insert_node(self, data):
        """
        :param data: Node data
        :return: None
        """
        node = Node(data)
        node.next = self.head
        self.head = node

    def display_list(self):
        current = self.head
        while current:
            print(current.value, end="->")
            current = current.next

    def delete_duplicates(self):

        current = self.head
        # This is require to keep track of the prev Node
        prev = None
        duplicate_dict = dict()
        while current:
            if current.value not in duplicate_dict:
                duplicate_dict[current.value] = None
                # Track the prev Node
                prev = current
            else:
                # When a duplicate is found assign prev Node's next to current's next
                prev.next = current.next

            current = current.next

l = LinkedList()
l.insert_node(25)
l.insert_node(35)
l.insert_node(15)
l.insert_node(32)
l.insert_node(25)
l.insert_node(80)
l.insert_node(15)
l.display_list()
print()
l.delete_duplicates()
l.display_list()
```

### Stacks e Queues:

Por que e quando pilha ou fila é usada em vez de matrizes/listas?

1. Usamos pilha ou fila em vez de arrays/listas quando queremos os elementos em uma ordem específica, ou seja, na ordem em que os colocamos (fila) ou na ordem inversa (pilha). 
2. Filas e pilhas são dinâmicas enquanto arrays são estáticos. Portanto, quando exigimos memória dinâmica, usamos fila ou pilha sobre arrays.
3. Pilhas e filas são usadas em arrays quando o acesso sequencial é necessário.
4. Para remover com eficiência quaisquer dados do início (fila) ou do final (pilha) de uma estrutura de dados.
5. Quando você quiser retirar os itens na mesma ordem em que os colocou, use uma fila (FIFO)
6. Quando você precisar trazer as coisas na ordem oposta em que foram colocadas, use uma pilha (LIFO)

Por que pilha ou fila são úteis em termos de complexidade de tempo?

Porque adicionar ou remover itens na pilha e na fila leva tempo constante, porque você sabe exatamente onde eles estão localizados.

### Trees:
```python
class Node:

    def __init__(self, chave):
        self.dado = chave
        self.esq = None
        self.dir = None


def inserir(raiz, x):
    if raiz is None:
        return Node(x)
    if x < raiz.dado:
        raiz.esq = inserir(raiz.esq, x)
    elif x > raiz.dado:
        raiz.dir = inserir(raiz.dir, x)
    return raiz


def kesimomenor(raiz):
    global k

    if raiz is None:
        return None

    esquerda = kesimomenor(raiz.esq)

    if esquerda is not None:
        return esquerda

    k -= 1
    if k == 0:
        return raiz

    return kesimomenor(raiz.dir)


def printar(raiz):
    res = kesimomenor(raiz)

    if res is None:
        print("Há menos que k nós na árvore.")
    else:
        print("O elemento é", res.dado)


if __name__ == '__main__':

    raiz = None
    chaves = [16, 11, -5, 13, 15, 18, 20]

    for x in chaves:
        raiz = inserir(raiz, x)

    k = 4

    printar(raiz)
```

### Hash Tables:

```java
import java.util.HashMap;
import java.util.Map;

public class table {
    public int[] Alteracao_HashMap(int[] numero, int numerador) {
        Map<Integer, Integer> mapaTable = new HashMap<>();

        for (int p = 0; p < numero.length; p++) {
            mapaTable.put(numero[p], p);
        }

        for (int k = 0; k < numero.length; k++) {
            int auxiliar = numerador - numero[k];
            if (mapaTable.containsKey(auxiliar) && mapaTable.get(auxiliar) != k) {
                return new int[]{k, mapaTable.get(auxiliar)};
            }
        }
        return null;
    }
}

```
