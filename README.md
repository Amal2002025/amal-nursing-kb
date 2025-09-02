# Amal Nursing KB (MkDocs Material)

> מאגר ידע ציבורי לבוט הסיעוד של עמל ומעבר – מוכן לפריסה על GitHub Pages.

## איך משתמשים
1. צרו ריפו ציבורי בשם `amal-nursing-kb`.
2. העלו את הקבצים או פרסו אותם מ-zip.
3. עדכנו ב-`mkdocs.yml` את `site_url` עם המשתמש/ארגון שלכם.
4. ב-Settings → Pages בחרו Source: **GitHub Actions**.
5. בצעו push ל-main. ה-Action יפרוס ל-`gh-pages`. הכתובת תופיע ב-Settings → Pages.

## עריכה מהירה
- התוכן נמצא בתיקיית `docs/` כקבצי Markdown (עברית + RTL).
- ניתן להוסיף קובץ חדש ולהוסיף אותו לניווט תחת `nav` ב-`mkdocs.yml`.

## בנייה מקומית (אופציונלי)
```bash
pip install mkdocs mkdocs-material
mkdocs serve
```