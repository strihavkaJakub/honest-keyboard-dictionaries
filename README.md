# Honest Keyboard dictionaries

Word dictionaries for an iOS keyboard, one file per language, built from
OpenSubtitles 2018 data; the Czech one also from Wiktionary, Wikipedia and
GeoNames. Honest Keyboard, the app they are made for, downloads them from this
repository's releases when its user asks for a language; they are published
here so that anyone can get the same files under the same licence as the data
they come from.

| Code | Language | File |
|---|---|---|
| `cs` | Czech | `cs.kbdict` |
| `de` | German | `de.kbdict` |
| `en` | English | `en.kbdict` |
| `es` | Spanish | `es.kbdict` |
| `fr` | French | `fr.kbdict` |
| `it` | Italian | `it.kbdict` |
| `pl` | Polish | `pl.kbdict` |
| `pt` | Portuguese | `pt.kbdict` |
| `sk` | Slovak | `sk.kbdict` |

The files are in the [releases](../../releases). Each release also has a
`manifest.json` listing every file with its size in bytes, its SHA-256 and its
format version.

## Downloading

No account or API key is needed.

- The newest manifest: `https://github.com/strihavkaJakub/honest-keyboard-dictionaries/releases/latest/download/manifest.json`
- A file of that release: `https://github.com/strihavkaJakub/honest-keyboard-dictionaries/releases/download/<release>/<file>`,
  where `<release>` is the manifest's `release` field.

A release is never changed after it is published; a rebuild comes out as a new
release. Reading the manifest first and then fetching the files of the release
it names means a new release cannot mix with an older one half way through a
download. Check the size and SHA-256 before using a file.

```json
{
  "schema": 1,
  "release": "2026-12-19",
  "dictionaries": [
    {"code": "de", "name": "German", "file": "de.kbdict", "bytes": 13543860,
     "sha256": "2eb6…", "format": 1}
  ]
}
```

## The file format

A `.kbdict` file is meant to be memory-mapped and read in place, so nothing is
parsed when a keyboard opens it. All integers are little-endian. A 64-byte
header (80 bytes in format 2) starts with the bytes `KBD1` and the format
version (32-bit, the manifest's `format`), followed by the counts and offsets of the
sections. Then come a trie over the words with their accents and capitals
folded away (12 bytes a node, children contiguous and sorted), the word
entries in trie order (string offset, frequency score 0 to 255, flags), the
words themselves as length-prefixed UTF-8, a table of which word tends to follow
which (at most 24 followers a word, each with a score), and a list of the most
frequent words. A word keeps a capital letter when the source text writes it
with one at least 85% of the time inside a sentence.

Format 2 (Czech and English since 22 December 2026) adds a table at the end:
which word tends to follow which two words, for triples seen at least 10 times,
at most 8 followers for each pair of words.

## Sources

All languages:

- Word counts: [hermitdave/FrequencyWords](https://github.com/hermitdave/FrequencyWords),
  `content/2018/<lang>/<lang>_full.txt`, made from the OpenSubtitles 2018 corpus.
- Word pairs and capitals: counted from the first 100 MB of each language's
  text in [OPUS OpenSubtitles v2018](https://opus.nlpl.eu/OpenSubtitles-v2018.php).
- The subtitles themselves come from [opensubtitles.org](https://www.opensubtitles.org/).
  OPUS asks that it is linked, and that P. Lison and J. Tiedemann,
  *OpenSubtitles2016: Extracting Large Parallel Corpora from Movie and TV
  Subtitles* (LREC 2016) is cited.

Czech also uses:

- Entries and their case and verb forms from the
  [Czech Wiktionary](https://cs.wiktionary.org/) (CC BY-SA 4.0), dump of
  1 December 2026.
- Words from articles of the [Czech Wikipedia](https://cs.wikipedia.org/)
  (CC BY-SA 4.0), the first 300 MB of the dump of 1 December 2026.
- Names of Czech towns, villages, mountains, rivers and regions from
  [GeoNames](https://www.geonames.org/) (CC BY 4.0).

What was changed: the word counts were filtered (words seen only a few times
dropped, at most 360,000 words a language kept from the subtitles, and spellings that look like
the same word typed without its accents or apostrophe removed), a few
corrections were added for Czech and English
(for example English contractions put back together), word pairs and capitals
were counted from the text, and the result was turned into the binary format
above. For Czech, words too rare in the subtitles were added when a spell
checker, Wiktionary or Wikipedia vouches for them; only single words were taken,
no text, ranked by how many articles use them. Place names were reduced to
single words and given their common case forms, and a short list of exercise
and cooking words was written by hand. Apart from Czech and English, no speaker of the language has checked
the result.

## Licence

The source data (except the GeoNames names, which are CC BY 4.0) is licensed under
[Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/)
(CC BY-SA 4.0), and so are these dictionaries, which are derived from it. The
full text is in [LICENSE](LICENSE).

In short, you may copy, share and adapt them for any purpose, also
commercially, as long as you:

- **credit** the sources above and link the licence,
- **say what you changed**, and
- **share what you make from them under the same licence** (CC BY-SA 4.0 or a
  compatible one).

## Privacy policy

The app's privacy policy is in [`docs/privacy/index.html`](docs/privacy/index.html)
and is published at <https://strihavkajakub.github.io/honest-keyboard-dictionaries/privacy/>.
The CC BY-SA licence above covers the dictionary files, not this page.
