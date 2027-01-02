# Ang Malayang Biblia (AMB-OT) — Agent Onboarding & Translation Guide

**Project:** *Ang Malayang Biblia* Old Testament (**AMB-OT**) — Modern Conversational Philippine Filipino Translation from the Brenton Greek Septuagint (LXX)  
**Maintainer:** Teofilo (`SalitaNgDiyos`)  
**Last Synced:** December 31, 2026 (`Asia/Manila`, `UTC+8`)

---

## 1. Mission & Non-Negotiable Ground Rules

1. **Translate directly from the Greek Septuagint (LXX) only.** Never use Brenton's English translation, any other English Bible, or any existing Tagalog Bible (Ang Biblia 1905, ADB, MBB, SND, ABTAG, etc.) to translate into Filipino.
2. **Prioritize the updated TGEL / `GBL-EPV` Dictionary in GitHub.** Always pull and consult the latest `GBL-EPV_*.dct.zip` from `SalitaNgDiyos/The-Greek-Bible-English-Lexicons` first (containing Thayer's Greek-English Lexicon, LSJ, and BDB/contextual definitions across `G1–G15741`), using Muraoka (2009), LEH (2003), Lampe, Donnegan, Perseus, and Packard & Robinson Morphology for secondary verification.
3. **Align 1-to-1 with The Bible Maker's `LXX (Brenton)` project layout.** Every chapter, verse count, printed verse label, and KJV-vs-Brenton boundary must match `include/lxx_brenton_defs.inc` and the latest `LXX_Brenton_Brenton-numbered_*_USFM.zip` with **0 empty verses** and **0 `\vp` tags**.
4. **Never insert `<FI>...<Fi>` or USFM `\add ...\add*` tags.** Do not wrap `po` or any other word in `<FI>` or `\add`—The Bible Maker (TBM) inserts `<FI>` italics automatically on theWord export for unlinked/supplied words.
5. **Convert biblical money, weight, distance, and volume to modern Philippine pesos (`piso`) and metric units.** Anchor currency at **`600 piso` per drachma/denarius (2026)** and always include the original Greek unit, conversion basis, and **valuation year (`2026`)** in the footnote.
6. **Preserve the maintainer's edits verbatim.** Always pull the latest commits from `Ang-Malayang-Biblia-Translation` before translating or rebuilding any book; never overwrite verses already edited in the repo.
7. **Never modify Bible book files in the repository.** Agents are **not allowed** to edit or overwrite the plain-text Bible book files (`01 Genesis`, `02 Exodus`, ..., `40 Matthew`–`66 Revelation`) directly. Always deliver updated translations as verified **USFM 3.0** files (`.usfm` / `_USFM.zip`) so the maintainer can review and update the repository himself.
8. **Privacy & GitHub attribution.** Never put the maintainer's real/full name in any GitHub file, commit, or release. Never push to or modify GitHub repositories unless explicitly asked; attribute commits and patches strictly to `Teofilo <46296587+SalitaNgDiyos@users.noreply.github.com>` with zero AI co-author trailers.

## 2. Authoritative Repositories & Current Baselines

| Purpose | Repository / Source | Branch | Verified Baseline |
| :--- | :--- | :--- | :--- |
| **AMB Translation Repo** | `https://github.com/SalitaNgDiyos/Ang-Malayang-Biblia-Translation` | `master` | `82af0e5` (`Update Genesis 21:31`) |
| **Greek LXX Source (Brenton)** | `https://github.com/SalitaNgDiyos/LXX-Strongs-and-Morph-Codes` | `master` | `53273f15` — `modules/LXX_Brenton_Brenton-numbered_2026-12-20_1805_USFM.zip` (53 books, 28,597 verses) |
| **Primary Greek Lexicon (TGEL / `GBL-EPV`)** | `https://github.com/SalitaNgDiyos/The-Greek-Bible-English-Lexicons` | `main` | `d0bb179` — `GBL-EPV_2026-12-02_1259.dct.zip` (`G1–G15741`, 34,993 topics) |
| **Master Versification Layout** | `https://github.com/SalitaNgDiyos/The-Bible-Maker` | `Neon` | `include/lxx_brenton_defs.inc` (53 books, 1,103 chapters, 28,597 verses, 2,367 special labels, 7,027 KJV overrides) |
| **Reader App Reference** | `https://github.com/SalitaNgDiyos/Timotheos-Study-Bible` | `Neon` | Referenced in Filipino-only About/README/copyright pages |

**Local / Drive Project Files:** Active `.tbm` project files (`BrentonLXX_Tagalog_LXX-Brenton_*.tbm`) live in the maintainer's Google Drive `TBM Files` folder. Always back up any `.bib` or `.tbm` SQLite file with a timestamp before modifying it, protect `pare_pares` word links with 100% token-equality checks, and confirm `PRAGMA integrity_check;` returns `ok`.

## 3. Brenton LXX Versification & USFM 3.0 Rules

- **1 Brenton Greek verse = 1 Tagalog verse.** Keep Brenton's exact book order, chapter counts, and printed verse labels from `lxx_brenton_defs.inc`—including lettered verses (e.g., `Gen 31:50a`, `Exo 25:5a`, `Exo 28:29a`) and Codex Vaticanus skips (e.g., `Gen 31:51`, `Gen 35:21`, `1 Kgdm 17:12–31`).
- **Alexandrinus footnotes are NOT verses.** Passages Brenton printed at the foot of the page from Codex Alexandrinus are excluded.
- **Verify content at KJV-vs-Brenton boundaries.** Do not just copy verse numbers—verify the actual Greek text at every offset (for example, Brenton `Gen 32:1` corresponds to KJV `31:55`, and Brenton `Gen 32:2` corresponds to KJV `32:1`). KJV verse numbers are hidden cross-references only in TBM.
- **USFM 3.0 markers:** Use `\v <exact_printed_label>` directly (including lettered labels). Emit **0 `\vp` tags** and **0 empty verses**. Never import a Brenton-numbered USFM into a legacy `lxx_rahlfs` TBM project.
- **Export format differences:**
  - **USFM 3.0, TBM (`.tbm`), Timotheos, and print:** Retain Brenton's exact numbering with zero empty verses.
  - **theWord (`.ot`) and e-Sword (`.bbli`):** Map to KJV slots—a Greek verse with no KJV slot joins its neighbor (never dropped), while a KJV slot absent from Brenton stays blank.

## 4. Tagalog Register, Grammar & `pare_pares` Linking Rules

- **1990s Modern Conversational Philippine Filipino:** Write in natural, idiomatic Philippine Filipino following KWF orthography (*pero, dahil, para, niyo, lalake, tignan, ganoon, yung, pwede*).
  - **Avoid archaic/stiff forms:** *ngunit, nguni't, sapagkat, sapagka't, datapuwat, datapwa't, tingnan, subalit, upang, lalaki, kundi*.
  - Prefer **`dahil`** over `kasi` in narrative and speech.
  - After `Hindi,` (`οὐχί, ἀλλά`), do not use `kundi`—use **`sa halip ay`** (contrastive replacement) or **`talagang`** (emphatic rebuttal).
  - Never use `tsaka`; use **`at`** as default for `καί` and **`saka`** for sequential *"and then"* or list relief.
- **Keep pronouns adjacent to verbs for `pare_pares` linking:** Place the matching Tagalog person/number pronoun right next to the verb (`sila`/`nila`, `siya`/`niya`, `ka`/`mo`, `kayo`/`niyo`/`Niyo`, `tayo`/`natin`, `ako`/`ko`) so Greek-to-Tagalog word links in TBM remain clean and 1-to-1 (e.g., `Huwag po sana Niyong ikagalit`).
- **Post-nominal possessives:** Prefer `Testamento Ko`, `bahay niya`, `ari niyo`, `kagustuhan niyo` over pre-nominal `Aking`/`kanyang`/`inyong`. (`ninyo` is acceptable after `at` for euphony, e.g., `sa pagitan Ko at ninyo`.)
- **Greek participles & discourse markers:**
  - Simultaneous speech (`λέγουσα` / `λέγων`) -> **`habang sinasabi`** (preferred over `na sinasabi`).
  - Sequential aorist participles (`ἀποκριθείς`, `καταβάς`, `ὀρθρίσαντες`) -> crisp **`pag-` gerunds** (`pagsagot`, `pagbaba`, `paggising`).
  - Topic-shift `δέ` -> **`Ngayon`** (e.g., `Ngayon si Lot ay nakaupo...`).
- **Spatial prepositions & direction:**
  - `ἐν` + named city, territory, or enclosed space (and `εἰσέρχομαι εἰς` entering an interior) -> **`sa loob ng`** (`sa loob ng Sodom`, `sa loob ng bahay niya`).
  - `ἐν` + open terrain -> **`sa gitna ng`** (`sa gitna ng ilang`, `sa gitna ng kalsada`).
  - Non-spatial, temporal, or abstract `ἐν` -> **`sa`**.
  - Directional `εἰς` / `πρός` / `ἐπί` motion or gaze -> **`papunta sa`**.
  - `ἐπί` at a landmark -> **`sa harap ng`**; pair compass directions symmetrically (`sa gawing dagat` ... `sa gawing silangan`).
  - Keep **`lupa`** vs. **`daigdig`** strictly context-dependent—never mechanically swap them.
- **Numerals, genealogies & punctuation:**
  - Prefer **Arabic numerals** for counts and ordinals (`ika-8 araw`, `10`, `30`, `134`); keep `isa` and `dalawang` spelled out in normal prose.
  - Insert **`na`** after numerals ending in **`4`, `6`, and `9`** before `taon` / `taong gulang` (`134 na taon`, `86 na taong gulang`, `99 na taong gulang`).
  - Genealogy formulas: `At nabuhay si [A] nang [N] taon, saka niya isinilang si [B].` / `At nabuhay pa si [A] nang [N] taon matapos na maisilang/isilang niya si [B], at nagsilang pa siya ng mga anak na lalake at mga anak na babae, saka siya namatay.`
  - Format narrator glosses (`αὕτη ἐστίν` / `οὗτός ἐστιν` / chronological asides) in parentheses: `(ito ay ang ...)` / `(ito ay si ...)` / `(iyon ay bago pa ...)`.
  - Always put single spaces around em-dashes: ` — ... — `.
- **Respect, capitalization & accents:**
  - Capitalize all pronouns referring to God (*Siya, Niya, Kanya, Ko, Kayo, Niyo, Inyo, Akin, Kanyang, Inyong*).
  - Accent **`búhay`** when used as a noun (*life*).
  - Use 2nd-person plural (*Kayo, Niyo, Inyo*) + plain **`po`** (no `<FI>`/`\add`) when addressing God, kings/Paraon, parents/elders, or superiors.
  - Invitation agreement: **`halika`** (singular `δεῦρο`), **`halikayo`** (plural `δεῦτε` and polite plural address).
  - Match plural subjects with plural adjectives (`mga tao ... masasama`). For `σφόδρα`, pick natural contextual intensifiers (*napaka-*, *sobra*, *lubos*, *husto*, *matindi*—do not default to `ubod`).

## 5. Money, Weight, Distance & Volume Conversions (2026 Standard)

Per AMB `README.md` and AMB NT conventions, convert all biblical currency units into **Philippine pesos (`piso`)** and all weights/distances/volumes into **metric units** (`gramo`, `kilo`, `metro`, `litro`) in the main text.

**2026 Peso Valuation Table (`1 drachma = 600 piso`, based on 2026 PH average daily wage):**

| Greek Unit | Relationship | 2026 Peso Value | Example |
| :--- | :--- | ---: | :--- |
| `δραχμή` / `δηνάριον` | 1 day's wage | **600 piso** | `1 drachma` -> `600 piso` |
| `δίδραχμον` | 2 drachmas (LXX shekel) | **1,200 piso** | `1,000 didrakma` -> `1.2 milyong piso`; `400 didrakma` -> `480,000 piso` |
| `στατήρ` | 4 drachmas | **2,400 piso** | `1 stater` -> `2,400 piso` |
| `μνᾶ` | 100 drachmas | **60,000 piso** | `1 mina` -> `60,000 piso` |
| `τάλαντον` | 6,000 drachmas / 60 minas | **3.6 milyong piso** | `1 talento` -> `3.6 milyong piso` |
| `λεπτόν` / `κοδράντης` / `ἀσσάριον` | Fractional coins | **`sentimo`** | Convert to closest `sentimo` equivalent |

**Mandatory Footnote Rule:** Every currency conversion footnote MUST include:
1. The original Greek term and quantity (`Gr. ...`),
2. The conversion basis (e.g., `1 drakma = 1 araw na sahod = 600 piso`), and
3. The **valuation year** (`sa taong 2026` or `(2026)`).

Example: `<RF>Gr. 1,000 didrakma. Ang isang didrakma ay dalawang drakma; ang isang drakma ay katumbas ng isang araw na sahod ng manggagawa na humigit-kumulang 600 piso (2026).<Rf>`

*(For `χρυσοῦς` / gold pieces — e.g., `Gen 24:22`, `Gen 37:28`, `Gen 45:22` — **keep the gold translation** (`pirasong ginto`) rather than converting to pesos.)*

## 6. Approved OT House Lexicon

| Greek Term | AMB-OT Rendering | Notes |
| :--- | :--- | :--- |
| `θεός` / `κύριος` | `Diyos` / `Panginoon` | Lowercase `panginoon` for human masters |
| `Δέσποτα κύριε` | `Panginoong Diyos` | Not `Panginoong Tagapamahala` |
| `παῖς` / `δοῦλος` / `οἰκέτης` / `οἰκογενής` / `παιδίσκη` | `alipin` / `aliping babae` | Reserve `lingkod` for devotional `θεράπων` or attendant `ἅβρα` |
| `υἱός` / `θυγάτηρ` / `ἄνδρες` | `anak na lalake` / `anak na babae` / `mga kalalakihan` | LXX age idiom `υἱὸς ... ἐτῶν` -> `taong gulang` |
| `πρεσβυτέρα` | `nakatatandang babae` | Feminine comparative (`Gen 19:31, 33, 34, 37; 29:26`) |
| `υἱὸν τοῦ υἱοῦ αὐτοῦ` / `ἄνθρωποι ἀδελφοί` | `na apo niyang lalake` / `magkamag-anak` | Kinship idioms |
| `διαθήκη` / `διατηρέω` | `Testamento` (God) / `kasunduan` (human-to-human) / `patuloy na tutupdin` | Use `kasunduan` for human pacts (`Gen 21:27, 32; 26:28; 31:44`); contextually `kalooban` in `Gen 6:18` |
| `οἶνος` / `σίκερα` | `katas ng ubas` / `alak` | Always `katas ng ubas` for `οἶνος`; reserve `alak` for `σίκερα` |
| `Φρέαρ τοῦ ὅρκου` | `Balon ng Panunumpa` | With `<RF>o Beerseba<Rf>` where appropriate (`Gen 21:31–33; 26:23, 33; 28:10; 46:1, 5`) |
| `κληρονομέω` / `κληρονόμος` | `tagapagmana` / `magiging tagapagmana` | — |
| `συντάσσω` / `εἰς ὥρας` | `isasaayos` / `at oras`, `sa takdang oras` | `Gen 18:10, 14, 19` |
| `πύλη` / `πλατεῖα` | `tarangkahan` / `sa gitna ng kalsada` | Reserve `pintuan` for `θύρα` |
| `καταλύω` / `πότος` / `πέσσω` | `pansamantalang tutuloy` (or `magpalipas ng gabi`) / `inuman` / `nagluto` | `Gen 19:2–3` |
| `δοκός` / `ἄδικον` | `biga` / `kasamaan` | `Gen 19:8` |
| `ποιμήν` / `παράδεισος` / `περίχωρος` | `pastor` / `hardin` / `lugar sa palibot` | Never `pastol` |
| `ὑπάρχοντα` / `κατοικεῖν ἅμα` | `mga ari-arian` / `mamuhay ng magkasama` | — |
| `ἐπάρας τοὺς ὀφθαλμούς` / `ἀνάβλεψον` | `tumingala` | — |
| `συμπορεύομαι` / `ἀπαίρω` | `kasamang naglalakbay` / `bumiyahe` | — |
| `καταστρέφω` (cities) / `περιποιέομαι` | `itinaob` / `iiwan nilang buháy` | — |
| `σάββατον` / `πάσχα` / `Ἰησοῦς` (Joshua) | `ika-7 araw` / `Paskua` / `Jesus` | — |
| `σκηνὴ τοῦ μαρτυρίου` / `κιβωτός` / `ἱλαστήριον` / `ἐρυθρὰ θάλασσα` | `tolda ng patotoo` / `arko` / `luklukan ng awa` / `Pulang Dagat` | — |
| `οὐκ ἔγνωσαν ἄνδρα` / `καθὰ ἂν ἀρέσκῃ ὑμῖν` / `οὗ εἵνεκεν` | `wala pang karanasan sa lalake` / `ayon sa kagustuhan niyo` / `na siyang dahilan kaya` | Natural idioms (`Gen 19:8`) |
| Face-to-face | `nang mukhaan` | `Gen 16:13–14` |

## 7. Proper Names & Footnotes

- Base proper names on the **Greek LXX** aligned with `amb+.nt`, applying all **6 Filipino transliteration rules** in both main text and `<RF>o ...<Rf>` footnotes:
  1. `ph` -> `f`
  2. Initial `I` (+ vowel) -> `J` (`I` + consonant stays `I`)
  3. `ou` -> `u`
  4. Initial/middle `Ch/ch` -> `H/h` or `K/k`
  5. Final `ch` -> `c`
  6. `th` -> `t`
- Put the Greek LXX form in the main text and any traditional variant in `<RF>o ...<Rf>`.
- Concise Greek/literal notes (`<RF>Gr. ...<Rf>` or `<RF>literal, ...<Rf>`) are encouraged where helpful.
- **NO `<RF>KJV: ...<Rf>` or `\ft KJV: ...` footnotes.**

## 8. Continuous-Prose Paragraphing, Quotations & Tag Hygiene

Punctuate and paragraph continuously as if there were no verse numbers (never add `<CI>` mechanically at every verse).

| theWord / Repo Tag | USFM 3.0 Tag | Usage |
| :--- | :--- | :--- |
| `<PF>` | `\p` | Narrative paragraphs & top-level human `"..."` quotations (never `<PI1>` for top-level human speech) |
| `<PI1>` / `<PI1><PF>` | `\pi1` | Direct/implied speech of God AND all nested `'...'` quotations |
| `<PF0>` / `<PI0><PF>` | `\m` | Flush-left mid-verse continuation after a closing quotation mark |
| `<CM>` | `\b` | Double line break after every quoted speech |

**Strict Tag Hygiene:**
- Tag order: boundary (`<CM>`/`<CI>`) -> left indent (`<PI*>`) -> first-line indent (`<PF*>`).
- Zero spaces inside or around tags; zero anomalies (`<CM><PF><PF>`, `<PF><PI1>`, bare `<PI>`, `<CM><PI0><PF0>`, `<CM><CM>`).
- **Zero `<FI>...<Fi>` and zero `\add ...\add*` tags.**

## 9. Deliverable Naming, Release Hygiene & Pre-Delivery QA Checklist

- **Deliverable filenames:** Append local `Asia/Manila` (`UTC+8`) timestamp `_YYYY-MM-DD_HHMM` (e.g., `AMB-OT-Brenton_GEN_2026-12-31_1205_USFM.zip`).
- **Plain-text repo books:** Named with 2-digit prefix + English title (`01 Genesis`, `02 Exodus`, ..., `40 Matthew`–`66 Revelation`) with `Book C:V ` line prefixes. About/copyright pages (`README.md`, USFM `copr.htm`, `.bbli` Details) are **Filipino-only** and reference **Timotheos Bible App**.
- **GitHub Release Hygiene:** Keep GitHub Releases clean—whenever publishing a new release or cleaning up releases, remove deprecated/superseded releases (and their tags), remove duplicate or outdated assets (such as old `amb+.*` files), and keep only the latest backup snapshot in `tbm-backups` (never accumulate older backup `.tbm.zip` files).

Before delivering any AMB-OT book or USFM export, verify programmatically:
- [ ] Latest commits pulled from `Ang-Malayang-Biblia-Translation`, `LXX-Strongs-and-Morph-Codes`, and `The-Greek-Bible-English-Lexicons`
- [ ] All existing maintainer edits in the repo preserved verbatim
- [ ] Translated strictly from Brenton Greek LXX + `GBL-EPV` (zero Brenton English or Tagalog Bible borrowing)
- [ ] Exact 1-to-1 match against `lxx_brenton_defs.inc` (chapter count, verse count, exact ordered `(chapter, label)` list, KJV boundary verification)
- [ ] `0` empty verses, `0` `\vp` tags, `0` `<FI>`/`\add` tags, `0` `KJV:` footnotes, `0` tag-order anomalies
- [ ] All money/measure units converted to 2026 Philippine pesos (`600 piso`/drachma) and metric units with Greek unit + valuation year `(2026)` in footnotes
- [ ] House lexicon, 1990s conversational Filipino register, `pare_pares` pronoun placement, and 6-rule proper-name transliteration verified
- [ ] On GitHub Releases (when releasing/cleaning up): deprecated/superseded releases and older backup assets removed so only the latest release and latest `tbm-backups` snapshot remain
