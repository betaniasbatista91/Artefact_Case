# Detecção de Fraudes e Análise Preditiva (2025 – Jan/2026)

## 1\. Resumo Executivo

Este projeto apresenta uma análise dos padrões históricos de fraudes transacionais ao longo de **2025** em conjunto com os resultados da classificação preditiva para **janeiro de 2026** (limiar `0,30`), com foco em identificar segmentos de risco comportamentais, temporais, comerciais e geográficos para apoiar estratégias preventivas e regras de *risk scoring*.

|Indicador|Base Histórica (2025)|Jan/2026 (Modelo — Limiar 0,30)|
|-|:-:|:-:|
|**Total de transações**|523.525|44.451|
|**Fraudes reais**|20.485 (3,9%)|sem rótulo|
|**Alertas do modelo (limiar 0,30)**|—|2.347 (5,3%)|
|**Fraude estimada (soma das probabilidades)**|—|\~1.747 (3,9%)|

### Comparação Uniforme: Jan/2025 × Jan/2026

A fraude estimada para jan/2026 (≈3,9%) está em linha com 2025. O modelo estimou 1.737 fraudes para jan/2025, contra 1.659 reais — uma superestimação de cerca de 5%. Não há sinal de queda nem de alta relevante.

|Indicador|Jan/2025|Jan/2026|
|-|:-:|:-:|
|**Transações**|44.463|44.451|
|**Fraudes reais**|1.659 (3,7%)|sem rótulo|
|**Alertas do modelo**|2.287|2.352|
|**Fraude estimada (soma das prob.)**|1.737|1.751|

*Nota: os valores desta tabela vêm de um modelo treinado sem janeiro/2025, para que os dois meses sejam comparados de forma justa (ambos previstos por um modelo que não os viu). Por isso diferem levemente do resumo acima (2.347 alertas; ~1.747 fraudes estimadas), que usa o modelo final treinado com todo o ano de 2025 e é o que gera o arquivo classificado e o painel.*

----

## 2\. Principais Fatores de Risco e Achados Analíticos

### A. Status do Dispositivo (*Device Status*)

A familiaridade do dispositivo é um dos sinais relevantes de risco, embora não explique a fraude sozinha:

* **Histórico 2025:** transações em dispositivo novo (*New Device*) registraram **12,9%** de taxa de fraude, mais de 6 vezes a taxa de dispositivo conhecido (*Known Device*), com **2,1%**. Ainda assim, uma parcela expressiva das fraudes reais de 2025 (**45%**, ou **9.286** de **20.485**) ocorreu em dispositivo conhecido.
* **Jan/2026 (limiar 0,30):** transações em *New Device* registraram **17,9%** de transações com alerta (**1.314** alertas; **56,0%** do total de alertas), contra **2,8%** em *Known Device* (**1.033** alertas; **44,0%** do total de alertas).

|Status do Dispositivo|Taxa de Fraude 2025 (%)|% de Transações com Alerta Jan/2026|Alertas Jan/2026|% do Total de Alertas Jan/2026|
|-|:-:|:-:|:-:|:-:|
|**New Device** (Dispositivo novo)|12,9%|17,9%|1.314|56,0%|
|**Known Device** (Dispositivo conhecido)|2,1%|2,8%|1.033|44,0%|

---

### B. Turno e Hora da Transação (*Shift* e *Hour*)

A atividade fraudulenta concentra-se de forma expressiva no período noturno (*Night*), seguido pelo turno da tarde (*Afternoon*):

|Turno|Taxa de Fraude 2025 (%)|% de Transações com Alerta Jan/2026|
|-|:-:|:-:|
|**Noite (*Night*)**|10,2%|12,2%|
|**Tarde (*Afternoon*)**|3,4%|5,4%|
|**Madrugada (*Early Morning*)**|1,3%|2,2%|
|**Manhã (*Morning*)**|0,7%|1,3%|

