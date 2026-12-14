---
id: DOC-GOV-02
titulo: Fluxo Docs-First — Entrevista → Documentação v1 → Gate
dono: scrum-master
status: aprovado
versao: 1.0
revisores: [product-owner, analista-negocios]
origem: []
atualizado: 2026-12-14
---

# Fluxo Docs-First

## 1. Visão geral

```mermaid
flowchart LR
    A[Kickoff + consentimento] --> B[Entrevista S01<br/>/entrevista]
    B --> C[Registro + PRM/INC]
    C --> D[Ondas de documentação<br/>/gerar-docs-v1]
    D --> E{INC bloqueante<br/>aberta?}
    E -- sim --> F[Nova sessão ou<br/>/to-questionnaire]
    F --> C
    E -- não --> G[Revisão cruzada]
    G --> H[Validação com cliente]
    H --> I{/gate-v1<br/>100% verde?}
    I -- não --> D
    I -- sim --> J[Aprovação formal + tag<br/>docs-v1.0]
    J --> K[PR de ativação CODE-V2]
```

## 2. Etapas

### Etapa 0 — Preparação (SM)
- Criar o repositório do cliente a partir do template (**privado**).
- Preencher `docs/01-entrevista/README.md`: participantes, papéis, agenda e contato do responsável pela aprovação do lado do cliente.
- Obter **consentimento** para gravação/transcrição, se houver (registrar no registro da sessão).

### Etapa 1 — Entrevista (BA conduz, PO co-conduz, SM facilita)
- Seguir [docs/01-entrevista/roteiro-entrevista.md](../01-entrevista/roteiro-entrevista.md). A **sessão 1** cobre as perguntas marcadas ★ de todos os temas (visão ampla). As sessões seguintes aprofundam os temas com mais incertezas.
- Registrar cada sessão em `docs/01-entrevista/sessoes/ENT-Sxx.md` a partir do template. **Registro em até 24 h** após a sessão.
- Toda resposta vira um item com ID (`ENT-S01-NEG-03`). Toda lacuna vira `INC-nnn`; toda suposição, `PRM-nnn`.

### Etapa 2 — Produção da documentação em ondas (`/gerar-docs-v1`)
Cada onda só começa quando as entradas dela atendem à **DoR** (seção 4).

| Onda | Agentes | Entradas | Saídas |
|---|---|---|---|
| **1. Fundação** | PO, BA | Registros de entrevista | Visão, escopo/MVP, backlog (US/RF/CA), regras (RN), processos AS-IS/TO-BE, glossário |
| **2. Usuário e dados** | UX, DBA (conceitual), InfoSec (classificação de dados) | Onda 1 | Personas, jornadas, arquitetura da informação, fluxos de tela; modelo conceitual; inventário e classificação de dados (LGPD) |
| **3. Solução** | UI, Full-Stack, Back-end, Front-end, Mobile, DBA (lógico/físico), Infra | Ondas 1–2 | Design system; arquitetura de solução; contratos de API/eventos; specs de front/mobile; modelo lógico e físico; ambientes, CI/CD planejado, observabilidade, custos |
| **4. Garantia** | QA, InfoSec | Ondas 1–3 | Estratégia e plano de testes, cenários de aceite, matriz de rastreabilidade; threat model, requisitos de segurança, checklist de auditoria |
| **5. Consolidação** | SM (+ todos) | Tudo | Revisão cruzada, painel de status, relatório de prontidão para o Gate |

Regras da produção:
- Cada agente escreve **apenas na sua pasta** (ver CLAUDE.md §3).
- Um item que depende de outro agente cita o ID dele, nunca copia o conteúdo.
- Contradição encontrada → registrar `INC` e avisar o dono; **não** corrigir o documento alheio.

### Etapa 3 — Revisão cruzada
Cada documento tem pelo menos **1 revisor consumidor** (quem usa aquela saída). Matriz mínima:

