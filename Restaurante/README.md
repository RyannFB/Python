# Restaurante

Simulação, em console, do fluxo de pedidos de um restaurante (o "Delizia di Pasta"). Três filas controlam cada etapa do atendimento: espera, preparo e entrega. A estrutura de dados **Fila** foi implementada do zero, como lista encadeada com nó cabeça.

## Como funciona

```
Cliente entra  →  Fila de espera  →  Fila de preparo  →  Fila de entrega  →  Pedido entregue
                  (faz o pedido)     (prato fica pronto)
```

| Opção | Ação |
|---|---|
| `e` | Insere um cliente na fila de atendimento e informa sua posição |
| `c` | Chama o cliente da frente da fila de espera, registra nome e pedido e pede confirmação. Informa a posição na fila de preparo e o tempo estimado (20 min por pedido na fila) |
| `i` | Inicia o preparo: retira o próximo pedido da fila de preparo e, quando fica pronto, envia para a fila de entrega |
| `r` | Realiza a entrega do pedido que está na frente da fila de entrega |
| `q` | Encerra o programa |

O menu exibe o estado das três filas a cada interação.

## Arquivos

| Arquivo | Função |
|---|---|
| `Fila.py` | Fila encadeada com nó cabeça (classes `No`, `Head`, `Fila` e `FilaException`). Operações: `enfileirar`, `desenfileirar`, `elementoDaFrente`, `busca`, `elemento`, `estaVazia` e `len` |
| `Pedido.py` | Representa um pedido (nome do cliente e prato) |
| `Pessoa.py` | Representa uma pessoa (nome, dinheiro e idade) |
| `Restaurante.py` | Gerencia as três filas e move os pedidos entre elas |
| `mainRestaurante.py` | Programa principal com o menu interativo |

## Como executar

Requisito: Python 3 (não usa bibliotecas externas). O menu usa cores ANSI, então prefira um terminal que as suporte.

```bash
python mainRestaurante.py
```

## Conceitos praticados

- Estrutura de dados fila (FIFO) com lista encadeada
- Orientação a objetos: encapsulamento, `@property` e métodos especiais (`__str__`, `__len__`, `__eq__`)
- Exceções personalizadas (`FilaException`, `RestauranteException`)
- Separação de responsabilidades entre estrutura de dados, regras do restaurante e interface
