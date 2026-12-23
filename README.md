# <img src="docs/about/mark.svg" width="36" height="36" alt="" align="center"> Dua Collection

<!-- film -->
![Ten seconds of the Dua Collection: a reader types the word fed, finds two supplications said after food with their translation and their source, and copies the first](docs/about/flow-en.gif)

Supplications from the Quran and Sunnah, each with its source.

**[Open it](https://siteq8.github.io/duaarepo/)** | [How it works](https://siteq8.github.io/duaarepo/about/en/) | [بالعربية](#بالعربية)
<!-- /film -->

<p align="center">بِسْمِ ٱللَّهِ ٱلرَّحْمَٰنِ ٱلرَّحِيمِ</p>

<p align="center">«وَقَالَ رَبُّكُمُ ادْعُونِي أَسْتَجِبْ لَكُمْ»<br>غافر 40:60</p>

A page of 337 supplications and remembrances from the Quran, the Sunnah and Hisn al-Muslim, with the source under each one.

## What it does

- Shows the supplications in 19 chapters, from prayer, sleep and travel to sickness and Hajj
- Finds one from a single remembered word, typed with or without vowel marks, in Arabic or English, or from the name of its source
- Shows one supplication a day, taken from the whole collection
- Saves the ones you choose in your own browser, and copies or shares any of them with its source
- Reads in Arabic or English, by day or by night, on a phone or a desk

58 of the entries carry an English translation. The 279 taken from Hisn al-Muslim are in Arabic, with the occasion each is said on and the note the book gives it.

## Sources

| Source | What is taken from it |
|--------|-----------------------|
| القرآن الكريم | Supplications in the Quran, with the surah and the verse |
| صحيح البخاري وصحيح مسلم | Hadith |
| سنن أبي داود والترمذي والنسائي وابن ماجه | Hadith |
| حصن المسلم | Remembrances from the Quran and the Sunnah, by Sa'id bin Ali bin Wahf al-Qahtani |

The text of Hisn al-Muslim comes from the dataset [rn0x/hisn_almuslim_json](https://github.com/rn0x/hisn_almuslim_json).

## Run it

The page is plain HTML, CSS and JavaScript with no build step. Its typefaces are in `docs/about/fonts`, so it asks nothing of the network.

```bash
git clone https://github.com/SiteQ8/duaarepo.git
cd duaarepo
python3 -m http.server 8000 --directory docs
```

Then open `http://localhost:8000`.

```
docs/index.html   the page, with the 58 translated supplications in DUAS
docs/hisn.js      the 279 entries of Hisn al-Muslim
docs/about/       the About page
```

## Corrections and additions

A mistake in a text, a translation or a source comes before anything else: use the [correction form](https://github.com/SiteQ8/duaarepo/issues/new?template=dua-correction.md) and name the source you checked it against. To add a supplication, see [CONTRIBUTING.md](CONTRIBUTING.md). Each one needs its Arabic text, its source and, if possible, a translation.

<!-- about -->
The Dua Collection is the work of [Ali AlEnezi](https://3li.info), a senior security architect in Kuwait. [My other tools](https://github.3li.info/)

<div dir="rtl">

## بالعربية

<!-- film-ar -->
![عشر ثوان من مجموعة الأدعية: يكتب القارئ كلمة المطر بلا تشكيل فيظهر الدعاء إذا نزل المطر والذكر بعد نزوله ومع كل منهما مصدره، ثم ينسخ أولهما](docs/about/flow.gif)

أدعية من القرآن والسنة ومع كل دعاء مصدره.

**[افتحها](https://siteq8.github.io/duaarepo/)** | [شرحها](https://siteq8.github.io/duaarepo/about/)
<!-- /film-ar -->

في المجموعة 337 دعاء وذكرا من القرآن والسنة وحصن المسلم في 19 بابا، ومع كل منها مصدره، فإذا تذكرت كلمة من دعاء أو المناسبة التي يقال فيها فاكتبها بلا تشكيل لتجد نصه كاملا، ومن وجد خطأ في نص أو مصدر فليرسل الصواب والكتاب الذي راجعه فيه من [صفحة التصحيح](https://github.com/SiteQ8/duaarepo/issues/new?template=dua-correction.md).

المجموعة من عمل [علي العنزي](https://3li.info)، وهو مهندس وقيادي في أمن المعلومات في الكويت، و[هذه بقية أدواتي](https://github.3li.info/ar/).

</div>
<!-- /about -->

## License

The code is under the [MIT License](LICENSE).
