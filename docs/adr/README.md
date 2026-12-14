# Architecture Decision Records (ADR)

Decisões difíceis de reverter, que surpreenderiam um leitor futuro e que resultaram de uma escolha real entre alternativas.

## Formato

O template segue o formato da skill `domain-modeling` (mattpocock/skills, arquivo `.claude/skills/domain-modeling/ADR-FORMAT.md`), com **uma linha obrigatória a mais** para a rastreabilidade:

```md
# {Título curto da decisão}

{1 a 3 frases: contexto, o que decidimos e por quê.}

_Requisitos relacionados_: RF-…, RNF-…, RS-…
```

Seções opcionais (`## Considered Options`, `## Consequences`) só quando agregam valor. **Exceção do template:** ADRs de escolha de stack, SGBD, autenticação, abordagem mobile e provedor/região de nuvem **sempre** trazem `## Considered Options` com ≥ 2 alternativas, porque o cliente aprova essas escolhas.

- Nome do arquivo: `NNNN-slug.md`, numeração sequencial (procure o maior número e some 1).
- Quando criar: só quando os três critérios da skill valem (difícil de reverter, surpreendente sem contexto, trade-off real).

## Quando uma decisão muda
- **Antes do Gate:** siga a skill: escreva o novo ADR, cite o anterior em "Considered Options" e apague o antigo (o Git guarda o histórico).
- **Depois do Gate (`docs-v1.0`):** ADR aprovado não é apagado. A mudança passa por *change request* (issue `mudanca-v1`) e o novo ADR cita o anterior; o antigo recebe no topo a linha `_Substituído por_: ADR-NNNN`. Isso preserva a trilha de auditoria do que o cliente aprovou.