Dentro do turno *Night*, a fraude está concentrada em **22h–23h** (**63,3%** das fraudes em **8,3%** das transações). Em dispositivo novo, a taxa nessas horas chega a cerca de **60%**.

|Faixa Horária (2025)|% das Transações|% das Fraudes|Taxa de Fraude|
|-|:-:|:-:|:-:|
|**22h–23h**|8,3%|63,3%|29,7%|
|**12h–14h**|12,5%|21,7%|6,8%|
|**9h–11h e 15h–19h**|33,3%|0 fraudes|0,0%|

---

### C. Tipo de Estabelecimento (*Merchant Type*)

**Combustível (*Fuel*)** e **Alimentos e Bebidas (*Food \& Beverage*)** lideram as taxas de fraude em 2025 e os percentuais de transações com alerta em janeiro de 2026:

|Tipo de Estabelecimento|Taxa de Fraude 2025 (%)|% de Transações com Alerta Jan/2026|
|-|:-:|:-:|
|**Combustível (*Fuel*)**|7,5%|12,2%|
|**Alimentos e Bebidas (*Food \& Beverage*)**|6,6%|9,6%|
|**Comércio Eletrônico (*E-commerce*)**|3,1%|3,6%|
|**Varejo (*Retail*)**|2,5%|3,2%|
|**Supermercado (*Supermarket*)**|2,4%|2,5%|
|**Farmácia (*Pharmacy*)**|2,3%|3,0%|

---

### D. Faixa de Valor da Transação (*Amount Category*)

Em 2025, transações de valor médio (*Medium*, **4,6%**) e baixo (*Low*, **3,9%**) concentraram taxas superiores às de valor alto (*High*, **0,3%**). Uma hipótese, a ser validada com a área de fraude, é que valores elevados tenham maior fricção/controle prévio ou que ocorram testes em compras de menor valor. Em janeiro de 2026, a base classificada apresenta:

|Faixa de Valor|Taxa de Fraude 2025 (%)|Transações Jan/2026|Alertas Jan/2026|% de Transações com Alerta Jan/2026|
|-|:-:|:-:|:-:|:-:|
|**Médio (*Medium*)**|4,6%|15.663|940|6,0%|
|**Baixo (*Low*)**|3,9%|25.839|1.405|5,4%|
|**Alto (*High*)**|0,3%|2.949|2|0,1%|

---

### E. Distribuição Geográfica (*Region*)

As regiões correspondem às macrorregiões brasileiras monitoradas no case (abrangendo polos como São Paulo, Rio de Janeiro, Belo Horizonte, Curitiba, Porto Alegre, Recife e Salvador), com maior incidência no **Sudeste**:

|Região|Taxa de Fraude 2025 (%)|% de Transações com Alerta Jan/2026|
|-|:-:|:-:|
|**Sudeste**|4,9%|6,9%|
|**Sul**|3,7%|5,0%|
|**Nordeste**|2,6%|3,1%|

A região Sudeste é puxada por **São Paulo** (**5,49%**) e **Rio de Janeiro** (**5,47%**); **Belo Horizonte** tem **3,81%**, patamar próximo ao do Sul.

---

## 3\. Modelo Preditivo

**Algoritmo:** `HistGradientBoostingClassifier` (`scikit-learn`).

**Variáveis usadas:** `valor_transacao`, `hora`, `novo_disp`, `tipo_estabelecimento`, `cidade`, `device_type`.

**Variáveis excluídas:** `temperatura_celsius` e `score_interno` (médias quase iguais entre fraude e não fraude: `23,7` vs. `24,0 °C`; `499,3` vs. `500,4`); `turno`, `valor_categoria` e `cidade_regiao` (versões agrupadas de hora, valor e cidade); `nome_cliente` e `codigo_postal` (identificadores); `nome_estabelecimento` (detalha o tipo).

**Validação por tempo:** treino jan–set/2025, teste out–dez/2025.

