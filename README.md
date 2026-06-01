Note: upon uploading on the MDC, this will not be a GitHub repository; it will be a tar.gz file.

# AI4TALK Evenki-Russian Translation

## About the dataset
This is an adapted and reorganized Evenki-to-Russian translation subset of AIRI's AI4TALK dataset. It is intended for machine translation: each row contains Evenki source text and a Russian translation. This task is text-based and does not include audio files. The original AI4TALK language code and recommended MDC source locale are both `evn`.

## Data schema
The main data file is `translation.csv`.

- `id`: original AI4TALK row identifier.
- `lang`: original AI4TALK source-language code.
- `source`: Evenki source text.
- `translation`: Russian translation.

## Purpose of sharing
Making unique datasets visible.

## Attribution and license
Original dataset: AI4TALK by the Artificial Intelligence Research Institute (AIRI).

Original URL: https://github.com/AIRI-Institute/AI4TALK

License: Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0), https://creativecommons.org/licenses/by-sa/4.0/

This repository is an adapted/reorganized subset prepared for inspection before MDC upload.
