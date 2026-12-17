# Projeto Final: Central de Jogos

Sistema de busca de jogos em linha de comando. O programa lê um dataset em CSV com mais de 1.000 jogos de computador, armazena os dados em uma **árvore binária de busca** e permite pesquisar, filtrar e consultar estatísticas.

## Funcionalidades

| Opção | Ação |
|---|---|
| `p` | Pesquisar jogo pelo nome |
| `l` | Listar jogos por sistema operacional |
| `d` | Listar jogos por ano de lançamento |
| `y` | Ver quantos jogos foram lançados em cada ano |
| `o` | Ver o sistema operacional mais utilizado |
| `q` | Ver a quantidade de jogos armazenados |
| `s` | Sair |

Detalhes:

- **Pesquisa por nome:** a busca na árvore ignora maiúsculas e minúsculas. Se não houver correspondência exata, o sistema sugere jogos cujo nome começa com as mesmas três letras da pesquisa (comparadas com `Levenshtein.distance`).
- **Histórico de pesquisas:** as 5 pesquisas mais recentes aparecem no menu. Ele é implementado com a estrutura de dados pilha.
- **Tratamento do CSV:** o conversor lida com campos entre aspas que contêm vírgulas e padroniza as datas, escritas em inglês (`June 24, 2015`), para o formato `DD/MM/AAAA`. Quando o dataset informa só o ano, o dia e o mês aparecem como `XX`.

## Dataset

Arquivo `computer_games.csv`, com as colunas: `Name`, `Developer`, `Producer`, `Genre`, `Operating System` e `Date Released`.

## Arquivos

| Arquivo | Função |
|---|---|
| `main.py` | Programa principal: carrega os dados e exibe o menu |
| `CentraldeJogos.py` | Reúne os jogos em uma árvore e implementa pesquisas, filtros e contagens |
| `Jogo.py` | Classe que representa um jogo (nome, desenvolvedor, produtora, gênero, sistema e data). A comparação entre jogos é feita pelo nome |
| `ConversorCSVemLista.py` | Leitura do CSV e padronização das linhas e das datas |
| `BinarySearchTree.py` | Árvore binária de busca: inserção, busca, remoção, percursos (pré, em e pós-ordem), balanceamento e iterador. Baseada em código com autoria de Alex Cunha, indicada no cabeçalho do arquivo |
| `Pilha.py` | Pilha encadeada |
| `HistoricoSearch.py` | Histórico de pesquisas com limite de itens, construído sobre a pilha |
| `computer_games.csv` | Dataset de jogos |

## Como executar

Requisitos: Python 3 e a biblioteca Levenshtein.

```bash
pip install Levenshtein
python main.py
```

Execute dentro da pasta `Projeto final`, pois o programa lê o `computer_games.csv` pelo caminho relativo.

## Conceitos praticados

- Árvore binária de busca (inserção, busca, remoção, percursos e balanceamento)
- Pilha e sua aplicação em um histórico com limite
- Leitura e tratamento de arquivos CSV
- Orientação a objetos e sobrecarga de operadores de comparação

## Contribuidores

Projeto desenvolvido em grupo:

- [PauloAnt](https://github.com/PauloAnt)
- [rodrigoPadi](https://github.com/rodrigoPadi)
- [RyannFB](https://github.com/RyannFB)

## Licença

Distribuído sob a licença MIT.
