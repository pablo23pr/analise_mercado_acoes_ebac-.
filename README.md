# Análise do Mercado de Ações — EBAC (Google Sheets)

Projeto desenvolvido durante o curso *Profissão: Analista de Dados (EBAC)* utilizando *Google Sheets* para organização, normalização, estatística descritiva, análise de carteira e projeção temporal sobre uma base simulada de *2.000 operações* em 2023 (*R$ 50.905,24* movimentados).

## 🔗 Acesso ao projeto
- *Planilha interativa (Google Sheets):* https://docs.google.com/spreadsheets/d/1aANigqUD3YuISq4gRr-AjRiEhve9NiH8nPxf70mZI-k/edit?usp=sharing

## 📂 Estrutura das abas
- *mercado_acoes*: Base principal com código/nome/e-mail do cliente, operação (Compra/Venda), ticker, preço, preço normalizado e desdobramento de data (Dia, Mês, Ano).
- *Cliente_lucro_prejuizo: Consolidado por ativo (20 tickers da B3), somando **1.018 compras (R$ 26.074,86)* e *982 vendas (R$ 24.830,38)*.
- *Compra_venda / Cliente_Compra_venda*: Contagem e volume financeiro por cliente.
- *Perfil_cliente*: Consulta dinâmica (PROCV) de dados e perfil do cliente a partir do código.
- *Estatística*: Medidas de dispersão (variância e desvio padrão) para avaliação de volatilidade.
- *tendencia_temporal: Série mensal de operações (pico em dezembro com **187 operações) e previsão (172,2, erro de **14,8*).

## 📊 Principais destaques
- *Normalização Min-Max:* Escala de 0 a 1 sobre preços entre *R$ 1,30* e *R$ 80,28*.
- *Ativos em evidência:* Maior volume financeiro em *VALE3* (*R$ 6.735,71) e maior volume de operações em **WEGE3* (*121*).
- *Indicadores gerais:* Média de *R$ 25,45, mediana de **R$ 19,25* e moda de *10,71*.

## 🖼️ Prévia
![Contagem de Stiker](Prints/Captura%20de%20tela%202026-12-27%20171644.png)
![Cliente lucro prejuízo](Prints/Captura%20de%20tela%202026-12-27%20171743.png)
![SUM de Preço](Prints/Captura%20de%20tela%202026-12-27%20171809.png)
![Comparativo de Operações](Prints/Captura%20de%20tela%202026-12-27%20171838.png)
![Distribuição / Desvio Padrão](Prints/Captura%20de%20tela%202026-12-27%20171913.png)
![Mês e Contagem de Operações](Prints/Captura%20de%20tela%202026-12-27%20171934.png)
