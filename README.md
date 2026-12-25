# investments

Personal investment analysis repository.

## Structure

```
analysis/          # Markdown research documents (source of truth)
template.md        # Generic analysis skeleton with inline GUIDE comments
AGENTS.md          # Repo conventions for agents
README.md          # Index + how to write an analysis
viewer/            # Astro + React + MDX static site
```

## Analyses

| File | Subject | Date |
|------|---------|------|
| `analysis/Symbotic_Investment_Thesis_Summary_2026-09-22.md` | Symbotic (SYM) | Sep 2026 |
| `analysis/AutoStore_Investment_Thesis_Summary_Sept2026.md` | AutoStore (AUTO) | Sep 2026 |
| `analysis/Warehouse_Robotics_Summary_2026-10-13.md` | Warehouse Robotics Sector | Oct 2026 |
| `analysis/Tesla_Investment_Case_Review_Oct2026.md` | Tesla (TSLA) | Oct 2026 |

## Writing an analysis

Start from [`template.md`](template.md) — it is a clean skeleton with one short instruction per subsection, wrapped in Markdown comments (`<!-- GUIDE: ... -->`).

**Conventions** (also in [`AGENTS.md`](AGENTS.md)):
- Filename: `{Company|Sector}_{Descriptor}_Date.md` in `analysis/`
- Date in filename: `YYYY-MM-DD` or `MonYYYY`
- Section order: Business Model → Moat → Strategy → Risks → Financials → Scenarios → Valuation → Austrian View
- Conservative valuation bias: explicit assumption evolution, probability-weighted optionality

**How to fill it in:**
- Keep the subsections relevant to the company; delete or mark as not applicable the rest.
- Separate observed facts from assumptions, and date every figure.
- Follow the `<!-- GUIDE: ... -->` instructions; they are hidden when rendered by the viewer.

**Cleanup:** once the analysis is written, strip every GUIDE line in one pass and add the title, date and purpose at the top:
```bash
sed -i '' '/^<!-- GUIDE:/d' analysis/<file>.md
```

**Publish:** copy the finished file to `viewer/src/content/analyses/` and run `npm run build` in `viewer/`.

## License

Apache 2.0 — see [LICENSE](LICENSE)