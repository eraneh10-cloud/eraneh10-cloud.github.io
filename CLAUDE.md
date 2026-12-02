# CLAUDE.md — בלוג Illuminism | אילומיניזם

*קובץ זיכרון לקלוד קוד. נקרא בתחילת כל שיחה. מתעדכן אחרי כל שינוי משמעותי בתשתית.*

---

## ⚠️ צעד אפס — לאמת באיזו תיקייה אתה עובד
הריפו האמיתי של Hugo חייב להיות בתיקייה שבה אתה עובד. לפי התיעוד הקיים הוא היה ב-`C:\dev\illuminist-blog`, אבל הוקצתה גם `C:\dev\blog`.
**לפני כל פעולה:** ודא שאתה בתיקייה שמכילה `hugo.yaml` + `content/` + `layouts/` + `.git`. אם התיקייה ריקה מאלה — אתה בתיקייה הלא נכונה. עצור ושאל את ערן לאן הריפו, או שכפל אותו לכאן:
```
git clone https://github.com/eraneh10-cloud/eraneh10-cloud.github.io.git .
```
אל תתחיל ליצור קבצים בתיקייה ריקה.

---

## מה זה
- **אתר:** https://eraneh10-cloud.github.io/
- **שם:** Illuminism | אילומיניזם — ערן אבן־חיים | פילוסופיה · מתמטיקה ומדע · תודעה
- **תוכן:** פילוסופיה רציונלית-אידיאליסטית בעברית; "מתמטיקה אונטולוגית". הבלוג הוא שכבת העומק הכתובה במערכת רב-פלטפורמית (יוטיוב = עוגן, אינסטגרם = גילוי, פייסבוק/בלוג = עומק).

## תשתית טכנית
- **פלטפורמה:** Hugo + תבנית **PaperMod**.
- **אירוח:** GitHub Pages. דיפלוי אוטומטי דרך GitHub Actions עם כל `git push` (~2 דק׳).
- **ריפו:** https://github.com/eraneh10-cloud/eraneh10-cloud.github.io
- **כיוון:** RTL תמיד.

## מערכת העיצוב — נעולה, לא לשנות בלי אישור ערן
- **ברירת מחדל:** Dark mode (אינדיגו כהה). מתג auto לפי העדפת המשתמש.
- **פלטה:**
  - רקע כהה: `#241A3A`
  - טקסט: `#EDE6D6`
  - הדגשות/קישורים: `#D4AF37` (זהב)
  - רקע בהיר: `#F5F2EC`
- **טיפוגרפיה:** Frank Ruhl Libre (כותרות), Heebo (גוף). נטענים מ-Google Fonts.
- **אסתטיקה:** שטוח, מינימלי, שוליים נדיבים, היררכיה טיפוגרפית חזקה, הרבה שטח ריק.
- **תנועה:** מאופקת — fade + עלייה קלה, easing רך. בלי קפיצות.
- **אסור:** מיסטיקה/ניו־אייג', עין, פירמידה, זוהר-יתר, גרדיאנטים צעקניים. הקור הגאומטרי הוא המותג.

## איפה דברים נמצאים (override paths)
- `hugo.yaml` — הגדרות ראשיות
- `assets/css/extended/custom.css` — צבעים ופונטים (override של PaperMod)
- `layouts/baseof.html` — תמיכת RTL
- `layouts/_partials/header.html` — לוגו + כיתוב
- `layouts/_partials/extend_head.html` — Google Fonts
- `layouts/_partials/templates/opengraph.html`, `layouts/rss.xml`
- *הערה:* תיקיית `_partials` (עם קו תחתון) היא קונבנציית Hugo החדשה. ודא מול גרסת Hugo בפועל לפני override.

## נוהל עבודה
1. עריכות עיצוב/תבנית → לערוך את הקבצים ב-`assets/css/extended/` וב-`layouts/`.
2. תמיד לבדוק מקומית לפני push: `hugo server -D` → http://localhost:1313
3. רק כשערן מאשר שזה תקין: `git add . && git commit -m "..." && git push`
4. אחרי push — לעדכן את "יומן העדכונים" בתחתית הקובץ הזה.

### פוסט חדש
```
hugo new posts/NNN-slug.md
```
Front matter סטנדרטי:
```yaml
---
title: "כותרת"
date: 2026-06-15
draft: false
tags: ["ליבה", "חושים"]
summary: "שורת פתיחה קצרה"
fbpost: "https://facebook.com/.../posts/..."   # אופציונלי, אם יש דיון מקביל
---
```

## כללי RTL (חשוב)
- `dir="rtl"` ברמת ה-`<html>`/`<body>`.
- בפריסת grid/flex: "ימין" הוא צד ההתחלה. סרגל ניווט → צד ימין.
- accent borders: השתמש ב-`border-inline-start` ולא ב-`border-left` כדי שיתהפך נכון ב-RTL.
- בדוק שמספרים, קוד וכתובות לטיניות לא "נשברים" בתוך טקסט עברי (עטוף ב-`<bdi>`/`<span dir="ltr">` במידת הצורך).
- **סגנון — מקפים:** בטקסט עברי: מקף קצר (–) בלבד, לא מקף ארוך ולא מקף כפול.

