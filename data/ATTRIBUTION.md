# Content data and licenses

## Hadith texts

The nine Arabic hadith collections in `hadith/` are adapted from the
[Open-Hadith-Data project](https://github.com/mhashim6/Open-Hadith-Data/tree/1515f6cba21efed20d8916bf55acef1dffa0d2d5).
The source project identifies
[hadith-islamware](https://github.com/ceefour/hadith-islamware) as the source
of its original CSV files. The site uses the source's `mushakkala` CSV records,
which include Arabic vowel marks (tashkeel), matched to the existing records by
hadith number and text. Unicode bidi controls are removed from the bundled
display text; browser RTL styling handles direction. The collections do not
include English translations or grading and contain 62,169 numbered records.

The source project distributes its database under the
[Open Database License 1.0 (ODbL)](https://opendatacommons.org/licenses/odbl/1-0/)
and individual contents under the
[Database Contents License 1.0 (DbCL)](https://opendatacommons.org/licenses/dbcl/1-0/).
See [hadith/LICENSE](./hadith/LICENSE). This adapted database is made available
under the same database terms.

## Supplications and adhkar

The Arabic and English supplications in `duas.js` are adapted from
[Islamic Pro - Azkar API](https://github.com/YousefAsalya/Islamic-Pro-azkar-API/tree/d793023e3b69c91674023f692425950c8ebbb64e),
specifically its Hisn al-Muslim dataset. The source provides 267 entries in
132 categories and declares the project and data MIT-licensed. The website
combines its Arabic and English files; no per-entry references are supplied.
See
[duas/LICENSE](./duas/LICENSE). Its data does not provide an individual
hadith/Qur'an reference for every entry, so the website identifies the source
collection without claiming per-entry verification.

Neither dataset contains 1,000 duas. No entries have been fabricated or
duplicated to reach that number.
