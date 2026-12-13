# Relatório de Experimento – Opção D.1

## Comparação entre BFS e IDS (Tree-Search)

**Equipe:**
- Ana Nínive Ribeiro de Oliveira
- Bruno Leonardo Assis Pimentel
- Everton Luan Gomes Batista
- Letícia Gomes da Silva

## 1. Pergunta de pesquisa

Como o aumento do tamanho do grid afeta o desempenho dos algoritmos BFS e IDS em relação à quantidade de nós gerados, ao tamanho máximo da fronteira e ao tempo de execução?

## 2. Explicação dos experimentos

Foram utilizados os algoritmos BFS (Busca em Largura) e IDS (Busca por Aprofundamento Iterativo), ambos na versão Tree-Search, sem controle de estados visitados.

As variáveis independentes foram o algoritmo de busca e o tamanho do grid. Foram avaliados grids de dimensões 3×3, 4×4, 5×5, 6×6 e 7×7, sem obstáculos, sem movimentos diagonais e com custo unitário por movimento.

O estado inicial foi definido como `(0, 0)` e o objetivo como `(N-1, N-1)`. Cada algoritmo foi executado uma vez para cada tamanho, sob as mesmas configurações.

As métricas avaliadas foram:

- Quantidade de nós gerados;
- Tamanho máximo da fronteira, como indicador do consumo de memória;
- Tempo de execução em segundos.

## 3. Resultados

| Grid | Algoritmo | Nós gerados | Fronteira máxima | Tempo (s) |
| :---: | :---: | ---: | ---: | ---: |
| 3×3 | BFS | 103 | 67 | 0,00086 |
| 3×3 | IDS | 52 | 7 | 0,00062 |
| 4×4 | BFS | 1.208 | 833 | 0,00913 |
| 4×4 | IDS | 429 | 11 | 0,00375 |
| 5×5 | BFS | 15.457 | 10.967 | 0,13350 |
| 5×5 | IDS | 4.759 | 17 | 0,04127 |
| 6×6 | BFS | 206.848 | 148.918 | 1,87636 |
| 6×6 | IDS | 59.988 | 22 | 0,47963 |
| 7×7 | BFS | 2.844.905 | 2.066.847 | 18,51851 |
| 7×7 | IDS | 797.676 | 28 | 4,34974 |

### Nós gerados

![Nós gerados](./grafico_nos_gerados.png)

### Tamanho máximo da fronteira

![Fronteira máxima](./grafico_fronteira_maxima.png)

### Tempo de execução

![Tempo de execução](./grafico_tempo_execucao.png)

## 4. Conclusão

Ambos os algoritmos encontraram soluções ótimas em todos os grids avaliados. Entretanto, o IDS apresentou melhores resultados nas três métricas. A maior diferença ocorreu no tamanho máximo da fronteira, pois o BFS armazena os nós que aguardam exploração por nível, enquanto o IDS realiza buscas com limites de profundidade.

Mesmo repetindo buscas, o IDS gerou menos nós e apresentou menor tempo de execução. Isso pode ser explicado pela limitação de profundidade e pela diferença na ordem de exploração dos nós. Portanto, para as condições avaliadas, o IDS apresentou melhor desempenho conforme o tamanho do grid aumentou. Os tempos obtidos podem variar conforme o ambiente de execução.
