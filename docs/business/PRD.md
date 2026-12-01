
# Product Requirements Document (PRD)

## Real Estate Financial Intelligence

| Atributo | Definição |
|---|---|
| Versão | 1.0.0 |
| Status | Aprovado para desenvolvimento |
| Empresa simulada | Horizonte Incorporadora |
| Segmento | Incorporação imobiliária residencial |
| Moeda | BRL |
| Periodicidade de atualização | Diária |
| Início do histórico | Janeiro de 2020 |

## 1. Visão do produto

Desenvolver uma plataforma de inteligência financeira capaz de integrar
dados macroeconômicos oficiais, informações públicas do mercado de
capitais e uma carteira sintética de recebíveis imobiliários.

A solução deverá apoiar decisões relacionadas à gestão de recebíveis,
inadimplência, risco de crédito, fluxo de caixa, securitização
e captação financeira.

## 2. Objetivos estratégicos

- Centralizar informações financeiras em um banco de dados.
- Automatizar processos de coleta e tratamento de dados.
- Monitorar a evolução da carteira de recebíveis.
- Identificar exposições ao risco de crédito.
- Projetar fluxos financeiros futuros.
- Avaliar alternativas de captação de recursos.
- Simular operações de securitização imobiliária.
- Disponibilizar indicadores operacionais e executivos.
- Garantir rastreabilidade e qualidade das informações.

## 3. Público-alvo

- Diretoria Financeira.
- Gerência de Operações Financeiras.
- Equipe de Tesouraria.
- Equipe de Crédito e Cobrança.
- Equipe de Mercado de Capitais.
- Analistas de Dados e Business Intelligence.

## 4. Arquitetura tecnológica

| Componente | Tecnologia |
|---|---|
| Banco de dados | PostgreSQL / Supabase |
| Ingestão | Python |
| Transformação | SQL e Python |
| Orquestração | Python |
| Modelagem financeira | Python e Excel |
| Business Intelligence | Power BI |
| Testes | Pytest e SQL |
| Versionamento | Git e GitHub |

A arquitetura deverá seguir o modelo Medallion,
com processamento predominantemente ELT.

### 4.1 Schemas

- bronze: dados brutos e metadados de ingestão.
- silver: dados tratados, validados e integrados.
- gold: indicadores financeiros e data marts.
- audit: controles, qualidade e rastreabilidade.

Todas as camadas persistentes deverão permanecer no Supabase.

Airflow não faz parte do escopo.

## 5. Dimensionamento

| Entidade | MVP | Versão expandida |
|---|---:|---:|
| Empreendimentos | 10 | 50 |
| Clientes | 1000 | 10000 |
| Contratos | 1000 | 10000 |
| Parcelas estimadas | 36000 | 360000 |
| Operações de CRI simuladas | 3 | 20 |

Os volumes deverão ser parametrizáveis.

A geração de dados sintéticos deverá utilizar uma semente
aleatória configurável para garantir reprodutibilidade.

## 6. Fontes de dados

### 6.1 Banco Central do Brasil

Indicadores previstos:

- Selic.
- CDI.
- IPCA.
- IGP-M.
- Expectativas de mercado (Focus).
- Indicadores de inadimplência.

Portal:
https://dadosabertos.bcb.gov.br/

### 6.2 Comissão de Valores Mobiliários

Dados previstos:

- Emissões de CRIs.
- Informes mensais.
- Securitizadoras.
- Características das operações.
- Saldos e indicadores disponíveis.

Portal:
https://dados.cvm.gov.br/

### 6.3 Instituto Brasileiro de Geografia e Estatística

Dados previstos:

- Indicadores socioeconômicos.
- Renda.
- Desemprego.
- Indicadores de custos da construção civil.

Portal:
https://servicodados.ibge.gov.br/api/docs/

### 6.4 Carteira sintética

Dados gerados por Python:

- Clientes.
- Empreendimentos.
- Imóveis.
- Contratos.
- Parcelas.
- Pagamentos.
- Renegociações.
- Distratos.
- Classificações de risco.
- Operações de securitização simuladas.

Dados públicos e sintéticos deverão ser claramente identificados.

A disponibilidade, granularidade e metodologia das séries
públicas deverão ser verificadas antes da implementação.

## 7. Regras de negócio

### RN001 - Empreendimentos

A versão expandida deverá contemplar 50 empreendimentos
distribuídos em 10 estados brasileiros.

