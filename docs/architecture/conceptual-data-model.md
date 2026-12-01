# Modelo conceitual de dados

O projeto usa arquitetura Medallion e processamento ELT. As camadas persistentes ficam no PostgreSQL/Supabase. As fontes oficiais (BCB, CVM e IBGE) e a carteira imobiliária sintética têm origem identificável. Emissões públicas de CRI e operações simuladas de captação permanecem em entidades segregadas.

| Camada | Responsabilidade |
|---|---|
| Bronze (`bronze`) | Dados brutos, metadados e histórico de ingestão |
| Silver (`silver`) | Núcleo relacional normalizado, com dados tratados, validados e integrados |
| Gold (`gold`) | Fatos, dimensões e views analíticas para Power BI e Excel |
| Audit (`audit`) | Rastreabilidade, controle de execuções, qualidade e reconciliação ao longo do ELT |

## Seis domínios de negócio

Os domínios agrupam entidades na Silver.

| Domínio | Entidades conceituais |
|---|---|
| Imobiliário | `locations`, `developments`, `properties` |
| Comercial | `customers`, `contracts`, `contract_terms` |
| Operações financeiras | `installments`, `payments`, `payment_allocations`, `installment_adjustments`, `renegotiations`, `renegotiation_installments`, `contract_cancellations`, `refunds` |
| Risco de crédito | `risk_ratings`, `credit_risk_assessments`, `credit_risk_parameters` |
| Mercado de capitais | `securitizers`, `cri_issuances`, `cri_monthly_reports`, `funding_operations`, `funding_collateral`, `funding_cash_flows` |
| Macroeconomia | `economic_series`, `economic_observations`, `economic_expectations` |

A unidade pertence a um empreendimento localizado em um município. O contrato liga cliente e unidade, preserva versões das condições financeiras e origina parcelas. Ajustes incidem sobre parcelas. Apropriações ligam pagamentos a parcelas. Renegociações ligam obrigações originais e substitutas. Distratos encerram os recebíveis afetados e podem gerar devoluções. Os atributos e vínculos dessas entidades estão no [modelo lógico parcial](logical-data-model.md).

## Fatos e dimensões da Gold

A Gold usa predominantemente esquema estrela. A gestão de recebíveis analisa parcelas pelas dimensões de data, cliente, empreendimento e imóvel. Quando usada em análises históricas, a classificação de risco respeita a avaliação na data de referência. Fluxos de caixa realizados e projetados devem ser identificados separadamente.

| Entidade | Granularidade |
|---|---|
| `dim_date` | Um dia |
| `dim_customer` | Um cliente |
| `dim_development` | Um empreendimento |
| `dim_property` | Um imóvel |
| `dim_risk_rating` | Uma classificação de risco |
| `fact_receivables` | Uma parcela |
| `fact_payments` | Um pagamento |
| `fact_portfolio_snapshot` | Uma parcela por data de referência, se houver persistência |
| `fact_credit_risk` | Uma avaliação de risco |
| `fact_cash_flow` | Um evento financeiro ou uma projeção identificada |
| `fact_cri_monthly` | Uma emissão por competência |
| `fact_funding_operations` | Uma operação simulada |
| `fact_economic_indicators` | Uma série por data de referência |

## Histórico e armazenamento

Preservar eventos financeiros na Silver e calcular saldos históricos sob demanda com SQL. Usar views para indicadores diários e materializar consultas quando o desempenho justificar. A persistência de snapshots mensais na Gold é opcional. Com 36 mil parcelas em todos os cortes, a estimativa ilustrativa é de 13.140.000 linhas para 365 cortes diários e 432.000 para 12 cortes mensais.

O [modelo lógico de risco de crédito](logical-data-model.md#risco-de-crédito) registra o histórico de avaliações por contrato. A modelagem lógica de mercado de capitais e macroeconomia, o detalhamento dimensional de Gold e os controles de Audit permanecem pendentes. Correção de contagem da conversa: os seis domínios acima são áreas de negócio. As sete frentes da lista de progresso agrupavam Imobiliário e Comercial em uma etapa e incluíam Gold e Audit como frentes transversais.

[PRD](../business/PRD.md)
