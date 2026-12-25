# AGENTS.md — investments repo

## What this repo is
Markdown investment analysis documents.

## Structure
```
analysis/          # Source markdown files (single source of truth)
README.md          # Index + how to write an analysis
template.md        # Generic analysis skeleton with inline GUIDE comments
LICENSE            # Apache 2.0
```

## Conventions for analysis files
- Filename: `{Company|Sector}_{Descriptor}_Date.md`
- Date in filename: `YYYY-MM-DD` or `MonYYYY`
- Sections: Business Model → Moat → Strategy → Risks → Financials → Scenarios → Valuation → Austrian View
- Conservative valuation bias: explicit assumption evolution, probability-weighted optionality
- Skeleton: `template.md`; fill-in instructions and GUIDE cleanup: `README.md` ("Writing an analysis")

## Working with this repo
- **Read analyses**: `read` or `glob` on `analysis/`
- **Write analyses**: Copy `template.md` to `analysis/` using the filename convention above, then follow `README.md` ("Writing an analysis")
- **No test/lint/CI** — pure document archive
