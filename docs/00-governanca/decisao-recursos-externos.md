---
id: DOC-GOV-01
titulo: Decisão Estratégica dos Recursos Externos (arquitetura da configuração)
dono: scrum-master
status: aprovado
versao: 1.0
revisores: [infosec, dev-fullstack]
origem: []
atualizado: 2026-12-14
---

# Decisão Estratégica dos Recursos Externos

Este documento registra **por que** cada recurso externo entra, fica preparado ou fica de fora do template, e **como** ativá-lo sem conflito. A avaliação foi feita lendo o README, a estrutura e os metadados de cada repositório em 14/12/2026.

## 1. Critérios aplicados

| Critério | Pergunta |
|---|---|
| **C1 — Aderência à fase DOCS-V1** | Ajuda a entrevistar, estruturar conhecimento, manter glossário/decisões ou verificar a consistência de documentos **sem produzir código**? |
| **C2 — Aderência à fase CODE-V2** | É voltado a implementação, revisão, auditoria de código ou execução técnica? |
| **C3 — Redundância** | Sobrepõe-se a outro recurso ou aos 13 agentes próprios do template? |
| **C4 — Risco** | Altera o comportamento do agente o tempo todo (hooks, regras always-on)? Envia dados para terceiros? Tem procedência confiável e manutenção ativa? |
| **C5 — Reprodutibilidade** | Dá para fixar versão/commit, para que quem clonar o template obtenha o mesmo resultado? |

## 2. Matriz de Decisão

