# Modelo lógico parcial da Silver

Este registro cobre Imobiliário, Comercial, Operações Financeiras e Risco de Crédito. As entidades, tipos PostgreSQL e chaves descrevem o modelo lógico. PK indica chave primária, FK chave estrangeira e UK chave única. As chaves técnicas são `bigint` e os códigos de negócio são independentes. Valores monetários em BRL usam `numeric(15,2)` no PostgreSQL e `Decimal` no Python. Taxas usam `numeric(10,8)` em forma decimal (1% = 0,01 e 12,75% = 0,1275). Datas de negócio usam `date` e timestamps de auditoria usam `timestamptz`.

## Imobiliário e Comercial

### `locations`

Um município oficial do IBGE.

| Atributo | Tipo PostgreSQL | Regra ou significado |
|---|---|---|
| `location_id` | `bigint` | PK |
| `ibge_city_code` | `integer` | UK |
| `city_name` | `varchar(120)` | Obrigatório |
| `state_code` | `char(2)` | Obrigatório |
| `state_name` | `varchar(50)` | Obrigatório |
| `region_name` | `varchar(30)` | Obrigatório |
| `created_at` | `timestamptz` | Auditoria |
| `updated_at` | `timestamptz` | Auditoria |

### `developments`

Um empreendimento.

| Atributo | Tipo PostgreSQL | Regra ou significado |
|---|---|---|
| `development_id` | `bigint` | PK |
| `location_id` | `bigint` | FK para locations |
| `development_code` | `varchar(30)` | UK |
| `development_name` | `varchar(150)` | Obrigatório |
| `market_segment` | `varchar(30)` | Segmento |
| `launch_date` | `date` | Lançamento |
| `expected_delivery_date` | `date` | Entrega prevista |
| `actual_delivery_date` | `date` | Entrega efetiva, admite nulo |
| `total_units` | `integer` | Maior que zero |
| `is_synthetic` | `boolean` | Origem sintética |
| `created_at` | `timestamptz` | Auditoria |
| `updated_at` | `timestamptz` | Auditoria |

### `properties`

Uma unidade imobiliária.

| Atributo | Tipo PostgreSQL | Regra ou significado |
|---|---|---|
| `property_id` | `bigint` | PK |
| `development_id` | `bigint` | FK para developments |
| `property_code` | `varchar(30)` | UK |
| `block_number` | `varchar(10)` | Bloco |
| `unit_number` | `varchar(10)` | Unidade |
| `property_type` | `varchar(30)` | Tipo |
| `private_area_m2` | `numeric(8,2)` | Área privativa em m² |
| `bedroom_count` | `smallint` | Quartos |
| `parking_spaces` | `smallint` | Vagas |
| `list_price` | `numeric(15,2)` | Preço anunciado, pode divergir do negociado |
| `is_synthetic` | `boolean` | Origem sintética |
| `created_at` | `timestamptz` | Auditoria |
| `updated_at` | `timestamptz` | Auditoria |

### `customers`

Um cliente integralmente sintético. Os atributos do cadastro excluem CPF, RG, telefone e endereço residencial. O histórico de risco é separado.

| Atributo | Tipo PostgreSQL | Regra ou significado |
|---|---|---|
| `customer_id` | `bigint` | PK |
| `customer_code` | `varchar(30)` | UK |
| `location_id` | `bigint` | FK para locations |
| `customer_name` | `varchar(150)` | Nome fictício |
| `birth_date` | `date` | Nascimento |
| `monthly_income` | `numeric(15,2)` | Renda mensal inicial |
| `employment_type` | `varchar(30)` | Ocupação |
| `marital_status` | `varchar(20)` | Estado civil |
| `customer_since` | `date` | Início do relacionamento |
| `is_synthetic` | `boolean` | Origem sintética |
| `created_at` | `timestamptz` | Auditoria |
| `updated_at` | `timestamptz` | Auditoria |

### `contracts`

Um contrato original de venda.

| Atributo | Tipo PostgreSQL | Regra ou significado |
|---|---|---|
| `contract_id` | `bigint` | PK |
| `contract_code` | `varchar(30)` | UK |
| `customer_id` | `bigint` | FK para customers |
| `property_id` | `bigint` | FK para properties |
| `contract_date` | `date` | Assinatura |
| `sale_price` | `numeric(15,2)` | Valor negociado |
| `down_payment` | `numeric(15,2)` | Entrada |
| `direct_financing` | `numeric(15,2)` | Parcelamento direto |
| `bank_financing` | `numeric(15,2)` | Financiamento bancário |
| `is_synthetic` | `boolean` | Origem sintética |
| `created_at` | `timestamptz` | Auditoria |
| `updated_at` | `timestamptz` | Auditoria |

