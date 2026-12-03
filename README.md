# Análise de Precificação, Antecedência e Receita Efetiva — Passagens Aéreas

Projeto de análise estatística descritiva em Python (`pandas`) para apoiar a equipe comercial de uma agência de viagens na definição de precificação, campanhas de compra antecipada e mitigação de cancelamentos/reembolsos[cite: 16, 17].

## Base de Dados e Qualidade
- **Fontes:** `voos.csv` (10.600 linhas) e `reservas.csv` (55.000 linhas), cruzadas pela chave `voo_id`[cite: 17].
- **Filtro de receita efetiva:** foram mantidas apenas as **48.285 reservas confirmadas** (`status == 'confirmada'`), excluindo canceladas e reembolsadas para refletir a receita efetiva[cite: 17].
- **Variáveis derivadas:** `antecedencia_dias` (diferença em dias entre `data_hora_partida` e `data_compra`) e `duracao_voo_min` (diferença em minutos entre `data_hora_chegada` e `data_hora_partida`)[cite: 17].

## Principais Achados
- **Distorção da média geral:** o desvio padrão geral de `valor_pago` (R$ 908,27) supera a média geral (R$ 892,36), enquanto a mediana é R$ 599,81 — evidenciando forte diferença entre as classes (`economica`, `premium` e `executiva`)[cite: 17].
- **Antecedência vs. preço:** compras feitas em cima da hora (`<= 7` dias) apresentam valores médios maiores do que compras antecipadas (`> 30` dias) dentro das classes[cite: 17].

## Recomendações Práticas
1. **Política de cancelamentos e reembolsos:** priorizar crédito ou remarcação quando aplicável e deixar as regras tarifárias claras antes da compra para reter receita efetiva[cite: 17].
2. **Campanhas de compra antecipada:** incentivar reservas com mais de 30 dias de antecedência destacando a economia frente às tarifas da última semana[cite: 17].
3. **Estratégia por classe:** adequar metas e abordagens comerciais separadamente para `economica`, `premium` e `executiva` em vez de depender apenas da média geral[cite: 17].

## Estrutura do Repositório
- `notebook/` — Notebook do Google Colab com o passo a passo da análise.
- `relatorio/` — Relatório executivo para tomada de decisão.
- `imagens/` — Boxplot de `valor_pago` por `classe`[cite: 17].