## מה לבנות / מה לא (מיושר לרודמאפ של ערן)
**מותר ורצוי עכשיו:** מסטהד גדול, אינדקס קריאה מסודר, ניווט קודם/הבא ברצף, חיפוש (PaperMod מובנה), זמן קריאה, תוכן עניינים, תמונת שער לפוסט, פוסט נעוץ, עמוד "התחילו כאן", עמוד "אודות", קישורי "ערוך ב-GitHub" לאדמין.
**לא לבנות עכשיו (נדחה במכוון):** ניוזלטר, מערכת תגובות (הדיון נשאר בפייסבוק), אנליטיקס, דומיין מותאם, דפי מושגים — עד שיהיו ~10 פוסטים. Decap CMS — רק כשערן מבקש.

## "מצב אדמין" וקישורי עריכה
- כל פוסט מקבל קישור "✏️ ערוך" אל עורך GitHub:
  `https://github.com/eraneh10-cloud/eraneh10-cloud.github.io/edit/main/{.File.Path}`
- הקישור מוצג רק כש-`localStorage.illAdmin === '1'`. כניסה אחת ל-`?admin=1` מדליקה; `?admin=0` מכבה.
- זו לא אבטחה (העריכה ממילא דורשת הרשאת כתיבה לריפו) — רק ניקיון: קוראים לא רואים את הכפתור.

---

