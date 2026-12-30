# Bruno Q. Pereira

### CTO · VP de Tecnologia & Inovação · Head of IT & Digital

Lidero times de engenharia e tecnologia da estratégia à execução: arquitetura de sistemas, escalabilidade, IA aplicada e cultura de engenharia orientada a resultado de negócio.

Escrevo sobre IA que realmente age na operação, governança e interoperabilidade de dados na saúde. Veja os [artigos e a participação em mídia](#artigos-e-mídia).

[![LinkedIn](https://img.shields.io/badge/LinkedIn-bruno--q--pereira-0A66C2?style=flat-square)](https://www.linkedin.com/in/bruno-q-pereira/)

![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Java](https://img.shields.io/badge/-Java-007396?style=flat-square&logo=openjdk&logoColor=white) ![Go](https://img.shields.io/badge/-Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![AWS](https://img.shields.io/badge/-AWS-232F3E?style=flat-square) ![Azure](https://img.shields.io/badge/-Azure-0078D4?style=flat-square) ![GCP](https://img.shields.io/badge/-GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white) ![Kubernetes](https://img.shields.io/badge/-Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

[Sobre](#sobre) · [Artigos e mídia](#artigos-e-mídia) · [Projetos](#projetos-em-destaque) · [Formação](#formação-e-mentoria) · [Stack](#stack-principal) · [Must Follow 2027](#must-follow-2027) · [Radar](#radar-de-tecnologia) · [Referências](#referências-para-times-de-alta-performance)

<details>
<summary><b>English summary</b></summary>

<br>

Technology executive (CTO / VP of Technology & Innovation) based in São Paulo, Brazil. I lead engineering teams from strategy to execution, across distributed architecture, multi-cloud, applied AI and DevSecOps, and I write about AI, governance and data interoperability in healthcare.

</details>

## Sobre

Executivo de tecnologia (C-Level) com atuação de ponta a ponta: definição de estratégia técnica, arquitetura de plataformas escaláveis, formação e liderança de times de alta performance, e entrega de produtos digitais que geram valor mensurável de negócio. Transito com fluência entre a mesa de decisão (roadmap, budget, risco, parcerias) e o código (arquitetura de referência, revisão técnica, prova de conceito).

- **Liderança executiva:** estratégia de engenharia, OKRs, budgeting, gestão de risco, M&A técnico e due diligence.
- **Engenharia:** arquitetura distribuída, event-driven, plataformas internas (IDP) e métricas DORA.
- **Cloud & Multi-cloud:** AWS, Azure, GCP e OCI, com arquitetura, IaC e migração entre provedores.
- **IA aplicada:** RAG, agentes, MCP, RPA inteligente, IA corporativa self-hosted e governança de modelos.
- **DevSecOps & Plataforma:** GitOps, IaC, políticas como código e segurança no ciclo de vida.

Os repositórios públicos deste perfil foram organizados e publicados a partir de 2026 como uma iniciativa pessoal de compartilhar referências práticas de arquitetura e engenharia com a comunidade técnica, com base em padrões e decisões consolidados ao longo da minha atuação profissional.

## Artigos e mídia

- 📰 [O ano em que a inteligência artificial terá de provar que age](https://medicinasa.com.br/ia-provar-age/): artigo autoral na Medicina S/A sobre agent washing, governança e IA que realmente age na operação (2026).
- 📰 [O custo invisível da IA na saúde começa antes da tecnologia](https://saudedigitalnews.com.br/24/06/2026/o-custo-invisivel-da-ia-na-saude-comeca-antes-da-tecnologia/): artigo autoral na Saúde Digital News sobre dívida de contexto, interoperabilidade e governança de dados (2026).
- 📰 [Do registro à ação: o novo papel do prontuário eletrônico na era agêntica](https://medicinasa.com.br/salux-edicao34/): matéria na Medicina S/A (Edição 34) sobre agentes de IA e prontuário eletrônico.
- 🎤 [Podcast Saúde Business, EP 9 | Hospitalar 2026](https://www.youtube.com/watch?v=oWTKVAjts2U): participação no podcast do Portal Saúde Business, gravado na 31ª edição da Hospitalar.

## Projetos em destaque

| Projeto | O que mostra | Stack | CI |
|---|---|---|---|
| [ai-rag-platform](https://github.com/bruno1186/ai-rag-platform) | Plataforma RAG com servidor MCP e modo demo que roda sem credenciais | Python / FastAPI | – |
| [rpa-ai-automation](https://github.com/bruno1186/rpa-ai-automation) | Orquestrador RPA (retry e idempotência) com triagem por IA plugável | Python / IA | [![CI](https://github.com/bruno1186/rpa-ai-automation/actions/workflows/ci.yml/badge.svg)](https://github.com/bruno1186/rpa-ai-automation/actions) |
| [cloud-multicloud-iac](https://github.com/bruno1186/cloud-multicloud-iac) | Infraestrutura como código multi-cloud: AWS, Azure, GCP e OCI | Terraform | [![CI](https://github.com/bruno1186/cloud-multicloud-iac/actions/workflows/terraform-ci.yml/badge.svg)](https://github.com/bruno1186/cloud-multicloud-iac/actions) |
| [devsecops-toolkit](https://github.com/bruno1186/devsecops-toolkit) | Pipelines com security gates, IaC e políticas como código | Terraform / OPA | [![CI](https://github.com/bruno1186/devsecops-toolkit/actions/workflows/security.yml/badge.svg)](https://github.com/bruno1186/devsecops-toolkit/actions) |
| [payments-api-dotnet](https://github.com/bruno1186/payments-api-dotnet) | API de pagamentos (autoriza, captura e estorna) com idempotência e testes | .NET 8 / C# | [![CI](https://github.com/bruno1186/payments-api-dotnet/actions/workflows/ci.yml/badge.svg)](https://github.com/bruno1186/payments-api-dotnet/actions) |
| [data-lakehouse-etl](https://github.com/bruno1186/data-lakehouse-etl) | Pipeline ETL bronze/silver/gold portável para Snowflake e Databricks | Python / DuckDB | [![CI](https://github.com/bruno1186/data-lakehouse-etl/actions/workflows/ci.yml/badge.svg)](https://github.com/bruno1186/data-lakehouse-etl/actions) |
| [engineering-metrics-dora](https://github.com/bruno1186/engineering-metrics-dora) | Calculadora de métricas DORA com classificação Elite/High/Medium/Low | Python | [![CI](https://github.com/bruno1186/engineering-metrics-dora/actions/workflows/ci.yml/badge.svg)](https://github.com/bruno1186/engineering-metrics-dora/actions) |
| [software-engineering-playbook](https://github.com/bruno1186/software-engineering-playbook) | Playbook de liderança técnica: arquitetura, pessoas, projetos e ADRs | Documentação | – |

<details>
<summary><b>Ver os outros 13 projetos</b></summary>

<br>

| Projeto | Descrição | Stack |
|---|---|---|
| [aws-serverless-orders-api](https://github.com/bruno1186/aws-serverless-orders-api) | API serverless de pedidos com Lambda, API Gateway e DynamoDB | AWS SAM / Node.js |
| [azure-functions-notifications](https://github.com/bruno1186/azure-functions-notifications) | Serviço de notificações orientado a eventos (HTTP + Queue trigger) | Azure Functions |
| [gcp-cloudrun-inventory](https://github.com/bruno1186/gcp-cloudrun-inventory) | Microsserviço de inventário containerizado para Cloud Run | Go / Docker |
| [backend-api](https://github.com/bruno1186/backend-api) | API REST com Swagger e caminho produtivo com Prisma | NestJS |
| [java-task-api](https://github.com/bruno1186/java-task-api) | API de tarefas em Java puro (sem framework), com JUnit | Java |
| [url-shortener](https://github.com/bruno1186/url-shortener) | Encurtador de URLs com storage plugável e testes | Go |
| [integracoes-service](https://github.com/bruno1186/integracoes-service) | Serviço de integrações que recebe webhooks, transforma eventos e encaminha para APIs | Node.js / TypeScript |
| [frontend-web](https://github.com/bruno1186/frontend-web) | Aplicação web com App Router e consumo da backend-api | Next.js / React |
| [retail-dashboard-angular](https://github.com/bruno1186/retail-dashboard-angular) | Dashboard de varejo com KPIs reativos e testes headless | Angular / RxJS |
| [mobility-app-flutter](https://github.com/bruno1186/mobility-app-flutter) | App de mobilidade com tarifa dinâmica, testes unitários e de widget | Flutter / Dart |
| [mobile-app](https://github.com/bruno1186/mobile-app) | App iOS e Android com navegação, estado global e integração com API | React Native / Expo |
| [crypto-web3](https://github.com/bruno1186/crypto-web3) | Smart contracts e dApp (Hardhat, ethers.js, testes) | Solidity / React |
| [ringbuffer-c](https://github.com/bruno1186/ringbuffer-c) | Ring buffer em C11 para streaming de eventos (gcc/clang, ASan) | C |

</details>

O selo de CI mostra o resultado atual de build e testes no GitHub Actions. Os projetos `gcp-cloudrun-inventory`, `backend-api`, `java-task-api` e `url-shortener` também publicam [imagens Docker no GHCR](https://github.com/bruno1186?tab=packages).

## Formação e mentoria

- **[Carreira_Tech](https://github.com/bruno1186/Carreira_Tech):** referência viva que uso para orientar squads e mentorados. Uma trilha estruturada de carreira em tecnologia e engenharia de dados, construída a partir da minha experiência liderando times de alta performance.
- **[Inovacao-IA-IoT-Robotica](https://github.com/bruno1186/Inovacao-IA-IoT-Robotica):** trilha de estudos e curadoria sobre inovação, IoT, inteligência artificial e robótica.

## Stack principal

| Área | Tecnologias |
|---|---|
| **Linguagens** | TypeScript · JavaScript/Node · Python · Java · C# / .NET · C · Go · Dart · Solidity |
| **Backend** | NestJS · Express/Node · Spring · FastAPI · ASP.NET Core |
| **Frontend** | React · Next.js · Angular · Tailwind |
| **Mobile** | Flutter · React Native · Expo |
| **Cloud** | AWS (Lambda, API Gateway, DynamoDB, S3) · Azure (Functions, Storage) · GCP (Cloud Run, GCS) · OCI (Object Storage) |
| **Dados/ETL** | PostgreSQL · Kafka · Snowflake · Databricks · dbt · DuckDB · Airbyte |
| **IA & RPA** | RAG · Agentes · MCP · LangChain · LlamaIndex · Ollama/vLLM · automação RPA + LLM |
| **Infra** | Docker · Kubernetes · Terraform · GitHub Actions · Argo CD |

## Must Follow 2027

| Categoria | Projeto | Valor para liderança |
|---|---|---|
| IA | [OpenAI Cookbook](https://github.com/openai/openai-cookbook) | Arquiteturas e boas práticas de LLMs |
| IA | [LangChain](https://github.com/langchain-ai/langchain) | Agentes e aplicações corporativas |
| IA | [LlamaIndex](https://github.com/run-llama/llama_index) | Gestão de conhecimento e RAG |
| IA | [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) | Sistemas multiagentes em produção (sucessor do AutoGen) |
| IA | [CrewAI](https://github.com/crewAIInc/crewAI) | Orquestração de agentes |
| Cloud | [Crossplane](https://github.com/crossplane/crossplane) | Infraestrutura como código multi-cloud via Kubernetes |
| Plataforma | [Backstage](https://github.com/backstage/backstage) | Governança da engenharia |
| Observabilidade | [OpenTelemetry](https://github.com/open-telemetry/opentelemetry-collector) | Padrão de telemetria |
| GitOps | [Argo CD](https://github.com/argoproj/argo-cd) | Entrega contínua e automação |
| Dados | [Apache Kafka](https://github.com/apache/kafka) | Backbone de eventos em tempo real |
| Segurança | [Keycloak](https://github.com/keycloak/keycloak) | Identidade e acesso |
| Infra | [Kubernetes](https://github.com/kubernetes/kubernetes) | Orquestração de contêineres |
| Arquitetura | [Temporal](https://github.com/temporalio/temporal) | Workflows duráveis e resilientes |

## Radar de tecnologia

Curadoria dos projetos open source que uso como referência de arquitetura e acompanho de perto.

**Em observação (dezembro de 2026):** projetos em alta no GitHub que estou acompanhando, ainda sem recomendação de uso.

| Tendência | Projeto | Por que observar |
|---|---|---|
| Custo de agentes | [TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | Busca reduzir o custo de agentes de código sem trocar de ferramenta |
| Agentes que usam o computador | [NVIDIA NOCA](https://github.com/NVIDIA/NOCA) | Automação de desktop e navegador em máquina isolada, com foco em pesquisa |
| Interfaces geradas por IA | [OpenUI](https://github.com/thesysdev/openui) | A IA monta telas a partir de componentes definidos pelo time |
| Skills e plugins de agentes | [Cursor Plugins](https://github.com/cursor/plugins) · [OpenAI Plugins](https://github.com/openai/plugins) | Empacotam práticas e ferramentas do time para reuso por agentes |

<details>
<summary><b>Ver o radar completo por área</b></summary>

<br>

| Área | Projetos |
|---|---|
| **IA Generativa & Agentes** | [OpenAI Cookbook](https://github.com/openai/openai-cookbook) · [LangChain](https://github.com/langchain-ai/langchain) · [LlamaIndex](https://github.com/run-llama/llama_index) · [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) · [CrewAI](https://github.com/crewAIInc/crewAI) · [Open WebUI](https://github.com/open-webui/open-webui) · [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) |
| **IA Corporativa (self-hosted / inferência)** | [Ollama](https://github.com/ollama/ollama) · [vLLM](https://github.com/vllm-project/vllm) · [LiteLLM](https://github.com/BerriAI/litellm) · [Haystack](https://github.com/deepset-ai/haystack) · [Dify](https://github.com/langgenius/dify) |
| **RPA & Automação Inteligente** | [Robocorp RPA Framework](https://github.com/robocorp/rpaframework) · [n8n](https://github.com/n8n-io/n8n) · [Playwright](https://github.com/microsoft/playwright) · [Apache Airflow](https://github.com/apache/airflow) |
| **Engenharia de Software & Plataforma** | [Backstage](https://github.com/backstage/backstage) · [OpenTelemetry](https://github.com/open-telemetry/opentelemetry-collector) · [SonarQube](https://github.com/SonarSource/sonarqube) · [Dependency-Track](https://github.com/DependencyTrack/dependency-track) · [Apache APISIX](https://github.com/apache/apisix) |
| **Cloud & Multi-cloud** | Terraform Providers ([AWS](https://github.com/hashicorp/terraform-provider-aws), [Azure](https://github.com/hashicorp/terraform-provider-azurerm), [GCP](https://github.com/hashicorp/terraform-provider-google), [OCI](https://github.com/oracle/terraform-provider-oci)) · [AWS SAM](https://github.com/aws/serverless-application-model) · [Azure Functions Core Tools](https://github.com/Azure/azure-functions-core-tools) · [Google Cloud Run](https://github.com/GoogleCloudPlatform/cloud-run-samples) · [Crossplane](https://github.com/crossplane/crossplane) |
| **DevOps & GitOps** | [Argo CD](https://github.com/argoproj/argo-cd) · [Flux](https://github.com/fluxcd/flux2) · [Tekton](https://github.com/tektoncd/pipeline) · [Kubernetes](https://github.com/kubernetes/kubernetes) · [Helm](https://github.com/helm/helm) |
| **Observabilidade** | [Grafana](https://github.com/grafana/grafana) · [Prometheus](https://github.com/prometheus/prometheus) · [Jaeger](https://github.com/jaegertracing/jaeger) · [VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics) · [Loki](https://github.com/grafana/loki) |
| **Arquitetura de Dados & Analytics** | [Apache Kafka](https://github.com/apache/kafka) · [Apache Flink](https://github.com/apache/flink) · [Airbyte](https://github.com/airbytehq/airbyte) · [dbt](https://github.com/dbt-labs/dbt) · [DuckDB](https://github.com/duckdb/duckdb) · [Delta Lake](https://github.com/delta-io/delta) · [Snowflake Connector](https://github.com/snowflakedb/snowflake-connector-python) |
| **Segurança & DevSecOps** | [OWASP Cheat Sheets](https://github.com/OWASP/CheatSheetSeries) · [Trivy](https://github.com/aquasecurity/trivy) · [Falco](https://github.com/falcosecurity/falco) · [Keycloak](https://github.com/keycloak/keycloak) · [HashiCorp Vault](https://github.com/hashicorp/vault) |
| **Arquitetura Moderna** | [Temporal](https://github.com/temporalio/temporal) · [NATS](https://github.com/nats-io/nats-server) · [OpenFeature](https://github.com/open-feature/spec) · [OpenFGA](https://github.com/openfga/openfga) · [PocketBase](https://pocketbase.io/docs) |

</details>

## Referências para times de alta performance

Curadoria de repositórios que uso para formar critério técnico e de liderança em engenharia, dados, IA, integração/automação, cloud, segurança e gestão de pessoas e projetos em tecnologia.

<details>
<summary><b>Ver as 15 referências</b></summary>

<br>

| Tema | Repositório | Por que importa |
|---|---|---|
| Arquitetura & System Design | [system-design-primer](https://github.com/donnemartin/system-design-primer) | Referência clássica para design de sistemas em escala |
| Arquitetura & System Design | [awesome-software-architecture](https://github.com/mehdihadeli/awesome-software-architecture) | Curadoria de padrões (DDD, clean architecture, event-driven) |
| Arquitetura & System Design | [awesome-scalability](https://github.com/binhnguyennus/awesome-scalability) | Estudos de caso reais de sistemas de grande escala |
| Formação técnica | [developer-roadmap](https://github.com/nilbuild/developer-roadmap) | Trilhas de aprendizado para times de engenharia |
| IA & LLMs | [langchain](https://github.com/langchain-ai/langchain) | Framework de referência para agentes e apps com LLM |
| IA & LLMs | [transformers](https://github.com/huggingface/transformers) | Base de modelos de ML para texto, visão e áudio |
| IA & LLMs | [generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | Formação estruturada em IA generativa para times |
| Automação & Integração | [n8n](https://github.com/n8n-io/n8n) | Plataforma de automação de workflows e agentes de IA |
| Cloud & Multi-cloud | [terraform-provider-aws](https://github.com/hashicorp/terraform-provider-aws) | Referência de IaC para AWS em escala |
| Cloud & Multi-cloud | [azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | SDKs e boas práticas oficiais para integração com Azure |
| Dados & Analytics Engineering | [dbt](https://github.com/dbt-labs/dbt) | Padrão de mercado para transformação de dados como código |
| Dados & Analytics Engineering | [airflow](https://github.com/apache/airflow) | Orquestração de pipelines de dados |
| DevSecOps | [CheatSheetSeries](https://github.com/OWASP/CheatSheetSeries) | Referência de boas práticas de segurança de aplicações |
| Liderança & CTO | [awesome-cto](https://github.com/kuchin/awesome-cto) | Curadoria de recursos para CTOs e VPs de Engenharia |
| Gestão de pessoas & carreira | [engineeringladders](https://github.com/jorgef/engineeringladders) | Framework de trilhas de carreira em engenharia |

</details>

---

Quer trocar ideias sobre arquitetura, IA aplicada ou liderança técnica? Fale comigo pelo [LinkedIn](https://www.linkedin.com/in/bruno-q-pereira/).
