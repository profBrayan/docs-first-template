---
name: entrevista
description: Prepara, conduz e registra uma sessão de entrevista estruturada com o cliente seguindo o roteiro Docs-First, gerando o registro ENT-Sxx, premissas (PRM) e incertezas (INC).
disable-model-invocation: true
argument-hint: "[preparar|registrar|triagem] [nº da sessão]"
---

# /entrevista

Workflow do **Analista de Negócios** (com PO e SM). Três modos; sem argumento, pergunte qual.

## Modo `preparar <nº>` — antes da sessão
1. Leia `docs/01-entrevista/roteiro-entrevista.md`, `premissas-e-incertezas.md` e as sessões anteriores em `docs/01-entrevista/sessoes/`.
2. Se for a sessão 1: monte a pauta com **todas as perguntas ★**, na ordem dos temas.
3. Se for 2+: monte a pauta com (a) INC bloqueantes, (b) INC altas, (c) perguntas sem ★ dos temas com mais lacunas. Converta cada INC em uma pergunta aberta, neutra, com sondagem de exemplo concreto.
4. Estime o tempo (≈ 3 min por pergunta) e corte para caber em 60–90 min; o que sobrar vira questionário (`/to-questionnaire`).
5. Entregue a pauta na conversa (não crie arquivo) e pergunte se o usuário quer ajustes.

## Modo `registrar <nº>` — depois da sessão
1. Peça as notas/transcrição da sessão (colar na conversa ou caminho de arquivo **fora** do Git).
2. Copie `registro-sessao.TEMPLATE.md` para `docs/01-entrevista/sessoes/ENT-S<nº>.md`.
3. Para cada resposta: crie a linha com ID `ENT-S<nº>-<CÓDIGO>`, resumo fiel, citação literal quando relevante e nível de confiança. **Não interprete:** interpretação vira PRM.
4. Substitua dados pessoais reais por marcadores (`[NOME-CLIENTE-1]`, `[CPF]`) ou exemplos fictícios.
5. Lance as PRM e INC novas em `premissas-e-incertezas.md` (IDs sequenciais, nunca reutilizados).
6. Liste termos novos na seção 7 do registro e proponha a inclusão no `GLOSSARY.md` (use a skill `domain-modeling`, se instalada).
7. Marque o registro como `em-revisao` com o PO como revisor.

## Modo `triagem` — após registrar
1. Liste todas as INC abertas com severidade proposta (critério em `docs/00-governanca/fluxo-docs-first.md` §6).
2. Para cada uma, proponha o canal: próxima sessão (bloqueantes, decisões que exigem conversa) ou questionário assíncrono (fatos, números, documentos).
3. Pergunte ao usuário, em uma rodada numerada com recomendação por item, se aceita as classificações. Depois atualize o registro.
4. Informe quais ondas de documentação já atendem à DoR e podem rodar com `/gerar-docs-v1`.

## Regras
- Nunca invente respostas do cliente. Lacuna = INC.
- Gravações e transcrições brutas nunca entram no repositório.
- Fase DOCS-V1: nenhum código, nenhum protótipo.
