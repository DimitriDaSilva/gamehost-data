# gamehost-data

Word packs for the offline word check of GameHost, a board game companion app. Data only: no app code.

## Packs

Each pack is a release of this repo, named after its language and month (`fr-2026-12`), with one asset: `<version>.tsv.gz`.

| Pack | Language | Source dump |
| --- | --- | --- |
| [`fr-2026-12`](https://github.com/DimitriDaSilva/gamehost-data/releases/tag/fr-2026-12) | French | frwiktionary-20261201-pages-articles |

A pack is a gzipped, UTF-8, tab-separated file:

- First line: `gamehost-word-pack`, the format number, the pack version.
- Then one line per part-of-speech section of a word: word, part of speech, `1` if it is an inflected form, verb form (`i` infinitive, `p` past participle, `c` conjugated), base word, then one field per sense.
- Inflected forms word their senses alike but for their base word ("Pluriel de chat." is "Pluriel de ~." with base word `chat`). Each wording is a gloss line, `#` then one field per sense with `~` for the base word, written once before the first form that uses it. Such a form has a single sense field, `#<n>`: the n-th gloss line, from 1.

Format 1 (first `fr-2026-12` upload) left out the senses of inflected forms. Format 2 has them.

## Source and license

The packs are built from the [Wiktionnaire](https://fr.wiktionary.org) database dumps (https://dumps.wikimedia.org/frwiktionary/), by the Wiktionnaire contributors.

They are **modified**: only the French entries, only word classes (no proper nouns, abbreviations, symbols or affixes), only words made of letters, and senses converted from wikitext to plain text, without examples or notes.

Like their source, the packs are licensed under [Creative Commons Attribution-ShareAlike 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0): see [LICENSE](LICENSE). You may share and adapt them, giving credit to Wiktionnaire and sharing your changes under the same license.
