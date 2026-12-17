# Projetos em Python

Projetos desenvolvidos durante a graduação em Redes de Computadores (IFPB), com foco em orientação a objetos e na implementação de estruturas de dados do zero (fila, pilha e árvore binária de busca).

## Projetos

| Projeto | Descrição | Conceitos |
|---|---|---|
| [Calendário](./Calend%C3%A1rio) | Classe `Data` com validação de dia, mês e ano | POO, validação com `assert`, tratamento de exceções |
| [Restaurante](./Restaurante) | Simulação do fluxo de pedidos de um restaurante com três filas (espera, preparo e entrega) | Fila encadeada, POO |
| [Projeto final](./Projeto%20final) | Sistema de busca de jogos sobre um dataset com mais de 1.000 títulos (projeto em grupo) | Árvore binária de busca, pilha, leitura de CSV |

## Tecnologias

- Python 3
- Biblioteca [Levenshtein](https://pypi.org/project/Levenshtein/) (apenas no Projeto final)

## Como executar

```bash
git clone https://github.com/RyannFB/Python.git
cd Python
```

Cada projeto roda dentro da própria pasta:

```bash
cd Calendário
python mainData.py
```

```bash
cd Restaurante
python mainRestaurante.py
```

```bash
cd "Projeto final"
pip install Levenshtein
python main.py
```

## Estrutura do repositório

```
Python/
├── Calendário/
│   ├── Data.py
│   └── mainData.py
├── Restaurante/
│   ├── Fila.py
│   ├── Pedido.py
│   ├── Pessoa.py
│   ├── Restaurante.py
│   └── mainRestaurante.py
└── Projeto final/
    ├── main.py
    ├── CentraldeJogos.py
    ├── Jogo.py
    ├── BinarySearchTree.py
    ├── Pilha.py
    ├── HistoricoSearch.py
    ├── ConversorCSVemLista.py
    └── computer_games.csv
```

## Autor

**José Ryann Ferreira de Brito**
[GitHub](https://github.com/RyannFB) · [LinkedIn](https://www.linkedin.com/in/jos%C3%A9-ryann/)
