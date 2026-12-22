<!-- logo -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/about/logo-dark.svg">
    <img src="docs/about/logo.svg" height="84" alt="Dua Collection">
  </picture>
</p>
<!-- /logo -->

# مجموعة الأدعية | Dua Collection

<p align="center">بِسْمِ ٱللَّهِ ٱلرَّحْمَٰنِ ٱلرَّحِيمِ</p>

<p align="center">«وَقَالَ رَبُّكُمُ ادْعُونِي أَسْتَجِبْ لَكُمْ»<br>غافر 40:60</p>

A page of 337 supplications and remembrances from the Quran, the Sunnah and Hisn al-Muslim, with the source under each one: [siteq8.github.io/duaarepo](https://siteq8.github.io/duaarepo/).

![The page, with the supplication of the day and the chapters](docs/about/shot-en.webp)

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

The page is plain HTML, CSS and JavaScript with no build step. It loads one typeface, Amiri, from Google Fonts and asks nothing else of the network.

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
## About

Dua Collection is a page of 337 supplications and remembrances from the Quran, the Sunnah and Hisn al-Muslim, arranged in 19 chapters with the source under each one. It is by [Ali AlEnezi](https://3li.info), a senior security architect in Kuwait. The collection serves whoever remembers one word of a supplication and wants its text and source, since the search needs no vowel marks. Corrections come through a form that asks for the source.

<div dir="rtl">

## عن الأداة

مجموعة الأدعية صفحة فيها 337 دعاء وذكرا من القرآن والسنة وحصن المسلم، مرتبة في 19 بابا ومع كل منها مصدره.

الأداة من إعداد [علي العنزي](https://3li.info)، وهو مهندس وقيادي في أمن المعلومات في الكويت.

تصلح المجموعة لمن يتذكر كلمة من الدعاء ويريد نصه ومصدره، فالبحث فيها لا يحتاج إلى تشكيل، ومن وجد خطأ أرسل الصواب ومصدره في صفحة التصحيح.

</div>
<!-- /about -->

## License

The code is under the [MIT License](LICENSE).
