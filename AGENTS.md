# Translation Rules (`../AutoServiceLogSpecEn`)

`../AutoServiceLogSpecEn` is the English version of this specification. This repository (`AutoServiceLogSpecRu`) is the source of truth.

## Repository Structure

- `../AutoServiceLogSpecEn` **must mirror the exact directory and file structure** of this repository (`README.md`, `docs/`, `schemas/`, etc.).
- Keep all directory names, file names, and relative links identical between both repositories.
- When files are added, renamed, or deleted here, apply the same structural changes in `../AutoServiceLogSpecEn`.

## What to Translate

- All Markdown prose, headings, lists, tables, status labels, and link text in `README.md` and `docs/`.
- Human-readable `description` fields in `schemas/*.schema.json`.
- Human-readable example values (e.g., comments or sample text), while keeping JSON keys and formats intact.

## What NOT to Change

- **File and directory names** (`root.json`, `works/`, `docs/01.requirements.md`, `schemas/root.schema.json`, etc.).
- **Requirement and rule IDs** (e.g., `ZIP-1`, `NAME-1`, `JSON-1`, and all numbered requirement identifiers).
- **JSON Schema structure and constraints**: `$schema`, `type`, `required`, `properties` keys, `const`, `pattern`, `minLength`, `additionalProperties`, etc. Only translate `description` (and `title` if it is not a filename).
- **Technical terms, standards, and formats**: RFC 8259, RFC 9562, ISO 3779, PKWARE APPNOTE, UTF-8, UUID, `YYYY-MM-DD`, etc.

## Translation Style

- Preserve exact technical meaning without adding or removing requirements.
- Translate normative wording consistently: «должен» → `must`, «не должен» → `must not`.
- Keep terminology consistent across `README.md`, `docs/`, and `schemas/`.
- Keep the tone concise, clear, and specification-oriented.
