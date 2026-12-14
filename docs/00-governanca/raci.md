---
id: DOC-SM-02
titulo: Matriz RACI da Documentação v1
dono: scrum-master
status: em-revisao
versao: 0.1
revisores: [product-owner]
origem: []
atualizado: AAAA-MM-DD
---

# Matriz RACI

> Pré-preenchida com o padrão do método. Ajuste no início do projeto (ex.: se uma pessoa acumula papéis ou se o cliente quer revisar mais documentos) e passe para `aprovado`.

**R** = responsável (escreve) · **A** = aprova (uma única pessoa/papel por linha) · **C** = consultado (revisor) · **I** = informado

| Artefato | PO | BA | SM | UX | UI | FS | FE | BE | MB | DBA | Infra | QA | InfoSec | Cliente |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Registros de entrevista (ENT) | C | **R** | I | I | | I | | | | I | | | I | C |
| Premissas e incertezas | C | **R** | **A** | C | C | C | C | C | C | C | C | C | C | C |
| Visão, escopo, backlog, roadmap | **R/A** | C | I | I | | I | | | | | | C | | C |
| Regras, processos, exceções, glossário | **A** | **R** | I | C | | | | C | | C | | C | | C |
| Personas, jornadas, IA, fluxos, wireframes | **A** | C | I | **R** | C | | C | | C | | | C | C | C |
| Design system (tokens, componentes, padrões) | A | | I | C | **R** | | C | | C | | | C | | C |
| Arquitetura, integração, RNF, ADR de stack | C | | I | | | **R/A** | C | C | C | C | C | C | C | I |
| Especificação back-end | | C | I | | | **A** | C | **R** | C | C | | C | C | |
| Especificação front-end | | | I | C | C | **A** | **R** | C | | | | C | | |
| Especificação mobile | | | I | C | C | **A** | | C | **R** | | | C | C | |
| Modelos de dados, dicionário, retenção | | C | I | | | **A** | | C | | **R** | C | | C | |
| Ambientes, CI/CD, observabilidade, custos | C | | I | | | **A** | | | C | C | **R** | C | C | C |
| Inventário LGPD, threat model, RS, checklist v2 | I | C | I | C | | C | | C | C | C | C | C | **R/A** | C |
| Estratégia, plano, cenários, rastreabilidade | C | C | I | | | C | | | | | | **R/A** | C | |
| Painel, relatório do Gate, ata | C | C | **R/A** | I | I | I | I | I | I | I | I | C | C | **A** (ata) |
