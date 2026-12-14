# Changelog

Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/). Versões do template seguem `template-vMAJOR.MINOR.PATCH` (ver CONTRIBUTING.md).

## [template-v1.0.0] — 2026-12-14
Primeira versão pública.

### Adicionado
- `CLAUDE.md` mestre com fases `DOCS-V1 → GATE-V1 → CODE-V2`, regras comuns e prefixos de ID.
- 13 agentes especializados em `.claude/agents/`.
- Skills próprias `/entrevista`, `/gerar-docs-v1` e `/gate-v1`.
- Skills de descoberta de `mattpocock/skills` (commit `665a2d0`), fixadas em `skills-lock.json`, com configuração pré-preenchida em `docs/agents/`.
- Barreira de código em `.claude/settings.json` e verificação de fase no CI.
- Decisão estratégica dos 7 recursos externos, fluxo Docs-First com DoR/DoD e checklist do Gate.
- Roteiro de entrevista (14 temas), modelo de registro de sessão, registro de premissas e incertezas.
- 45 modelos de documento da v1 (`docs/02` a `docs/10`) e modelos de governança (RACI, impedimentos, relatório do Gate, ata).
- Painel de status com links, glossário e guia de ADR alinhados à skill `domain-modeling`.
- `.github/`: formulários de issue (incerteza, mudança, melhoria do template), modelo de PR, CODEOWNERS comentado, workflow de verificação de links e de fase.
- Exemplo fictício com um fio de rastreabilidade completo (`exemplos/`).
- `THIRD_PARTY_NOTICES.md` com a licença das skills incluídas.
