# quran-tafsir-data

Downloadable tafsir packs for the Quran app (`com.mahmoudsaad.quran`).

Each release asset `<key>.db.zip` holds one SQLite file with a single table:

```sql
CREATE TABLE tafsir (sura INTEGER, aya INTEGER, text TEXT, PRIMARY KEY (sura, aya));
```

`manifest.json` (in the latest release) lists every pack with its category, size and download URL.

## Source

The tafsir texts come from the [Quranic Universal Library (QUL) by Tarteel](https://qul.tarteel.ai),
fetched through [spa5k/tafsir_api](https://github.com/spa5k/tafsir_api) (v1.2.3).
All credit for the texts goes to their authors and to QUL. The packs are built with
`tools/tafsir_pack/build.py` from the app repository.
