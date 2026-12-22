# Contributing to Dua Collection

## Adding New Duas

All duas must include:
1. **Arabic text**, from an authenticated source
2. **English translation**, accurate and clear
3. **Source citation**: the surah and verse, the collection of hadith, or a scholarly reference

Format in the DUAS array:
```javascript
{cat:'category', ar:'Arabic text', en:'English translation', src:'Source reference'}
```

## Categories
Use an existing category ID: quran, morning, evening, prayer, daily, sleep, waking, protection, forgiveness, praise, distress, travel, food, sickness, death, weather, fasting, occasions, hajj, faith

## Accuracy Standards
- Quran text must match the Uthmani Mushaf
- Hadith must cite the collection (Bukhari, Muslim, etc.)
- Translations should be clear and faithful to the Arabic meaning

## Submitting
Fork the repository, edit `docs/index.html` on a branch, open the page to check it, then send a pull request.

Questions: Site@hotmail.com