| Estado | Empreendimentos |
|---|---:|
| MG | 12 |
| SP | 10 |
| RJ | 6 |
| PR | 5 |
| BA | 4 |
| GO | 3 |
| PE | 3 |
| ES | 3 |
| SC | 2 |
| CE | 2 |

Cada empreendimento deverá possuir entre 150 e 350 unidades.

O valor dos imóveis deverá variar entre R$ 180 mil
e R$ 500 mil.

### RN002 - Composição contratual

O valor de venda será composto por:

- Entrada: entre 5% e 15%.
- Parcelamento direto: entre 10% e 30%.
- Financiamento bancário: percentual restante.

Equação:

Valor do imóvel = Entrada + Parcelamento direto
                  + Financiamento bancário

A soma das três modalidades deverá corresponder
integralmente ao valor do imóvel.

A entrada será considerada liquidada na contratação.

O financiamento bancário será registrado para contextualização,
mas não integrará a carteira de recebíveis diretos.

### RN003 - Parcelamento direto

- Prazo mínimo: 12 meses.
- Prazo máximo: 60 meses.
- Periodicidade: mensal.
- Amortização original: parcelas de principal constantes.
- Moeda: BRL.

A última parcela deverá absorver eventuais diferenças
de arredondamento monetário.

A soma do principal das parcelas deverá corresponder
ao valor original do parcelamento direto.

### RN004 - Correção monetária

Distribuição contratual proposta:

| Indexador | Participação |
|---|---:|
| IPCA | 50% |
| INCC | 35% |
| Sem correção | 15% |

Fórmula:

Parcela corrigida = Parcela original
                    x Fator acumulado do indexador

Os fatores deverão considerar a competência,
a data-base e a defasagem prevista no contrato.

A disponibilidade de uma fonte pública adequada para
o INCC deverá ser validada.

O SINAPI não deverá ser tratado como equivalente ao INCC.

### RN005 - Pagamentos

Uma parcela poderá receber:

- Pagamento integral.
- Pagamento parcial.
- Pagamento antecipado.
- Pagamento em atraso.
- Múltiplos pagamentos.

Os pagamentos deverão possuir identificação,
data, valor e vínculo com a parcela correspondente.

O saldo deverá considerar apenas eventos registrados
até a data de referência.

Não será permitido saldo devedor negativo por parcela.

### RN006 - Status das parcelas

Status previstos:

- pending
- paid
- partially_paid
- overdue
- renegotiated
- cancelled

O status deverá ser derivado da situação financeira,
da data de referência e dos eventos contratuais.

Parcelas parcialmente pagas e vencidas também deverão
integrar os indicadores de inadimplência.

O status não deverá ser a única fonte para determinar
a exposição financeira.

### RN007 - Encargos por atraso

Premissas contratuais fictícias:

- Multa moratória: 2%.
- Juros de mora: 1% ao mês.
- Juros proporcionais aos dias de atraso.
- Base mensal: 30 dias.

A multa deverá ser aplicada uma única vez por evento
de atraso da parcela.

Os juros deverão considerar o saldo vencido
e os pagamentos parciais realizados ao longo do período.

Principal, correção monetária, multa e juros
deverão ser identificáveis separadamente.

### RN008 - Aging List

A classificação será realizada com base nos dias de atraso
e no saldo em aberto na data de referência.

| Faixa | Dias de atraso |
|---|---|
| Current | Sem atraso |
| 01-30 | 1 a 30 |
| 31-60 | 31 a 60 |
| 61-90 | 61 a 90 |
| 91-180 | 91 a 180 |
| 181-360 | 181 a 360 |
| 360+ | Acima de 360 |

Parcelas integralmente liquidadas não deverão
compor o saldo do aging.

### RN009 - Renegociações

As renegociações deverão preservar o histórico
das obrigações originais.

A operação deverá registrar:

- Contrato relacionado.
- Parcelas renegociadas.
- Saldo renegociado.
- Descontos concedidos.
- Encargos incorporados.
- Novas parcelas.
- Data da renegociação.

Obrigações substituídas não poderão ser contabilizadas
simultaneamente com suas novas parcelas.

### RN010 - Distratos

Contratos cancelados deverão possuir evento formal
de distrato, contendo data e valor de cancelamento.

Os recebíveis cancelados deverão ser excluídos
da carteira ativa a partir da data do evento.

Eventuais devoluções aos clientes deverão ser
identificadas separadamente no fluxo financeiro.

### RN011 - Risco de crédito

O modelo deverá considerar:

- Probability of Default (PD).
- Loss Given Default (LGD).
- Exposure at Default (EAD).
- Expected Credit Loss (ECL).

