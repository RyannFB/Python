# Calendário

Classe `Data` em Python que representa uma data e valida seus valores, acompanhada de um programa de console para testá-la.

## Funcionalidades

- Criação de uma data com validação: ano maior que zero, mês entre 1 e 12 e dia compatível com o mês
- Alteração de dia, mês e ano por meio de setters que repetem a validação (por exemplo, não permite trocar para um mês que não comporta o dia atual)
- Mensagens de erro claras para entradas inválidas
- Leitura pelo teclado com repetição até que uma data válida seja digitada

## Arquivos

| Arquivo | Função |
|---|---|
| `Data.py` | Classe `Data` com validação, getters (`dia`, `mes`, `ano`) e setters (`set_dia`, `set_mes`, `set_ano`) |
| `mainData.py` | Programa principal: lê uma data, altera cada campo e imprime o resultado |

## Como executar

Requisito: Python 3 (não usa bibliotecas externas).

```bash
python mainData.py
```

## Exemplo de uso

```python
from Data import Data

data = Data(15, 8, 2024)
print(data)        # 15/8/2024

Data(31, 4, 2024)  # AssertionError: Dia inserido não está contido no mês 4
```

## Limitações conhecidas

- Fevereiro sempre tem 28 dias (anos bissextos não são tratados)
- A data é exibida sem zero à esquerda (ex.: `5/3/2024`)

## Conceitos praticados

- Orientação a objetos: encapsulamento com atributos privados e `@property`
- Validação de dados com `assert`
- Tratamento de exceções (`ValueError`, `AssertionError`)