### `contract_terms`

Uma versão das condições de um contrato.

| Atributo | Tipo PostgreSQL | Regra ou significado |
|---|---|---|
| `term_id` | `bigint` | PK |
| `contract_id` | `bigint` | FK para contracts |
| `version_number` | `integer` | Versão, única em conjunto com contract_id |
| `term_months` | `smallint` | Prazo em meses |
| `indexer` | `varchar(20)` | IPCA, INCC ou NONE |
| `index_base_date` | `date` | Data-base da correção |
| `index_lag_months` | `smallint` | Defasagem do índice |
| `monthly_interest_rate` | `numeric(10,8)` | Juros remuneratórios mensais |
| `late_penalty_rate` | `numeric(10,8)` | Multa moratória |
| `monthly_late_interest_rate` | `numeric(10,8)` | Juros de mora mensais |
| `first_due_date` | `date` | Primeiro vencimento |
| `valid_from` | `date` | Início da vigência |
| `valid_to` | `date` | Término da vigência |
| `created_at` | `timestamptz` | Auditoria |

## Operações Financeiras

### `installments`

Uma obrigação por parcela contratual. Tipos previstos: `regular`, `intermediate` e `renegotiated`. O MVP prioriza regulares e renegociadas.

| Atributo | Tipo PostgreSQL | Regra ou significado |
|---|---|---|
| `installment_id` | `bigint` | PK |
| `contract_id` | `bigint` | FK para contracts |
| `term_id` | `bigint` | FK para contract_terms do mesmo contrato |
| `installment_number` | `integer` | Número da parcela |
| `installment_type` | `varchar(30)` | Tipo da obrigação |
| `issue_date` | `date` | Constituição |
| `due_date` | `date` | Vencimento |
| `original_principal` | `numeric(15,2)` | Principal original |
| `created_at` | `timestamptz` | Auditoria |

### `payments`

Um evento de recebimento financeiro. Modalidades simuladas incluem PIX, boleto, transferência e débito automático.

| Atributo | Tipo PostgreSQL | Regra ou significado |
|---|---|---|
| `payment_id` | `bigint` | PK |
| `contract_id` | `bigint` | FK para contracts |
| `payment_code` | `varchar(50)` | UK |
| `payment_date` | `date` | Pagamento |
| `settlement_date` | `date` | Liquidação |
| `payment_amount` | `numeric(15,2)` | Valor recebido |
| `payment_method` | `varchar(30)` | Modalidade |
| `external_reference` | `varchar(100)` | Referência da operação |
| `created_at` | `timestamptz` | Auditoria |

### `payment_allocations`

Uma apropriação de um pagamento a uma parcela, com os componentes discriminados.

| Atributo | Tipo PostgreSQL | Regra ou significado |
|---|---|---|
| `allocation_id` | `bigint` | PK |
| `payment_id` | `bigint` | FK para payments |
| `installment_id` | `bigint` | FK para installments |
| `allocation_date` | `date` | Apropriação |
| `principal_amount` | `numeric(15,2)` | Principal amortizado |
| `indexation_amount` | `numeric(15,2)` | Correção monetária |
| `penalty_amount` | `numeric(15,2)` | Multa |
| `late_interest_amount` | `numeric(15,2)` | Juros de mora |
| `contractual_interest_amount` | `numeric(15,2)` | Juros remuneratórios |
| `created_at` | `timestamptz` | Auditoria |

### `installment_adjustments`

Um evento de ajuste financeiro de uma parcela. Tipos previstos: `monetary_indexation`, `late_penalty`, `late_interest`, `contractual_interest`, `discount` e `reversal`. Ajustes têm sinal conforme sua natureza.

| Atributo | Tipo PostgreSQL | Regra ou significado |
|---|---|---|
| `adjustment_id` | `bigint` | PK |
| `installment_id` | `bigint` | FK para installments |
| `adjustment_type` | `varchar(30)` | Natureza do ajuste |
| `reference_date` | `date` | Competência |
| `effective_date` | `date` | Efeito financeiro |
| `calculation_base` | `numeric(15,2)` | Base de cálculo |
| `applied_rate` | `numeric(10,8)` | Taxa aplicada |
| `adjustment_amount` | `numeric(15,2)` | Valor do ajuste |
| `description` | `text` | Justificativa |
| `created_at` | `timestamptz` | Auditoria |

