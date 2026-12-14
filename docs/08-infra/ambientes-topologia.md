---
id: DOC-IN-01
titulo: Ambientes e Topologia
dono: engenheiro-infra
status: rascunho
versao: 0.0
revisores: [dev-fullstack, infosec]
origem: []
atualizado: AAAA-MM-DD
---

# Ambientes e Topologia

> **Dono:** `engenheiro-infra` · **Onda:** 3 · **Entradas:** visão de arquitetura, RNF, sessões ENT (OPE-05, SEG-06)
> Substitua cada `[PREENCHER]`, apague os comentários `<!-- -->` e mantenha a estrutura de seções.
> Lacuna → `[INCERTEZA: INC-nnn]`. Suposição → `PRM-nnn`.

## Ambientes

| Ambiente | Finalidade | Diferenças em relação a prod | Dados usados |
|---|---|---|---|
| [PREENCHER] | [PREENCHER] | [PREENCHER] | [PREENCHER] |

## Provedor e região

<!-- Residência de dados (SEG-06) e restrições (OPE-05, RES-03). Decisão em ADR. -->

[PREENCHER]

## Topologia

```mermaid
flowchart LR
    Internet --> LB[Balanceador]
    LB --> APP[Aplicação]
    APP --> DB[(Banco)]
```

## Gestão de segredos

[PREENCHER]

## Acesso administrativo

[PREENCHER]

## Revisões

<!-- - [aberta|resolvida] <revisor> AAAA-MM-DD: <observação> -->
