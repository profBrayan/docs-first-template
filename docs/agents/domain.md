# Domain Docs

> Pré-configurado pelo template (layout **single-context**). Lido pelas skills do mattpocock.

How the skills should consume this repo's domain documentation.

## Before exploring, read these

- **`GLOSSARY.md`** at the repo root.
- **`docs/adr/`**: read ADRs that touch the area you're about to work in.
- In the `DOCS-V1` phase there is no code yet: the specification under `docs/02-produto` … `docs/10-qualidade` is the source of truth. Cross-reference statements against those documents instead of code.

## File structure

```
/
├── GLOSSARY.md
├── docs/
│   ├── adr/
│   │   └── 0001-<slug>.md
│   └── 02-produto/ … 10-qualidade/
└── (code only after the Gate: phase CODE-V2)
```

## Use the glossary's vocabulary

When your output names a domain concept (in a document, an issue title, a test name), use the term as defined in `GLOSSARY.md`. Don't drift to synonyms the glossary lists under `_Avoid_`.

If the concept you need isn't in the glossary yet, that's a signal: either you're inventing language the project doesn't use (reconsider) or there's a real gap (record it for the `analista-negocios` agent / `/domain-modeling`).

## Flag ADR conflicts

If your output contradicts an existing ADR, surface it explicitly rather than silently overriding:

> _Contradicts ADR-0003 (PostgreSQL as the system of record), but worth reopening because…_
