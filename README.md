# Trabalho Prático 1: Quicksort

Este repositório contém a implementação e os testes empíricos desenvolvidos para o Trabalho Prático da disciplina de **Projeto e Análise de Algoritmos (PAA)** da **Pontifícia Universidade Católica de Minas Gerais (PUC Minas)**, ministrada pelo **Prof. Walisson Ferreira de Carvalho**.

O objetivo do projeto é realizar um estudo comparativo detalhado do desempenho de três variantes do algoritmo de ordenação *Quicksort*.

## 👥 Integrantes do Grupo
* **Eduardo Alves Salgado**
* **Gabriel Batista**
* **João Pedro Reis**
* **Mariana Aram Silva**

---

## 🎯 Objetivos do Trabalho
O projeto consiste na implementação, análise experimental e comparação estatística de três versões do algoritmo *Quicksort*:
1. **Quicksort Recursivo Tradicional:** Versão clássica com pivô fixo (último elemento do subvetor).
2. **Quicksort Híbrido:** Interrompe a recursão quando os subvetores possuem menos de M elementos, finalizando a ordenação por meio do algoritmo *Insertion Sort*. O parâmetro M é determinado empiricamente.
3. **Quicksort Híbrido com Mediana de Três:** Otimização da versão híbrida que utiliza a técnica da mediana de três elementos (primeiro, elemento central e último) para a escolha do pivô, minimizando a ocorrência do pior caso em vetores já ordenados ou inversamente ordenados.

---

## 📊 Cenários de Teste e Massas de Dados
Os algoritmos são avaliados sob quatro cenários distintos com vetores de tamanho N = 1000:
* **Vetor Aleatório (Caso Médio):** Elementos gerados aleatoriamente para avaliar o desempenho geral.
* **Vetor Ordenado (Pior Caso para as versões A e B):** Força o comportamento assintótico de pior caso (O(N²)) nas implementações tradicionais devido à escolha inadequada do pivô fixo.
* **Vetor Ordenado Inversamente:** Também força o pior caso para as duas primeiras implementações.
* **Vetor com Elementos Repetidos:** Avalia a eficiência e o comportamento dos algoritmos na presença de chaves redundantes e de alta repetição.

Cada cenário é executado múltiplas vezes (10 execuções) para a extração de médias confiáveis das seguintes métricas:
* ⏱️ **Tempo de Execução:** Medido utilizando o relógio de alta precisão da máquina via `time.perf_counter()`.
* 🔄 **Número de Comparações:** Contagem das comparações fundamentais efetuadas entre chaves pelos algoritmos.
* 🔀 **Número de Trocas (Swaps):** Contagem das movimentações e trocas efetivas de posição dos elementos na memória.

---

## ⚙️ Funcionamento do Código (`QuickSort.py`)
O fluxo de execução do script principal divide-se em duas etapas automatizadas de forma transparente:

1. **Busca Empírica de M:** O programa testa valores de M no intervalo de 5 a 50 (com passos de 5) em vetores aleatórios. O valor de M que obtiver o menor tempo médio de execução é selecionado automaticamente como o limiar ideal para os testes subsequentes.
2. **Execução dos Experimentos Finais:** Utilizando o melhor M encontrado na etapa anterior, as três versões ordenam exatamente as mesmas massas de dados sob as mesmas condições experimentais. Os resultados médios de cada métrica são exibidos formatados diretamente no terminal.

---

## 🚀 Como Executar o Projeto

### Pré-requisitos
Certifique-se de ter instalado em sua máquina local:
* Python 3.10 ou superior
* Git

### Passos para Execução
1. **Clonar o Repositório:**
   ```bash
   git clone <link>
   cd TP-Quicksort

2. **Executar o Script de Testes:**
   ```bash
   python QuickSort.py
   ```

---

## 📄 Relatório Técnico (LaTeX / Overleaf)
Conforme exigido pelas diretrizes de avaliação, as análises teóricas, tabelas estatísticas e gráficos comparativos de desempenho estão consolidados em um relatório formal produzido via Overleaf.

* 🔗 **Acesse o relatório completo aqui:** https://www.overleaf.com/read/rtxgvyczptgm#98aa47