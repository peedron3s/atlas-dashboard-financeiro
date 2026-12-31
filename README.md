# ATLAS | Dashboard financeiro em Excel

**Como uma empresa pode fechar o ano no vermelho com seis meses de saldo positivo?** Para responder, analisei 1.000 lançamentos de 2025 e comparei receitas e despesas por mês, categoria e modalidade de pagamento.

![Resultado financeiro mensal](ATLAS.png)

[Leia o estudo de caso completo](ATLAS.pdf)

## Como construí a análise

- Power Query para carregar a consulta Base_Financeira no Excel.
- Na base, cada lançamento tem ID, data, tipo, categoria, descrição, modalidade, valor e campos de período. As colunas Receita, Despesa e Resultado permitem consolidar entradas e saídas separadamente.
- Cinco tabelas dinâmicas resumem o período, a evolução mensal, as categorias de receita e despesa e as modalidades de pagamento.
- Três segmentações filtram as cinco tabelas por mês, trimestre e pagamento. Seis indicadores e quatro gráficos apresentam os resultados.
- INFODADOSTABELADINÂMICA recupera os totais. MÉDIASE exclui a linha Total Geral das médias mensais.

## Validação

Conferi 1.000 IDs distintos e recalculei os totais diretamente na base. Os filtros permitem reproduzir os seguintes cenários no painel original.

| Seleção | Receita (R$) | Despesa (R$) | Resultado (R$) |
|---|---:|---:|---:|
| Ano completo | 645.217,13 | 702.867,21 | -57.650,08 |
| 1º trimestre | 140.097,38 | 202.318,56 | -62.221,18 |
| 2º trimestre com boleto | 50.739,20 | 22.375,79 | 28.363,41 |
| 4º trimestre com boleto | 44.818,88 | 41.788,55 | 3.030,33 |

## Decisão apoiada pelos dados

Estoque representou 83,58% das despesas. Antes de sugerir cortes, eu compararia o giro por produto com os prazos de pagamento e a sazonalidade das vendas. A base não informa os saldos de estoque necessários para concluir se houve excesso de compras.

Esta versão pública apresenta resultados agregados. A planilha com os registros individuais fica fora do repositório.
