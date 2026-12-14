---
id: DOC-SM-01
titulo: Painel de Status da Documentação v1
dono: scrum-master
status: em-revisao
versao: 0.1
atualizado: AAAA-MM-DD
---

# Painel da Documentação v1

> Mantido pelo `scrum-master` (`/gerar-docs-v1 status`). Fase atual: ver topo do [CLAUDE.md](../CLAUDE.md).
> Legenda de status: ⬜ a fazer (modelo intacto) · 📝 rascunho · 🔍 em-revisao · ✅ aprovado · ➖ n/a

## Governança e entrevista

| ID | Documento | Dono | Status |
|---|---|---|---|
| DOC-GOV-01 | [Decisão dos recursos externos](00-governanca/decisao-recursos-externos.md) | scrum-master | ✅ |
| DOC-GOV-02 | [Fluxo Docs-First](00-governanca/fluxo-docs-first.md) | scrum-master | ✅ |
| DOC-GOV-03 | [Gate v1](00-governanca/gate-v1.md) | scrum-master | ✅ |
| DOC-SM-02 | [RACI](00-governanca/raci.md) | scrum-master | 🔍 |
| DOC-SM-03 | [Impedimentos](00-governanca/impedimentos.md) | scrum-master | ⬜ |
| DOC-ENT-01 | [Roteiro de entrevista](01-entrevista/roteiro-entrevista.md) | analista-negocios | ✅ |
| DOC-ENT-02 | [Premissas e incertezas](01-entrevista/premissas-e-incertezas.md) | analista-negocios | ⬜ |
| ENT-Sxx | Registros de sessão ([01-entrevista/sessoes/](01-entrevista/sessoes/)) | analista-negocios | ⬜ |

## Produção v1

