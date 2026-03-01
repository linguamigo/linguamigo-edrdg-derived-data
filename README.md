# Linguamigo EDRDG-derived Data

This repository publishes **EDRDG-derived metadata/data exports** used by the Linguamigo app (for example, vocabulary readings and meanings derived from JMdict/KANJIDIC2-based processing).

## Attribution (EDRDG / JMdict / KANJIDIC2)

This application uses data derived from the **JMdict** and/or **KANJIDIC2** dictionary files. These files are the property of the **Electronic Dictionary Research and Development Group (EDRDG)** and are used in conformance with the Group’s licence.

- EDRDG licence page: https://www.edrdg.org/edrdg/licence.html
- JMdict project: https://www.edrdg.org/wiki/index.php/JMdict-EDICT_Dictionary_Project
- KANJIDIC2 project: https://www.edrdg.org/wiki/index.php/KANJIDIC_Project

## License

JMdict/KANJIDIC2 are distributed by EDRDG under **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)** (see EDRDG licence page for details and conditions).

## Changes Made

The original dictionary data has been transformed into application-specific fields, including (for example):

- normalized readings
- gloss/meaning fields used in app records
- derived vocab metadata used for lessons/reviews

## Repository Contents

- `exports/edrdg_derived_vocab_metadata.json`  
  EDRDG-derived vocab-related export (meanings/readings and minimal identifiers)

- `exports/checksums.txt`  
  Checksums for exported files

- `NOTICE_EDRDG_DERIVED_DATA.md`  
  Attribution and licensing notice for redistributed derived data

## Scope

This repository is intended to publish EDRDG-derived data exports and related notices. It does not necessarily include all application code, mnemonics, curriculum sequencing, or unrelated app-specific original content.
