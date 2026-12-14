# Contribuindo com o Docs-First Template

Este repositório é um **template de método**. Contribuições devem tornar o método mais claro, mais consistente ou mais fácil de replicar, sem adicionar código de aplicação.

## Dois tipos de uso

| Você está… | Faça |
|---|---|
| **Usando** o template num projeto de cliente | Crie um repositório (privado) via *Use this template*. Adaptações específicas do cliente ficam **no repositório do cliente**, não aqui. |
| **Melhorando** o template | Abra uma issue descrevendo o problema e depois um PR neste repositório. |

## O que é bem-vindo
- Perguntas novas no roteiro de entrevista que evitaram retrabalho real (explique o caso no PR).
- Seções obrigatórias que faltaram num agente (com exemplo do problema causado).
- Melhorias de clareza, correções e traduções.
- Avaliação de novos recursos externos (skills, ferramentas), seguindo os critérios C1–C5 de [decisao-recursos-externos.md](docs/00-governanca/decisao-recursos-externos.md).

## O que não é aceito
- Código de aplicação, scaffolding de projeto ou protótipos executáveis.
- Conteúdo de cliente real (nomes, dados, documentos).
- Recursos externos instalados de forks não mantidos ou de fontes não oficiais.

## Padrões obrigatórios

### Agentes (`.claude/agents/*.md`)
Todo agente deve manter as seções: **Papel** · **Entradas** · **Saídas obrigatórias** (tabela arquivo/ID/seções) · **Regras específicas** · **Interfaces** · **Checklist de aceite**. O `tools` padrão é `Read, Write, Edit, Glob, Grep` (sem `Bash`), para reforçar a fase sem código.

### Documentos (`docs/`)
- Cabeçalho YAML conforme `CLAUDE.md` §4.1.
- Prefixos de ID da tabela do `CLAUDE.md` §4.2. **Prefixo novo exige atualizar** essa tabela, a matriz de rastreabilidade do QA e o checklist do Gate.
- Diagramas em Mermaid.
- Português do Brasil com acentuação correta.

### Mudanças que afetam o fluxo
Alterações em `CLAUDE.md`, no fluxo, no Gate ou na barreira de código (`.claude/settings.json`) precisam de:
1. Descrição do impacto em projetos já iniciados com versões anteriores do template.
2. Atualização coerente de todos os arquivos que referenciam a regra (agentes, skills, painel, README).
3. Entrada no `CHANGELOG.md`.

### Modelos de documento
Os 45 modelos de `docs/02-produto` a `docs/10-qualidade` seguem as seções obrigatórias definidas em cada agente. **Mudou um agente? Mude o modelo correspondente no mesmo PR** (e vice-versa). Todo campo a preencher usa o marcador `[PREENCHER]`, que o `/gate-v1` procura.

### Skills de terceiros (`.claude/skills/` + `skills-lock.json`)
- **Nunca edite** os arquivos de uma skill de terceiro: o hash no `skills-lock.json` deixa de bater. Adaptações vão no `CLAUDE.md`, nos agentes ou em `docs/agents/`.
- Atualização = PR próprio: rode `npx skills@1.11.0 update -p`, **leia o diff de cada `SKILL.md`**, verifique os avisos de auditoria do CLI e registre a revisão em `docs/00-governanca/decisao-recursos-externos.md`.
- Skill nova de terceiro: avalie pelos critérios C1–C5, atualize `THIRD_PARTY_NOTICES.md` com a licença e use `--copy`.

### Commits e PRs
- Mensagens no imperativo, em português: `Adiciona pergunta sobre residência de dados ao roteiro`.
- Um assunto por PR.
- Verifique os links relativos (nenhum link quebrado entre documentos).

## Versionamento do template
Versionamento semântico em tags (`template-vMAJOR.MINOR.PATCH`):
- **MAJOR:** muda o fluxo, o Gate ou os prefixos de ID (projetos em andamento precisam migrar).
- **MINOR:** novos agentes, seções, perguntas ou skills, compatíveis com projetos existentes.
- **PATCH:** correções de texto e links.