### `renegotiations`

Uma operação de renegociação de um contrato.

| Atributo | Tipo PostgreSQL | Regra ou significado |
|---|---|---|
| `renegotiation_id` | `bigint` | PK |
| `contract_id` | `bigint` | FK para contracts |
| `renegotiation_code` | `varchar(30)` | UK |
| `renegotiation_date` | `date` | Data do evento |
| `original_balance` | `numeric(15,2)` | Saldo renegociado antes dos encargos incorporados separadamente |
| `discount_amount` | `numeric(15,2)` | Desconto concedido |
| `capitalized_charges` | `numeric(15,2)` | Encargos incorporados |
| `new_principal` | `numeric(15,2)` | Principal das novas obrigações |
| `new_term_months` | `smallint` | Novo prazo |
| `reason` | `varchar(100)` | Motivo |
| `created_at` | `timestamptz` | Auditoria |

### `renegotiation_installments`

Um vínculo de uma parcela a uma renegociação no papel de original ou substituta.

| Atributo | Tipo PostgreSQL | Regra ou significado |
|---|---|---|
| `renegotiation_item_id` | `bigint` | PK |
| `renegotiation_id` | `bigint` | FK para renegotiations |
| `installment_id` | `bigint` | FK para installments |
| `relationship_type` | `varchar(20)` | original ou replacement |
| `allocated_amount` | `numeric(15,2)` | Valor vinculado ao evento |
| `created_at` | `timestamptz` | Auditoria |

### `contract_cancellations`

Um evento formal de distrato.

| Atributo | Tipo PostgreSQL | Regra ou significado |
|---|---|---|
| `cancellation_id` | `bigint` | PK |
| `contract_id` | `bigint` | FK para contracts |
| `cancellation_date` | `date` | Data do distrato |
| `outstanding_balance` | `numeric(15,2)` | Saldo cancelado |
| `total_paid` | `numeric(15,2)` | Total pago pelo cliente |
| `retained_amount` | `numeric(15,2)` | Valor retido |
| `refund_amount` | `numeric(15,2)` | Obrigação de devolução |
| `reason` | `varchar(100)` | Motivo |
| `created_at` | `timestamptz` | Auditoria |

### `refunds`

Uma devolução efetiva de caixa vinculada a um distrato.

| Atributo | Tipo PostgreSQL | Regra ou significado |
|---|---|---|
| `refund_id` | `bigint` | PK |
| `cancellation_id` | `bigint` | FK para contract_cancellations |
| `refund_date` | `date` | Devolução |
| `refund_amount` | `numeric(15,2)` | Valor devolvido |
| `payment_method` | `varchar(30)` | Modalidade |
| `created_at` | `timestamptz` | Auditoria |

## Cardinalidades e condições contratuais

| Origem (lado 1) | Destino (lado N) |
|---|---|
| `locations` | `developments`, `customers` |
| `developments` | `properties` |
| `customers`, `properties` | `contracts` |
| `contracts` | `contract_terms`, `installments`, `payments`, `renegotiations` |
| `contract_terms` | `installments` |
| `payments` | `payment_allocations` |
| `installments` | `payment_allocations`, `installment_adjustments`, `renegotiation_installments` |
| `renegotiations` | `renegotiation_installments` |
| `contract_cancellations` | `refunds` |

Cada distrato referencia um contrato, que pode existir sem distrato. Uma obrigação de devolução pode gerar zero ou várias devoluções efetivas. Os relacionamentos N:N entre pagamentos e parcelas e entre renegociações e parcelas são representados pelas respectivas entidades de vínculo. Um imóvel pode ter vários contratos ao longo do tempo, com no máximo um ativo simultaneamente. As vigências de `contract_terms` para o mesmo contrato não se sobrepõem.

- **Composição original (RN002).** `sale_price = down_payment + direct_financing + bank_financing`. Entrada de 5% a 15%, liquidada na contratação. Parcelamento direto de 10% a 30%. Financiamento bancário corresponde ao restante e fica fora da carteira direta.
- **Cronograma original (RN003).** Prazo de 12 a 60 meses, vencimentos mensais e principal constante, com diferença de arredondamento absorvida na última parcela.
- **Correção e encargos (RN004 e RN007).** Aplicar o fator acumulado conforme competência, data-base e defasagem contratual. Distribuição contratual prevista de 50% IPCA, 35% INCC e 15% sem correção. A fonte pública do INCC precisa ser validada e o SINAPI não é equivalente. Multa fictícia de 2% uma vez por evento de atraso. Juros de mora de 1% ao mês proporcionais aos dias em base de 30 dias, considerando o saldo vencido e os pagamentos parciais. Juros remuneratórios podem iniciar em zero no MVP enquanto o método de cálculo estiver pendente.

