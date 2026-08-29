# Changelog

## v2026-08-29

Replaces the March release entirely. The previous export was generated from a
superseded data model and was structurally unusable.

**Added**

- `exports/vocab.csv` — 77 entries: written form, hiragana reading, English gloss,
  teaching level and order.
- `exports/kanji_readings_meanings.csv` — 40 kanji: English meaning, on'yomi,
  kun'yomi, Jōyō grade, teaching level and order. This data was absent from the
  previous release, which published vocabulary only.
- `CHANGELOG.md` — this file.
- `checksums.txt` — SHA-256 for every published file.

**Removed**

- `exports/edrdg_derived_vocab_metadata.json`. It reported 8,598 records with
  `withSpelling: 0` — every entry's written form was null — and keyed records by
  synthetic identifiers such as `__なん__0` rather than by the word. The Firestore
  collection it was generated from has since been restructured, so the file could
  not be repaired in place.

**Changed**

- Gloss format. The previous export carried JMdict's full multi-sense strings
  (`"what || how many || many; a lot of || several; a few; some"`). Glosses are now
  the single sense each entry is taught for, rewritten for a beginner audience.
  See `NOTICE_EDRDG_DERIVED_DATA.md`.
- `README.md` and `NOTICE_EDRDG_DERIVED_DATA.md` rewritten to describe the files
  actually published, the specific modifications made to each, and EDRDG's
  additional licence conditions.
- Scope stated explicitly: EDRDG-derived data only. KanjiVG-derived stroke and
  component data is a separate work under CC BY-SA 3.0 and lives in
  [linguamigo-kanji-derived-data](https://github.com/linguamigo/linguamigo-kanji-derived-data).

**Coverage**

Levels 1–2: 77 vocabulary entries, 40 kanji. Grows as further levels are authored.

## v2026-03-01

Initial public export of EDRDG-derived vocabulary metadata
(`edrdg_derived_vocab_metadata.json`), with attribution and CC BY-SA 4.0
compliance notices.
