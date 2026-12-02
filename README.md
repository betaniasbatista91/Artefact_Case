# Detecção de Fraudes e Análise Preditiva (2025 – Jan/2026)

## 1. Resumo Executivo

Este projeto apresenta uma análise dos padrões históricos de fraudes transacionais ao longo de **2025** em conjunto com os resultados da classificação preditiva para **janeiro de 2026**, com foco em identificar segmentos de risco comportamentais, temporais, comerciais e geográficos para apoiar estratégias preventivas e regras de *risk scoring*.

| Indicador Geral | Base Histórica (2025) | Previsão (Jan/2026) |
| :--- | :---: | :---: |
| **Total de transações** | 523.500 | 44.451 |
| **Casos de fraude** | 20.485 | 1.241 |
| **Taxa geral de fraude (%)** | 3,91% | 2,79% |

---

## 2. Principais Fatores de Risco e Achados Analíticos

### A. Status do Dispositivo (*Device Status*)
A familiaridade do dispositivo é um dos principais sinais de risco observados:
- **Histórico 2025:** transações em dispositivo novo (*New Device*) registraram **12,9%** de taxa de fraude, mais de 6 vezes a taxa de dispositivo conhecido (*Known Device*), com **2,1%**.
- **Previsão Jan/2026:** **97,9%** dos casos previstos de fraude (**1.215** de **1.241**) ocorreram em *New Device*, contra **26** casos em *Known Device*.

| Status do Dispositivo | Taxa de Fraude 2025 (%) | Casos Previstos Jan/2026 | % das Fraudes Previstas Jan/2026 |
| :--- | :---: | :---: | :---: |
| **New Device** (Dispositivo novo) | 12,9% | 1.215 | 97,9% |
| **Known Device** (Dispositivo conhecido) | 2,1% | 26 | 2,1% |

---

### B. Turno da Transação (*Shift*)
A atividade fraudulenta concentra-se de forma expressiva no período noturno (*Night*):

| Turno | Taxa de Fraude 2025 (%) | Taxa Prevista Jan/2026 (%) |
| :--- | :---: | :---: |
| **Noite (*Night*)** | 10,2% | 7,1% |
| **Tarde (*Afternoon*)** | 3,4% | 2,6% |
| **Madrugada (*Early Morning*)** | 1,3% | 0,9% |
| **Manhã (*Morning*)** | 0,7% | 0,6% |

---

### C. Tipo de Estabelecimento (*Merchant Type*)
**Combustível (*Fuel*)** e **Alimentos e Bebidas (*Food & Beverage*)** lideram as taxas de fraude nos dois períodos:

| Tipo de Estabelecimento | Taxa de Fraude 2025 (%) | Taxa Prevista Jan/2026 (%) |
| :--- | :---: | :---: |
| **Combustível (*Fuel*)** | 7,55% | 6,02% |
| **Alimentos e Bebidas (*Food & Beverage*)** | 6,63% | 4,80% |
| **Comércio Eletrônico (*E-commerce*)** | 3,12% | 1,71% |
| **Varejo (*Retail*)** | 2,51% | 1,87% |
| **Supermercado (*Supermarket*)** | 2,37% | 1,62% |
| **Farmácia (*Pharmacy*)** | 2,33% | 1,95% |

---

### D. Faixa de Valor da Transação (*Amount Category*)
Em 2025, transações de valor médio (*Medium*, **4,6%**) e baixo (*Low*, **3,9%**) concentraram taxas bem superiores às de valor alto (*High*, **0,3%**), indicando maior atrito/controle em valores elevados ou testes em compras de menor valor. Em janeiro de 2026, a base classificada apresenta:

| Faixa de Valor | Taxa de Fraude 2025 (%) | Transações Jan/2026 | Casos Previstos Jan/2026 | Taxa Prevista Jan/2026 (%) |
| :--- | :---: | :---: | :---: | :---: |
| **Médio (*Medium*)** | 4,6% | 15.663 | 516 | 3,29% |
| **Baixo (*Low*)** | 3,9% | 25.839 | 725 | 2,81% |
| **Alto (*High*)** | 0,3% | 2.949 | 0 | 0,00% |

---

### E. Distribuição Geográfica (*Region*)
As regiões correspondem às macrorregiões brasileiras monitoradas no case (abrangendo polos como São Paulo, Rio de Janeiro, Belo Horizonte, Curitiba, Porto Alegre, Recife e Salvador):

| Região | Taxa de Fraude 2025 (%) | Taxa Prevista Jan/2026 (%) |
| :--- | :---: | :---: |
| **Sudeste** | 4,92% | 3,55% |
| **Sul** | 3,72% | 2,68% |
| **Nordeste** | 2,59% | 1,79% |

---

## 3. Recomendações Estratégicas

- **Autenticação Reforçada em Dispositivos Novos:** exigir MFA ou validação biométrica em transações iniciadas em *New Device*, com atenção redobrada no turno *Night*.
- **Regras Dinâmicas para Segmentos de Alto Risco:** aplicar controles de velocidade e *risk scoring* em tempo real para *Fuel* e *Food & Beverage*, priorizando a região **Sudeste**.
- **Monitoramento de Testes em Valores Baixos e Médios:** manter detecção de anomalias nas faixas *Low* e *Medium* para identificar testes de cartão/conta com menor fricção.













