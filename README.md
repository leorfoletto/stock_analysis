# stock_analysis

# 📈 Screener Quantitativo e Valuation Automatizado (BR & US)

[![Open In Colab - BR](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/leorfoletto/stock_analysis/blob/main/analise_bolsa_br.ipynb)
[![Open In Colab - US](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/leorfoletto/stock_analysis/blob/main/analysis_us.ipynb)

## 🎯 Objetivo
Este repositório contém uma suíte automatizada para extração de dados financeiros, cálculo de múltiplos e ranqueamento de ações (*screening*). O sistema avalia o mercado brasileiro (B3) e o mercado americano (S&P 500, NASDAQ, Dow 30) aplicando metodologias consagradas de *Value Investing* e *Growth at a Reasonable Price (GARP)*.

## 💼 Contexto de Negócio
No mercado de *Asset Management* e análise fundamentalista, a triagem inicial de milhares de ativos é um processo denso e demorado. O objetivo deste projeto é **otimizar o tempo de pesquisa** ao reduzir a coleta manual de dados, entregando um diagnóstico quantitativo imediato. A ferramenta filtra empresas com baixa liquidez ou fundamentos ausentes e gera um *score* composto, destacando assimetrias entre preço de tela e valor intrínseco.

## 🧠 Metodologias Aplicadas
Os scripts processam os balanços e dados de mercado para testar cada ação contra as seguintes teses de investimento:

1. **Benjamin Graham (Deep Value):** Cálculo do Valor Intrínseco baseando-se em LPA e VPA, exigindo uma margem de segurança mínima (ajustada para >20% no mercado US, dada a sua maior eficiência).
2. **Peter Lynch (GARP):** Utilização do índice PEG (*Price/Earnings-to-Growth*) para encontrar empresas com alto crescimento de lucros negociadas a múltiplos justos (PEG < 1.0 ou < 1.5 para GARP).
3. **Fórmula Mágica (Joel Greenblatt):** Ranqueamento cruzado focado em qualidade e preço. Prioriza empresas com alto ROIC (Retorno sobre Capital Investido) e alto *Earnings Yield* (ou *Free Cash Flow Yield* no modelo US). Setores financeiros e de *utilities* são isolados nesta métrica.
4. **Décio Bazin / Luiz Barsi (Foco em Renda - Brasil):** Cálculo do "Preço Teto" baseado no *Dividend Yield* histórico, exigindo um *yield* mínimo de 6% ao ano. *(Estratégia substituída pelo modelo de Dividend Growers no cenário americano)*.

## 📂 Estrutura do Repositório

* `analise_bolsa_br.ipynb`: Notebook focado na B3 (IBOV e Small Caps). Avalia as 4 estratégias acima e gera visualizações interativas do mercado nacional.
* `analysis_us.ipynb`: Notebook adaptado para a taxonomia contábil americana. Inclui métricas avançadas como *Free Cash Flow Yield* e analisa a consistência de crescimento de dividendos (*Dividend Growers / Chowder Rule*).

## 🛠️ Tecnologias e Bibliotecas Utilizadas
* **Python 3**
* `yfinance`: Conexão com a API do Yahoo Finance para extração de preços e demonstrativos financeiros.
* `pandas` & `numpy`: Limpeza de dados, tratamento de exceções (dados ausentes/nulos) e vetorização de cálculos financeiros.
* `plotly` (Express e Graph Objects): Construção de visualizações interativas (Heatmaps setoriais, Scatter plots de ROIC x EY, e distribuições de score).
* `concurrent.futures`: Processamento paralelo (multithreading) com limitação de *workers* e *backoff* exponencial para contornar limites de requisição (*rate limits*).

## 🚀 Como Executar
1. Clique nos botões **Open in Colab** no topo deste documento para abrir os notebooks diretamente no seu navegador, sem necessidade de instalação local.
2. Não é necessário inserir chaves de API. O código utiliza *scrapers* dinâmicos (via Wikipedia) para montar o universo de *tickers* e o `yfinance` para o download dos fundamentos.
3. No menu do Colab, clique em `Ambiente de Execução` > `Executar Tudo`. 
4. *Nota:* A primeira execução levará alguns minutos para extrair os dados completos, mas o código implementa um sistema de **cache local em disco** para que reexecuções no mesmo dia sejam quase instantâneas.

## 📈 Exemplos de Saída (Visualizações)
O código gera automaticamente relatórios interativos, incluindo:
* Tabelas ranqueadas com destaque de cores (mapa de calor) para os melhores *scores*.
* Gráficos de dispersão (*Scatter Plots*) identificando a "Zona Greenblatt" (Alto ROIC vs Alto Yield).
* Resumos setoriais para identificar quais indústrias estão mais descontadas.

> *Aviso legal: Este projeto tem fins estritamente educacionais e de demonstração técnica de habilidades em programação e finanças quantitativas. Nenhuma saída dos algoritmos constitui recomendação de compra ou venda de ativos.*
