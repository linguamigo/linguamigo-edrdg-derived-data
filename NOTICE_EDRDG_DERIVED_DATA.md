# Attribution and modification notice

## Original works

**JMdict** — Japanese–English dictionary file
**KANJIDIC2** — Kanji information in XML format

Copyright © Electronic Dictionary Research and Development Group (EDRDG)
Licence statement: https://www.edrdg.org/edrdg/licence.html

Licensed under the **Creative Commons Attribution-ShareAlike 4.0 International**
licence (CC BY-SA 4.0).

- Deed: https://creativecommons.org/licenses/by-sa/4.0/
- Legal code: https://creativecommons.org/licenses/by-sa/4.0/legalcode
- Full text: [`LICENSES/`](LICENSES/)

## Acknowledgement

The wording EDRDG asks applications to display, reproduced here and shown on the
Linguamigo licence screen:

> This application uses the JMdict and/or KANJIDIC2 dictionary files. These files
> are the property of the Electronic Dictionary Research and Development Group and
> are used in conformance with the Group's licence.

EDRDG's copyright in JMdict and KANJIDIC2 is unaffected by this repository, and
no copyright is claimed over material derived from their files.

## Changes made

**`exports/vocab.csv`.** Vocabulary entries drawn from JMdict. For each entry the
written form and hiragana reading are taken from JMdict. The English gloss has in
most cases been **shortened and rewritten** for a beginner audience: JMdict lists
every sense, separated by `;` within a sense and `||` between senses, whereas
these glosses give the single sense the entry is taught for, in plain wording
(JMdict's 一つ reads "one; only one; unique"; this file reads "one (thing)").
The glosses are published here as derived work rather than asserted as
independent, because JMdict is where they started.

Selection of entries, their assignment to teaching levels, and their order within
a level are Linguamigo's editorial work, included so the rest of the file is
interpretable.

**`exports/kanji_readings_meanings.csv`.** Per-kanji data drawn from KANJIDIC2 and
reproduced substantially unchanged: the English meaning string, the on'yomi and
kun'yomi lists in KANJIDIC2's own notation (katakana on'yomi; hiragana kun'yomi
with `.` before okurigana and `-` marking affix position), and the Jōyō grade.
Records were restructured from KANJIDIC2's XML into flat CSV rows, and the field
set was reduced to the four fields the app uses.

Teaching level and order are Linguamigo's editorial work.

## Not derived from EDRDG, and not covered by this notice

- Mnemonics, sound-alike hooks and pedagogical framing — original Linguamigo
  works, all rights reserved.
- Stroke data, radical decompositions and component mappings — from **KanjiVG**,
  © Ulrich Apel, licensed CC BY-SA 3.0. Published separately at
  https://github.com/linguamigo/linguamigo-kanji-derived-data
- Audio recordings — produced for Linguamigo.
- Linguamigo application source code.

## Availability

This repository is the public source for the EDRDG-derived data distributed with
Linguamigo. It is linked from the app's licence screen.