Fórmula simplificada:

ECL = PD x LGD x EAD

PD e LGD deverão permanecer entre zero e um.

O horizonte temporal da PD deverá ser explicitado.

Inicialmente, os parâmetros serão simulados,
com possibilidade de estimação posterior utilizando
o histórico sintético.

Classificações previstas:

- A: baixo risco.
- B: risco moderado.
- C: risco relevante.
- D: risco elevado.
- E: risco crítico.

O modelo possui finalidade demonstrativa e não representa
uma implementação integral do CPC 48 ou IFRS 9.

### RN012 - Elegibilidade para securitização

Os recebíveis deverão atender aos seguintes
critérios internos simulados:

- Contrato ativo.
- Ausência de parcelas vencidas com saldo em aberto.
- Histórico mínimo de seis meses de pagamentos.
- Rating A ou B.
- Prazo residual mínimo de 12 meses.
- Documentação regular.
- Ausência de vinculação incompatível a outra operação.

Os critérios deverão ser parametrizáveis.

Essas regras representam uma política interna fictícia
e não requisitos legais universais de emissão de CRIs.

### RN013 - Securitização

As operações simuladas deverão permitir:

- Seleção dos recebíveis elegíveis.
- Constituição de carteira de lastro.
- Definição do volume da operação.
- Aplicação de deságio.
- Definição de custos de estruturação.
- Projeção de amortizações.
- Definição da taxa de remuneração.
- Avaliação da cobertura financeira.
- Comparação com alternativas de financiamento.

A natureza da operação, cessão ou financiamento estruturado,
deverá ser explicitada em cada cenário.

Operações sintéticas não poderão ser apresentadas
como emissões reais registradas na CVM.

### RN014 - Fluxo de caixa

O fluxo financeiro deverá distinguir:

- Recebimentos previstos.
- Recebimentos realizados.
- Recebimentos em atraso.
- Recuperação de crédito.
- Encargos recebidos.
- Devoluções decorrentes de distratos.
- Captações financeiras.
- Custos e amortizações das operações simuladas.

Valores realizados e projetados deverão ser
identificados separadamente.

### RN015 - Data de referência

Todas as análises de carteira deverão permitir
a utilização de uma data de referência.

Eventos posteriores a essa data não poderão
influenciar os indicadores históricos.

## 8. Requisitos funcionais

| ID | Requisito | Prioridade |
|---|---|---|
| RF001 | Ingerir indicadores do BCB | Alta |
| RF002 | Ingerir informações públicas de CRIs | Alta |
| RF003 | Ingerir indicadores do IBGE | Média |
| RF004 | Gerar carteira imobiliária sintética | Alta |
| RF005 | Controlar contratos e parcelas | Alta |
| RF006 | Processar pagamentos | Alta |
| RF007 | Calcular saldos históricos | Alta |
| RF008 | Calcular inadimplência e aging | Alta |
| RF009 | Classificar risco de crédito | Alta |
| RF010 | Calcular perda esperada | Alta |
| RF011 | Projetar fluxo de caixa | Alta |
| RF012 | Identificar recebíveis elegíveis | Alta |
| RF013 | Simular operações de securitização | Alta |
| RF014 | Comparar alternativas de captação | Alta |
| RF015 | Disponibilizar simulador Excel | Alta |
| RF016 | Disponibilizar dashboards Power BI | Alta |
| RF017 | Registrar execuções de pipelines | Alta |
| RF018 | Executar testes de qualidade | Alta |
| RF019 | Executar reconciliações financeiras | Alta |
| RF020 | Documentar fontes e metodologias | Alta |

## 9. Requisitos não funcionais

| ID | Requisito |
|---|---|
| RNF001 | Pipelines idempotentes |
| RNF002 | Cargas incrementais quando aplicáveis |
| RNF003 | Rastreabilidade da origem dos dados |
| RNF004 | Tratamento de exceções |
| RNF005 | Logging estruturado |
| RNF006 | Proteção das credenciais |
| RNF007 | Integridade referencial |
| RNF008 | Precisão monetária |
| RNF009 | Reprodutibilidade dos dados sintéticos |
| RNF010 | Código modular e documentado |
| RNF011 | Testes automatizados |
| RNF012 | Versionamento do banco de dados |
| RNF013 | Segregação entre dados reais e sintéticos |
| RNF014 | Controle de permissões no banco |
| RNF015 | Monitoramento do consumo de armazenamento |

## 10. Indicadores financeiros

