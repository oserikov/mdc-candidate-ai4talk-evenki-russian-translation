# MDC Technical Datasheet: AI4TALK Evenki-Russian Translation

## Overview
An Evenki-to-Russian machine translation subset of AIRI AI4TALK. It contains source-language text and Russian translations in CSV format.

## Source and provenance
- Original dataset: AI4TALK.
- Creator/licensor: Artificial Intelligence Research Institute (AIRI).
- Original URL: https://github.com/AIRI-Institute/AI4TALK.
- Original release license: Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0).
- This package is a language/task-filtered subset of the labeled AI4TALK training data.

## Task
- MDC task: MT.
- Source language: Evenki.
- Target language: Russian.
- MDC locale value to use: `evn, ru`.
- Original AI4TALK language code: `evn`.

## Contents
- Rows: 1523.
- Format: CSV.
- Columns: id, lang, source, translation.

## CSV schema
- `id`: original AI4TALK row identifier.
- `lang`: original AI4TALK source-language code.
- `source`: source-language text.
- `translation`: Russian translation.

## Audio
No audio is included. The AI4TALK translation task is text-based; the `source` column contains source-language text, not an audio filename.

## Intended use
Research and development for low-resource language technology.

## Known limitations
- This subset is text-to-Russian translation data and does not provide speech audio.
- The upstream AI4TALK Markdown documentation does not provide per-language source-corpus citations, consent details, speaker demographics, or recording-location metadata.
- This package is not a claim of new dataset authorship; it is an adapted redistribution under CC BY-SA 4.0.

## License and attribution
Redistribution and adaptation must comply with CC BY-SA 4.0. Attribute AI4TALK and AIRI, link the original repository, link the license, and mark this package as an adapted/reorganized subset.
