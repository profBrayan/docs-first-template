---
name: gate-v1
description: Executa a verificação do Gate de aprovação da documentação v1, item a item, com evidências, e gera o relatório que decide se a fase de código pode ser liberada.
disable-model-invocation: true
argument-hint: "[verificar | relatorio]"
---

# /gate-v1

Workflow do **Scrum Master**, com o `analista-qa` para os blocos C e D. O checklist oficial é `docs/00-governanca/gate-v1.md`; esta skill **não** altera o checklist, só o verifica.

## Procedimento
1. Mude temporariamente o marcador para `FASE ATUAL: GATE-V1` no `CLAUDE.md` (o SM registra a data no painel).
2. **Bloco A (completude):** leia o cabeçalho de todos os documentos esperados no painel `docs/README.md`. Procure seções vazias, `[PREENCHER]`, "TBD", "A definir", "TODO" e `[INCERTEZA` em todo `docs/` e no `GLOSSARY.md` (ignore `docs/agents/` e os arquivos `*.TEMPLATE.md`). Liste as ocorrências por arquivo.
3. **Bloco B (incertezas):** leia `docs/01-entrevista/premissas-e-incertezas.md`; conte as INC por severidade e status e as PRM por status. Procure marcadores `[INCERTEZA: INC-nnn]` cujo INC esteja `resolvida`.
4. **Blocos C e D (rastreabilidade e consistência):** delegue ao subagente `analista-qa`:
   - extrair todos os IDs definidos e todos os IDs citados em `docs/` e `GLOSSARY.md`;
   - montar ou atualizar `docs/10-qualidade/matriz-rastreabilidade.md`;
   - listar órfãos, `RF` sem `CA`/`CT`, `RN` sem `RF`/`CT`, `API` sem `RF`;
   - comparar nomes de entidades/campos entre DBA, contratos de API e wireframes; comparar perfis entre personas, autorização e RS.
   - *(Opcional)* se o graphify estiver instalado e o usuário autorizar, rodar `/graphify docs/` e anexar os achados relevantes.
5. **Bloco E (segurança):** confira, nos documentos do InfoSec, os itens E1–E4.
6. **Bloco F e G:** verifique a existência e o conteúdo da ata (`ata-aprovacao-v1.md`) e das aprovações internas. **Não** marque G1 sem nome, papel e data do aprovador do cliente.
7. Escreva `docs/00-governanca/relatorio-gate-v1.md` com: data · tabela item a item (`✅`/`❌`, **evidência** com arquivo/ID, dono da pendência) · resumo · decisão (`APROVADO` / `REPROVADO`).

## Resultado
- **REPROVADO:** volte o marcador para `DOCS-V1`, liste as pendências agrupadas por dono e sugira a ordem de correção (bloqueantes primeiro).
- **APROVADO:** mantenha `GATE-V1` e mostre ao usuário o procedimento de liberação (seção final de `gate-v1.md`). **Não** execute a tag, o PR, a remoção das regras `deny` nem a instalação das ferramentas da v2 sem pedido explícito do usuário.

## Regras
- Nunca marque um item sem evidência verificável.
- Nunca "conserte" documentos durante o Gate: pendência é registrada e devolvida ao dono.