## Reconstrução e reconciliação financeira

Na data de referência, o saldo da parcela é o principal original mais os ajustes financeiros líquidos, menos as apropriações líquidas de estornos e as baixas por renegociação ou distrato. Considerar somente obrigações constituídas e eventos com efeito até o corte. A competência do ajuste é distinta de sua data de efeito. O recebimento em caixa e a apropriação à parcela são eventos distintos. O saldo, os dias em atraso e o status financeiro são derivados. Parcelas parcialmente pagas e vencidas entram no aging pelo saldo em aberto.

A renegociação preserva o histórico e altera as obrigações a partir da data do evento. O principal novo é o saldo renegociado menos o desconto mais os encargos capitalizados. As parcelas originais substituídas deixam de compor a carteira ativa quando entram as substitutas. A operação não gera recebimento em caixa. No distrato, os recebíveis cancelados saem da carteira ativa a partir da data do evento. Retenções e devoluções são premissas simuladas. A obrigação a devolver e as saídas efetivas são acompanhadas separadamente.

| Controle | Validação |
|---|---|
| FIN001 | A soma do principal das parcelas originais coincide com o parcelamento direto |
| FIN002 | O total apropriado, somados todos os componentes e parcelas, é limitado pelo valor recebido |
| FIN003 | O saldo devedor de cada parcela é não negativo |
| FIN004 | Há no máximo uma multa por evento de atraso da parcela |
| FIN005 | Identificar pagamentos duplicados pelo controle do identificador único |
| FIN006 | Reconciliar o valor recebido com a soma de suas apropriações e evidenciar a diferença ainda não apropriada |
| FIN007 | Reconciliar os valores vinculados às obrigações originais com o saldo renegociado na mesma base e o principal das substitutas com o novo principal |
| FIN008 | Evitar a dupla contagem de obrigações substituídas e substitutas |
| FIN009 | A soma das devoluções efetivas é limitada pela obrigação de reembolso |
| FIN010 | Excluir eventos futuros dos indicadores históricos |
| FIN011 | Pagamento e parcela de cada apropriação pertencem ao mesmo contrato |
| FIN012 | Preservar a rastreabilidade do evento original em cada estorno |

## Exemplos e correções de apresentação

- Uma apropriação ilustrativa de R$ 1.300,00 soma R$ 1.000,00 de principal, R$ 200,00 de correção, R$ 24,00 de multa e R$ 76,00 de juros de mora. A decomposição demonstra a reconciliação do total.
- No exemplo simplificado de saldo, R$ 1.000,00 de principal mais R$ 50,00 de correção dão uma base de R$ 1.050,00. A multa de 2% é R$ 21,00, e os juros de mora de 1% por 30 dias são R$ 10,50. Após o pagamento de R$ 400,00 ao fim do período, o saldo é **R$ 681,50**. Esse valor corrige os R$ 671,00 do cartão ilustrativo e mantém a base e as taxas exibidas no simulador.
- Na renegociação ilustrativa, R$ 3.000,00 menos R$ 300,00 de desconto mais R$ 150,00 de encargos incorporados resultam em R$ 2.850,00, reconciliados com seis parcelas de R$ 475,00.

## Risco de crédito

