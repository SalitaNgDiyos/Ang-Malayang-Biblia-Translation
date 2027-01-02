---
trigger: always_on
---

# AMB-OT Project Onboarding & Translation Rules

Before reading, translating, editing, converting, or exporting any file in `SalitaNgDiyos/Ang-Malayang-Biblia-Translation`, read and strictly follow `AGENTS.md` at the repository root.

Key non-negotiables (full specification in `AGENTS.md`):
- Translate directly from the Brenton Greek Septuagint (LXX) only—never from Brenton's English or any existing English/Tagalog Bible.
- Prioritize the latest `GBL-EPV_*.dct.zip` (TGEL) in `SalitaNgDiyos/The-Greek-Bible-English-Lexicons`.
- Align 1-to-1 with The Bible Maker's `include/lxx_brenton_defs.inc` (`0` empty verses, `0` `\vp` tags, `0` `<FI>`/`\add` tags).
- Convert currency to 2026 Philippine pesos (`1 drachma = 600 piso`, keeping `χρυσοῦς` as gold) with the Greek unit, basis, and valuation year `(2026)` in every footnote, and convert weights/measures to metric.
- **Never modify Bible book files (`01 Genesis`, etc.) directly in the repo.** Always deliver updated translations as verified USFM 3.0 files so the maintainer can update the repo himself.
- **Keep GitHub Releases clean:** Remove deprecated/superseded releases (and their tags) and older backup assets in `tbm-backups`, keeping only the latest release and latest backup snapshot.
- Preserve existing maintainer edits verbatim, never put the maintainer's real/full name anywhere on GitHub (commit strictly as `Teofilo <46296587+SalitaNgDiyos@users.noreply.github.com>`), and never push to GitHub unless explicitly asked.
