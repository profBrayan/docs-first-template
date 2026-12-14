---
id: DOC-SI-02
titulo: Modelo de Ameaças (STRIDE)
dono: infosec
status: rascunho
versao: 0.0
revisores: [dev-backend, engenheiro-infra]
origem: []
atualizado: AAAA-MM-DD
---

# Modelo de Ameaças (STRIDE)

> **Dono:** `infosec` · **Onda:** 4 · **Entradas:** visão de arquitetura, topologia, contratos de API
> Substitua cada `[PREENCHER]`, apague os comentários `<!-- -->` e mantenha a estrutura de seções.
> Lacuna → `[INCERTEZA: INC-nnn]`. Suposição → `PRM-nnn`.

## Escopo e fronteiras de confiança

<!-- Use as fronteiras de DOC-FS-01. -->

[PREENCHER]

## Diagrama de fluxo de dados

```mermaid
flowchart LR
    U[Usuário] -->|HTTPS| A[API]
    A --> D[(Banco)]
```

## Ameaças

| AM | Categoria STRIDE | Elemento | Descrição | Probabilidade | Impacto | Mitigação (RS) |
|---|---|---|---|---|---|---|
| [PREENCHER] | [PREENCHER] | [PREENCHER] | [PREENCHER] | [PREENCHER] | [PREENCHER] | [PREENCHER] |

## Risco residual aceito

| AM | Risco residual | Aceito por | Data |
|---|---|---|---|
| [PREENCHER] | [PREENCHER] | [PREENCHER] | [PREENCHER] |

## Revisões

<!-- - [aberta|resolvida] <revisor> AAAA-MM-DD: <observação> -->