| ID | Documento | Dono | Onda | Status | Revisores |
|---|---|---|---|---|---|
| DOC-BA-01 | [03-negocio/regras-negocio.md](03-negocio/regras-negocio.md) | analista-negocios | 1 | ⬜ | PO, DBA |
| DOC-BA-02 | [03-negocio/processos-as-is-to-be.md](03-negocio/processos-as-is-to-be.md) | analista-negocios | 1 | ⬜ | PO, UX |
| DOC-BA-03 | [03-negocio/fluxos-excecoes.md](03-negocio/fluxos-excecoes.md) | analista-negocios | 1 | ⬜ | PO, Back-end |
| DOC-PO-01 | [02-produto/visao-produto.md](02-produto/visao-produto.md) | product-owner | 1 | ⬜ | BA, QA |
| DOC-PO-02 | [02-produto/escopo-v1-mvp.md](02-produto/escopo-v1-mvp.md) | product-owner | 1 | ⬜ | BA, QA |
| DOC-PO-03 | [02-produto/backlog-v1.md](02-produto/backlog-v1.md) | product-owner | 1 | ⬜ | BA, QA |
| DOC-PO-04 | [02-produto/roadmap-pos-mvp.md](02-produto/roadmap-pos-mvp.md) | product-owner | 1 | ⬜ | BA |
| DOC-BA-04 | [GLOSSARY.md](../GLOSSARY.md) | analista-negocios | 1 | ⬜ | PO, DBA |
| DOC-DB-01 | [07-dados/modelo-conceitual.md](07-dados/modelo-conceitual.md) | dba | 2 | ⬜ | BA, Back-end |
| DOC-SI-01 | [09-seguranca/inventario-dados-lgpd.md](09-seguranca/inventario-dados-lgpd.md) | infosec | 2 | ⬜ | DBA, Back-end |
| DOC-UX-01 | [04-ux/personas.md](04-ux/personas.md) | ux-designer | 2 | ⬜ | PO, InfoSec |
| DOC-UX-02 | [04-ux/jornadas.md](04-ux/jornadas.md) | ux-designer | 2 | ⬜ | PO |
| DOC-UX-03 | [04-ux/arquitetura-informacao.md](04-ux/arquitetura-informacao.md) | ux-designer | 2 | ⬜ | UI, Front-end |
| DOC-UX-04 | [04-ux/fluxos-tela.md](04-ux/fluxos-tela.md) | ux-designer | 2 | ⬜ | PO, Front-end |
| DOC-UX-05 | [04-ux/wireframes-descritivos.md](04-ux/wireframes-descritivos.md) | ux-designer | 2 | ⬜ | UI, Front-end |
| DOC-UX-06 | [04-ux/criterios-usabilidade.md](04-ux/criterios-usabilidade.md) | ux-designer | 2 | ⬜ | QA |
| DOC-BE-01 | [06-arquitetura/backend/servicos.md](06-arquitetura/backend/servicos.md) | dev-backend | 3 | ⬜ | Full-Stack |
| DOC-BE-02 | [06-arquitetura/backend/contratos-api.md](06-arquitetura/backend/contratos-api.md) | dev-backend | 3 | ⬜ | Full-Stack, Front-end, DBA |
| DOC-BE-03 | [06-arquitetura/backend/autenticacao-autorizacao.md](06-arquitetura/backend/autenticacao-autorizacao.md) | dev-backend | 3 | ⬜ | InfoSec |
| DOC-BE-04 | [06-arquitetura/backend/tratamento-erros.md](06-arquitetura/backend/tratamento-erros.md) | dev-backend | 3 | ⬜ | Front-end, InfoSec |
| DOC-DB-02 | [07-dados/modelo-logico.md](07-dados/modelo-logico.md) | dba | 3 | ⬜ | Back-end, InfoSec |
| DOC-DB-03 | [07-dados/modelo-fisico.md](07-dados/modelo-fisico.md) | dba | 3 | ⬜ | Back-end, Infra |
| DOC-DB-04 | [07-dados/dicionario-dados.md](07-dados/dicionario-dados.md) | dba | 3 | ⬜ | InfoSec |
| DOC-DB-05 | [07-dados/retencao-backup-integridade.md](07-dados/retencao-backup-integridade.md) | dba | 3 | ⬜ | InfoSec, Infra |
| DOC-FE-01 | [06-arquitetura/frontend/componentes-e-estados.md](06-arquitetura/frontend/componentes-e-estados.md) | dev-frontend | 3 | ⬜ | UX, Full-Stack |
| DOC-FE-02 | [06-arquitetura/frontend/consumo-contratos.md](06-arquitetura/frontend/consumo-contratos.md) | dev-frontend | 3 | ⬜ | Back-end |
| DOC-FE-03 | [06-arquitetura/frontend/acessibilidade-responsividade.md](06-arquitetura/frontend/acessibilidade-responsividade.md) | dev-frontend | 3 | ⬜ | UX, QA |
| DOC-FS-01 | [06-arquitetura/visao-arquitetura.md](06-arquitetura/visao-arquitetura.md) | dev-fullstack | 3 | ⬜ | Back-end, Infra, InfoSec |
| DOC-FS-02 | [06-arquitetura/integracao-ponta-a-ponta.md](06-arquitetura/integracao-ponta-a-ponta.md) | dev-fullstack | 3 | ⬜ | Back-end, Front-end |
| DOC-FS-03 | [06-arquitetura/requisitos-nao-funcionais.md](06-arquitetura/requisitos-nao-funcionais.md) | dev-fullstack | 3 | ⬜ | Infra, QA |
| DOC-IN-01 | [08-infra/ambientes-topologia.md](08-infra/ambientes-topologia.md) | engenheiro-infra | 3 | ⬜ | Full-Stack, InfoSec |
| DOC-IN-02 | [08-infra/ci-cd-planejado.md](08-infra/ci-cd-planejado.md) | engenheiro-infra | 3 | ⬜ | Full-Stack, QA |
| DOC-IN-03 | [08-infra/observabilidade.md](08-infra/observabilidade.md) | engenheiro-infra | 3 | ⬜ | Full-Stack, InfoSec |
| DOC-IN-04 | [08-infra/escalabilidade-custos.md](08-infra/escalabilidade-custos.md) | engenheiro-infra | 3 | ⬜ | PO, Full-Stack |
| DOC-MB-01 | [06-arquitetura/mobile/requisitos-plataforma.md](06-arquitetura/mobile/requisitos-plataforma.md) | dev-mobile | 3 | ⬜ | UX, Full-Stack |
| DOC-MB-02 | [06-arquitetura/mobile/offline-e-sincronizacao.md](06-arquitetura/mobile/offline-e-sincronizacao.md) | dev-mobile | 3 | ⬜ | Back-end, InfoSec |
| DOC-UI-01 | [05-ui/design-tokens.md](05-ui/design-tokens.md) | ui-designer | 3 | ⬜ | UX, Front-end |
| DOC-UI-02 | [05-ui/componentes.md](05-ui/componentes.md) | ui-designer | 3 | ⬜ | UX, Front-end, Mobile |
| DOC-UI-03 | [05-ui/padroes-visuais.md](05-ui/padroes-visuais.md) | ui-designer | 3 | ⬜ | UX |
| DOC-SI-03 | [09-seguranca/requisitos-seguranca.md](09-seguranca/requisitos-seguranca.md) | infosec | 3–4 | ⬜ | Back-end, Infra, DBA |
| DOC-QA-01 | [10-qualidade/estrategia-qa.md](10-qualidade/estrategia-qa.md) | analista-qa | 4 | ⬜ | PO |
| DOC-QA-02 | [10-qualidade/plano-testes.md](10-qualidade/plano-testes.md) | analista-qa | 4 | ⬜ | PO, Infra |
| DOC-QA-03 | [10-qualidade/cenarios-aceite.md](10-qualidade/cenarios-aceite.md) | analista-qa | 4 | ⬜ | PO, BA |
| DOC-QA-04 | [10-qualidade/matriz-rastreabilidade.md](10-qualidade/matriz-rastreabilidade.md) | analista-qa | 4 | ⬜ | SM |
| DOC-SI-02 | [09-seguranca/threat-model.md](09-seguranca/threat-model.md) | infosec | 4 | ⬜ | Back-end, Infra |
| DOC-SI-04 | [09-seguranca/checklist-auditoria-v2.md](09-seguranca/checklist-auditoria-v2.md) | infosec | 4 | ⬜ | Infra, QA |

## Gate

| ID | Documento | Dono | Status |
|---|---|---|---|
| DOC-SM-04 | [Relatório do Gate](00-governanca/relatorio-gate-v1.md) | scrum-master | ⬜ |
| DOC-SM-05 | [Ata de aprovação](00-governanca/ata-aprovacao-v1.md) | scrum-master | ⬜ |

## Pendências em destaque

- INC bloqueantes abertas: —
- Revisões abertas: —
- Impedimentos: —
