<!-- הקובץ מנוהל ב-release\public-repo בפרויקט ומסונכרן לכאן בכל פרסום גרסה: עריכה ישירה ב-GitHub תידרס -->
<div dir="rtl" align="center">

<img src="assets/logo.webp" alt="Yfilter" width="112">

# Yfilter

**סינון תמונות חכם, מקומי ופרטי, לכל דפדפני Chromium ב-Windows**

[![הגרסה האחרונה](https://img.shields.io/github/v/release/yosef-chai/yfilter?label=%D7%92%D7%A8%D7%A1%D7%94&color=1d4fae)](https://github.com/yosef-chai/yfilter/releases/latest)
[![הורדות](https://img.shields.io/github/downloads/yosef-chai/yfilter/total?label=%D7%94%D7%95%D7%A8%D7%93%D7%95%D7%AA&color=2E63C9)](https://github.com/yosef-chai/yfilter/releases)
[![Windows 10 | 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4)](#דרישות)
[![רישיון: שימוש פרטי](https://img.shields.io/badge/%D7%A8%D7%99%D7%A9%D7%99%D7%95%D7%9F-%D7%A9%D7%99%D7%9E%D7%95%D7%A9%20%D7%A4%D7%A8%D7%98%D7%99-555)](#רישיון)

### [⬇ הורדה ל-Windows](https://github.com/yosef-chai/yfilter/releases/latest/download/Yfilter-Setup.exe)

[האתר](https://yfilter.pages.dev) · [כל הגרסאות](https://github.com/yosef-chai/yfilter/releases) · [מה חדש](CHANGELOG.md) · [שאלות נפוצות](https://yfilter.pages.dev/#faq)

</div>

<div dir="rtl">

Yfilter מטשטש תמונות לא הולמות בזמן אמת, בכל טאב ובכל דפדפן מבוסס Chromium שמותקן במחשב. הזיהוי רץ על המחשב עצמו, ושום תמונה לא נשלחת לרשת. ההגדרות, ההשהיה וההסרה נעולות בסיסמת מנהל.

## יכולות

- **מטושטש כברירת מחדל.** כל תמונה מוסתרת כבר בטעינת הדף ונחשפת רק אחרי שהמנוע אישר אותה. אם המנוע נעצר, הכול נשאר מטושטש.
- **זיהוי מקומי.** מודל זיהוי שרץ על כרטיס המסך (DirectML), בלי ענן, בלי חשבון ובלי שרת.
- **שלוש רמות סינון.** מהצנועה ביותר, שבה תמונה שנחסמה מוסתרת כולה, ועד סינון של תוכן מפורש בלבד.
- **כל הדפדפנים.** Chrome, Edge, Brave ושאר דפדפני Chromium, בכל טאב ובכל פריים. טשטוש סרטונים לפי בחירה.
- **נעול בסיסמה.** שינוי הגדרות, השהיה זמנית, מצב מוסתר והסרה דורשים את סיסמת המנהל.
- **עברית ואנגלית** בכל הממשק.

## צילומי מסך

<p align="center">
  <img src="assets/setup-welcome.webp" alt="מסך הפתיחה של ההתקנה" width="31%">
  <img src="assets/setup-auth.webp" alt="בחירת סיסמת מנהל" width="31%">
  <img src="assets/setup-finish.webp" alt="סיום ההתקנה" width="31%">
</p>

## דרישות

| | |
|---|---|
| מערכת הפעלה | Windows 10 או Windows 11, ‏64 סיביות |
| דפדפן | כל דפדפן Chromium בגרסה 109 ומעלה |
| כרטיס מסך | תומך DirectX 12, לזיהוי מהיר (בלעדיו הזיהוי רץ על המעבד) |
| הרשאות | חשבון מנהל, להתקנה בלבד |

כל מה שהתוכנה צריכה כלול במתקין, כולל סביבת ההרצה של ‎.NET, כך שאין מה להוריד בנפרד.

## התקנה

1. מורידים את [`Yfilter-Setup.exe`](https://github.com/yosef-chai/yfilter/releases/latest/download/Yfilter-Setup.exe) מהגרסה האחרונה.
2. מפעילים אותו ומאשרים את הבקשה להרשאות מנהל.
3. באשף בוחרים סיסמת מנהל ורמת סינון. התוסף מתווסף לכל הדפדפנים שבמחשב.

> [!IMPORTANT]
> המתקין עדיין לא חתום דיגיטלית, ולכן Windows SmartScreen עלול להציג את ההודעה "Windows הגן על המחשב שלך". לוחצים על **מידע נוסף** ואז על **הפעל בכל זאת**. כדאי להוריד רק מהעמוד הזה או מהאתר הרשמי.

**הסרה:** הגדרות ← אפליקציות ← Yfilter ← הסרה. ההסרה מבקשת את סיסמת המנהל.

## אימות ההורדה

לכל גרסה מצורף קובץ `SHA256SUMS.txt`. כדי לוודא שהקובץ שירד זהה למקור, מריצים ב-PowerShell ומשווים לערך שבקובץ או בהערות הגרסה:

```powershell
(Get-FileHash .\Yfilter-Setup.exe -Algorithm SHA256).Hash
```

## פרטיות

התמונות נבדקות במחשב בלבד ואף פעם לא נשלחות לרשת. אין חשבון, אין מעקב ואין פרסומות. יומן הפעולות לא כולל כתובות אתרים או תמונות.

## חשוב לדעת

> [!WARNING]
> - **Yfilter לא מחליף שירות סינון תכנים מקצועי בתשלום.** זה כלי עזר שמשלים סינון, לא תחליף לו.
> - **התוכנה אינה בפיקוח רבנים.** היא לא נבדקה ולא אושרה על ידי רב, בית דין או גוף כשרות. מי שצריך סינון בפיקוח רבני, כדאי שישתמש בשירות מוסמך.
> - **אין חסימה מושלמת.** הזיהוי עלול לפספס, ומנהל מערכת של Windows תמיד יכול להסיר את התוכנה. מומלץ שהמשתמש המסונן יעבוד בחשבון Windows רגיל.

## רישיון

© 2026 Yfilter. כל הזכויות שמורות.

התוכנה ניתנת בחינם לשימוש פרטי בלבד. אין לשנות, להעתיק, להפיץ, לבצע הנדסה הפוכה או להשתמש בה לצורך מסחרי בלי אישור בכתב. התוכנה מסופקת כמו שהיא (AS IS), בלי אחריות מכל סוג.

</div>

---

<details>
<summary><b>English</b></summary>

**Yfilter** is a free, on-device image filter for every Chromium-based browser on Windows 10/11. Images are blurred by default and revealed only after a local detection model (GPU-accelerated via DirectML) approves them. No image ever leaves the computer. Settings, pausing and uninstalling are protected by an admin password.

- **Download:** [Yfilter-Setup.exe](https://github.com/yosef-chai/yfilter/releases/latest/download/Yfilter-Setup.exe) · [All releases](https://github.com/yosef-chai/yfilter/releases) · [Changelog](CHANGELOG.md) · [Website](https://yfilter.pages.dev)
- **Requirements:** Windows 10 or 11 (64-bit), a Chromium browser version 109 or later. A DirectX 12 GPU is recommended.
- **SmartScreen:** the installer is not code-signed yet. Choose *More info* → *Run anyway*.
- **Not a replacement** for a professional paid content-filtering service, and not under rabbinical supervision.
- **License:** proprietary freeware for personal use only. All rights reserved.

</details>
