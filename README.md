
# Real Estate Financial Intelligence

> Engenharia de Dados aplicada a Operações Financeiras, Gestão de Recebíveis, Risco de Crédito e Mercado de Capitais.

![Status](https://img.shields.io/badge/Status-Under%20Development-orange)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?logo=microsoftexcel&logoColor=white)

## 1. Visão geral

Real Estate Financial Intelligence é um projeto de inteligência financeira voltado ao setor imobiliário.

O projeto simula um ambiente corporativo de operações financeiras, integrando dados econômicos oficiais, informações do mercado de capitais e uma carteira sintética de recebíveis imobiliários.

A proposta é demonstrar como Engenharia de Dados, SQL, programação e modelagem financeira podem apoiar a tomada de decisão em uma diretoria financeira.

## 2. Problemas de negócio

A solução pretende responder às seguintes perguntas:

- Qual é o saldo atual da carteira de recebíveis?
- Qual é a exposição financeira à inadimplência?
- Quais contratos apresentam maior risco de crédito?
- Qual é a expectativa de recebimentos futuros?
- Como juros e inflação afetam o fluxo de caixa?
- Qual é o volume de recebíveis elegíveis para securitização?
- Qual é o custo efetivo de uma operação de captação?
- Como comparar estruturas alternativas de financiamento?

## 3. Arquitetura da solução

O projeto utiliza arquitetura Medallion e processamento ELT, com armazenamento centralizado no PostgreSQL/Supabase.

```mermaid
flowchart TD
    A[BCB] --> E[Python Ingestion]
    B[CVM] --> E
    C[IBGE] --> E
    D[Synthetic Portfolio] --> E

    E --> F

    subgraph SUPABASE[Supabase - PostgreSQL]
        F[Bronze - Raw Data]
        G[Silver - Validated Data]
        H[Gold - Business Data]
        I[Audit - Data Quality]

        F --> G
        G --> H

        F -.-> I
        G -.-> I
        H -.-> I
    end

    H --> J[Power BI]
    H --> K[Excel]

    J --> L[Financial Decision Making]
    K --> L
```

## 4. Stack tecnológica

| Tecnologia | Aplicação |
|---|---|
| Python | Ingestão, automação, simulação e cálculos financeiros |
| PostgreSQL | Armazenamento e processamento de dados |
| Supabase | Infraestrutura de banco de dados em nuvem |
| SQL | Modelagem, transformações e consultas analíticas |
| Power BI | Dashboards e indicadores financeiros |
| Excel | Modelagem financeira e simulação de cenários |
| Pytest | Testes automatizados |
| Git | Controle de versão |
| GitHub | Documentação e portfólio |

## 5. Fontes de dados

| Fonte | Dados previstos | Natureza |
|---|---|---|
| Banco Central do Brasil | Selic, CDI, IPCA e expectativas | Pública |
| CVM | Informações sobre CRIs e securitização | Pública |
| IBGE | Indicadores socioeconômicos e construção civil | Pública |
| Python | Contratos, clientes, parcelas e pagamentos | Sintética |

### Portais oficiais

- BCB: https://dadosabertos.bcb.gov.br/
- CVM: https://dados.cvm.gov.br/
- IBGE: https://servicodados.ibge.gov.br/api/docs/

## 6. Arquitetura de dados

| Schema | Responsabilidade |
|---|---|
| bronze | Dados brutos e metadados de ingestão |
| silver | Dados tratados, validados e integrados |
| gold | Data marts e indicadores de negócio |
| audit | Rastreabilidade, auditoria e qualidade |

## 7. Domínios analíticos

### Gestão de recebíveis

- Saldo da carteira.
- Recebimentos previstos e realizados.
- Aging list.
- Inadimplência.
- Recuperação de crédito.
- Análise de safras de contratos.

### Risco de crédito

- Probability of Default (PD).
- Exposure at Default (EAD).
- Loss Given Default (LGD).
- Expected Credit Loss (ECL).
- Roll rate.
- Concentração de risco.

### Mercado de capitais

- Certificados de Recebíveis Imobiliários (CRI).
- Securitização de recebíveis.
- Estruturas de captação.
- Custo efetivo de financiamento.
- Duration e fluxo de amortização.
- Análise de elegibilidade de lastro.

### Modelagem financeira

- Fluxo de caixa projetado.
- Valor Presente Líquido (VPL).
- Taxa Interna de Retorno (TIR).
- Análise de sensibilidade.
- Cenários econômicos.
- Comparação de alternativas de captação.

## 8. Estrutura do repositório

| Diretório | Finalidade |
|---|---|
| config/ | Parâmetros e configurações |
| src/database/ | Conexão e operações de banco |
| src/ingestion/ | Integração com fontes externas |
| src/simulation/ | Geração da carteira sintética |
| src/transformation/ | Transformações de dados |
| src/validation/ | Qualidade e validação |
| src/analytics/ | Cálculos e regras financeiras |
| src/utils/ | Funções auxiliares |
| pipelines/ | Coordenação dos processos |
| sql/ | Modelagem e processamento SQL |
| notebooks/ | Análises exploratórias |
| data/samples/ | Amostras públicas ou sintéticas |
| data/temp/ | Arquivos temporários |
| docs/ | Documentação técnica e de negócio |
| excel/ | Modelos financeiros |
| powerbi/ | Dashboards e modelos semânticos |
| tests/ | Testes automatizados |
| logs/ | Registros locais de execução |

## 9. Qualidade e governança

- Rastreabilidade das fontes de dados.
- Controle de execução dos pipelines.
- Cargas incrementais e idempotentes.
- Validação de integridade referencial.
- Reconciliação de valores financeiros.
- Controle de duplicidades.
- Testes unitários e de integração.
- Proteção de credenciais.
- Segregação entre dados públicos e sintéticos.

## 10. Roadmap

- [x] Estruturação do repositório.
- [x] Definição da arquitetura.
- [x] Configuração do Git local.
- [x] Configuração do Gitignore.
- [ ] Configuração do ambiente Python.
- [ ] Definição dos requisitos de negócio.
- [ ] Modelagem de dados.
- [ ] Configuração do Supabase.
- [ ] Ingestão de dados macroeconômicos.
- [ ] Ingestão de dados da CVM.
- [ ] Ingestão de dados do IBGE.
- [ ] Geração da carteira imobiliária sintética.
- [ ] Desenvolvimento dos pipelines ELT.
- [ ] Indicadores de recebíveis.
- [ ] Modelagem de risco de crédito.
- [ ] Modelagem de securitização.
- [ ] Simulador financeiro em Excel.
- [ ] Dashboards em Power BI.
- [ ] Testes e reconciliação.
- [ ] Documentação final.
- [ ] Publicação no GitHub.

## 11. Segurança e política de dados

Credenciais devem permanecer exclusivamente na configuração local, por meio de variáveis de ambiente. O arquivo `.env` não deve ser versionado.

As camadas persistentes de dados permanecem no Supabase.

Apenas pequenas amostras públicas ou sintéticas, devidamente revisadas, poderão ser disponibilizadas no repositório.

## 12. Aviso

Este projeto possui finalidade educacional e de demonstração profissional.

A carteira imobiliária e as operações financeiras simuladas não representam dados reais de nenhuma incorporadora.

Os indicadores e modelos desenvolvidos não constituem recomendações de investimento.

## 13. Status

Projeto em desenvolvimento.

A arquitetura e os domínios de negócio foram definidos. Os pipelines, modelos financeiros e dashboards ainda serão implementados e validados.
