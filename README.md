# Relatório Executivo: Detecção de Fraudes e Análise Preditiva (2025 – Jan/2026)


## 1. Resumo Executivo

Este relatório apresenta uma análise detalhada dos padrões históricos de fraudes transacionais ao longo de 2025, em conjunto com os resultados da classificação preditiva para janeiro de 2026. O objetivo é identificar os principais segmentos de risco — comportamentais, temporais e geográficos — para apoiar estratégias preventivas e fortalecer as regras de pontuação de risco (risk scoring).

### Base Histórica de 2025: 
- De um total de 523.500 transações analisadas, 20.485 foram identificadas como fraudulentas, resultando em uma taxa histórica geral de fraude de 3,91% (Fraud Rate).

- Panorama Preditivo de Janeiro de 2026: De um total de 44.451 transações avaliadas, o modelo sinalizou 1.241 possíveis fraudes (Predicted Fraud), representando uma taxa prevista de 2,79%.

## 2. Principais Fatores de Risco e Achados Analíticos

### A. Status do Dispositivo (Device Status: New Device vs. Known Device)

#### A familiaridade do dispositivo é o indicador isolado mais forte de risco de fraude nas duas bases analisadas:

- Histórico 2025: Transações realizadas a partir de um dispositivo novo (New Device) registraram uma taxa de fraude de 12,9%, mais de 6 vezes maior do que a taxa observada em dispositivos conhecidos (Known Device), que ficou em 2,1%.

- Previsão Janeiro de 2026: 97,9% de todos os casos previstos de fraude (1.215 de 1.241) têm origem em um dispositivo novo (New Device), contra apenas 26 casos em dispositivos conhecidos (Known Device).

### B. Turno da Transação (Shift)
#### A atividade fraudulenta apresenta uma clara concentração no período noturno:

- Histórico 2025: O turno da noite (Night) liderou com 10,2% de taxa de fraude, seguido por tarde (Afternoon, 3,4%), madrugada (Early Morning, 1,3%) e manhã (Morning, 0,7%).

- Previsão Janeiro de 2026: O padrão se mantém, com a noite (Night) atingindo 7,1% de taxa prevista de fraude, enquanto tarde (Afternoon, 2,6%), madrugada (Early Morning, 0,9%) e manhã (Morning, 0,6%) permanecem em patamares bem inferiores.

### C. Tipo de Estabelecimento (Merchant Type)
#### O risco varia de forma expressiva entre os segmentos comerciais:

- Histórico 2025: Combustível (Fuel, 7,55%) e Alimentos e Bebidas (Food & Beverage, 6,63%) registraram as maiores incidências de fraude, seguidos por Comércio Eletrônico (E-commerce, 3,12%), Varejo (Retail, 2,51%), Supermercado (Supermarket, 2,37%) e Farmácia (Pharmacy, 2,33%).

- Previsão Janeiro de 2026: Combustível (Fuel, 6,02%) e Alimentos e Bebidas (Food & Beverage, 4,80%) seguem no topo do risco, à frente de Farmácia (Pharmacy, 1,95%), Varejo (Retail, 1,87%), Comércio Eletrônico (E-commerce, 1,71%) e Supermercado (Supermarket, 1,62%).

### D. Faixa de Valor da Transação (Amount Category)
- Histórico 2025: Transações de valor médio (Medium) apresentaram a maior taxa de fraude (4,6%), seguidas de perto pelas de valor baixo (Low, 3,9%). Já as transações de valor alto (High) tiveram taxa significativamente menor (0,3%), indicando controles preventivos mais rígidos para valores elevados ou a preferência de fraudadores por valores menores que geram menos atrito na aprovação.

### E. Distribuição Geográfica (Region — Macrorregiões Brasileiras)

- Histórico 2025: A região Sudeste apresentou a maior taxa de fraude (4,92%), seguida por Sul (3,72%) e Nordeste (2,59%).

- Previsão Janeiro de 2026: O Sudeste continua liderando a taxa prevista de fraude (3,55%), seguido por Sul (2,68%) e Nordeste (1,79%). (Nota: As regiões correspondem às macrorregiões brasileiras, abrangendo polos monitorados como São Paulo, Rio de Janeiro, Belo Horizonte, Curitiba, Porto Alegre, Recife e Salvador.)

## 3. Recomendações Estratégicas
- Autenticação Reforçada em Dispositivos Novos: Exigir autenticação multifator (MFA) ou validação biométrica sempre que uma transação for iniciada em um dispositivo novo (New Device), especialmente durante o turno da noite (Night).

- Regras Dinâmicas para Segmentos de Alto Risco: Aplicar limites de velocidade mais restritivos e pontuação comportamental em tempo real para transações nos segmentos de Combustível (Fuel) e Alimentos e Bebidas (Food & Beverage), com atenção prioritária à região Sudeste.

- Monitoramento de Testes em Valores Baixos e Médios: Manter detecção automatizada de anomalias nas faixas baixa (Low) e média (Medium), já que fraudadores costumam testar cartões e contas em compras de menor valor para contornar revisões manuais.

