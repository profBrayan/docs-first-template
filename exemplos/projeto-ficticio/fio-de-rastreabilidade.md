# Fio de rastreabilidade — "Cancelar consulta" (EXEMPLO FICTÍCIO)

Uma única funcionalidade, do que o cliente disse até o caso de teste. Cada trecho abaixo estaria no documento indicado; aqui eles aparecem juntos para mostrar **como os IDs se ligam**.

```mermaid
flowchart LR
    ENT[ENT-S01-REG-01/02] --> RN[RN-004]
    NEG[ENT-S01-NEG-03] --> OBJ[OBJ-01]
    OBJ --> US[US-003] --> RF[RF-007] --> CA[CA-007]
    RF --> RN
    RF --> TL[TL-05]
    TL --> API[API-012]
    API --> ENTD[ENT-DADO-03]
    API --> RS[RS-005]
    RS --> AM[AM-004]
    CA --> CT[CT-015..017]
    RN --> CT
```

---

## Produto — Product Owner
**`02-produto/visao-produto.md`**

| OBJ | Objetivo | Métrica | Linha de base | Meta | Prazo | Origem |
|---|---|---|---|---|---|---|
| OBJ-01 | Reduzir faltas sem aviso | % de consultas com falta sem aviso | 15% | ≤ 7% | 6 meses após a implantação | ENT-S01-NEG-02, ENT-S01-NEG-03 |

**`02-produto/backlog-v1.md`**

### US-003 — Cancelar consulta pelo celular
- **História:** Como **Tutor**, quero cancelar uma consulta pelo celular, para liberar o horário sem precisar ligar.
- **Prioridade:** Must · **RF:** RF-007 · **Origem:** ENT-S01-NEG-01, ENT-S01-REG-01

| RF | Descrição | US | OBJ | RN | Prioridade | Origem |
|---|---|---|---|---|---|---|
| RF-007 | O sistema permite ao tutor cancelar uma consulta futura e informa, antes da confirmação, se haverá taxa de cancelamento tardio | US-003 | OBJ-01 | RN-004 | Must | ENT-S01-REG-01 |

### CA-007 (RF-007)
```gherkin
Dado que o tutor tem uma consulta de R$ 180,00 marcada para hoje às 15h00
Quando ele solicita o cancelamento às 13h30
Então o sistema informa que haverá taxa de cancelamento tardio de R$ 90,00
E só cancela depois que o tutor confirmar ciente da taxa
```

## Negócio — Analista de Negócios
**`03-negocio/regras-negocio.md`**

### RN-004 — Taxa de cancelamento tardio
- **Enunciado:** cancelamento feito com menos de 2 h de antecedência do horário da consulta gera taxa de 50% do valor da consulta.
- **Tipo:** cálculo + temporal
- **Exemplo numérico:** consulta de R$ 180,00 às 15h00. Cancelada às 12h59 → sem taxa. Às 13h00 → sem taxa (exatamente 2 h). Às 13h01 → taxa de R$ 90,00.
- **Exceções e quem autoriza:** isenção pela sócia-proprietária (ENT-S01-REG-04).
- **Quem pode alterar a regra:** sócia-proprietária (parâmetros `antecedencia_minima` e `percentual_taxa`).
- **RF relacionados:** RF-007 · **Origem:** ENT-S01-REG-01, ENT-S01-REG-02 · **Pendência:** [INCERTEZA: INC-001] (vale para retornos?)

**`GLOSSARY.md`**

> **Cancelamento tardio**:
> Cancelamento de uma **Consulta** feito com menos de 2 h de antecedência, sujeito a taxa.
> _Avoid_: cancelamento em cima da hora, desistência
> _Origem_: ENT-S01-REG-01

## UX e UI
**`04-ux/wireframes-descritivos.md` — TL-05 Detalhe da consulta**