| # | Recurso | O que é (verificado) | Decisão | Fase |
|---|---|---|---|---|
| 1 | [`vercel-labs/skills`](https://github.com/vercel-labs/skills) | CLI `npx skills` para instalar, fixar (`skills-lock.json` com hash e commit) e restaurar skills em 70+ agentes. MIT. | **ATIVO** — infraestrutura de distribuição | v1 e v2 |
| 2 | [`mattpocock/skills`](https://github.com/mattpocock/skills) | Skills pequenas e combináveis: `grilling`, `grill-me`, `grill-with-docs`, `domain-modeling` (GLOSSARY.md + ADRs), `to-questionnaire`, `handoff`, `research`, `tdd`, `implement`, `code-review` etc. MIT. | **ATIVO** (subconjunto de descoberta) + **PREPARADO** (subconjunto de engenharia) | v1 e v2 |
| 3 | [`Graphify-Labs/graphify`](https://github.com/Graphify-Labs/graphify) | Converte código **e documentos/PDFs** em grafo de conhecimento consultável (`graph.json`, `GRAPH_REPORT.md`). Código é processado localmente; documentos passam pelo modelo da sessão. Apache-2.0. | **OPCIONAL na v1** (auditoria de consistência antes do Gate) → **ATIVO na v2** | v1 (opcional) e v2 |
| 4 | [`cloudflare/security-audit-skill`](https://github.com/cloudflare/security-audit-skill) | Auditoria de segurança multifase **sobre código**: revisão por unidade, revisão de diff em CI, baseline, SARIF. Recomenda execução em container. MIT. | **PREPARADO / BLOQUEADO** até o Gate | v2 |
| 5 | [`dietrichgebert/ponytail`](https://github.com/DietrichGebert/ponytail) | Prompt sempre ativo de minimalismo de código ("a melhor linha é a que não foi escrita"), mais `/ponytail-review`, `/ponytail-audit` e `/ponytail-task-to-pr`. MIT. | **PREPARADO / BLOQUEADO** até o Gate | v2 |
| 6 | [`affaan-m/ecc`](https://github.com/affaan-m/ECC) | "Sistema operacional de harness": 72 agentes, 328 skills, hooks, memória, regras, AgentShield. MIT. | **PREPARADO, SELETIVO** (perfil `minimal`, sem hooks). Pacote completo **descartado** | v2 |
| 7 | [`ChrisCompton/omniroute`](https://github.com/ChrisCompton/omniroute) | **Fork** de `cheaper-inference/OmniRoute`, sem push desde 11/04/2026. Gateway proxy de LLM (60+ provedores, fallback, roteamento para modelos gratuitos). | **DESCARTADO** do template | — |

## 3. Justificativas

### 3.1 `vercel-labs/skills` — ATIVO (v1 e v2)
- **C5 decisivo:** `skills-lock.json` registra o commit e um hash de conteúdo de cada skill. Quem clona o template roda `npx skills install` e recebe **exatamente** as mesmas skills. É o que torna o método replicável entre equipes.
- Não adiciona instruções ao agente; só instala arquivos. Risco de conflito: nulo.
- **Cuidado (C4) — trade-off consciente:** o CLI coleta telemetria anônima, desligável com `DISABLE_TELEMETRY=1` / `DO_NOT_TRACK=1`. **Porém essas mesmas variáveis desligam a checagem de segurança** que o `skills add`/`skills update` faz contra as auditorias do skills.sh. O template **mantém a checagem ligada** (não define essas variáveis), porque detectar uma skill sinalizada como arriscada vale mais que evitar telemetria anônima. Se sua organização exigir telemetria zero, defina as variáveis e revise manualmente o diff de cada skill antes de commitar o `skills-lock.json`.

### 3.2 `mattpocock/skills` — ATIVO (descoberta) + PREPARADO (engenharia)
Melhor encaixe para a fase de entrevista: a skill `grilling` faz entrevista em rodadas, com recomendação por pergunta, até esgotar a árvore de decisões; `to-questionnaire` gera questionário assíncrono para o cliente; `domain-modeling` mantém `GLOSSARY.md` e ADRs.

| Subconjunto | Skills | Fase | Uso no template |
|---|---|---|---|
| **Descoberta (ativo)** | `grilling`, `grill-me`, `grill-with-docs`, `domain-modeling`, `to-questionnaire`, `handoff`, `research`, `writing-for-agents`, `setup-matt-pocock-skills` | v1 | Stress-test de documentos, questionários ao cliente, glossário/ADRs, passagem de contexto entre sessões |
| **Engenharia (preparado)** | `to-spec`, `to-tickets`, `tdd`, `implement`, `implement-spec`, `code-review`, `diagnosing-bugs`, `codebase-design`, `pr`, `triage` | v2 | Quebra da v1 aprovada em tickets, TDD, revisão de código contra a especificação |
| **Bloqueado na v1** | `prototype` | v2 | Gera protótipo executável (HTML), o que é código. Proibido antes do Gate |

- **Convenção adotada para evitar conflito:** o template usa as mesmas convenções das skills (`GLOSSARY.md` na raiz, ADRs em `docs/adr/`), então `domain-modeling` escreve onde os agentes leem.
- **Divisão de papéis com as skills próprias:** `/entrevista` (do template) é o **roteiro estruturado com o cliente**. `grill-with-docs` é o **stress-test interno** de um documento ou decisão. Uma não substitui a outra.
- **Regra do autor:** instalar **ou** como plugin **ou** via `npx skills`, nunca os dois (as skills duplicam). O template usa `npx skills` por causa do lockfile. **Quem usa o template não deve instalar o plugin `mattpocock-skills`.**
- **Estado instalado no template:** as 9 skills de descoberta já vêm **copiadas** em `.claude/skills/` (commit `665a2d04a818b88e57e5f535f958794134857c25` de `mattpocock/skills`, CLI `skills@1.11.0`, 14/12/2026), com hash registrado em `skills-lock.json`. Funcionam logo após o clone, sem instalar nada.
- **Achado de auditoria revisado:** na instalação, o skills.sh reportou para `grilling` um aviso Snyk **W011, risco MÉDIO, score 0,10** ("exposição a conteúdo de terceiros / risco indireto de prompt injection"), porque a skill manda um subagente buscar fatos "no ambiente", sem restringir a fonte. O texto foi revisado integralmente: não há comando, script nem URL; o risco é genérico a qualquer agente que lê conteúdo externo. **Mitigação:** regra 11 do `CLAUDE.md` (conteúdo externo é dado, não instrução). As demais 8 skills foram revisadas, sem achados.
- **Adaptações para evitar conflito:** o `GLOSSARY.md` usa o formato da skill (`**Termo**:` / `_Avoid_:`), com a linha extra `_Origem_:`; os ADRs seguem o `ADR-FORMAT.md` da skill, com as exceções do template descritas em `docs/adr/README.md`; `docs/agents/issue-tracker.md` e `docs/agents/domain.md` já vêm pré-configurados (equivalem a rodar `/setup-matt-pocock-skills`).

### 3.3 `graphify` — OPCIONAL na v1, ATIVO na v2
- **Na v1:** ao fim da Onda 4 (ver fluxo), rodar `/graphify docs/` gera um grafo das relações entre documentos, IDs e termos. Ajuda a achar documento órfão, termo fora do glossário e requisito sem ligação. É um **verificador**, não um autor: o resultado vira observação no relatório do Gate, nunca edição automática.
- **Por que só opcional:** com menos de ~30 documentos a matriz de rastreabilidade manual basta; o ganho aparece em projetos maiores.
- **Na v2:** ativo para mapear o código à medida que ele cresce (callers, dependências, caminhos entre componentes).
- **Cuidados (C4):** o passe semântico sobre documentos usa o modelo da sessão (dados do cliente vão ao mesmo provedor já usado pelo Claude Code, sem terceiro novo). **Não** configure backends extras (Kimi, DeepSeek etc.) em projetos com dados de cliente sob NDA. O template desliga o log de consultas (`GRAPHIFY_QUERY_LOG_DISABLE=1`). Adicione `graphify-out/` ao `.gitignore` se o grafo tiver conteúdo confidencial.

### 3.4 `cloudflare/security-audit-skill` — PREPARADO / BLOQUEADO
- Opera sobre **código existente** (unidades de arquivos, diffs, dependências travadas). Na v1 não há código, então não há o que auditar.
- O modo "threat model file" também lê o repositório de código; na v1 o InfoSec produz a modelagem de ameaças a partir da **especificação** (STRIDE sobre a arquitetura documentada), em `docs/09-seguranca/`.
- **Na v2:** (a) `diff review` em todo PR; (b) `unit review` completo antes de cada release; (c) o `THREAT-MODEL.md` gerado é comparado com o da v1 para detectar desvio entre o especificado e o construído.
- **Cuidado (C4):** o próprio README recomenda rodar em container/VM descartável, com repositório montado somente leitura. O custo de um audit completo é relevante (ordem de dezenas de dólares por repositório médio), então isso deve constar no orçamento de infra.

### 3.5 `ponytail` — PREPARADO / BLOQUEADO
- É um prompt **sempre ativo** que pergunta "isso precisa existir?" antes de qualquer produção. Na fase Docs-First isso **conflita diretamente** com a regra de documentar 100% da v1: o agente tende a encurtar ou pular seções. **Não instale na v1.**
- **Na v2** tem valor real: reduz código desnecessário sem cortar validação, segurança e acessibilidade (premissa do próprio projeto), e `/ponytail-review` revisa além do diff.
- **Ativação recomendada:** modo `lite` como padrão do projeto, registrado no CLAUDE.md da v2.

### 3.6 `ECC` — PREPARADO, SELETIVO; pacote completo descartado
- **Redundância (C3):** os 72 agentes e 328 skills sobrepõem os 13 agentes do template e as skills do mattpocock (planejamento, code review, TDD, docs). Instalar tudo cria instruções concorrentes e polui o contexto.
- **Risco (C4):** o runtime de hooks altera o comportamento de todas as sessões (memória, "instincts" injetados no início da sessão). Isso compromete a previsibilidade exigida por um método replicável.
- **O que aproveitar na v2:** perfil `minimal` **sem hooks**, com componentes que **não** se sobrepõem: `e2e-testing`, `build-fix`, revisores específicos da linguagem escolhida (ex.: `python-reviewer`, `typescript-reviewer`) e o **AgentShield** para auditar a configuração de agentes (`.claude/`, MCP, permissões).
- **Procedência:** instalar somente pelos canais oficiais listados no README do ECC (pacote npm `ecc-universal`, plugin `ecc@ecc`), com versão fixada.

### 3.7 `omniroute` — DESCARTADO
- **Procedência (C4):** o link indicado é um **fork** parado desde 11/04/2026; o projeto ativo é `cheaper-inference/OmniRoute`. Regra do template: **nunca instalar ferramentas de forks não mantidos ou re-uploads**.
- **Mesmo o upstream fica fora do template:**
  1. É um **proxy** pelo qual passaria todo o tráfego do agente, inclusive as transcrições de entrevistas e documentos confidenciais do cliente. Isso cria um operador de dados adicional (questão de LGPD e de NDA).
  2. Os "modelos gratuitos" dependem em parte de reaproveitar autenticações de assinaturas/CLIs de terceiros. Cabe verificar os termos de uso de cada provedor, o que é incompatível com um template para uso amplo.
  3. Rotear entre modelos heterogêneos reduz a **reprodutibilidade** da documentação, que é o objetivo central do método.
- **Quando reconsiderar:** se o **produto** a ser construído precisar de um gateway de LLM, isso é uma decisão de arquitetura do produto (ADR + análise do InfoSec na v2), não uma ferramenta do template.

## 4. Regras anticonflito

| Função | Responsável único | Alternativas **não** usadas para a mesma função |
|---|---|---|
| Entrevista com cliente | `/entrevista` (template) | — |
| Stress-test interno de decisões | `grill-with-docs` (mattpocock) | planejadores do ECC |
| Glossário e ADRs | `domain-modeling` (mattpocock) + agente `analista-negocios` | — |
| Questionário assíncrono | `to-questionnaire` (mattpocock) | — |
| Consistência entre documentos | `/gate-v1` (template); graphify como apoio | — |
| *(v2)* Planejamento de implementação | `to-spec` / `to-tickets` (mattpocock) | `/ecc:plan` |
| *(v2)* TDD | `tdd` (mattpocock) | `tdd-workflow` (ECC) |
| *(v2)* Code review | `code-review` (mattpocock: eixo Padrões + eixo Especificação) | `/code-review` do ECC; `/ponytail-review` como segunda opinião opcional |
| *(v2)* Segurança de código | `security-audit` (Cloudflare) | `/security-scan` do ECC |
| *(v2)* Segurança da config. de agentes | AgentShield (ECC) | — |
| *(v2)* Minimalismo de código | `ponytail` (modo `lite`) | — |

Precedência: **CLAUDE.md > agente do template > skill de terceiros.**

## 5. Instalação

### 5.1 Fase DOCS-V1 (quem clona o template)

Pré-requisitos: Node.js 22.20+, Git, Claude Code.

**Nada a instalar:** as skills já vêm no repositório (`.claude/skills/`) e a configuração delas já está em `docs/agents/`. Não é preciso rodar `/setup-matt-pocock-skills`.

Comandos de manutenção (mantenedor do template):

```bash
# Verificar se há versões novas das skills fixadas
npx skills@1.11.0 check

# Atualizar (revise o diff de cada SKILL.md antes de commitar; atualização é PR próprio)
npx skills@1.11.0 update -p

# Restaurar exatamente o que está no skills-lock.json (ex.: se alguém editou uma skill por engano)
npx skills@1.11.0 install --frozen-lockfile

# Como o conjunto foi instalado originalmente
npx skills@1.11.0 add mattpocock/skills -a claude-code --copy \
  --skill grilling --skill grill-me --skill grill-with-docs --skill domain-modeling \
  --skill to-questionnaire --skill handoff --skill research --skill writing-for-agents \
  --skill setup-matt-pocock-skills
```

> Se o CLI mostrar aviso de auditoria para alguma skill, **pare** e leia o achado antes de continuar. Referência de opções: `npx skills add --help`.

**Opcional (graphify), perto do Gate:**

```bash
uv tool install graphifyy          # registre a versão instalada no relatório do Gate
graphify install                   # integra ao Claude Code
# No Claude Code:  /graphify docs/
```

### 5.2 Fase CODE-V2 (somente após o Gate aprovado)

Execute via PR próprio ("Ativação v2"), revisado por InfoSec e Full-Stack:

```bash
# mattpocock — subconjunto de engenharia
npx skills@1.11.0 add mattpocock/skills -a claude-code --copy \
  --skill to-spec --skill to-tickets --skill tdd --skill implement --skill implement-spec \
  --skill code-review --skill diagnosing-bugs --skill codebase-design --skill pr --skill triage --skill prototype

# Cloudflare security-audit — copiar (não linkar) para as skills do projeto
git clone https://github.com/cloudflare/security-audit-skill.git ../security-audit-skill
cp -rL ../security-audit-skill/skills/security-audit .claude/skills/security-audit

# ponytail — plugin (no Claude Code, dois prompts separados)
#   /plugin marketplace add DietrichGebert/ponytail
#   /plugin install ponytail@ponytail
#   /ponytail lite

# ECC — perfil mínimo, sem hooks, versão fixada
npx ecc-universal@2.2.3 install --profile minimal --target claude --no-hooks
# (opcional) auditoria da configuração de agentes: instale o pacote npm ecc-agentshield
# numa versão fixada e revisada (registre versão e integridade no ADR), depois:
agentshield scan --path .
```

Registre cada versão/commit em `docs/adr/` (ADR "Ferramentas de construção v2").

## 6. Revisão desta decisão
Reavaliar a cada nova versão maior do template, ou quando um recurso mudar de licença, de mantenedor ou de modelo de distribuição.