O MVP avalia cada contrato em uma data de referência e usa uma probabilidade de inadimplência (PD) com horizonte de 12 meses. A perda em caso de inadimplência (LGD) e a PD usam parâmetros simulados e versionados. O modelo demonstrativo segue a fórmula simplificada da [RN011 do PRD](../business/PRD.md#rn011---risco-de-crédito).

### `risk_ratings`

Uma linha por faixa de risco. A classificação vai de A (baixo risco) a E (risco crítico), passando por B (moderado), C (relevante) e D (elevado).

| Atributo | Tipo PostgreSQL | Regra ou significado |
|---|---|---|
| `risk_rating_id` | `bigint` | PK |
| `rating_code` | `char(1)` | UK, de A a E |
| `description` | `text` | Descrição da faixa |

### Atribuição do rating no MVP

Na data de referência, atribuir o rating pelo maior atraso em dias entre as parcelas vigentes do contrato com saldo em aberto. Calcular o atraso pela diferença entre a data de referência e a data de vencimento quando o vencimento já tiver passado. Uma parcela vencida e parcialmente paga continua na análise enquanto houver saldo em aberto. Usar a mesma data de corte do aging da carteira.

| Rating | Maior atraso em aberto |
|---|---|
| A | Sem atraso |
| B | 1 a 30 dias |
| C | 31 a 60 dias |
| D | 61 a 90 dias |
| E | Acima de 90 dias |

A avaliação usa a versão vigente dos parâmetros para o rating atribuído. Se o contrato estiver sem principal em aberto, EAD e ECL são iguais a zero.

### `credit_risk_parameters`

Uma versão dos parâmetros por rating, horizonte e vigência.

| Atributo | Tipo PostgreSQL | Regra ou significado |
|---|---|---|
| `risk_parameter_id` | `bigint` | PK |
| `risk_rating_id` | `bigint` | FK para `risk_ratings` |
| `horizon_months` | `smallint` | Horizonte da PD em meses, 12 no MVP |
| `pd` | `numeric(10,8)` | Probabilidade de inadimplência entre 0 e 1, inclusive |
| `lgd` | `numeric(10,8)` | Perda em caso de inadimplência entre 0 e 1, inclusive |
| `valid_from` | `date` | Início da vigência |
| `valid_to` | `date` | Fim da vigência |

### Primeira versão dos parâmetros simulados

| Rating | PD em 12 meses | LGD | ECL para EAD de R$ 30.000,00 |
|---|---:|---:|---:|
| A | 1% | 20% | R$ 60,00 |
| B | 3% | 30% | R$ 270,00 |
| C | 10% | 40% | R$ 1.200,00 |
| D | 25% | 50% | R$ 3.750,00 |
| E | 60% | 60% | R$ 10.800,00 |

Os percentuais são premissas do cenário sintético e são armazenados em forma decimal. Por exemplo, o rating A usa `pd = 0.01` e `lgd = 0.20`. A última coluna ilustra o cálculo com a mesma EAD em todas as faixas.

### `credit_risk_assessments`

Uma avaliação por contrato e data de referência. A combinação `contract_id` e `reference_date` é única.

| Atributo | Tipo PostgreSQL | Regra ou significado |
|---|---|---|
| `credit_risk_assessment_id` | `bigint` | PK |
| `contract_id` | `bigint` | FK para `contracts` |
| `risk_parameter_id` | `bigint` | FK para a versão de `credit_risk_parameters` usada na avaliação |
| `reference_date` | `date` | Data de referência da avaliação |
| `ead` | `numeric(15,2)` | Exposição em BRL na data de referência |
| `created_at` | `timestamptz` | Auditoria |

Cada rating pode ter várias versões de parâmetros. Cada versão pode ser usada em várias avaliações e cada contrato pode ter avaliações em várias datas. As vigências de um mesmo rating e horizonte não se sobrepõem. A avaliação referencia a versão vigente na data de referência, preservando o rating, a PD, a LGD e o horizonte usados no cálculo histórico.

A EAD do MVP é aproximada pelo **principal em aberto da carteira direta do contrato** na data de referência, somando parcelas vencidas e a vencer. A EAD deve ser não negativa e reconciliar com o saldo de principal no mesmo corte, respeitando apropriações de principal e baixas com efeito até essa data. Obrigações substituídas ou canceladas saem da exposição a partir do evento aplicável. Eventos posteriores ficam fora da avaliação histórica.

A perda esperada (ECL) é derivada por `PD × LGD × EAD`. No rating C, por exemplo, uma EAD de R$ 30.000,00 com PD de 10% e LGD de 40% resulta em ECL de R$ 1.200,00.

## Decisões pendentes

- Ordem de apropriação de pagamentos entre parcelas e componentes financeiros.
- Detalhamento dos estornos de pagamentos, apropriações e ajustes. A decisão registrada é preservar os eventos originais e vincular cada estorno ao evento que lhe deu origem.
- Forma de registrar as baixas por parcela em renegociações e distratos.
- Definição do evento de default para estimar a PD com base no histórico.
- Detalhamento das análises de safras e roll rate.
- Método de cálculo de juros remuneratórios e detalhamento lógico das frentes pendentes no [modelo conceitual](conceptual-data-model.md).

Referência de negócio: [PRD](../business/PRD.md).
