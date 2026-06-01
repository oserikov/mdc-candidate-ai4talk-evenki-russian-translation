# Evenki Translation Data

## Source and collection
The source dataset is AI4TALK, the AI Journey 2022 track prepared by AIRI for processing speech and text in languages spoken in Russia. This reorganized folder was derived from the labeled training split only.

## Attribution and license
- Original dataset: AI4TALK, released by the Artificial Intelligence Research Institute (AIRI).
- Original URL: https://github.com/AIRI-Institute/AI4TALK
- License: Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0).
- License URL: https://creativecommons.org/licenses/by-sa/4.0/
- This folder is an adapted/reorganized subset of the original AI4TALK training data. The changes are task/language filtering and CSV splitting. No audio was copied because the AI4TALK translation task is text-based.

- Original source folder: `training_data/`
- Language code: `evn`
- Language: Evenki
- Row filter used for this folder: `lang == "evn"`
- Rows included: 1523
- Unique source texts: 1380

## Contents
- `translation.csv`: filtered text-to-Russian translation pairs.

## CSV columns
- `id`: original row identifier from `training_data/translation.csv`.
- `lang`: source language code.
- `source`: source-language text to translate.
- `translation`: Russian translation.

## Audio note
No audio files are copied here because the AI4TALK translation task is text-based. The `source` column contains text, not an audio filename.
