# Appointment Booking (Vercel)

מערכת זימון פגישות פשוטה: טופס HTML שמזרים נתונים לפונקציה ללא‑שרת ב‑Vercel ושולח מייל טקסט ל‑**Henliber@gmail.com**.

## פריסה מהירה
1. צרו פרויקט חדש ב‑Vercel וחברו ל‑GitHub (או העלו כ‑Import).
2. הגדירו משתנה סביבה **RESEND_API_KEY** עם המפתח שלכם מ‑[Resend](https://resend.com).
3. (אופציונלי) עדכנו את `FROM_EMAIL` ב‑`api/send.js` לכתובת מאומתת ב‑Resend (לבדיקות אפשר `onboarding@resend.dev`).
4. פרסו (Deploy).

## קבצים
- `index.html` – הטופס בצד לקוח (עברית, RTL).
- `api/send.js` – פונקציית Node שמרכיבה טקסט ושולחת מייל דרך Resend.
- `package.json`, `vercel.json` – תלות וניתוב.

## התאמות
- יעד המייל מוגדר כ‑`TO_EMAIL = 'Henliber@gmail.com'`.
- רוצים SMTP של Gmail במקום Resend? אפשר להחליף ל‑`nodemailer` ו‑App Password.
