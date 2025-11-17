# 🚀 Análise de Desempenho de Algoritmos de Ordenação em C (A2)

**Status:** ✅ Entregue | **RGM:** `45313181`

---

## 1. 📋 Resumo Executivo e Métodos

O objetivo deste projeto foi conduzir uma análise comparativa de desempenho (*benchmark*) entre três classes distintas de algoritmos de ordenação, medindo **tempo de CPU** e **passos operacionais**.

### Algoritmos Testados

| Método | Complexidade Assintótica | Performance Observada | Foco Principal |
| :--- | :--- | :--- | :--- |
| **Insertion Sort** | $O(n^2)$ | Inviável para $N \ge 1000$ | Vetores **quase ordenados** ou **$N$ muito pequeno** |
| **Merge Sort** | $O(n \log n)$ (Garantido) | Confiável, mas mais lento que Quick Sort em média | **Estabilidade** e garantia de pior caso |
| **Quick Sort** | $O(n \log n)$ (Média) | Mais rápido na prática para $N$ grande | **Velocidade** e baixo número de trocas |

---

## 2. 🛠️ Configuração e Execução

### Estrutura de Arquivos

* `main.c`: Lógica principal de *benchmark* e saída CSV.
* `sorts.c`: Implementação dos algoritmos (`insertion_sort`, `merge_sort`, `quick_sort`).
* `sorts.h`: Definições de `Metrics` e macros de contagem.

### Compilação e Uso

Para compilar, utilize a otimização mínima (`-O1`) para garantir a contagem precisa de passos:

```bash
# Compilação
gcc -O1 -std=c11 main.c sorts.c -o ordena

# Execução (Substitua SEU_RGM)
./ordena SEU_RGM
