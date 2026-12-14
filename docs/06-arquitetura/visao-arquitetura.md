---
id: DOC-FS-01
titulo: Visão de Arquitetura
dono: dev-fullstack
status: rascunho
versao: 0.0
revisores: [dev-backend, engenheiro-infra, infosec]
origem: []
atualizado: AAAA-MM-DD
---

# Visão de Arquitetura

> **Dono:** `dev-fullstack` · **Onda:** 3 · **Entradas:** backlog, regras, fluxos de tela, sessões ENT (INT, OPE, RES, PLT)
> Substitua cada `[PREENCHER]`, apague os comentários `<!-- -->` e mantenha a estrutura de seções.
> Lacuna → `[INCERTEZA: INC-nnn]`. Suposição → `PRM-nnn`.

## Contexto (C4 nível 1)

```mermaid
flowchart LR
    U[Usuário] --> S[Sistema]
    S --> E[Sistema externo]
```

## Contêineres (C4 nível 2)

```mermaid
flowchart LR
    W[Web] --> A[API]
    A --> D[(Banco)]
```

## Responsabilidades por contêiner

| Contêiner | Responsabilidade | Tecnologia (ADR) | RF/RNF principais |
|---|---|---|---|
| [PREENCHER] | [PREENCHER] | [PREENCHER] | [PREENCHER] |

## Fronteiras de confiança

<!-- Insumo do threat model do InfoSec. -->

| Fronteira | De → Para | Dados que cruzam | Controle |
|---|---|---|---|
| [PREENCHER] | [PREENCHER] | [PREENCHER] | [PREENCHER] |

## Integrações externas

| Sistema | Dono | Protocolo | Síncrona/assíncrona | Origem (INT-…) |
|---|---|---|---|---|
| [PREENCHER] | [PREENCHER] | [PREENCHER] | [PREENCHER] | [PREENCHER] |

## Stack proposta

<!-- Decisão registrada em ADR com ≥ 2 alternativas e critérios. -->

- ADR: [PREENCHER]

## Revisões

<!-- - [aberta|resolvida] <revisor> AAAA-MM-DD: <observação> -->
