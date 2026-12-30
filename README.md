# vocaverse-assets

Data for the Vocaverse app.

## Sentence banks

`sentences/sentences_{japanese,korean,chinese}.json` holds practice sentences grouped by estimated test level (JLPT N5 to N1, TOPIK 1 to 6, HSK 1 to 9). Levels are estimates, not official test material.

## Sources

- Some Japanese sentences and their English translations: Tanaka Corpus, now maintained by Tatoeba, via [odashi/small_parallel_enja](https://github.com/odashi/small_parallel_enja). Licensed CC BY. Tiles, readings and Indonesian translations were added.
- Some Chinese sentences and their English translations: [Tatoeba](https://tatoeba.org), via the npm package `tatoeba-sentence-pairs-in-mandarin-chinese-english`. Licensed CC BY. Tiles, readings and Indonesian translations were added.
- HSK word levels: npm package `hsk3.1-syllabus` (MIT).
- JLPT word levels: [open-anki-jlpt-decks](https://github.com/jamsinclair/open-anki-jlpt-decks) (MIT), based on the unofficial lists from tanos.co.uk.
- All other sentences were written for Vocaverse with AI assistance.
