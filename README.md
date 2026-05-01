#  Análise de Performance de Vendas por Região e Produto

##  Objetivo

Analisar dados de vendas para identificar padrões de desempenho por estado e produto, apoiando decisões de negócio.

---

## Problema

A base apresentava problemas comuns:

* Dados não estruturados (informações em uma única coluna)
* Valores ausentes
* Tipos inconsistentes

---

##  Processo

###  ETL

* Separação de colunas com `str.split()`
* Tratamento de valores vazios com `replace()`
* Conversão de tipos com `pd.to_numeric()`

###  Análise

* Agrupamento com `groupby`
* Agregações com `agg`
* Identificação de máximos com `idxmax`

---

##  Resultados

* Estado com maior volume de vendas: **RJ**
* Produto mais vendido: **ProdutoA**

---

##  Insight

O estado do RJ concentra a maior parte das vendas do ProdutoA, indicando forte desempenho desse produto nessa região.

---

##  Tecnologias

Python, Pandas, Google Colab