| Indicador | Definição |
|---|---|
| Portfolio Balance | Saldo total em aberto |
| Overdue Balance | Saldo vencido em aberto |
| Current Balance | Saldo a vencer |
| Delinquency Rate | Saldo vencido / saldo total |
| Delinquency 90+ | Saldo vencido acima de 90 dias / saldo total |
| Collection Rate | Recebido da safra / previsto da mesma safra |
| Recovery Rate | Recuperação da carteira vencida / saldo inicial da carteira |
| Average Ticket | Valor dos contratos / quantidade de contratos |
| PD | Probabilidade de inadimplência |
| LGD | Percentual de perda em caso de inadimplência |
| EAD | Exposição no momento da inadimplência |
| ECL | PD x LGD x EAD |
| Eligible Receivables | Saldo de recebíveis elegíveis |
| Funding Cost | Custo efetivo da captação |
| NPV | Valor presente líquido |
| IRR | Taxa interna de retorno |
| Duration | Prazo médio ponderado pelo valor presente |
| DSCR | Fluxo disponível / serviço da dívida |

Denominadores iguais a zero deverão ser tratados explicitamente.

As métricas monetárias deverão identificar se incluem
principal, correção monetária e encargos.

As fórmulas detalhadas deverão ser documentadas
no dicionário de indicadores.

## 11. Entregáveis

### 11.1 Banco de dados

- Schemas Medallion.
- Tabelas relacionais.
- Constraints e índices.
- Views analíticas.
- Funções SQL.
- Scripts de migração.

### 11.2 Python

- Conectores de fontes públicas.
- Gerador de dados sintéticos.
- Pipelines de ingestão e transformação.
- Módulos de validação.
- Cálculos financeiros.
- Testes automatizados.

### 11.3 Excel

Simulador financeiro contendo:

- Premissas editáveis.
- Projeção de fluxo de caixa.
- Simulação de securitização.
- VPL e TIR.
- Custo efetivo da captação.
- Análise de sensibilidade.
- Comparação de cenários.

### 11.4 Power BI

Páginas previstas:

1. Executive Overview.
2. Receivables Management.
3. Credit Risk.
4. Capital Markets and CRI.
5. Macroeconomic Overview.

### 11.5 Documentação

- PRD.
- Arquitetura da solução.
- Modelo entidade-relacionamento.
- Dicionário de dados.
- Dicionário de indicadores.
- Metodologia financeira.
- Instruções de execução.
- Evidências dos resultados.
- Relatório executivo final.

## 12. Critérios de aceitação do MVP

- Ingestão funcional das fontes públicas selecionadas.
- Criação dos quatro schemas no Supabase.
- Geração de 1000 contratos sintéticos.
- Integridade entre clientes, imóveis e contratos.
- Reconciliação entre valores contratuais e parcelas.
- Reconciliação entre pagamentos e saldos.
- Ausência de duplicidades indevidas.
- Reexecução dos pipelines sem duplicar registros.
- Reconstrução de indicadores por data de referência.
- Cálculo validado de inadimplência e aging.
- Cálculo validado de perda esperada simplificada.
- Identificação de recebíveis elegíveis.
- Simulação financeira de securitização.
- Simulador Excel funcional.
- Dashboard Power BI funcional.
- Testes automatizados aprovados.
- Ausência de credenciais no repositório.
- Documentação suficiente para reprodução do projeto.

## 13. Fora do escopo

- Contabilidade completa da incorporadora.
- Gestão de obras e engenharia civil.
- Sistema ERP.
- Aplicação web para clientes.
- Operações financeiras reais.
- Integrações bancárias privadas.
- Dados pessoais reais.
- Apache Airflow.
- Implementação regulatória integral do CPC 48.
- Emissão efetiva de valores mobiliários.

## 14. Riscos e limitações

| Risco | Estratégia de mitigação |
|---|---|
| Limites do Supabase | Desenvolvimento incremental |
| Indisponibilidade de APIs | Retries e controle de falhas |
| Alteração das fontes | Validação de estrutura |
| Dados sintéticos pouco realistas | Premissas parametrizáveis |
| Erros financeiros | Testes e reconciliação |
| Vazamento de credenciais | Variáveis de ambiente e Gitignore |
| Duplicação de registros | Chaves únicas e idempotência |
| Escopo excessivo | Priorização do MVP |
| Viés do modelo de risco | Documentação das limitações |
| Ausência de séries públicas | Revisão formal das premissas |

## 15. Controle de versões

| Versão | Descrição |
|---|---|
| 1.0.0 | Definição inicial dos requisitos e regras de negócio |
