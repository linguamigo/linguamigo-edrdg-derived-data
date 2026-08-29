# Linguamigo — EDRDG-derived data

This repository publishes the **EDRDG-derived dictionary data distributed with the
Linguamigo app**, so that it is available under the same licence as the original
work, as CC BY-SA 4.0 requires.

It contains only EDRDG-derived material. It is not the app, not the curriculum,
and not the study content.

## Source and licence

| | |
|---|---|
| Original works | **JMdict** and **KANJIDIC2** |
| Copyright | © Electronic Dictionary Research and Development Group (EDRDG) |
| Licence | **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)** |
| Licence statement | https://www.edrdg.org/edrdg/licence.html |
| JMdict project | https://www.edrdg.org/wiki/index.php/JMdict-EDICT_Dictionary_Project |
| KANJIDIC2 project | https://www.edrdg.org/wiki/index.php/KANJIDIC_Project |

EDRDG's acknowledgement, as they ask applications to display it:

> This application uses the JMdict and/or KANJIDIC2 dictionary files. These files
> are the property of the Electronic Dictionary Research and Development Group and
> are used in conformance with the Group's licence.

Everything in this repository is derived from those files and is distributed under
CC BY-SA 4.0. Changes were made; they are described in
[`NOTICE_EDRDG_DERIVED_DATA.md`](NOTICE_EDRDG_DERIVED_DATA.md).

Note that EDRDG's licence statement adds conditions beyond stock CC BY-SA: keep
derived copies reasonably current with upstream releases, acknowledge the source
in documentation and on-screen, and do not claim copyright over material derived
from their files. EDRDG's copyright in the originals is unaffected by this
repository.

## Contents

| file | rows | contents |
|---|---|---|
| `exports/vocab.csv` | 77 | vocabulary entries: written form, hiragana reading, English gloss, teaching level and order |
| `exports/kanji_readings_meanings.csv` | 40 | per-kanji English meaning, on'yomi, kun'yomi and Jōyō grade, with teaching level and order |
| `checksums.txt` | | SHA-256 for every published file |

Coverage matches the content the app actually publishes, and grows as new levels
are authored. At this release that is levels 1–2.

`onyomi` and `kunyomi` keep KANJIDIC2's conventions: on'yomi in katakana, kun'yomi
in hiragana with `.` marking the okurigana boundary and `-` marking affix position.

## What is deliberately not here

- **Study content** — mnemonics, sound-alike hooks and the pedagogical framing
  around each entry. These are original Linguamigo works, are not derived from
  JMdict or KANJIDIC2, and are not licensed under CC BY-SA.
- **Stroke and component data** — SVG stroke files, radical decompositions and
  component mappings come from **KanjiVG** (© Ulrich Apel, CC BY-SA **3.0**), a
  different work under a different licence version. Published separately at
  [linguamigo-kanji-derived-data](https://github.com/linguamigo/linguamigo-kanji-derived-data).
- **Audio.** Recorded and generated for Linguamigo, not from EDRDG.
- **Application source code.**

## Using this material

You may share and adapt it, including commercially, provided you give appropriate
credit, link to the licence, indicate if changes were made, and distribute any
adaptation under CC BY-SA 4.0 or a compatible licence. EDRDG additionally asks
that you acknowledge them in your own documentation and interface, and that you
keep your copy reasonably current with their releases.

Prefer a tagged release (for example `v2026-08-29`) over the branch tip if you
need a stable reference.