## יומן עדכונים
- 2026-12-02 — Post 016 deployed in Hebrew and English; bundles `015-two-plus-two`, weight 16. Content + scoped blockquote style: `fe721ab`; EN copyedit: `2ac03c8` (five wording/grammar fixes; the three original blockquotes and exact inline quotation preserved). Source: `C:\dev\illuminism\research\claude_calculator_eran-final_2026-12-02.md` (Eran’s final Hebrew, plus the colon he requested in the opening quote); Hebrew unchanged. Added gold start-side borders, tinted backgrounds and Frank Ruhl Libre to distinguish the interlocutor’s quotations. The initial global rule also affected two quotations in the existing English `002-two-ways-to-truth` post; work stopped, and Eran explicitly approved restricting the rule to post 016 only. Both CSS selectors now require a canonical URL ending in `/posts/015-two-plus-two/`, covering HE+EN only. Hugo build passed with 0 warnings/errors (HE 142 / EN 73). Actions build and deploy succeeded: https://github.com/eraneh10-cloud/eraneh10-cloud.github.io/actions/runs/46891891189. Live checks on 2026-12-02 at 13:30 UTC: both post URLs return 200, bodies match the tested build, three styled blockquotes and four footnotes per language, reciprocal language switching, EN disclaimer, previous navigation to post 014, four-line 7 list and Hebrew LTR spans verified. Browser comparisons confirmed the existing English post and home-page quote widget remain unchanged in dark and light modes, locally and live. Full EN change list and evidence: C:\dev\illuminism\research\codex_blog-016_report_2026-12-02.md. Unrelated local edits and untracked files were preserved.
- 2026-11-28 — Post 014 deployed in Hebrew and English; bundles `013-ai-vs-oi`, weight 14. Content: `e08e133`; EN copyedit: `ea2dd99` (three wording fixes); English title changed to "Why Artificial Intelligence Will Never Truly Surpass Human Reason" at Eran’s explicit request: `50290eb`. Source: `C:\dev\illuminism\posts\published\AI VS OI.docx`. Hebrew preserved; image immediately after "[ראו תמונה]"; EN image has the Hebrew caption cropped and an English caption below. Hugo build passed (HE 132 / EN 68); Actions deployment succeeded, including run 46159161919 for the title. Live checks passed on 2026-11-28 at 16:04 UTC: both post pages and both images return 200; published bodies match the tested build; reciprocal language switching, five footnotes per language, previous-post navigation, and image placement/caption verified. Browser inspection confirmed the four Hebrew formula lines and 2+2=4 read left-to-right. HTTPS was repaired after custom-domain re-provisioning and waiting: both hostnames validate against all four Pages IPv4 addresses, the renewed certificate expires 2027-01-13, HTTPS enforcement is enabled, and HTTP/www redirect to https://illuminism.net/. GitHub Community Pages report https://github.com/orgs/community/discussions/214233 was submitted and updated as resolved. Evidence and full handoff: C:\dev\illuminism\research\codex_blog-014_report_2026-11-28.md. Unrelated local edits in posts 001 and 010 were left untouched.
- 2026-09-10 — Published source posts 009, 011 and 012 in Hebrew and faithful English translation, with each DOCX embedded image. Skipped video 010. Bundles: 008-meritocracy (weight 9), 010-humes-guillotine (weight 11), 011-hempels-dilemma (weight 12), paired by identical HE/EN slugs. Numeric-only source headings removed; documented titles used for 009 and 011, source title retained for 012. Original Hebrew wording, emphasis and source links preserved. Hugo build and six-page browser checks passed, including RTL/LTR, images and reciprocal translations. User explicitly requested publication. Source and translation audit retained at C:/dev/illuminism/publication-2026-09-10/.
- 2026-08-01 — **פורסם פוסט 008 "הקיטוב אינו תקלה בדמוקרטיה" (עברית בלבד)** (commit `3caa0b1` → main). מקור: `posts/008.docx` בלבד — **אין מקור אנגלי** (`posts/ENGLISH/` מכיל 001–007 בלבד), לכן הפוסט עלה בעברית בלבד; כשיגיע תרגום יש ליצור `content/en/posts/007-polarization-not-a-bug/` עם **אותו slug** כדי שהזיווג יקרה אוטומטית. **ניקוי RTL (המקור היה מבולגן):** ה-docx הומר דרך pandoc (`gfm --wrap=none --extract-media`) והופק כשהוא עטוף כמעט כולו ב-`<span dir="rtl">` — כ-40 עטיפות הוסרו (מיותרות: ה-RTL מוגדר ברמת ה-`<html>`, והעטיפות דווקא פיצלו פסקאות באמצע). נוסף על כך: הוסרו hard-breaks של pandoc (`\`), הופרדו פסקאות שנדחסו לאחת דרך `\`+`\`, הוסרה שורת כותרת-המקור העודפת, ו**סימני פיסוק שנתקעו מחוץ לספאנים הוחזרו למקומם** (למשל `</span>.`, `</span> .`, `**...**` שהנקודה שלו נפלה החוצה, ו-`. <img>` שהנקודה שלו שייכת לפסקה שלפניה). הערות שוליים: `\[1\]`–`\[6\]` בגוף → Goldmark `[^1]`–`[^6]`, וההגדרות `\[^N\]:` → `[^N]:` (אומת: 6 refs + 6 backrefs). מרכאות היו ישרות במקור ונשארו ישרות; 0 em-dashes (המקור כבר השתמש ב-`–`). **בדיקת bidi:** נבדק בדפדפן שהביבליוגרפיה המעורבת (לטינית בתוך עברית) מסתדרת נכון — הציטוט הלטיני יושב מימין והפרשנות העברית זורמת שמאלה, כלומר סדר לוגי=סדר ויזואלי. **לכן לא נוספו עטיפות `<bdi>`/`dir="ltr"`** — תואם ליתר הפוסטים שגם בהם אין עטיפות כאלה. **מבנה:** page bundle (בגלל תמונה) `content/posts/007-polarization-not-a-bug/` — תמונה אחת (המחשה: קהל כחול מול קהל צהוב סביב קלפי) הומרה PNG→JPEG q85 (2.33MB→277KB, לפי קונבנציית ה-`.jpeg` של באנדל 001), ממוקמת בסוף הגוף לפני המקורות. סעיף `## להרחבה` (3 פריטים) נשמר ככותרת רגילה; **הערה:** Goldmark תמיד מרים הגדרות הערות שוליים לתחתית המסמך, ולכן סדר הרינדור הוא גוף → להרחבה → הערות שוליים (במקור ה-docx "מקורות" הופיע לפני "להרחבה"). **מספור:** השמיני ברצף → `weight: 8`; קידומת שם קובץ `007` (=weight−1). ניווט רצף אומת: 007 (PSR) ← 008, ואין "הבא" (אחרון). אינדקס הבית מציג "08 הקיטוב אינו תקלה בדמוקרטיה". אומת `hugo --gc` נקי (HE 104 / EN 52, 0 אזהרות) + בדיקה בדפדפן. **לתשומת לב ערן:** במשפט "כשיציבותם של מהלכים אינדיבידואליים מניבה תוצאה קולקטיבית הרסנית" ייתכן שנפלה טעות הקלדה במקור (אולי "כשרציונליות"?) — **הושאר כלשונו במקור, לא תוקן**.
- 2026-07-20 — **פורסם פוסט 007 "עקרון הסיבה המספקת (PSR)" / "The Principle of Sufficient Reason" (HE+EN)** (commits `83a8aac` HE, `dc43525` תיקון כותרת, `e21e426` EN → main). **עברית:** מקור `posts/007.docx` הומר דרך pandoc (`gfm --wrap=none`), נוקה מארטיפקטים (`<span dir="rtl">`, hard-breaks `\`, כותרת-מקור "007" עודפת), מרכאות נורמלו ל-`"..."` ישרות (כולל `''...''` כפולות→ישרות), גרשים בודדים `'...'` נשמרו, 0 em-dashes. שתי הערות שוליים Goldmark: `[^1]` (PSR/Theodicy/Monadology) ו-`[^2]` (הומר מהערת `[1]` ידנית). **תיקון כותרת:** תוקנה מ-"מי ברא את אלוהים?" ל-"עקרון הסיבה המספקת (PSR)" לבקשת ערן (שם הקובץ נשאר `006-sufficient-reason.md` — הקידומת נגזרת מ-weight ולא מהכותרת). **אנגלית:** ערן סיפק `posts/ENGLISH/007-principle-of-sufficient-reason.en.md` מוכן (MD, לא docx). עובד לפי קונבנציית EN: נוספו `draft:false`+`weight:7`, מרכאות ישרות→מסולסלות (`"..."`), הערת `[1]` ידנית→Goldmark `[^1]` (ב-EN אין הערת Theodicy, לכן הערה אחת בלבד). **הערת EN:** ה-EN השמיט את הערת השוליים הביבליוגרפית (Theodicy/Monadology) שקיימת ב-HE — הפרש מכוון של המקור. קבצים: `content/posts/006-sufficient-reason.md` + `content/en/posts/006-sufficient-reason.md` — **slug זהה מזווג אוטומטית** (אומת hreflang he↔en הדדי בשני העמודים). **מספור:** השביעי ברצף → `weight: 7`; קידומת שם קובץ `006` (=weight−1). ניווט רצף: 006 (חלום/מציאות) ← → 007. **מבנה מיוחד:** נספח "המהלך המלא, צעד אחר צעד" (7 צעדים ממוספרים, תת-סעיפים א/ב) אחרי `---` — תוכן מכוון (לא "ירד בעריכה"), נשמר בשתי השפות. נושא: עקרון הסיבה המספקת (לייבניץ); מסתיים ב-"נגיע אליה"/"גם לזה נגיע" (רומז לפוסטים 008+). אומת `hugo --gc` נקי (HE 95 / EN 52, 0 אזהרות).
- 2026-07-12 — **פורסם פוסט 006 "מה ההבדל בין חלום למציאות?" / "What Separates a Dream from Reality?"** (commit `e880cfe` → main). מקור: `posts/006.docx` + `posts/ENGLISH/006.docx` (עדיין untracked — קובצי Word בלבד). הומרו דרך pandoc (`gfm --wrap=none`). האנגלית יצאה נקייה (curly quotes כמו יתר פוסטי EN). העברית נוקתה מארטיפקטים (`<span dir>`, hard-breaks `\`, `\#`, כותרת-מקור "006" עודפת), המרכאות נורמלו ל-`"..."` ישרות (כמו יתר פוסטי HE), מקפים נשארו קצרים (`–`, 0 em-dashes). קבצים: `content/posts/005-dream-vs-reality.md` + `content/en/posts/005-dream-vs-reality.md` — **slug זהה `005-...` מזווג את התרגומים אוטומטית** (אומת: hreflang he/en הדדי). **מספור:** זהו הפוסט השישי ברצף → `weight: 6`; שם הקובץ בקידומת `005` לפי הקונבנציה הקיימת (קידומת שם הקובץ = weight−1, כמו `004-where-laws-exist.md` עם weight 5). ניווט רצף אומת: 006 ← → 005 (איפה נמצא חוק הכבידה). front matter: `draft:false`, `date:2026-07-12`, tags (חלום צלול/תודעה/מטריאליזם/מתמטיקה אונטולוגית). ה-CTA/דיסקליימר AI ב-EN עובדים אוטומטית. אומת `hugo --gc` נקי (HE 79 / EN 43, 0 אזהרות). הפוסט מפנה למחקר LaBerge 1981 (DOI קישור) ומסתיים ב-"על כך בפוסט הבא" (טרם קיים 007).
- 2026-07-08 — **פורסם פוסט 005 "איפה נמצא חוק הכבידה?" / "Where Is the Law of Gravity?"** (commit `5edc505` → main). הקבצים `content/posts/004-where-laws-exist.md` + `content/en/posts/004-where-laws-exist.md` (weight 5 — החמישי ברצף, "005" לפי weight ולא לפי שם הקובץ) הוסרו מ-`.gitignore` ("גיוני שחרור הדרגתי") — כעת ה-`.gitignore` נקי מהחזקות פוסטים. ב-front matter של שני הקבצים (HE+EN): `draft: true→false`, `date: 2026-06-19→2026-07-08`. אומת: `hugo --gc` נקי (HE 69 / EN 38 עמודים, 0 אזהרות). זהו הפוסט האחרון שהוחזק תחת השחרור ההדרגתי.
- 2026-06-13 — נוצר הקובץ. תשתית קיימת: Hugo+PaperMod+GitHub Pages, פלטה נעולה. ממתין לשדרוג: מסטהד, פריסה רב-עמודתית, קישורי עריכה, פוסט הקדמה נעוץ.
- 2026-06-13 — **שדרוג פריסה בוצע.** נבנה `layouts/index.html`: מסטהד ממורכז (זהב, ריחוף→לבן, placeholder לתמונת שער) + grid שלוש עמודות (ניווט מימין לפי `weight` עם מספור, פוסטים אמצע, ווידג'טים משמאל: אודות/ציטוט/סרטונים). רספונסיבי: <768px עמודה אחת + כפתור ☰ למגירת ניווט, ווידג'טים יורדים מתחת. תוקן חניקת הרוחב של PaperMod דרך `.main:has(.ill-home){max-width:none}`.
- 2026-06-13 — **עריכה עצמית כלל-אתרית.** כל הטקסטים (מסטהד, תת-כותרת, שם המחבר, ציטוט, אודות-סרגל, ערוצי וידאו) הועברו ל-`params` ב-`hugo.yaml` — נקודת עריכה אחת. נוסף סרגל אדמין בפוטר (אדמין בלבד): "✏️ הגדרות אתר" → `hugo.yaml`, "🎨 עיצוב (CSS) · מתקדם" → `custom.css`.
- 2026-06-13 — **קישורי עריכה + דיון פייסבוק.** "✏️ ערוך" על כל פוסט (בית + עמוד פוסט) אל עורך GitHub, נתיב `edit/main/content/{{ .File.Path }}` (תוקנה קידומת `content/`). מצב אדמין דרך `localStorage.illAdmin` (`?admin=1/0`). כפתור "💬 הצטרפו לדיון בפייסבוק" בתחתית פוסט — רק כשמוגדר `fbpost` ב-front matter.
- 2026-06-13 — **עיצוב טקסט.** `markup.goldmark.renderer.unsafe: true` להפעלת `<u>קו תחתון</u>`. תועד ב-`FORMATTING.md`. נמחק קובץ כפול תלוש `000-welcome.md` משורש הריפו.
- 2026-06-13 — **הועלה לאוויר** (commit `3ddd6a1` → main). כל השדרוגים לעיל נדחפו ל-GitHub; Actions בונה ומפרסם אוטומטית. אומת בדפדפן (Chrome headless דרך CDP) ב-1280px ו-375px לפני ה-push.
- 2026-06-13 — **ניווט קודם/הבא ברצף לפי `weight`.** נוצר override `layouts/_partials/post_nav_links.html` (לא `partials/` — קונבנציית `_partials` של Hugo 0.163) המחליף את ה-prev/next מבוסס-התאריך של PaperMod: ממיין את `posts` לפי `weight asc` ומציג את השכן הקודם/הבא ברצף הקריאה. מופעל דרך `ShowPostNavLinks: true` (כבר ב-hugo.yaml). עיצוב נוסף ל-`custom.css` תחת `.post-seq-nav`. **תיקון RTL:** ה-CSS המקורי רינדר "הבא" מימין; נוסף `flex-direction:row-reverse` + החלפת `text-align` כך ש"הבא ←" משמאל ו"→ הקודם" מימין, בהתאם לחצים. אומת ב-Chrome headless (1280/375) עם פוסטי-בדיקה זמניים שנמחקו: אמצעי=שני קישורים, ראשון=ללא קודם, אחרון=ללא הבא, מובייל=נערם אנכית מימין.
- 2026-06-13 — **פוסט 002 "אשליית החושים".** הומר מ-`posts/002/002.docx` ל-page bundle `content/posts/002-illusion-of-senses/` (התקנת pandoc דרך winget; `--extract-media`). שלוש תמונות (`image1/2/3.jpeg`) בערימה אנכית במיקומים לפי הטקסט, שני פוטנוטים (Goldmark), `weight: 2`. נוקו ארטיפקטים של pandoc (`{dir="rtl"}`, line-break `\`, מרכאות escaped) והושמט הקטע "ירד בעריכה" שמתחת ל-`----`. אומת ב-Chrome headless (1280/375): H1 בודד, תמונות, פוטנוטים, וניווט רצף 000↔002.
- 2026-06-16 — **דומיין + קאבר + פרומפטר ציטוטים** (commit `62b3eac` → main, אחרי rebase על `f3d1dfd`). `baseURL` שונה ל-`https://illuminism.net/` (⚠️ עדיין דורש `CNAME` + DNS ב-GitHub Pages כדי לעבוד בכתובת החדשה). תמונת שער: `static/images/cover.png` (עותק של `COVER-FINAL.PNG.png`, 1672×941) — ה-placeholder `.ill-masthead-cover` קיבל `background: url('/images/cover.png') center/cover`, ונוסף `params.images` ל-OG. תיבת הציטוט בסרגל הפכה ל**פרומפטר**: `sidebarQuotes` ב-`hugo.yaml` (15 ציטוטים + עוגן Sapere aude=16), רינדור כפול במסלול `.ill-quote-track` עם אנימציית `ill-prompter` (גלילה אנכית 75s, עצירה בריחוף, fallback ל-`prefers-reduced-motion`). הסט השני `aria-hidden`. סרגל: "סרטונים"→"רשתות חברתיות", יוטיוב/אינסטגרם תויגו "(בקרוב)". מקפים ארוכים בגוף הציטוטים הומרו ל-מקף קצר. אומת ב-`hugo --gc` (32 בלוקקווט). **לא נדחפו:** קובצי `posts/*.docx`, תמונות עבודה ב-`static/` (`COVER-FINAL.PNG.png`, `cover-a/b`, `logo.png.png`), `blog-infrastructure-v2.md`, וקובץ נעילה זמני `~$אודות.docx` — נשארו untracked בכוונה.
- 2026-06-16 — **כוונון קאבר (שני סבבים).** התמונה נחתכה ב-`cover` בגובה 120px. סבב א׳ (commit `9dddd08`): `aspect-ratio:16/9` + `max-height:400px` + `background-size:contain` על רקע כהה `#241A3A` — כל התמונה גלויה. סבב ב׳ (commit `50e47db`, לבקשת ערן): חזרה ל-`cover` עם `height:320px` ו-`background-position:center 30%` כדי לשמור על הלוגו הגאומטרי גלוי בלי כיתוב. זו הגרסה הנוכחית.
- 2026-06-17 — **שחזור הקאבר למצב המקורי (לבקשת ערן).** כל ניסיונות הקאבר של היום (מלא-רוחב / contain / cover 420) בוטלו. `assets/css/extended/custom.css` ו-`layouts/index.html` שוחזרו בדיוק ל-`db2837d` (הגרסה לפני היום) דרך `git checkout` — חזר ה-`.ill-masthead-cover` המקורי (div בתוך `.ill-masthead`, `height:320px`, `center 30%/cover`, ממורכז ב-1280px). **ה-Multilingual נשאר ללא שינוי** (אין הגדרות קאבר ב-hugo.yaml; כל השינויים שם היו רב-לשוניים). אומת ב-`hugo server`: `/`=rtl עם הקאבר המקורי, `/en/`=ltr עם הדיסקליימר. הרשומות למטה (720a083/8ea6093) הן הניסיונות שבוטלו — נשמרות לתיעוד.
- 2026-06-17 — **קאבר חזרה לפריסה מלאת-רוחב** (commit `720a083`). ה-`contain` השאיר שוליים כהים בצדדים; הוחזר ל-`background-size: cover` במיקום `center 35%`, גובה קבוע `420px` — התמונה ממלאת מקצה לקצה ללא שוליים. (טרייד-אוף ידוע: `cover` חותך אנכית, ועל מסכים רחבים מאוד / מובייל ייתכן חיתוך של חלק מהכיתוב; זו ההעדפה המפורשת של ערן — מלא-רוחב על פני כיתוב מלא.)
- 2026-06-17 — **תיקון חיתוך קאבר** (commit `8ea6093`). הכיתוב התחתון "ILLUMINISM · RATIONAL PHILOSOPHY" נחתך כי `.ill-cover-banner` היה `background-size: cover`. הוחלף ל-`contain` (center) על רקע כהה תואם `#241A3A` — כל התמונה גלויה (לוגו + כיתוב), והצדדים נטמעים. גובה הוקטן ל-`clamp(320px, 30vw, 420px)`. (הערה: 30%/320px עם `cover` היו מחמירים את החיתוך; `contain` הוא המימוש הנכון ל"להציג את כל התמונה".)
- 2026-06-17 — **קאבר מלא-רוחב + Hugo Multilingual (עב+אנג').** גיבוי לפני השינוי בסעיף "גיבוי" למטה.
  **(1) קאבר מלא-רוחב:** `layouts/index.html` — תמונת השער הוצאה מתוך `.ill-masthead` (שמוגבל ל-1280px) ל-`<section class="ill-cover-banner">` נפרד בראש העמוד; הכותרת/תת-כותרת נשארו במסטהד מתחתיו. ב-`custom.css` הוחלף `.ill-masthead-cover` ב-`.ill-cover-banner` בטכניקת full-bleed: `width:100vw; margin-inline:calc(50% - 50vw)` (סימטרי → בטוח ל-RTL), גובה `clamp(320px,38vw,480px)`, רקע `#241A3A url('/images/cover.png') center 30%/cover`. אומת: `dir="rtl"` נשמר, הבאנר נמתח לכל הרוחב.
  **(2) Multilingual:** `hugo.yaml` — הוסר `locale`; נוסף `defaultContentLanguage: he` + `defaultContentLanguageInSubdir: false`; בלוק `languages` הורחב ל-`he` (weight 1, `languagedirection: rtl`, `contentDir: content`, `title: "אילומיניזם"`) ו-`en` (weight 2, `languagedirection: ltr`, `contentDir: content/en`, `title: "Illuminism"`), כל אחד עם `params.description` משלו. נוסף `params.displayFullLangName: true` כדי שמתג השפה יציג "עברית"/"English". מתג השפה מרונדר אוטומטית ב-`_partials/header.html` הקיים (PaperMod, מופעל כש-`hugo.IsMultilingual`). הדיסקליימר: `layouts/_partials/disclaimer.html` חדש (מותנה `eq .Lang "en"`), נכלל ב-`layouts/baseof.html` בראש `<main>` — מופיע רק בדפי `/en/`. **הערה:** לא נוצר `layouts/en/partials/` (Hugo לא מאתר partials לפי תיקיית שפה — רק לפי סיומת שם קובץ); ופונקציית `lang.FormatAccordingTo` שבמפרט המקורי אינה ממירה כתובות, לכן הקישור "Read in Hebrew" מומש דרך `.AllTranslations` עם נפילה ל-`/`. אומת ב-`hugo --gc` (HE 22 / EN 8 דפים, ללא שגיאות) וב-`hugo server`: `/`=rtl, `/en/`=ltr, דיסקליימר רק ב-EN, אין כפילות `/en/` בצד העברי (specificity של `contentDir`).
  **הוספת פוסט אנגלי עתידי:** צור `content/en/posts/NNN-slug.md` עם front matter רגיל (`title`, `date`, `weight`, וכו'). הוא יופיע אוטומטית תחת `/en/posts/...` עם הדיסקליימר. לקישור תרגום הדדי, הוסף `translationKey: "xxx"` זהה בפוסט העברי המקביל וב-`.en` — אז "Read in Hebrew" יקשר ישירות לגרסה העברית.
  **שחזור:** ראה "## גיבוי" למטה (גיבויים `*.bak-20260617` + פקודות git).
- 2026-06-16 — **404 + CTA + תפריט תגיות + OG + מייל** (commits `fdd5c57`, `4540981`). (1) `layouts/404.html` חדש (override של `block "main"` ב-baseof): "הדף הזה לא קיים – אבל השאלות כן. חזרה ל**דף הבית**" (קישור ל-`/`), עיצוב `.ill-404` ב-custom.css. (2) כפתור CTA בעמוד הבית בין המסטהד לרשימת הפוסטים: "→ התחל לקרוא לפי הסדר" → `/posts/000-welcome/`, עיצוב `.ill-cta` (רקע זהב, hover סגול). (3) `menu.main` (top-level ב-hugo.yaml): "תגיות" → `/tags/`, weight 30 — מרונדר ב-`_partials/header.html` הקיים. (4) `params.description` (OG) + `languages.he.languageName: "עברית"`. (5) פוטר: `params.footer.text` עם `יצירת קשר: illuminism10@gmail.com` כקישור mailto (התבנית מרנדרת אותו אוטומטית — אין override לפוטר). (6) בלוק `services.googleAnalytics` מוכן **כהערה** ב-hugo.yaml — ממתין ל-`G-` ID שערן יפתח ב-analytics.google.com. הכל אומת ב-`hugo` build נקי. **תלוי פתוח:** הדומיין `illuminism.net` עדיין דורש `CNAME`+DNS; דף האודות (`content/about.md`) ממתין לטקסט מערן.
- 2026-06-19 — **ייבוא תוכן אנגלי (5 פוסטים + אודות) + עברית 003–005 + תרגום סרגל.** הומרו 8 קובצי Word (`posts/ENGLISH/001–005`, `posts/003–005`) ל-Markdown דרך pandoc (פורמט `gfm` + סקריפט ניקוי perl: הסרת `<span dir>`, hard-breaks, נרמול מקפים ל-`–`, המרת `<sup>`→`[^1]`). **פיצול 001:** נחתך ב-`======` — לפניו → `content/en/about.md` (About+Discussion+Disclaimer); אחריו → `content/en/posts/000-welcome.md` (Introduction). **פוסטים חדשים:** EN `002-illusion-of-senses` (bundle, 3 תמונות הועתקו מהבאנדל העברי), EN+HE `003-two-ways-to-truth` / `004-mathematics-discovered` / `005-where-laws-exist` (slugs זהים → Hugo מזווג תרגומים אוטומטית; אומת דו-כיוונית). הערות שוליים Goldmark, הקטע "Removed in editing" הושמט מ-002. **תרגום ווידג'טי הסרגל:** נוסף בלוק `languages.en.params` ב-hugo.yaml (sidebarAbout, sidebarQuote, 15 sidebarQuotes, channelsTitle, channels, navTitle) — override של ה-params הגלובליים העבריים; ב-`/en/` הסרגל אנגלי מלא, ב-`/` נשאר עברי. **תיקון טעות:** "פופוליים"→"פופולריים" (ציטוט גתה). אומת ב-`hugo --gc` (HE 69 / EN 38, ללא שגיאות) + `hugo server`: RTL/LTR, דיסקליימר AI ב-EN בלבד, תמונות והערות שוליים מרונדרות. **גיבוי:** ענף `backup/before-english-import-20260619`. **דורש אימות-מקור (משימת המשך):** חלק מתרגומי הציטוטים האנגליים הם תרגום פונקציונלי ולא בהכרח הנוסח הקנוני המקורי (ניטשה #1, ארנו, דייויס, ראסל, וילצ'ק, צילינגר, סוסקינד) — ערן ישלח נוסחים מקוריים.
- 2026-07-05 — **פורסם פוסט 004 "מתמטיקה: תגלית, לא המצאה" / "Mathematics: Discovered, Not Invented"** (commit `3c10d7f` → main). הקובץ בשם `003-mathematics-discovered.md` (weight: 4 — הרביעי ברצף, "004" לפי weight ולא לפי שם הקובץ, כדברי ההערה במשמרת הקודמת) הוסר משורות ה-`.gitignore` של "גיוני שחרור הדרגתי"; `004-where-laws-exist.md` (weight 5) עדיין מוחזק שם. ב-front matter של שני הקבצים (HE+EN): `draft: true→false`, `date: 2026-06-17→2026-07-05`. אומת: `hugo --gc` נקי (HE 59 / EN 33 עמודים), `hugo server` — כותרות נכונות בשתי השפות, ניווט רצף מ-002 (שתי דרכים אל האמת) מוביל עכשיו נכון ל-004 (מתמטיקה: תגלית, לא המצאה).
- 2026-07-04 — **פורסם פוסט 002 "שתי דרכים אל האמת" / "Two Ways to Truth"** (commit `3251bea` → main). הקבצים הוחזקו מקומית תחת "גיוני שחרור הדרגתי" ב-`.gitignore` (מוצפנים מ-git עד שמוכנים). הוסרו `content/posts/002-two-ways-to-truth.md` + `content/en/posts/002-two-ways-to-truth.md` מהרשימה (003 ו-004 עדיין מוחזקים שם). ב-front matter של שני הקבצים: `draft: true→false`, `date: 2026-06-15→2026-07-04` (תאריך הפרסום בפועל). אומת: `hugo --gc` נקי (HE 45 / EN 26 עמודים), `hugo server` — כותרת ותוכן נכונים בשתי השפות, ניווט רצף מ-001 (אשליית החושים) עכשיו מוביל נכון ל-002 (היה קודם מדלג עליו כי היה draft). **הערה למשמרת הבאה:** בשם הקבצים "002" מתייחס למספור הרצף בפועל (`weight`), לא בהכרח לזה שמופיע כרגע בשם הקובץ — בזמן הפרסום הזה השמות כבר תאמו (`002-two-ways-to-truth.md`, weight 3), אבל בעבר הייתה אי-התאמה בין slug למספר-בפועל (לדוגמה `003-mathematics-discovered.md` עם weight 4) — **לוודא תמיד לפי weight/כותרת, לא לפי המספר בשם הקובץ**, לפני שמפרסמים "פוסט מספר X".
- 2026-06-20 — **לוקליזציה מלאה של הממשק האנגלי + ניקוי deprecations.** (1) **בייליין:** עברית הופרדה ל-"ערן אבן־חיים · פילוסופיה · מתמטיקה · מדע · תודעה" (גם `subtitle` וגם `masthead.subtitle`); נוסף override אנגלי `languages.en.params.subtitle`+`masthead.subtitle`+`masthead.title:"Illuminism"` (קודם ה-header הציג עברית ב-`/en/`). (2) **author אנגלי:** `languages.en.params.author: "Eran Even-Haim"` (חל על כל הפוסטים האנגליים). (3) **תפריט:** `languages.en.menu.main` → "Tags" (`/en/tags/`); העברי נשאר "תגיות". (4) **i18n:** נוצרו `i18n/en.yaml` + `i18n/he.yaml` (override/השלמה ל-PaperMod) עם מפתחות: pinTag, ctaReadInOrder, navToggle, ariaPostLink/Quotes/SeqNav, seqNext/seqPrev, err404*. כל המחרוזות ה-hardcoded ב-`layouts/index.html`, `_partials/post_nav_links.html`, `404.html` הוחלפו ב-`{{ i18n }}`. תוצאה: תג "Pinned · Start here", CTA "Start reading in order →", ניווט "Next/Previous in series", 404 — כולם אנגלית ב-`/en/`, עברית ב-`/`. (5) **deprecations:** `languageName→label`, `languageCode→locale`, `languagedirection→direction` (he+en); `.Language.LanguageName→.Language.Label` ב-`_partials/header.html` ובאוברייד חדש `_partials/translation_list.html`. **build נקי לחלוטין — 0 אזהרות** (HE 69 / EN 38). (6) **תיקון em-dash** ב-`content/posts/000-welcome.md` (summary) → `–`. (7) **7 ציטוטים אנגליים** הוחלפו בנוסח קנוני שמסר ערן (ראסל, ארנו 1686, דייויס, וילצ'ק, צילינגר, סוסקינד, ניטשה #1). **חריג מכוון:** סרגל האדמין וקישורי "✏️ ערוך" נשארו עברית — כלי עורך בלבד, מוסתרים מ-visitor רגיל (CSS, `?admin=1`). יחיד עברי גלוי שנותר ב-`/en/`: תווית מתג השפה "עברית" (תקין).

---

## גיבוי hugo.yaml לפני קאבר + multilingual — 17.6.2026

**גיבויים פיזיים שנוצרו (שחזור בפקודה אחת):**
- `hugo.yaml.bak-20260617`
- `assets/css/extended/custom.css.bak-20260617`

> הקבצים `hugo.yaml` ו-`custom.css` ממילא מנוהלים ב-git ונקיים ב-HEAD (commit `db2837d`).
> קובץ ה-CSS ארוך (~600 שורות) ולכן לא הוטמע כאן מילולית כדי לא לנפח את CLAUDE.md (נקרא בכל שיחה) —
> הגיבוי המלא שלו הוא `custom.css.bak-20260617` + גרסת ה-git.

### שחזור (revert ידני) אם משהו נשבר
```bash
# אופציה א׳ — מהגיבוי הפיזי:
cp hugo.yaml.bak-20260617 hugo.yaml
cp assets/css/extended/custom.css.bak-20260617 assets/css/extended/custom.css
# מחיקת קבצים שנוספו במשימות 1+2:
rm -rf content/en layouts/_partials/disclaimer.html

# אופציה ב׳ — מ-git (HEAD = לפני השינוי):
git checkout HEAD -- hugo.yaml assets/css/extended/custom.css layouts/index.html layouts/baseof.html
git clean -fd content/en layouts/_partials/disclaimer.html
```

### קבצים שנגעתי בהם במשימות 1+2
| קובץ | משימה | פעולה |
|------|--------|--------|
| `hugo.yaml` | 1+2 | נערך (multilingual + cover param) |
| `assets/css/extended/custom.css` | 1 | נערך (`.ill-cover-banner` החליף את `.ill-masthead-cover`) |
| `layouts/index.html` | 1 | נערך (באנר מלא-רוחב הוצא מהמסטהד) |
| `layouts/baseof.html` | 2 | נערך (הכללת partial הדיסקליימר) |
| `content/en/_index.md` | 2 | **נוצר** |
| `content/en/posts/.gitkeep` | 2 | **נוצר** (תיקייה ריקה לתוכן עתידי) |
| `layouts/_partials/disclaimer.html` | 2 | **נוצר** |

### גיבוי מלא של hugo.yaml (לפני השינוי)
```yaml
baseURL: "https://illuminism.net/"
locale: "he"
title: "Illuminism | אילומיניזם"
theme: "PaperMod"
languages:
  he:
    direction: rtl
    languageName: "עברית"
markup:
  goldmark:
    renderer:
      unsafe: true
params:
  defaultTheme: dark
  images: ["images/cover.png"]
  description: "מתמטיקה אונטולוגית בעברית — פילוסופיה, מדע ותודעה"
  ShowReadingTime: true
  ShowToc: true
  ShowPostNavLinks: true
  mainSections:
    - posts
  # ... (יתר ה-params: author, subtitle, masthead, sidebarAbout,
  #      sidebarQuote, sidebarQuotes, channels, navTitle, footer —
  #      ללא שינוי; הגיבוי המלא ב-hugo.yaml.bak-20260617)
menu:
  main:
    - name: תגיות
      url: /tags/
      weight: 30
```