| Estado | Comportamento |
|---|---|
| Sucesso (cancelável sem taxa) | Botão "Cancelar consulta" → diálogo de confirmação simples |
| Sucesso (cancelamento tardio) | Diálogo mostra "Haverá taxa de R$ 90,00 (RN-004)" e exige marcar "Estou ciente" |
| Erro | "Não foi possível cancelar agora. Tente de novo ou ligue para a recepção." |
| Sem permissão | Consulta de outro tutor: tela não é exibida (redireciona para "Minhas consultas") |

**`05-ui/componentes.md`** — o diálogo usa `CMP-04 Diálogo de confirmação`, variante `alerta`, token `color.feedback.warning`.

## Arquitetura e desenvolvimento
**`06-arquitetura/backend/contratos-api.md`**

### API-012 — Cancelar consulta
- **Método e caminho:** `POST /consultas/{id}/cancelamento`
- **Finalidade / RF:** RF-007 · **Perfis permitidos:** Tutor (somente as próprias consultas)
- **Idempotência:** sim, chave `Idempotency-Key`

| Campo | Tipo | Obrigatório | Validação | RN |
|---|---|---|---|---|
| `cienteTaxa` | booleano | sim, se houver taxa | deve ser `true` quando `taxaPrevista > 0` | RN-004 |

| Código | Significado |
|---|---|
| 200 | Cancelada; corpo traz `taxaAplicada` |
| 409 | `TAXA_NAO_CONFIRMADA`: há taxa e `cienteTaxa` ausente ou falso |
| 403 | Consulta de outro tutor |

**`06-arquitetura/requisitos-nao-funcionais.md`** — `RNF-002`: p95 < 800 ms para API-012 com 50 requisições simultâneas.

## Dados
**`07-dados/modelo-logico.md`** — `ENT-DADO-03 Consulta`: atributos `situacao` (agendada, cancelada, realizada, falta), `canceladaEm`, `taxaCancelamento` (decimal, ≥ 0), `taxaIsentadaPor` (opcional).

## Segurança
**`09-seguranca/threat-model.md`** — `AM-004` (STRIDE: *Elevation of privilege*): tutor tenta cancelar consulta de outro tutor alterando o `{id}`. Mitigação → `RS-005`.

**`09-seguranca/requisitos-seguranca.md`** — `RS-005`: toda operação sobre uma consulta verifica que o tutor autenticado é o responsável pelo animal da consulta; tentativa negada gera evento de auditoria. Verificação: CT-017.

## Qualidade
**`10-qualidade/cenarios-aceite.md`** — os três casos de borda vêm do exemplo numérico da RN-004:

| CT | Tipo | Cenário | Resultado esperado | Verifica |
|---|---|---|---|---|
| CT-015 | borda | Cancelar exatamente 2 h antes (13h00 para 15h00) | Sem taxa | RN-004, CA-007 |
| CT-016 | borda | Cancelar 1 min depois do limite (13h01) sem `cienteTaxa` | 409 `TAXA_NAO_CONFIRMADA` | RN-004, API-012 |
| CT-017 | segurança | Tutor A tenta cancelar consulta do tutor B | 403 + evento de auditoria | RS-005, AM-004 |

**`10-qualidade/matriz-rastreabilidade.md`**

| OBJ | US / RF | CA | RN | TL | API | ENT-DADO | RS | CT |
|---|---|---|---|---|---|---|---|---|
| OBJ-01 | US-003 / RF-007 | CA-007 | RN-004 | TL-05 | API-012 | ENT-DADO-03 | RS-005 | CT-015, CT-016, CT-017 |

---

### O que este fio mostra
1. A **regra** nasceu de uma fala do cliente com número (REG-02); o exemplo numérico virou os casos de borda.
2. A dúvida não resolvida (retornos) **não** foi inventada: virou `INC-001` e ficou marcada no texto.
3. A **ameaça** (alterar o `{id}`) só foi vista porque a API estava especificada antes do código.
4. Se o cliente mudar a regra de 2 h para 4 h, a matriz mostra exatamente o que revisar: RN-004, CA-007, TL-05, CT-015 e CT-016.
