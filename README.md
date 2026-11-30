# CronoCheck

**Um projeto de auditoria de cronogramas, com regras explicáveis, evidências e revisão humana.**

![Estado: planejamento](https://img.shields.io/badge/estado-planejamento-8250DF)
![Produto: não implementado](https://img.shields.io/badge/produto-n%C3%A3o_implementado-BF8700)
![Python: validadores](https://img.shields.io/badge/Python-validadores-0969DA?logo=python&logoColor=white)
[![Validação documental](https://github.com/OsvaldoSantana/cronocheck/actions/workflows/repository-quality-gate.yml/badge.svg)](https://github.com/OsvaldoSantana/cronocheck/actions/workflows/repository-quality-gate.yml)

[Propósito](#o-que-é-e-para-quem) · [Estado](#onde-o-projeto-está) ·
[Explorar](#como-usar-este-repositório) · [Fluxo proposto](#como-o-produto-pretende-funcionar) ·
[Planejamento](#planejamento-e-decisões) · [Documentação](docs/README.md)

> [!IMPORTANT]
> **Fase 00 — descoberta e especificação. Gate G0 não aprovado.**
> O repositório contém documentos, validadores Python e planilhas sintéticas.
> C#/React são componentes da arquitetura proposta; não há aplicação implementada,
> interface navegável ou deploy do produto.

**Legenda:** 🟢 Implementado/evidenciado · 🔵 Em andamento documentado · 🟡 Pendente/a definir · 🟣 Experimental · 🔴 Bloqueio/cuidado concreto. A cor sempre acompanha um texto; não indica, sozinha, qualidade ou aprovação.

## O que é e para quem

O CronoCheck pretende ajudar profissionais de planejamento e gestão de obras a encontrar
problemas em cronogramas, entender por que cada problema foi sinalizado e registrar a
revisão. Os públicos e jornadas ainda são **hipóteses**, descritas nas
[personas](docs/product/personas-jtbd.md), sem entrevistas confirmatórias concluídas.

**Visão:** uma plataforma de auditoria e governança de versões de cronogramas. O
[blueprint](docs/CRONOCHECK_BLUEPRINT_V1.md) organiza esse destino; o
[PRD](docs/product/prd.md) descreve o escopo proposto do primeiro produto.

## Onde o projeto está

| Camada | Estado | Evidência |
|---|---|---|
| Requisitos, domínio e arquitetura | 🔵 Documentados e em revisão | [Estado do projeto](docs/PROJECT_STATE.md) |
| Planilhas de teste sintéticas | 🟢 Arquivos e validadores versionados | [Catálogo de fixtures](tests/fixtures/README.md) |
| UX e fluxos | 🟣 Desenhos propostos, sem interface executável | [Fluxos](docs/ux/flows.md) e [wireframes](docs/ux/wireframes.md) |
| Decisões OQ-01 e OQ-02 | 🟢 Aprovadas no alcance registrado | [Decisões de 14/10/2026](docs/product/decisions-2026-10-14.md) |
| PRD, OQ-03 a OQ-09 e Gate G0 | 🟡 Aprovação pendente | [Dossiê G0](docs/product/g0-readiness.md) |
| Aplicação e Fase 01 | 🔴 Não iniciadas; dependem das decisões previstas | [Estado do projeto](docs/PROJECT_STATE.md) |

## Como usar este repositório

### 1. Entender a proposta

Comece pelo [índice guiado](docs/README.md). Depois leia a
[jornada atual e proposta](docs/product/journey-as-is-to-be.md), o
[glossário](docs/product/domain-glossary.md) e os
[pontos que precisam de decisão](docs/product/decision-brief-f00.md).

### 2. Conferir os documentos e exemplos

Requer Python 3; os validadores abaixo usam a biblioteca padrão e não instalam o produto.

```bash
git clone https://github.com/OsvaldoSantana/cronocheck.git
cd cronocheck
python tests/documentation/validate_requirements.py
python tests/documentation/validate_ux_flows.py
python tests/documentation/validate_architecture.py
python tests/fixtures/validate_fixtures.py
python tests/documentation/validate_governance.py
python tests/documentation/validate_gate_readiness.py
```

Os comandos conferem integridade documental, rastreabilidade e estrutura das planilhas.
Eles não executam um parser de produção, não auditam cronogramas reais e não aprovam o Gate G0.

> [!TIP]
> *Fixture* é um exemplo de entrada criado para um teste. As planilhas de `tests/fixtures/`
> são sintéticas e incluem casos válidos e erros deliberados.

## Como o produto pretende funcionar

**Fluxo proposto, ainda não implementado.** Leia os detalhes e alternativas na
[arquitetura](docs/architecture/context-and-containers.md) e no
[contrato XLSX](docs/product/xlsx-import-contract-v0.md).

```mermaid
flowchart TD
    ENTRADA["Cronograma XLSX"] --> IMPORTACAO["Validar importação e preservar origem"]
    IMPORTACAO -->|"Entrada inválida"| ERRO["Explicar o erro de importação"]
    IMPORTACAO -->|"Versão aceita"| AUDITORIA["Executar regras determinísticas"]
    AUDITORIA --> ACHADOS["Achados ligados às evidências"]
    ACHADOS --> REVISAO["Revisão humana e registro da decisão"]
    REVISAO --> HISTORICO["Histórico e comparação de versões"]
    classDef proposta fill:#fbefff,stroke:#8250df,color:#1f2328
    classDef cuidado fill:#ffebe9,stroke:#cf222e,color:#1f2328
    class ENTRADA,IMPORTACAO,AUDITORIA,ACHADOS,REVISAO,HISTORICO proposta
    class ERRO cuidado
```

## Planejamento e decisões

| Etapa | Resultado previsto | Estado e próximo critério |
|---|---|---|
| **Fase 00** | Descoberta, requisitos, domínio, UX e preparação do gate | 🔵 Documentos elaborados; revisão e validação humana pendentes |
| **Gate G0** | Deliberar se a base permite avançar | 🟡 Não aprovado; conferir [dossiê](docs/product/g0-readiness.md) e [riscos/KPIs](docs/product/risk-kpi-plan.md) |
| **Fase 01** | Definições técnicas previstas no blueprint | 🔴 Não iniciada; depende de autorização e decisões correspondentes |
| **Fases funcionais seguintes** | Construir e validar a aplicação | 🟡 Planejadas no [blueprint](docs/CRONOCHECK_BLUEPRINT_V1.md); não são entregas existentes |

Os registros de planejamento não estabelecem novas datas nesta revisão. A decisão de produto,
a aprovação arquitetural e a configuração administrativa do GitHub têm registros separados.

## Colaborar e reutilizar

Leia [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) e
[SECURITY.md](SECURITY.md). Os modelos de issues e PRs já orientam a descrição de evidências.
Envie somente dados sintéticos autorizados; o repositório é público.

**Licença: a definir.** Não há arquivo LICENSE na base auditada. A definição de uma licença
de reutilização cabe ao mantenedor; esta documentação não atribui uma licença ao projeto.

## Catálogo detalhado da Fase 00

<details>
<summary><strong>Abrir entregas, histórico de evolução e referências existentes</strong></summary>

## Documentação

- [`docs/CRONOCHECK_BLUEPRINT_V1.md`](docs/CRONOCHECK_BLUEPRINT_V1.md) — plano diretor e arquitetura proposta.
- [`docs/product/prd.md`](docs/product/prd.md) — requisitos e escopo do MVP (rascunho).
- [`docs/product/personas-jtbd.md`](docs/product/personas-jtbd.md) — personas e cenários hipotéticos.
- [`docs/product/open-questions.md`](docs/product/open-questions.md) — decisões pendentes.
- [`docs/product/f00-backlog.md`](docs/product/f00-backlog.md) — etapas e entregáveis da fase 00.
- [`docs/product/traceability-matrix.md`](docs/product/traceability-matrix.md) — requisitos, evidências e marcos.
- [`docs/PROJECT_STATE.md`](docs/PROJECT_STATE.md) — situação operacional do projeto.

## Colaboração

Consulte [`CONTRIBUTING.md`](CONTRIBUTING.md) antes de propor alterações. O conteúdo documental é preliminar e depende de revisão humana. Não envie cronogramas reais de clientes, credenciais nem outros dados sensíveis para este repositório público.

## Avanço da Fase 00

- [Registro de decisões da Fase 00](docs/product/decisions-2026-10-14.md): OQ-01 e OQ-02 aprovadas; outras pendentes.
- [Jornadas AS-IS / TO-BE](docs/product/journey-as-is-to-be.md): rascunho hipotético da F00-E02, ainda sem validação empírica ou aceite humano.
- A autorização para **dados sintéticos** não autoriza publicar arquivos reais de clientes; o PRD e o Gate G0 continuam pendentes de aprovação.

## Contrato XLSX v0 (Fase 00)

- [Contrato de importação v0](docs/product/xlsx-import-contract-v0.md) — proposta sintética a revisar, não parser implementado.
- [Catálogo de fixtures XLSX](tests/fixtures/README.md) — dez arquivos sintéticos e resultados esperados versionados.
- [Validação estrutural](tests/fixtures/validate_fixtures.py) — verificações OOXML e categorias de teste, independentes do futuro produto.
- **Pendente:** OQ-08 (calendário e semântica de duração, entre outras decisões), análise do PRD e Gate G0.

## Modelo conceitual de domínio (CRONO-003)

- [Glossário de domínio](docs/product/domain-glossary.md) — conceitos de Activity, Dependency, Calendar, Duration, ScheduleVersion, AuditRun e rastreabilidade.
- [Invariantes de domínio](docs/product/domain-invariants.md) — regras de integridade, separação entre importação e auditoria e cenários de teste propostos.
- [Issue CRONO-003](https://github.com/OsvaldoSantana/cronocheck/issues/4) — entregáveis, critérios de aceite e pendências.
- **Decisões abertas:** OQ-03 (precedências), OQ-08 (semântica temporal/XLSX) e OQ-09 (identidade interna e ambiguidade de IDs); **não** são regras de produção aprovadas.

## Priorização e rastreabilidade (CRONO-004)

- [Matriz de prioridades MoSCoW](docs/product/requirements-prioritization.md): lançamento MVP, sequência técnica e metas de RNF provisórias são eixos distintos.
- [Registro de requisitos](docs/product/requirements-register.json): estrutura legível por máquinas para 11 RF e 10 RNF.
- [Matriz de rastreabilidade](docs/product/traceability-matrix.md): fases, cenários, critérios do PRD e fixtures sintéticas.
- [Validador documental](tests/documentation/validate_requirements.py): verificações de integridade das especificações, **não** testes da aplicação.
- [Issue CRONO-004](https://github.com/OsvaldoSantana/cronocheck/issues/6): pendências e aceite humano.

As prioridades são propostas para revisão; nenhum RF/RNF foi implementado ou homologado, o PRD permanece pendente e o Gate G0 ainda não foi aprovado.

## Experiência de usuário — CRONO-005

- [Fluxos de navegação e jornadas](docs/ux/flows.md) — FL-01..FL-05, sitemap, contexto de projeto, importação e revisão de achados.
- [Wireframes de baixa fidelidade](docs/ux/wireframes.md) — W-01..W-11, estados desktop/mobile e casos de erro.
- [Plano de revisão de usabilidade](docs/ux/usability-review.md) — tarefas UXT-01..10 **não executadas**.
- [Issue CRONO-005](https://github.com/OsvaldoSantana/cronocheck/issues/8) — escopo, revisão e decisões abertas.

Os diagramas e wireframes são documentação proposta, **não uma interface navegável**.
Testes com usuários, protótipos clicáveis, F02 e Gate G0 continuam pendentes.

## Arquitetura proposta — CRONO-006

- [ADR-001: monólito modular](docs/architecture/adr/ADR-001-modular-monolith.md) — alternativas, módulos, invariantes transacionais e critérios de verificação.
- [ADR-002: fronteira frontend/API](docs/architecture/adr/ADR-002-frontend-boundary.md) — React/TypeScript, comparação Vite/Next.js e segurança OIDC/BFF.
- [Contexto e contêineres C4 L1/L2](docs/architecture/context-and-containers.md) — fronteiras de confiança e responsabilidades.
- [Issue CRONO-006](https://github.com/OsvaldoSantana/cronocheck/issues/10) — revisão, evidências e próximos passos.

**Status:** ADRs propostas, sem aceite humano; OQ-04, Gate G0 e F01 permanecem pendentes.

## Governança GitHub — CRONO-007

- [Contribuições](CONTRIBUTING.md) e [reporte privado de segurança](SECURITY.md).
- [Política de branches, rulesets e decisões administrativas](docs/engineering/repository-governance.md).
- [Templates de issues](.github/ISSUE_TEMPLATE/) para defeitos, propostas de funcionalidades e tarefas.
- [Template de pull request](.github/PULL_REQUEST_TEMPLATE.md) e [CODEOWNERS](.github/CODEOWNERS).
- [Quality gate dos PRs](.github/workflows/repository-quality-gate.yml): valida requisitos, UX, arquitetura, fixtures sintéticas e governança; **não** valida código da aplicação.
- [Issue CRONO-007](https://github.com/OsvaldoSantana/cronocheck/issues/12).

**Decisões pendentes:** GOV-01 (repositório público versus privado) e GOV-02
(proteções efetivas da `main`). Nenhuma configuração administrativa foi
alterada; o Gate G0 e a Fase 01 permanecem pendentes.

## Preparação do Gate G0 (F00-E05)

- [Dossiê de prontidão](docs/product/g0-readiness.md) — evidências e lacunas da Fase 00, sem aprovação presumida.
- [Brief de decisões](docs/product/decision-brief-f00.md) — recomendações para OQ-03..09 e GOV-01/02 (administrativas).
- [Plano de riscos e KPIs](docs/product/risk-kpi-plan.md) — R-01..09, KPI-01..03 e metas de RNF provisórias, sem resultados inventados.
- [Issue F00-E05 / #14](https://github.com/OsvaldoSantana/cronocheck/issues/14) — revisão e deliberações necessárias para G0.

**Gate G0 continua não aprovado.** Essas entregas são preparação para a
decisão humana; não autorizam F01 nem comprovam funcionalidade C#/React.

</details>
