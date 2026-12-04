# ANIMEDEX — Editorial rebuild

אתר סטטי עם 3 קובצי מקור בלבד:
- `index.html` — מבנה האתר וכל העמודים
- `style.css` — העיצוב
- `app.js` — ניווט, AniList API, חיפוש ומועדפים

## פרסום ב-GitHub Pages
העלה את שלושת הקבצים ישירות לשורש המאגר. ב-Settings → Pages בחר Deploy from a branch, branch `main`, folder `/ (root)`.

האתר משתמש בנתיבים יחסיים `./style.css` ו-`./app.js`, כך שהוא מתאים לכתובת Repository Pages כמו `/ANIMEDEX/`.

## API
האתר משתמש ב-AniList GraphQL API בכתובת `https://graphql.anilist.co`. נתוני קריאה ציבוריים אינם דורשים התחברות. השירות חיצוני ועלולות להיות בו הגבלות קצב או תקלות זמניות.

## התאמות
בקובץ `index.html`, החלף את כתובת הקישור של `discordLink` בקישור תקין לפרופיל או לשרת שלך. הוסף קישור לתיק העבודות במקום הטקסט הזמני כאשר יהיה מוכן.
