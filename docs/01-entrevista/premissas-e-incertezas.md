---
id: DOC-ENT-02
titulo: Registro de Premissas e Incertezas
dono: analista-negocios
status: rascunho
versao: 0.1
revisores: [product-owner, scrum-master]
origem: []
atualizado: AAAA-MM-DD
---

# Premissas e Incertezas

Registro único do projeto. **Qualquer agente** pode abrir uma INC ou propor uma PRM; o BA mantém o registro e o SM acompanha na triagem após cada sessão. Severidade: ver [fluxo-docs-first.md §6](../00-governanca/fluxo-docs-first.md).

## Incertezas (INC)

| ID | Descrição | Severidade | Aberta por | Afeta | Quem pode responder | Canal | Status | Resolução (ID de origem) |
|---|---|---|---|---|---|---|---|---|
| INC-001 | *Exemplo: limite de crédito por cliente é fixo ou varia por categoria?* | bloqueante | analista-negocios | RN-004, RF-012 | Gerente financeiro | Sessão S02 | aberta | — |

Status: `aberta` · `em-questionario` · `resolvida` · `convertida-em-PRM` · `adiada-v2`

## Premissas (PRM)

| ID | Premissa | Origem (INC/ENT) | Assumida por | Impacto se falsa | Status | Confirmado por / data |
|---|---|---|---|---|---|---|
| PRM-001 | *Exemplo: o sistema terá no máximo 200 usuários simultâneos no primeiro ano.* | INC-003 | engenheiro-infra | Redimensionar infra e testes de carga | a-validar | — |

Status: `a-validar` · `confirmada` · `rejeitada` (rejeitada → volta como INC)
