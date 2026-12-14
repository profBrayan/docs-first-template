# Docs-First Template

**Template de repositório para projetos de software que documentam 100% da versão 1 antes de escrever qualquer linha de código.**

Você entrevista o cliente com um roteiro estruturado, 13 agentes especializados do Claude Code transformam as respostas em documentação padronizada e rastreável, e um **Gate** objetivo decide quando a construção pode começar.

```
Entrevista ──► Documentação v1 (13 agentes, 5 ondas) ──► Revisão cruzada ──► GATE ──► Código (v2)
```

---

## Por que Docs-First?

- **Menos retrabalho:** decisões de escopo, regras, dados e segurança são tomadas e validadas com o cliente antes de virar código.
- **Rastreabilidade:** cada requisito tem origem (a resposta do cliente) e destino (o caso de teste). `OBJ → RF → RN → Tela → API → Dado → Teste`.
- **Agentes melhores:** coding agents produzem código muito melhor quando recebem especificação precisa, glossário único e critérios de aceite testáveis.
- **Método replicável:** a mesma estrutura, os mesmos IDs e o mesmo Gate para qualquer projeto e qualquer equipe.

## O que tem aqui

```
.
├── CLAUDE.md                     # Regras mestras: fase atual, proibição de código, regras comuns
├── GLOSSARY.md                   # Vocabulário único do domínio
├── CONTRIBUTING.md               # Como contribuir e adaptar o template
├── skills-lock.json              # Versões fixadas das skills de terceiros
├── THIRD_PARTY_NOTICES.md        # Licenças das skills incluídas
├── exemplos/                     # Projeto fictício mostrando a rastreabilidade de ponta a ponta
├── .github/                      # Formulários de issue, modelo de PR, verificação de links
├── .claude/
│   ├── settings.json             # Barreira técnica: bloqueia edição em pastas de código
│   ├── agents/                   # 13 agentes especializados
│   │   ├── product-owner.md      ├── ux-designer.md      ├── dba.md
│   │   ├── analista-negocios.md  ├── ui-designer.md      ├── engenheiro-infra.md
│   │   ├── scrum-master.md       ├── dev-fullstack.md    ├── analista-qa.md
│   │   ├── dev-frontend.md       ├── dev-backend.md      ├── infosec.md
│   │   └── dev-mobile.md
│   └── skills/
│       ├── entrevista/           # /entrevista — preparar, registrar e triar sessões
│       ├── gerar-docs-v1/        # /gerar-docs-v1 — orquestra as ondas de documentação
│       ├── gate-v1/              # /gate-v1 — verifica o Gate com evidências
│       └── grilling/, grill-me/, grill-with-docs/, domain-modeling/, to-questionnaire/,
│           handoff/, research/, writing-for-agents/, setup-matt-pocock-skills/   # mattpocock/skills
└── docs/
    ├── README.md                 # Painel de status de todos os documentos (com links)
    ├── agents/                   # Configuração das skills do mattpocock (pré-preenchida)
    ├── 00-governanca/            # Decisão de recursos externos, fluxo, Gate, RACI, impedimentos, ata
    ├── 01-entrevista/            # Roteiro, template de registro, premissas e incertezas, sessões
    ├── 02-produto/               # PO: visão, escopo/MVP, backlog, roadmap
    ├── 03-negocio/               # BA: regras, processos AS-IS/TO-BE, exceções
    ├── 04-ux/                    # Personas, jornadas, IA, fluxos, wireframes descritivos
    ├── 05-ui/                    # Tokens, componentes, padrões visuais
    ├── 06-arquitetura/           # Full-Stack + backend/ frontend/ mobile/
    ├── 07-dados/                 # Modelos conceitual, lógico e físico, dicionário, retenção
    ├── 08-infra/                 # Ambientes, CI/CD planejado, observabilidade, custos
    ├── 09-seguranca/             # Inventário LGPD, threat model, requisitos, checklist v2
    ├── 10-qualidade/             # Estratégia, plano, cenários, matriz de rastreabilidade
    └── adr/                      # Architecture Decision Records
```

### Os 13 agentes

| Área | Agentes |
|---|---|
| Descoberta, produto e gestão | Product Owner · Analista de Negócios · Scrum Master |
| Experiência e design | UX Designer · UI Designer |
| Desenvolvimento (especificação) | Full-Stack · Front-end · Back-end · Mobile |
| Dados, infraestrutura e qualidade | DBA · Engenheiro de Infraestrutura · Analista de QA |
| Apoio técnico | Segurança da Informação |

Cada agente tem entradas, saídas obrigatórias com seções definidas, interfaces com os outros agentes e um checklist de aceite. Veja [.claude/agents/](.claude/agents/).

## Recursos externos: o que entra e quando

