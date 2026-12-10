# Análise de Precificação, Antecedência e Receita Efetiva — Passagens Aéreas

Projeto de análise estatística descritiva em Python (`pandas`) e visualização interativa no Google Sheets para apoiar a equipe comercial de uma agência de viagens na definição de precificação, campanhas de compra antecipada e mitigação de cancelamentos/reembolsos.

## Base de Dados e Qualidade
- **Fontes:** `voos.csv` (10.600 linhas) e `reservas.csv` (55.000 linhas), cruzadas pela chave `voo_id`, após conferência de tipos, valores nulos e integridade referencial.
- **Filtro de receita efetiva:** foram mantidas apenas as **48.285 reservas confirmadas** (`status == 'confirmada'`), segregando **6.715** reservas canceladas ou reembolsadas para refletir a receita efetiva.
- **Variáveis derivadas:** `antecedencia_dias` (diferença em dias entre `data_hora_partida` e `data_compra`), `duracao_voo_min` (diferença em minutos entre `data_hora_chegada` e `data_hora_partida`) e `Faixa_Antecedencia` (`Até 7 dias`, `8 a 30 dias` e `Mais de 30 dias`).

## Principais Achados
- **Distorção da média geral e segmentação por classe:** na base geral, o desvio padrão de `valor_pago` (R$ 908,27) supera a média geral (R$ 892,36), enquanto a mediana é R$ 599,81. Ao segmentar por `classe` (`economica`, `premium` e `executiva`), a média e a mediana ficam próximas dentro de cada categoria e a dispersão interna é menor — evidenciando que a média global mistura patamares de preço muito distintos e não representa nenhuma classe isoladamente.
- **Antecedência vs. preço:** compras realizadas em cima da hora (`<= 7` dias) apresentam ticket médio superior ao das compras antecipadas (`> 30` dias) em todas as classes analisadas.
- **Volume não efetivado:** 6.715 reservas não se convertem em receita confirmada, exigindo atenção comercial sobre cancelamentos e reembolsos.

## Recomendações Práticas
1. **Política de cancelamentos e reembolsos:** priorizar crédito ou remarcação quando aplicável e deixar as regras tarifárias claras antes da compra para reter receita efetiva.
2. **Campanhas de compra antecipada:** incentivar reservas com mais de 30 dias de antecedência destacando a economia frente às tarifas da última semana (`<= 7` dias), mantendo a estratégia de margem para compras de última hora.
3. **Estratégia por classe:** adequar metas e abordagens comerciais separadamente para `economica`, `premium` e `executiva` em vez de depender apenas da média geral.

## Dashboard Interativo (Google Sheets)
Painel consolidado com KPIs principais, comparativos de ticket médio por classe e antecedência e filtro interativo por `classe`:
- [Acessar planilha interativa no Google Sheets]((https://docs.google.com/spreadsheets/d/1ydTFn4HnTum4eYMVDkb5Z9nWs2ea1FowxJEEwBaNfGQ/edit?usp=sharing))

![Dashboard Comercial](dashboard_sheets.png)

![Dashboard Comercial](dashboard_sheets.png)

## Estrutura do Repositório
- `Passagens_aereas.ipynb` — Notebook do Google Colab com o passo a passo da análise estatística e visualizações.
- `passagens_aereas.py` — Script em Python com a lógica da análise.
- `Relatorio Executivo Passagens Aereas.pdf` — Relatório executivo para tomada de decisão.
- `dashboard_sheets.png` — Captura do dashboard interativo construído no Google Sheets.
