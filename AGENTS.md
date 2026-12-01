# Real Estate Financial Intelligence

## 1. Contexto do projeto

Projeto de portfolio profissional voltado a Engenharia de Dados,
Operacoes Financeiras, Gestao de Recebiveis, Risco de Credito
e Mercado de Capitais no setor imobiliario.

A solucao deve simular um ambiente corporativo de inteligencia
financeira, integrando dados publicos e uma carteira imobiliaria
sintetica.

O projeto nao representa uma operacao real da MRV&CO e nao utiliza
dados privados de empresas.

## 2. Stack tecnologica

- Python: ingestao, simulacao, automacao e calculos financeiros.
- SQL: modelagem, transformacao e consultas analiticas.
- PostgreSQL/Supabase: armazenamento centralizado.
- Excel: modelagem financeira e simulacao de cenarios.
- Power BI: dashboards operacionais e executivos.
- Git e GitHub: versionamento e documentacao.
- Pytest: testes automatizados.

Airflow esta fora do escopo.

## 3. Arquitetura de dados

Adotar arquitetura Medallion e processamento ELT.

Todas as camadas persistentes devem permanecer no Supabase:

- bronze: dados brutos e metadados de ingestao.
- silver: dados tratados, padronizados e integrados.
- gold: indicadores financeiros e data marts analiticos.
- audit: auditoria, qualidade e controle dos pipelines.

Nao manter copias permanentes das camadas no ambiente local.

Python deve executar prioritariamente a extracao, carga,
orquestracao e calculos especializados.

SQL deve executar prioritariamente as transformacoes relacionais
e a construcao das estruturas analiticas.

## 4. Fontes de dados previstas

- Banco Central do Brasil (BCB).
- Comissao de Valores Mobiliarios (CVM).
- Instituto Brasileiro de Geografia e Estatistica (IBGE).
- Carteira imobiliaria sintetica gerada em Python.

Dados publicos e sinteticos devem ser identificaveis e segregados.

## 5. Dominios de negocio

- Indicadores macroeconomicos.
- Gestao de contratos imobiliarios.
- Gestao de recebiveis.
- Inadimplencia e recuperacao de credito.
- Risco de credito.
- Fluxo de caixa.
- Certificados de Recebiveis Imobiliarios (CRI).
- Securitizacao e captacao financeira.
- Modelagem financeira e analise de cenarios.

## 6. Estrutura do projeto

- config/: parametros e configuracoes.
- src/database/: conexoes e operacoes de banco.
- src/ingestion/: integracao com fontes externas.
- src/simulation/: geracao de dados sinteticos.
- src/transformation/: transformacoes de dados.
- src/validation/: validacoes e qualidade.
- src/analytics/: regras de negocio e calculos financeiros.
- src/utils/: funcoes auxiliares.
- pipelines/: coordenacao dos processos.
- sql/migrations/: versionamento do banco.
- sql/schemas/: definicao dos schemas.
- sql/tables/: definicao das tabelas.
- sql/views/: views analiticas.
- sql/functions/: funcoes PostgreSQL.
- sql/queries/: consultas analiticas.
- notebooks/: analises exploratorias.
- data/samples/: pequenas amostras publicas ou sinteticas.
- data/temp/: arquivos temporarios nao versionados.
- docs/: documentacao tecnica e de negocio.
- excel/: modelos financeiros.
- powerbi/: dashboards e modelos semanticos.
- tests/: testes unitarios e de integracao.
- logs/: logs locais nao versionados.

## 7. Padroes de desenvolvimento

- Utilizar nomenclatura tecnica em ingles.
- Utilizar snake_case para identificadores Python e SQL.
- Escrever a documentacao de negocio em portugues.
- Adotar funcoes modulares e reutilizaveis.
- Utilizar type hints nas funcoes Python.
- Evitar duplicidade de regras de negocio.
- Implementar tratamento de excecoes e logging.
- Garantir idempotencia nos pipelines.
- Utilizar cargas incrementais quando aplicavel.
- Utilizar tipos numericos adequados para valores monetarios.
- Evitar SELECT * em consultas de producao.
- Utilizar consultas SQL parametrizadas.
- Documentar premissas e formulas financeiras.
- Garantir rastreabilidade dos dados.
- Implementar testes de qualidade e reconciliacao.

## 8. Seguranca

- Nunca versionar credenciais, senhas ou tokens.
- Utilizar variaveis de ambiente.
- Preservar o arquivo .env.example sem credenciais reais.
- Aplicar o principio de menor privilegio no banco.
- Nao expor schemas ou tabelas desnecessariamente.
- Nao publicar dados pessoais ou privados.
- Nao executar operacoes destrutivas sem autorizacao.

## 9. Versionamento

- Utilizar Git.
- Manter a branch principal main.
- Adotar Conventional Commits.
- Produzir commits pequenos e coerentes.
- Nao realizar push ou publicar repositorios sem autorizacao.

## 10. Diretrizes para agentes de desenvolvimento

- Ler AGENTS.md e README.md antes de iniciar alteracoes.
- Verificar o estado atual do repositorio.
- Preservar alteracoes existentes.
- Respeitar as decisoes arquiteturais.
- Nao adicionar dependencias desnecessarias.
- Nao inventar dados, fontes ou regras financeiras.
- Diferenciar dados reais de simulacoes.
- Validar o codigo antes de considerar uma tarefa concluida.
- Atualizar a documentacao quando houver mudancas relevantes.
- Desenvolver uma etapa por vez.
- Aguardar validacao do usuario antes de avancar.
- Registrar decisoes arquiteturais duradouras.

## 11. Status inicial

- Estrutura de diretorios: concluida.
- Git local: configurado.
- Gitignore: configurado e validado.
- Arquitetura Medallion: definida.
- Supabase: pendente.
- Ambiente Python: pendente.
- Requisitos de negocio: pendentes.
- Modelagem de dados: pendente.
- Pipelines: pendentes.
- Excel e Power BI: pendentes.
- Publicacao no GitHub: pendente.
