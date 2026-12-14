---
id: ENT-S01
titulo: Registro da Sessão de Entrevista 01 (EXEMPLO FICTÍCIO)
dono: analista-negocios
status: aprovado
versao: 1.0
revisores: [product-owner]
data_sessao: 2026-03-02
duracao_min: 90
atualizado: 2026-03-03
---

# Sessão ENT-S01 — Visão ampla (perguntas ★)

> **Exemplo fictício.** Trecho reduzido: um registro real cobre todas as perguntas ★ do roteiro.

## 1. Participantes

| Nome | Papel | Organização | Aprovador? |
|---|---|---|---|
| [CLIENTE-1] | Sócia-proprietária, veterinária | Clínica (cliente) | sim |
| [CLIENTE-2] | Recepcionista-chefe | Clínica (cliente) | não |
| [BA] | Analista de Negócios (condução) | Consultoria | — |
| [PO] | Product Owner | Consultoria | — |

## 2. Consentimento (ABR-02)
- Gravação autorizada: **sim**. Arquivo fora do Git, exclusão em 2026-04-02.

## 3. Respostas

| ID | Pergunta | Resposta resumida | Citação literal | Confiança |
|---|---|---|---|---|
| ENT-S01-NEG-01 | NEG-01 | Tutores dependem de telefone para marcar; a recepção fica sobrecarregada nos horários de pico. | "Das 8h às 10h o telefone não para, e a gente perde ligação." | alta |
| ENT-S01-NEG-02 | NEG-02 | Estimam 15% de faltas sem aviso, o que gera horário ocioso do veterinário. | "Quando o tutor falta sem avisar, perdi aquele horário." | média |
| ENT-S01-NEG-03 | NEG-03 | Sucesso = reduzir faltas sem aviso e ligações para agendamento. | "Se cair pela metade as faltas, já pagou." | alta |
| ENT-S01-ESC-03 | ESC-03 | Fora da v1: pagamento online, prontuário, venda de produtos. | | alta |
| ENT-S01-REG-01 | REG-01 | Cancelamento com menos de 2 h de antecedência gera taxa; antes disso é grátis. | "Duas horas antes, sem desculpa, cobra metade da consulta." | alta |
| ENT-S01-REG-02 | REG-02 | Taxa = 50% do valor da consulta. Ex.: consulta de R$ 180,00 → taxa de R$ 90,00. | | alta |
| ENT-S01-REG-04 | REG-04 | A sócia pode isentar a taxa (ex.: emergência com o animal). | | alta |
| ENT-S01-DAD-02 | DAD-02 | Guardam nome, telefone e e-mail do tutor; dados do animal (espécie, raça, idade). | | alta |

## 4. Decisões tomadas na sessão
- D1. A v1 terá app/web para tutores agendarem e cancelarem; a recepção continua com o sistema interno atual.

## 5. Premissas geradas
- **PRM-001:** a taxa de cancelamento tardio será **registrada** para cobrança presencial na próxima visita (pagamento online está fora da v1, ESC-03).

## 6. Incertezas geradas
- **INC-001 (alta):** a regra das 2 h vale também para consultas de retorno? Quem responde: [CLIENTE-1]. Canal: questionário.
- **INC-002 (bloqueante):** há integração com o sistema interno de agenda da recepção, ou a agenda passa a ser única? Quem responde: [CLIENTE-1] + fornecedor do sistema atual. Canal: sessão S02.

## 7. Termos novos para o glossário
- **Cancelamento tardio:** cancelamento feito com menos de 2 h de antecedência do horário da consulta.
- **Tutor:** pessoa responsável pelo animal (a clínica não usa "cliente" nem "dono").

## 8. Próximos passos

| Ação | Responsável | Prazo |
|---|---|---|
| Enviar questionário sobre INC-001 | BA | 2026-03-04 |
| Agendar S02 com fornecedor do sistema de agenda | SM | 2026-03-09 |
