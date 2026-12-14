---
id: DOC-GOV-03
titulo: Gate de Aprovação da Documentação v1
dono: scrum-master
status: aprovado
versao: 1.0
revisores: [analista-qa, product-owner, infosec]
origem: []
atualizado: 2026-12-14
---

# Gate v1 — critério de saída para liberar código

O Gate é **binário**: todos os itens obrigatórios marcados = aprovado. Qualquer item obrigatório pendente = reprovado, e o relatório lista o que falta e quem é o dono. Rode `/gate-v1` para a verificação assistida; o resultado vai para `docs/00-governanca/relatorio-gate-v1.md`.

## A. Completude
- [ ] A1. Todos os documentos do painel [docs/README.md](../README.md) estão `aprovado` ou `n/a` (com justificativa).
- [ ] A2. Todo agente entregou todos os artefatos obrigatórios da sua definição.
- [ ] A3. Nenhuma seção obrigatória está vazia, e nenhum documento contém `[PREENCHER]`, "TBD", "A definir" ou "TODO".
- [ ] A4. Pelo menos 1 sessão de entrevista registrada e todas as perguntas ★ do roteiro respondidas ou convertidas em `INC`/`PRM`.

## B. Incertezas e premissas
- [ ] B1. Zero `INC` **bloqueante** aberta.
- [ ] B2. Toda `INC` **alta** foi resolvida ou convertida em `PRM` confirmada pelo cliente.
- [ ] B3. Toda `PRM` está `confirmada` ou `rejeitada` (rejeitadas já tratadas).
- [ ] B4. Nenhum marcador `[INCERTEZA: …]` aponta para `INC` fechada (texto desatualizado).

## C. Rastreabilidade (verificada pelo QA)
- [ ] C1. Todo `OBJ` tem ao menos 1 `US/RF` ligado.
- [ ] C2. Todo `RF` do MVP tem ≥ 1 `CA` e ≥ 1 `CT`.
- [ ] C3. Todo `RN` é referenciado por ≥ 1 `RF` e coberto por ≥ 1 `CT`.
- [ ] C4. Todo `RF` com interface tem `TL`/`FL`; todo `RF` com dado persistido tem `ENT-DADO`.
- [ ] C5. Todo `API`/`EVT` atende a ≥ 1 `RF`; nenhum `RF` de integração sem contrato.
- [ ] C6. Todo `RNF` e `RS` tem critério mensurável e um `CT` (ou verificação planejada).
- [ ] C7. Nenhum ID órfão (citado e inexistente, ou definido e nunca citado), salvo justificativa.

## D. Consistência
- [ ] D1. Termos de domínio usados nos documentos estão em `GLOSSARY.md`, sem sinônimos concorrentes.
- [ ] D2. Entidades e atributos são iguais entre modelo lógico (DBA), contratos de API (Back-end) e telas (UX/Front-end).
- [ ] D3. Perfis de acesso iguais entre personas (UX), regras (BA), matriz de autorização (Back-end) e requisitos de segurança (InfoSec).
- [ ] D4. Decisões estruturais registradas em ADR (`docs/adr/`) e nenhuma contradiz outro documento.
- [ ] D5. *(Opcional)* Relatório do graphify sobre `docs/` anexado, sem achado relevante em aberto.

## E. Segurança e privacidade
- [ ] E1. Threat model (STRIDE) cobre todas as fronteiras de confiança da arquitetura.
- [ ] E2. Inventário de dados pessoais com base legal (LGPD), finalidade, retenção e descarte por categoria.
- [ ] E3. Toda ameaça de risco alto/crítico tem mitigação mapeada para `RS` e `CT`.
- [ ] E4. Checklist de auditoria da v2 definido (o que a auditoria de código vai verificar).

## F. Viabilidade
- [ ] F1. Estimativa de custo de infraestrutura e de ferramentas (incluindo auditorias de segurança da v2) aprovada pelo cliente.
- [ ] F2. Prazos e restrições compatíveis com o escopo do MVP (validado pelo PO).
- [ ] F3. Estratégia de testes define ambientes, dados de teste (sem dados pessoais reais) e critérios de qualidade.

## G. Aprovação formal
- [ ] G1. Ata `docs/00-governanca/ata-aprovacao-v1.md` assinada (nome, papel, data) pelo responsável do cliente.
- [ ] G2. Aprovação dos donos internos: PO (produto), Full-Stack (técnico), InfoSec (segurança), QA (qualidade).
- [ ] G3. O SM confirma que o processo foi seguido (DoD em todos os documentos).

## Após aprovado — procedimento de liberação (SM)
1. Criar a tag `docs-v1.0` no commit aprovado.
2. Abrir PR "Ativação CODE-V2" que:
   - muda `FASE ATUAL` no `CLAUDE.md` para `CODE-V2`;
   - remove ou ajusta as regras `deny` de `.claude/settings.json` para as pastas da stack escolhida;
   - instala as ferramentas da v2 conforme [decisao-recursos-externos.md §5.2](decisao-recursos-externos.md);
   - adiciona o ADR "Ferramentas de construção v2" com versões fixadas.
3. Esse PR exige revisão de InfoSec e Full-Stack.
4. A partir daí, `/to-tickets` (mattpocock) quebra o backlog aprovado em tickets rastreados aos IDs da v1.
