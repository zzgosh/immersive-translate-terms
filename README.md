# Immersive Translate Terms

This repository manages a custom glossary CSV used with Immersive Translate. The CSV is the source of truth; the README documents the purpose and maintenance rules of the project instead of mirroring glossary entries.

## Directory Structure

```text
.
├── README.md
├── immersive-translate-system-prompt.md
└── immersive-translate-terms_glossary.csv
```

## Files

- `immersive-translate-terms_glossary.csv`: the glossary imported into Immersive Translate.
- `immersive-translate-system-prompt.md`: reference prompt and terminology context used when maintaining glossary entries.
- `README.md`: project overview and maintenance notes.

## Glossary Rules

- Keep glossary entries lowercase to avoid duplicate records caused by case variants.
- Treat the CSV as the only maintained artifact for glossary content.
- Update terms directly in the CSV instead of regenerating documentation from it.

## CSV Format

The glossary file currently uses these columns:

- `source`: source term.
- `target`: translated or normalized term.
- `tgt_lng`: target language scope, currently `auto`.

## Maintenance

This repository no longer auto-generates `README.md` from the glossary CSV. If automation is added again later, it should validate glossary quality rather than duplicate CSV content into documentation.
