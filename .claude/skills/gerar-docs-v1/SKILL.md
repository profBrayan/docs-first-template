---
name: gerar-docs-v1
description: Orquestra a produção da documentação v1 em ondas, acionando os agentes especializados na ordem correta, verificando a Definition of Ready antes de cada onda e atualizando o painel de status.
disable-model-invocation: true
argument-hint: "[onda 1-5 | agente <nome> | status]"
---

# /gerar-docs-v1

Workflow do **Scrum Master**. Lê o estado atual, decide o que pode rodar e delega aos agentes de `.claude/agents/`.

## Passo 0 — Verificações
1. Confirme que `CLAUDE.md` está em `FASE ATUAL: DOCS-V1`. Se estiver em `CODE-V2`, pare e avise o usuário.
2. Confirme que existe ≥ 1 registro `docs/01-entrevista/sessoes/ENT-S*.md` com status `em-revisao` ou `aprovado`. Se não, oriente a rodar `/entrevista` primeiro.

## Modo `status` (padrão sem argumento)
Leia o cabeçalho de todos os arquivos em `docs/`, atualize `docs/README.md` (painel) e mostre: documentos por status, revisões abertas, INC bloqueantes e a **próxima onda elegível**.

## Modo `onda <n>`
Ondas e agentes (detalhe em `docs/00-governanca/fluxo-docs-first.md` §2):

| Onda | Agentes (podem rodar em paralelo dentro da onda) |
|---|---|
| 1 | `product-owner`, `analista-negocios` |
| 2 | `ux-designer`, `dba` (só conceitual), `infosec` (só inventário LGPD) |
| 3 | `ui-designer`, `dev-fullstack` → depois `dev-backend`, `dev-frontend`, `dev-mobile`, `dba` (lógico/físico), `engenheiro-infra` |
| 4 | `analista-qa`, `infosec` (threat model, RS, checklist) |
| 5 | Revisão cruzada: cada agente revisor da matriz lê os documentos que consome e registra `## Revisões` |

Para cada agente da onda:
1. **DoR:** verifique se as entradas listadas na definição do agente existem e estão ≥ `em-revisao`, e se não há INC bloqueante no escopo dele. Se falhar, registre o motivo no painel e pule o agente.
2. **Delegue** ao subagente com uma instrução contendo: a onda, os arquivos de entrada exatos, os arquivos de saída exatos (os **modelos já existentes** em `docs/`) e o lembrete "preencha os modelos sem remover seções; siga sua definição e as regras comuns do CLAUDE.md; lacunas viram INC".
3. Ao retornar, confira: cabeçalho atualizado (`status`, `versao`, `origem`, `atualizado`), nenhuma seção removida, nenhum `[PREENCHER]` restante (ou justificado como INC), IDs com origem. Faltou algo → devolva ao agente uma vez com a lista; persistindo, registre como impedimento.

Na onda 3, `dev-fullstack` roda **antes** dos demais, porque define fronteiras e stack (ADR).

## Modo `agente <nome>`
Roda um único agente (útil para retrabalho após revisão ou mudança do cliente), com a mesma verificação de DoR.

## Ao final de qualquer modo
- Atualize o painel `docs/README.md`.
- Resuma para o usuário: o que foi produzido, INC novas (com severidade), impedimentos e o próximo passo recomendado (nova sessão, questionário, próxima onda ou `/gate-v1`).

## Regras
- Nenhum agente escreve fora da própria pasta; contradições viram INC.
- Nenhum código, scaffolding ou protótipo executável.
- Não altere status para `aprovado` sem revisões da matriz concluídas.
