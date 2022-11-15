# Respostas dos exercícios da Aula Assíncrona(14/11/2022):

## Questão 1: No contexto geral, qual a importância de cada tipo de estrutura de dados citada na apresentação no dia a dia dos programadores? Cite exemplos. 

**Resposta:** As estruturas de dados são muito utilizadas para o funcionamento eficiente e eficaz de diversos softwares, pois permitem a administração de uma grande quantidade de informações, como também assumem a função de organizar, relacionar e distribuir os diferentes tipos de dados em um determinado software.

Nesse sentido, cada tipo de estrutura de dados é usado para especificar e executar operações distintas, em vários níveis de complexidade, mas sempre com a finalidade de resolver um problema específico da maneira mais eficiente possível. 
Dessa forma, eles estão presentes em funções como inserir ou excluir um item; localizar na web um elemento específico; classificar itens em uma ordem escolhida ou ainda percorrer itens da estrutura para visualização total e etc.

## Questão 2: Responda cada Interview Question do vídeo com códigos (disponíveis no seu repositório) na linguagem da sua escolha. 

 
### Array:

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

### Stacks:

### Queues:

### Trees:

### Hash Tables:
