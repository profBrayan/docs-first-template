---
id: DOC-BE-04
titulo: Tratamento de Erros
dono: dev-backend
status: rascunho
versao: 0.0
revisores: [dev-frontend, infosec]
origem: []
atualizado: AAAA-MM-DD
---

# Tratamento de Erros

> **Dono:** `dev-backend` · **Onda:** 3 · **Entradas:** regras de negócio, fluxos de exceção, contratos de API
> Substitua cada `[PREENCHER]`, apague os comentários `<!-- -->` e mantenha a estrutura de seções.
> Lacuna → `[INCERTEZA: INC-nnn]`. Suposição → `PRM-nnn`.

## Formato padrão de erro

```json
{
  "codigo": "[PREENCHER]",
  "mensagem": "[PREENCHER]"
}
```

## Catálogo de erros de negócio

| Código | HTTP | Mensagem (do UX) | RN / EXC |
|---|---|---|---|
| [PREENCHER] | [PREENCHER] | [PREENCHER] | [PREENCHER] |

## Erros de integração e retentativa

| Integração | Erro | Política de retentativa | Fallback |
|---|---|---|---|
| [PREENCHER] | [PREENCHER] | [PREENCHER] | [PREENCHER] |

## O que é registrado em log

<!-- Nunca dados pessoais. Alinhar com observabilidade (Infra). -->

[PREENCHER]

## Revisões

<!-- - [aberta|resolvida] <revisor> AAAA-MM-DD: <observação> -->