|Métrica (teste out–dez/2025)|Valor|
|-|:-:|
|**ROC-AUC**|0,969|
|**PR-AUC**|0,642 (modelo aleatório: 0,043)|
|**Precisão (limiar 0,30)**|0,58|
|**Recall (limiar 0,30)**|0,67|
|**F1 (limiar 0,30)**|0,62|
|**% de transações com alerta**|5,0%|

**Variáveis mais importantes:** `hora` > `tipo_estabelecimento` > `novo_disp` > `cidade` > `valor_transacao` > `device_type`.

### Escolha do Limiar (`0,30`) e Régua de Decisão

**Por que `0,30` como corte de alerta:** é o limiar com maior **F1** (`0,62`), entregando o melhor equilíbrio entre pegar fraudes (*recall* `0,67`) e não alarmar à toa (*precisão* `0,58`). O limiar `0,20` teve custo total estimado ~3% menor (`82.476` vs. `85.349`), mas aumentaria os alertas de `5,0%` para `7,4%` das transações (`+48%`), sobrecarregando a equipe de análise e bloqueando mais clientes legítimos — exatamente os dois problemas citados no case.
* **Premissa de custo:** o custo de `10` por falso alarme é uma premissa hipotética; com custos reais da empresa, o limiar deve ser recalibrado.

#### Política de Decisão por Faixa de Probabilidade (`0,30` | `0,60` | `0,80`)

Em vez de aplicar um bloqueio binário único sobre todos os **2.347 alertas** de janeiro/2026, propomos uma régua progressiva baseada em `proba_fraude` para aplicar fricção proporcional ao risco:

|Faixa de Probabilidade (`proba_fraude`)|Transações Jan/2026|% da Base|Probabilidade média|Ação Operacional|
|-|:-:|:-:|:-:|-|
|**Abaixo de `0,30`**|42.104|94,7%|1,1%|**Aprovação Direta** (sem atrito)|
|**De `0,30` a `0,59`**|1.260|2,8%|39,6%|**Autenticação Leve** (OTP / token / push)|
|**De `0,60` a `0,79`**|884|2,0%|70,9%|**Biometria / Revisão Analítica** (validação facial/biométrica)|
|**`0,80` ou mais**|203|0,5%|83,8%|**Bloqueio Preventivo Imediato**|

**Nota: a faixa** "Aprovação Direta" (abaixo de 0,30) tem risco baixo, mas não zero. Como o modelo encontra cerca de 67% das fraudes (recall 0,67), aproximadamente 1 em cada 3 fraudes reais ainda fica abaixo do limiar e seria aprovada. Por isso, mesmo nessa faixa, é recomendável manter o monitoramento de anomalias e recalibrar os limiares periodicamente.
  
---

## 4\. Recomendações Estratégicas e Limitações

### Recomendações Estratégicas

* **Autenticação Reforçada em Dispositivos Novos:** exigir MFA ou validação biométrica em transações iniciadas em *New Device*, com atenção redobrada no turno *Night* e especialmente às **22h–23h**.
* **Regras Dinâmicas para Segmentos de Alto Risco:** aplicar controles de velocidade e *risk scoring* em tempo real para *Fuel* e *Food \& Beverage*, priorizando a região **Sudeste** (com destaque para **São Paulo** e **Rio de Janeiro**).
* **Monitoramento de Faixas Baixa e Média:** manter detecção de anomalias nas faixas *Low* e *Medium* — uma hipótese, a ser validada com a área de fraude, é que essas faixas concentrem testes de cartão/conta com menor fricção.

### Limitações e Próximos Passos

* **Ausência de rótulo confirmado em jan/2026:** os resultados de janeiro de 2026 refletem alertas e probabilidades do modelo, sem confirmação posterior de *chargeback* na base.
* **Calibração financeira e monitoramento contínuo:** os limiares (`0,30` | `0,60` | `0,80`) devem ser calibrados com os custos reais de operação, com monitoramento mensal de *drift* e retreinamento periódico do modelo.