| Recurso | Decisão | Fase |
|---|---|---|
| [vercel-labs/skills](https://github.com/vercel-labs/skills) | **Ativo:** instala e fixa versões das skills (`skills-lock.json`) | v1 e v2 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | **Ativo:** entrevista (`grilling`), glossário/ADR (`domain-modeling`), questionário (`to-questionnaire`). Skills de engenharia ficam preparadas | v1 e v2 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | **Opcional na v1** (auditoria de consistência dos docs), ativo na v2 | v1 opc. / v2 |
| [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | **Preparado, bloqueado** até o Gate (audita código) | v2 |
| [dietrichgebert/ponytail](https://github.com/DietrichGebert/ponytail) | **Preparado, bloqueado** (sempre ativo, conflita com Docs-First) | v2 |
| [affaan-m/ecc](https://github.com/affaan-m/ECC) | **Preparado, seletivo** (perfil mínimo sem hooks); pacote completo descartado por redundância | v2 |
| [ChrisCompton/omniroute](https://github.com/ChrisCompton/omniroute) | **Descartado** (fork desatualizado; proxy de LLM com riscos de privacidade e reprodutibilidade) | — |

Justificativa completa, regras anticonflito e comandos: [docs/00-governanca/decisao-recursos-externos.md](docs/00-governanca/decisao-recursos-externos.md).

---

## Instalação

### Pré-requisitos
- [Claude Code](https://docs.claude.com/en/docs/claude-code) instalado
- Git e conta no GitHub
- *(Opcional)* [GitHub CLI](https://cli.github.com/) (`gh`), para as skills criarem issues de incerteza

Não é preciso instalar nenhuma skill: as skills de terceiros usadas na fase de documentação já vêm no repositório, com versões fixadas em `skills-lock.json`.

### 1. Criar o repositório do projeto a partir do template

No GitHub: **Use this template → Create a new repository**. Marque **Private**: os documentos vão conter informações do cliente.

Ou pelo terminal:

```bash
gh repo create <projeto-cliente> --template profBrayan/docs-first-template --private --clone
cd <projeto-cliente>
```

### 2. Criar os labels usados pelos formulários de issue (uma vez por projeto)

```bash
gh label create incerteza     --color FBCA04 --description "INC aberta aguardando resposta"
gh label create mudanca-v1    --color D93F0B --description "Change request em documento aprovado"
gh label create gate          --color 0E8A16 --description "Pendência do Gate v1"
```

### 3. Abrir no Claude Code e conferir

```bash
claude
```

1. `/agents`: confira se os 13 agentes aparecem.
2. Digite `/` e confira as skills `/entrevista`, `/gerar-docs-v1`, `/gate-v1` e `/grill-with-docs`.
3. Abra `CLAUDE.md` e confirme `FASE ATUAL: DOCS-V1`.
4. Preencha [docs/01-entrevista/README.md](docs/01-entrevista/README.md) e o título do [GLOSSARY.md](GLOSSARY.md).

> **Não** instale o plugin `mattpocock-skills` neste repositório: as skills ficariam duplicadas.

---

## Como usar com um cliente

| Passo | O que fazer | Comando |
|---|---|---|
| **0. Preparar** | Preencha [docs/01-entrevista/README.md](docs/01-entrevista/README.md) (participantes, aprovador, agenda) e combine o consentimento de gravação. | — |
| **1. Pauta** | Gere a pauta da sessão 1 (perguntas ★ do roteiro). | `/entrevista preparar 1` |
| **2. Entrevistar** | Conduza a sessão com o [roteiro](docs/01-entrevista/roteiro-entrevista.md). Anote ou grave (fora do Git). | — |
| **3. Registrar** | Cole as notas; o BA gera `ENT-S01.md`, premissas e incertezas. | `/entrevista registrar 1` |
| **4. Triar** | Classifique as incertezas; decida a próxima sessão ou um questionário assíncrono. | `/entrevista triagem` · `/to-questionnaire` |
| **5. Documentar** | Rode as ondas 1 → 5. Entre ondas, resolva as incertezas bloqueantes. | `/gerar-docs-v1 onda 1` … `onda 5` |
| **6. Stress-test** | Antes de validar com o cliente, "grelhe" decisões críticas. | `/grill-with-docs` |
| **7. Validar** | O PO apresenta ao cliente; todas as premissas são confirmadas ou rejeitadas; registre a ata. | — |
| **8. Gate** | Verificação item a item com evidências. | `/gate-v1` |
| **9. Liberar código** | Gate aprovado → tag `docs-v1.0` + PR de ativação da v2 (procedimento em [gate-v1.md](docs/00-governanca/gate-v1.md)). | — |

Acompanhe tudo no painel [docs/README.md](docs/README.md) (`/gerar-docs-v1 status`).

Todos os documentos da v1 **já existem como modelos** em `docs/`, com cabeçalho, seções obrigatórias e marcadores `[PREENCHER]`. Os agentes preenchem os modelos; o Gate reprova qualquer `[PREENCHER]` restante. Para ver como fica um projeto preenchido, veja [exemplos/](exemplos/).

### Regras de ouro
1. **Nenhum código antes do Gate.** O `.claude/settings.json` bloqueia edição em `src/`, `app/`, `backend/` e outras pastas de código.
2. **Nada inventado.** Lacuna vira incerteza (`INC`); suposição vira premissa (`PRM`) que o cliente confirma.
3. **Um termo, um significado:** tudo passa pelo [GLOSSARY.md](GLOSSARY.md).
4. **Cada agente escreve só na sua pasta.** Contradição vira incerteza, não edição no documento alheio.
5. **Dados do cliente:** repositório privado, gravações fora do Git, exemplos fictícios nos documentos.

## FAQ

**Preciso usar os 13 agentes em todo projeto?**
Sim, mas documentos que não se aplicam (ex.: sem app mobile) são marcados `n/a` com justificativa. Isso também é uma decisão documentada.

**E se o cliente mudar algo depois do Gate?**
Vira *change request*: issue com label `mudanca-v1`, análise de impacto pelo PO, nova versão do documento e nova revisão.

**Posso usar outro agente de IA além do Claude Code?**
Os documentos são Markdown puro e servem para qualquer equipe. A orquestração (agentes, skills, barreira de código) foi escrita para o Claude Code.

## Contribuindo
Veja [CONTRIBUTING.md](CONTRIBUTING.md).

## Licença
MIT. Veja [LICENSE](LICENSE).
