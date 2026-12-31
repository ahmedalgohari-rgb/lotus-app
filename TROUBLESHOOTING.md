# Sprout Troubleshooting (2026-12-31)

- **Missing template:** `docs/marketing-brief chatgpt.md` (the canonical 7-slide template) does not exist on `dev` or in git history. Only `docs/marketing-brief.md` exists.
- **Impact:** The 2026-12-31 draft was built from the style lock and slide structure in the Sprout task prompt, plus `docs/marketing-brief.md` for brand context. It may not match the template's exact wording.
- **Fix:** Add the template at `docs/marketing-brief chatgpt.md` (note the space), or update the Sprout routine to point to the right file.
