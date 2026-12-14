# NominaCode – אתר · Website

**NominaCode by RabieMan Labs — Trilingual Name Numerology & Gematria (Hebrew · Arabic · English)**

האתר הציבורי של **NominaCode**, נומרולוגיה של שמות בעברית, בערבית ובאנגלית, מבית [RabieMan Labs](https://rabiemanlabs.com/).
הקוד של האפליקציה נמצא בריפו פרטי. כאן יש רק את מה שחייב להיות ציבורי. האתר מתפרסם ב-GitHub Pages מ-`main`. מ-6.12.2026 האתר נמצא בכתובת **https://nominacode.rabiemanlabs.com/** (קובץ `CNAME`, רשומת CNAME ב-Cloudflare בענן אפור, HTTPS של GitHub). הכתובת הישנה rabieman.github.io/nominacode-site מפנה אליה. המעבר נעשה אחרי ש-1.0.5, שפונה ישירות לכתובת החדשה, אושרה בשתי החנויות; ניסיון קודם ב-4.12 הוחזר כי עד 1.0.3 הדפים המשפטיים נשארו לבנים בתוך האפליקציה אחרי ההפניה.

The public website of NominaCode. The app code lives in a private repo; this repo holds only the public pages.

## דפים · Pages

| דף · Page | שפות · Languages | כתובת · URL |
|---|---|---|
| דף הבית · Landing | עברית · العربية · English (בורר שפות) | https://nominacode.rabiemanlabs.com/ |
| מדיניות פרטיות · Privacy | he · ar · en (`?lang=he\|ar\|en`) | https://nominacode.rabiemanlabs.com/privacy.html |
| תנאי שימוש · Terms | he · ar · en | https://nominacode.rabiemanlabs.com/terms.html |
| הודעות צד שלישי · Notices | he · ar · en | https://nominacode.rabiemanlabs.com/licenses.html (הקישור נמצא בסוף דף התנאים) |

הקישור למדיניות הפרטיות הוא הקישור שמוזן ב-Play Console. האפליקציה פותחת את שלושת הדפים המשפטיים מתוך מסך "אודות", בשפה שנבחרה.

## תוכן · Content

- **קשר:** nominacode@rabiemanlabs.com
- **סרטון:** סרטון נפרד לכל שפה (אפליקציה בין-לאומית, 3.12.2026), "לא רשום" עד החשיפה, מתחת לכותרת של אותה שפה: עברית `0yFGl8q9b0g`, ערבית `Cxk9S9wVPGw`, אנגלית `X-zQc13jZ90`. לכל שפה תמונת שער משלה `img/promo-poster-<lang>.jpg` (התמונה הממוזערת של אותה שפה ביוטיוב, עם תגי שתי החנויות: `nominacode-app/store/promo/youtube-thumbnail-<lang>.jpg`); נטען מ-youtube-nocookie רק בלחיצה, כך שהדף לא פונה ל-YouTube לפני כן (מוזכר גם במדיניות הפרטיות).
- **בורר שפות:** עברית · العربية · English בראש הדף, בסגול של האפליקציה, כמו באתר הבית: שפה אחת בכל פעם, נשמרת עם אותו מפתח `rl_lang` של rabieman.github.io; `?lang=he|ar|en` או `#ar` / `#en` פותחים שפה ישירות, והקישורים המשפטיים בתחתית עוברים באותה שפה.
- **תמונת שיתוף:** `img/og.jpg` (1200×630). היא נוצרת בריפו הפרטי עם `python3 tools/store_graphics.py` (`store/og-he.jpg`). אחרי שמחליפים אותה, מעלים את `?v=` בתגיות ה-OG ומרעננים ב-Facebook Sharing Debugger.
- **הדפים המשפטיים:** זהים לעותקים שבאפליקציה (`www/legal/`). כל שינוי נעשה בשני המקומות, ומעדכנים את תאריך "עודכן לאחרונה".

## סטטוס · Status

**בבדיקה סגורה ב-Google Play** (מנובמבר 2026). האתר ציבורי, ומ-3.12.2026 מוצגים כאן ובכרטיס באתר הבית כפתורי App Store ו-Google Play הרשמיים באפור (לא לחיצים) עם "בקרוב" מתחת לכל אחד. בהשקה הציבורית: כל כפתור נהיה פעיל עם הקישור לחנות (קישור App Store נפרד לכל שפה) (גם בתמונת השיתוף), והסרטון ביוטיוב יהפוך לציבורי. מ-1.12.2026 הדוח המלא (PDF) מופיע בעמוד כתכונה קיימת (בלי "בקרוב"), בשלוש השפות. מ-3.12.2026 (1.0.4) בחירת השם מתוארת כ"השמות הנפוצים בעברית, בערבית ובאנגלית", ומקור הנתונים (הלמ"ס) מצוין רק לשמות בעברית; בדף הרישיונות בערבית בלי שם המקור. החלק הערבי של דף הבית בלי אזכור של עברית (בלי כרטיס הגימטריה והתאריך העברי; "بالعربية والإنجليزية"), 4.12.2026.

## דומיין · Domain

`CNAME` = `nominacode.rabiemanlabs.com`. ב-Cloudflare הרשומה `nominacode` → `rabieman.github.io` נשארת **DNS only** (ענן אפור): ה-proxy של Cloudflare מוסיף כותרות שחוסמות את הדפים המשפטיים בתוך האפליקציה. ב-Settings → Pages מסומן Enforce HTTPS.

## `img/`

`icon.png` (גם האייקון בלשונית הדפדפן בכל הדפים: נחיתה, פרטיות, תנאים, רישיונות) · `rabieman-labs.webp` · `og.jpg` · צילומי מסך עם נתוני דמו – אותם ארבעה בכל שפה: `01-today` · `02-code` · `03-sky` · `04-names`, כל אחד ב-`-he.jpg`, ב-`-ar.jpg` וב-`-en.jpg`. הם נוצרים מאותו סקריפט Playwright מתוך `www/` של האפליקציה, באותו גודל (540×960).

---

© 2026 RabieMan Labs

## היסטוריה

- 14.12.2026 (עם 1.0.6): `licenses.html` לפי מערכת ההפעלה (`?os=ios|android`), Preferences ו-iOS, קישור רישיון Heebo; בחלק האנגלי של דף הבית בלי המשפט על הלמ"ס.
- 14.12.2026: השקה – תגי App Store ו-Google Play פעילים בשלוש השפות (קישור לכל שפה) במקום "בקרוב".

- 7.12.2026: `privacy.html` – נוסף שהאפליקציה בודקת בכל פתיחה אם האתר זמין ואם יש גרסה חדשה בחנות, בלי מידע אישי (he/ar/en); העותק באפליקציה מתעדכן ב-1.0.6.
