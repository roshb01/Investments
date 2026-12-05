# מעקב השקעות — אתר אישי עם סנכרון

אתר סטטי שרץ חינם על GitHub Pages. הקוד נמצא בריפו הזה (ציבורי, בלי שום נתון אישי).
הנתונים שלך נשמרים בקובץ `data.json` בריפו **פרטי** נפרד, וכל מכשיר (מחשב, טלפון, אייפד) מתחבר אליו עם טוקן.

## התקנה חד-פעמית (כ-10 דקות)

### 1. ריפו לאתר (ציבורי)
1. ב-GitHub: **New repository** ← שם, למשל `investments` ← Public ← Create.
2. **Add file → Upload files** ← גרור את כל התוכן של התיקייה הזו (כולל התיקיות `icons` ו-`.github`) ← Commit.
   > אם התיקייה `.github` לא עולה בגרירה (היא מוסתרת ב-Mac), צור ידנית: **Add file → Create new file**, שם: `.github/workflows/rates.yml`, והדבק את התוכן.
3. **Settings → Pages** ← Source: *Deploy from a branch* ← Branch: `main` / `(root)` ← Save.
   אחרי דקה-שתיים האתר זמין בכתובת `https://<שם-המשתמש>.github.io/investments/`.
4. **Settings → Actions → General** ← Workflow permissions: **Read and write permissions** ← Save.
5. **Actions** ← "עדכון שערי מטבע" ← **Run workflow** (בדיקה שהשערים מתעדכנים). מעכשיו הוא ירוץ לבד בכל יום עסקים ב-16:40.

### 2. ריפו לנתונים (פרטי)
1. **New repository** ← שם: `portfolio-data` ← **Private** ← Create (ריק, בלי README).

### 3. טוקן
1. **Settings (של החשבון) → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Repository access: **Only select repositories** ← `portfolio-data` בלבד.
3. Permissions → Repository permissions → **Contents: Read and write**.
4. Expiration: לבחירתך (שנה, למשל). Generate ← העתק את הטוקן.

### 4. חיבור ראשון (במחשב)
1. פתח את האתר ← נפתח חלון "חיבור וסנכרון".
2. מלא שם משתמש GitHub, `portfolio-data`, והטוקן ← **התחבר**.
3. בחר **ייבוא מקובץ data.json** ובחר את הקובץ `data.json` שקיבלת (הנתונים מהאקסל). הוא נשמר לריפו הפרטי.

### 5. טלפון ואייפד
1. פתח את כתובת האתר ב-Safari ← התחבר עם אותם שלושה פרטים.
2. כפתור השיתוף ← **הוסף למסך הבית** — נפתח כמו אפליקציה, במסך מלא.
   (באנדרואיד/Chrome: תפריט ← "התקן אפליקציה".)

## איך זה עובד
- **סנכרון:** כל שינוי נשמר תוך שנייה-שתיים לריפו הפרטי (כל שמירה = commit, כך שיש גם היסטוריית גרסאות מלאה). מכשיר אחר מושך את העדכון כשחוזרים אליו, וכל דקה כשהוא פתוח.
- **שערי מטבע:** GitHub Action מושך מ-API הרשמי של בנק ישראל את השערים היציגים לקובץ `rates.json`. אפשר לתקן ידנית מתוך האתר (לחיצה על השער למעלה).
- **בלי חיבור לרשת:** האתר נפתח מהמטמון ומציג את הנתונים האחרונים; שינויים נשמרים כשהחיבור חוזר.
- **גיבוי:** ⚙︎ ← "גיבוי JSON" מוריד עותק מלא; "שחזור מגיבוי" מחזיר אותו.

## אבטחה
- הטוקן נשמר רק בדפדפן של כל מכשיר, ויש לו גישה לריפו `portfolio-data` בלבד.
- אם מכשיר אבד: מחק את הטוקן ב-GitHub וצור חדש.
- הריפו של האתר ציבורי אבל לא מכיל שום נתון. הקובץ `data.json` לא עולה אליו לעולם.