| Documento de… | Revisado por |
|---|---|
| PO | BA, QA |
| BA | PO, DBA |
| UX | PO, UI, Front-end |
| UI | UX, Front-end, Mobile |
| Full-Stack | Back-end, Front-end, Infra |
| Back-end | Full-Stack, DBA, InfoSec |
| Front-end / Mobile | UX, Full-Stack |
| DBA | Back-end, InfoSec |
| Infra | Full-Stack, InfoSec |
| QA | PO, BA |
| InfoSec | Back-end, Infra, DBA |

O revisor registra as observações na seção `## Revisões` do documento: `- [aberta|resolvida] <revisor> AAAA-MM-DD: <observação>`. O documento só vai para `aprovado` com **zero revisões abertas**.

### Etapa 4 — Validação com o cliente
- O PO apresenta visão, escopo, backlog priorizado, fluxos de tela e critérios de aceite em linguagem de negócio.
- Todas as `PRM` precisam ser **confirmadas ou rejeitadas** pelo cliente. Rejeitada → volta como `INC`.
- Registrar a ata em `docs/00-governanca/ata-aprovacao-v1.md`, com nome, papel e data do aprovador do cliente.

### Etapa 5 — Gate (`/gate-v1`)
Checklist objetivo em [gate-v1.md](gate-v1.md). Aprovado → tag `docs-v1.0` e PR de ativação da fase CODE-V2.

## 3. Ciclo de vida de um documento

```
rascunho ──► em-revisao ──► aprovado
   ▲             │
   └─ revisão ◄──┘          (n/a = não se aplica, com justificativa)
```

Mudança em documento **aprovado** depois do Gate = **change request**: issue com label `mudanca-v1`, impacto avaliado pelo PO, nova versão do documento e nova revisão.

## 4. Definition of Ready (DoR) — para um agente começar um documento

- [ ] As entradas listadas na definição do agente existem e estão pelo menos em `em-revisao`.
- [ ] Não há `INC` **bloqueante** aberta sobre o escopo do documento.
- [ ] Os termos de domínio necessários estão em `GLOSSARY.md`.
- [ ] O dono e os revisores estão definidos no cabeçalho.

## 5. Definition of Done (DoD) — documental

Um documento está **pronto** quando:
- [ ] Tem cabeçalho completo (CLAUDE.md §4.1) e todas as seções obrigatórias do agente.
- [ ] Todo item numerado tem ID e origem (`ENT-…`, `PRM-…` ou ID de outro documento).
- [ ] Não há `[INCERTEZA]` sem `INC` correspondente; nenhuma `INC` bloqueante aberta.
- [ ] Usa somente termos do glossário.
- [ ] Os diagramas estão em Mermaid (versionáveis), não em imagem solta.
- [ ] Foi revisado pelo(s) revisor(es) da matriz da Etapa 3, sem revisões abertas.
- [ ] Os itens aparecem na matriz de rastreabilidade (QA).
- [ ] `status: aprovado` e versão incrementada.

## 6. Classificação de incertezas

| Severidade | Critério | Efeito |
|---|---|---|
| **Bloqueante** | Sem a resposta, não dá para definir escopo, regra, dado ou segurança de um RF do MVP | Impede o Gate |
| **Alta** | Afeta um RF do MVP, mas há premissa razoável | Vira PRM e exige confirmação do cliente antes do Gate |
| **Baixa** | Afeta item fora do MVP ou detalhe cosmético | Pode seguir para v2 como item de backlog |

## 7. Rituais

| Ritual | Frequência | Participantes | Saída |
|---|---|---|---|
| Sessão de entrevista | Conforme necessidade (60–90 min) | Cliente, BA, PO, SM | `ENT-Sxx.md` |
| Triagem de incertezas | Após cada sessão | BA, PO, SM | `INC` classificadas; próxima pauta |
| Revisão de onda | Ao fim de cada onda | Agentes da onda + revisores | Revisões registradas |
| Validação com cliente | 1× antes do Gate (mín.) | Cliente, PO, BA | Ata |
| Gate | 1× (repetir até aprovar) | SM, QA, PO, InfoSec | Relatório do Gate |
