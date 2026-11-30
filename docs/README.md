# Guia da documentação do CronoCheck

[← Visão geral](../README.md) · [Estado do projeto](PROJECT_STATE.md)

**Fase 00. Gate G0 não aprovado.** O objetivo deste índice é organizar a leitura dos
documentos existentes sem transformar propostas em decisões aprovadas.

## Leia conforme sua pergunta

| Pergunta | Documento de entrada | Complemento |
|---|---|---|
| Qual problema queremos resolver? | [PRD](product/prd.md) | [Personas e jornadas](product/personas-jtbd.md) |
| Qual é o destino do projeto? | [Blueprint](CRONOCHECK_BLUEPRINT_V1.md) | [Backlog da Fase 00](product/f00-backlog.md) |
| O que significam os termos? | [Glossário](product/domain-glossary.md) | [Invariantes](product/domain-invariants.md) |
| Como um arquivo deve ser interpretado? | [Contrato XLSX v0](product/xlsx-import-contract-v0.md) | [Fixtures](../tests/fixtures/README.md) |
| Como o usuário percorre o produto? | [Fluxos](ux/flows.md) | [Wireframes](ux/wireframes.md) |
| Como a solução foi desenhada? | [Contexto e contêineres](architecture/context-and-containers.md) | [ADRs](architecture/adr/) |
| Como cada requisito será comprovado? | [Matriz de rastreabilidade](product/traceability-matrix.md) | [Registro estruturado](product/requirements-register.json) |
| O que precisa de decisão agora? | [Brief da Fase 00](product/decision-brief-f00.md) | [Questões abertas](product/open-questions.md) |
| Podemos avançar? | [Dossiê G0](product/g0-readiness.md) | [Riscos e KPIs](product/risk-kpi-plan.md) |
| Como trabalhar neste repositório? | [Contribuição](../CONTRIBUTING.md) | [Governança](engineering/repository-governance.md) |

## Entenda os identificadores

| Sigla | Significado | Exemplo de uso |
|---|---|---|
| PRD | Documento dos requisitos do produto | Explica escopo e limites propostos |
| RF / RNF | Requisito funcional / não funcional | Comportamento esperado / qualidade esperada |
| OQ | Questão aberta para decisão | OQ-08 trata a semântica de importação |
| ADR | Registro de decisão de arquitetura | Uma ADR proposta ainda precisa de aceite |
| Gate | Ponto formal de avaliação antes de avançar | G0 continua não aprovado |
| GOV | Decisão administrativa do repositório | GOV-01/02 tratam visibilidade e proteções |
| KPI | Indicador para medir um resultado | Os KPIs previstos ainda não têm resultado de produto |

**Legenda:** 🟢 Implementado/evidenciado · 🔵 Em andamento documentado · 🟡 Pendente/a definir · 🟣 Experimental · 🔴 Bloqueio/cuidado concreto. A cor sempre acompanha um texto; não indica, sozinha, qualidade ou aprovação.

> [!NOTE]
> Os validadores conferem a consistência do acervo documental. Aprovar uma verificação ou
> integrar um PR não aprova automaticamente um requisito, uma ADR ou o Gate G0.
