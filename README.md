# 📊 Case de Análise de Risco de Transações — Power BI

Este projeto tem como objetivo analisar o comportamento de transações e identificar padrões relacionados ao **risco de chargeback**, utilizando técnicas de transformação de dados e visualização no Power BI.

---

## 📁 Estrutura dos Dados (Resumo)

| Coluna            | Tipo de Dado | Descrição                                     |
| ----------------- | ------------ | --------------------------------------------- |
| id_transacao      | Inteiro      | Identificador único da transação              |
| valor             | Moeda        | Valor monetário da transação                  |
| qtd_produtos      | Inteiro      | Quantidade de produtos na compra              |
| id_comprador      | Inteiro      | Identificador do comprador                    |
| id_vendedor       | Inteiro      | Identificador do vendedor                     |
| data_venda        | Data         | Data em que a transação foi realizada         |
| horario_venda     | Inteiro      | Hora da transação (0–23)                      |
| status            | Texto        | Situação da transação (autorizada, estornada) |
| qtd_parcelas      | Inteiro      | Número de parcelas da compra                  |
| tipo_pagamento    | Texto        | Forma de pagamento                            |
| categoria_produto | Texto        | Categoria do produto                          |

---

### 📌 Exemplo de Registros

| id_transacao | valor       | qtd_produtos | status     | categoria_produto  |
| ------------ | ----------- | ------------ | ---------- | ------------------ |
| 1            | R$ 1.959,90 | 1            | estornada  | papelaria          |
| 2            | R$ 22,34    | 5            | autorizada | antiquário         |
| 3            | R$ 49,24    | 1            | autorizada | esportes e outdoor |

---

## 🔧 Transformações e Modelagem (Power Query)

Foram aplicadas etapas de limpeza e enriquecimento dos dados:

### 🧹 Tratamento

* Conversão de tipos (data, número, moeda)
* Padronização de textos
* Ajustes na coluna de horário

### 🧠 Criação de Variáveis de Negócio

* **chargeback**

  * 1 → estornada
  * 0 → autorizada

* **faixa_horario**

  * Madrugada (00–05)
  * Manhã (06–11)
  * Tarde (12–17)
  * Noite (18–23)

* **risco_parcelas**

  * Alto → ≥ 6 parcelas
  * Baixo → < 6 parcelas

* **ticket_risco**

  * Alto → valor > R$ 500
  * Normal → valor ≤ R$ 500

* **dia da semana (nome e número)**
  Para análise temporal e ordenação correta

---

## 📈 Dashboard e Análises

O dashboard foi desenvolvido com foco em identificação de risco:

### 📊 Indicadores principais

* Total de transações
* Valor total transacionado
* Total de chargebacks
* Taxa de chargeback (%)

---

### 📉 Análises exploratórias

* Distribuição de chargeback por **dia da semana**
* Análise por **faixa de horário**
* Avaliação de risco por **quantidade de parcelas**
* Comparação entre **ticket alto vs normal**
* Ranking de **compradores e vendedores**
* Análise por **categoria de produto**

---

## 🔍 Principais Insights

Com base na análise dos dados, foram identificados padrões relevantes:

### ⚠️ 1. Transações de alto valor apresentam maior risco

Compras com valores elevados tendem a ter maior incidência de **chargeback**, indicando possível fraude ou contestação posterior.

---

### 💳 2. Parcelamento elevado é um forte indicativo de risco

Transações com **6 ou mais parcelas** mostram maior probabilidade de estorno, sugerindo comportamento financeiro mais arriscado.

---

### 🌙 3. Horários noturnos concentram mais risco

Transações realizadas no período da **noite/madrugada** apresentam maior incidência de chargeback.

---

### 🧑‍💼 4. Concentração de risco em perfis específicos

Foi possível identificar:

* Compradores com alto volume de estornos
* Vendedores com maior exposição ao risco

---

### 🛍️ 5. Categorias específicas podem ter maior vulnerabilidade

Alguns segmentos de produtos apresentam maior frequência de chargeback, indicando necessidade de atenção operacional.

---

## 🎯 Recomendações de Negócio

Com base nos insights:

* Implementar **validação adicional** para:

  * Transações acima de R$ 500
  * Compras com muitas parcelas

* Monitorar transações em horários críticos (noite/madrugada)

* Criar **score de risco por cliente e vendedor**

* Aplicar políticas específicas para categorias com maior incidência de chargeback

---

## 🚀 Ferramentas Utilizadas

* Power BI
* Power Query
* DAX

---

## 📌 Conclusão

Este projeto demonstra como a análise de dados pode ser utilizada para identificar padrões de risco em transações financeiras, contribuindo para:

* Redução de perdas com chargeback
* Melhoria na tomada de decisão
* Maior segurança nas operações







