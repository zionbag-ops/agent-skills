# מקור אמת — קטלוג סקילים וסוכנים

**שורש מאגר הסקילים:** כל `path_or_id` ב־YAML למטה הוא **יחסי לשורש המאגר** שבו יושבים כל תיקיות הסקילים (לא תלוי בתיקיית הפרויקט הפתוחה ב-Cursor). במחשב ברירת המחדל של המשתמש: `C:\Users\LENOVO\.agents\skills\` — אחרי `git clone` של [agent-skills](https://github.com/zionbag-ops/agent-skills) זה שורש הקלון.

הקטלוג למטה משקף את תיקיית הסקילים לצד `agent-orchestrator`. **סקילים גלובליים** של Cursor (למשל תחת `.cursor/skills-cursor/`) אינם מופיעים כאן — הוסף אותם ידנית ל־YAML אם האורקסטרטור צריך לכסות גם אותם.

עדכן קובץ זה בכל פעם שמוסיפים/מסירים סקיל או משנים `description` ב־`SKILL.md`.

```yaml
skills:
  - name: hebrew-document-generator
    path_or_id: hebrew-document-generator/SKILL.md
    description: >
      מסמכים מקצועיים בעברית — PDF, DOCX, PPTX עם RTL וטיפוגרפיה.
      חשבונית מס, חוזה, הצעת מחיר, פרוטוקול וכו׳. reportlab, WeasyPrint, python-docx, pptxgenjs.
    triggers: >
      יצירת PDF עברי, heshbonit, hozeh, מצגת עברית, מסמכי עסק ישראליים.
      לא ל-OCR או קריאת מסמכים קיימים.
    dependencies: Python 3.9+, Node ל-PPTX, פונטים עבריים במערכת

  - name: israeli-customer-support-automator
    path_or_id: israeli-customer-support-automator/SKILL.md
    description: >
      אוטומציית שירות לקוחות לעסקים ישראליים — סיווג פניות בעברית,
      תלונות לפי חוק הגנת הצרכן 1981, SLA ימים א׳–ה׳, תבניות תשובה.
      אינטגרציה Monday.com ו-Priority ERP.
    triggers: >
      הקמת תמיכה, ניתוב כרטיסים, sherut lakokhot, תלונות, helpdesk ישראלי.
      לא לבניית צ׳אטבוטים, לא ל-WhatsApp API ייעודי.
    dependencies: Python 3.9+

  - name: prompt-mastermind
    path_or_id: prompt-mastermind/SKILL.md
    description: >
      הנדסת פרומפטים — הפיכת כוונה גולמית לפרומפט מובנה;
      בחירת פריימוורק, שאלות הבהרה, system prompts ו-skill files.
    triggers: >
      "תכתוב לי פרומפט", שיפור פרומפט, system prompt, help me write a prompt,
      בונה סוכנים ומנסח הנחיות.
    dependencies: קריאת references/frameworks.md ו-references/questions-bank.md כשנדרש

  - name: wa-setup
    path_or_id: wa-whatsapp-agent/skills/wa-setup/SKILL.md
    description: >
      חיבור WhatsApp דרך Green API — בחירת סוג instance, מספר, QR,
      webhook, אימות סופי. לא כותב קוד.
    triggers: חבר WhatsApp, Green API, wa-setup, התחלת סוכן WhatsApp
    dependencies: חשבון Green API, טלפון/eSIM

  - name: wa-characterize
    path_or_id: wa-whatsapp-agent/skills/wa-characterize/SKILL.md
    description: >
      אפיון סוכן WhatsApp לפני קוד — שאלות קשות, פלט spec.json ל-wa-build.
      לא כותב קוד. דורש wa-setup הושלם.
    triggers: wa-characterize, אפיין סוכן, תכנון בוט
    dependencies: .env עם Green API

  - name: wa-build
    path_or_id: wa-whatsapp-agent/skills/wa-build/SKILL.md
    description: >
      בניית קוד סוכן מ-spec.json — FastAPI, LLM SDK, SQLite, רישום כלים מפורש.
    triggers: wa-build, בנה את הסוכן, תבנה קוד
    dependencies: spec.json מאושר

  - name: wa-deploy
    path_or_id: wa-whatsapp-agent/skills/wa-deploy/SKILL.md
    description: >
      פריסה ל-Render — CLI + API, דיסק, Postgres אופציונלי, webhook ל-Green API.
      לא כותב לוגיקת אפליקציה.
    triggers: wa-deploy, העלה סוכן, production Render
    dependencies: wa-build, מפתחות Render/GitHub

  - name: wa-connect
    path_or_id: wa-whatsapp-agent/skills/wa-connect/SKILL.md
    description: >
      חיבור כלי יחיד (Calendar, Gmail, קבוצות WA, handoff, Outlook) לסוכן חי.
      כל הפעלה — כלי אחד + redeploy.
    triggers: wa-connect, חבר יומן/מייל/כלי
    dependencies: wa-deploy חי, OAuth לפי הכלי

  - name: wa-persistence
    path_or_id: wa-whatsapp-agent/skills/wa-persistence/SKILL.md
    description: >
      זיכרון עמיד ב-Render — דיסק Render, Supabase, Render Postgres, או דילוג עם אזהרה.
    triggers: הבוט שוכח, wa-persistence, זיכרון לבוט
    dependencies: wa-deploy

  - name: wa-maintain
    path_or_id: wa-whatsapp-agent/skills/wa-maintain/SKILL.md
    description: >
      תחזוקה, דיבוג, עדכון סוכן חי — prompt, כלים, טוקנים, צ׳קליסט תקלות.
    triggers: wa-maintain, הסוכן לא עובד, עדכון בוט
    dependencies: wa-deploy

  - name: agent-orchestrator
    path_or_id: agent-orchestrator/SKILL.md
    description: >
      ניתוב ובחירת סקילים, שרשור זרימות, סינתזה — הסקיל הזה.
    triggers: אורקסטרטור, איזה סקיל, נתב, קטלוג סקילים, סדר הפעלה
    dependencies: קובץ זה (catalog.md)

wa_pipeline_order:
  - wa-setup
  - wa-characterize
  - wa-build
  - wa-deploy
  - wa-connect   # אופציונלי, חוזר
  - wa-persistence  # לפי צורך
  - wa-maintain  # לאורך חיים

agents:
  - name: cursor-main-agent
    role: >
      סוכן יחיד ב-runtimes של Cursor/Claude עם גישה לכלים (קבצים, טרמינל, MCP).
      האורקסטרטור רץ *בתוך* הסוכן הזה; "ניתוב" פירושו בחירת סקיל והנחיה עקבית
      לפי תוכן ה-SKILL.md, לא בהכרח תהליך OS נפרד.
    when_to_use: כל אינטראקציה ברירת המחדל
    tools: לפי הגדרות הפרויקט והמשתמש

# הוסף כאן סוכני Task/SDK/צוותים נפרדים אם קיימים אצלך
```

---

## שרשור סוכנים / סקילים — דוגמאות מהקטלוג

דוגמאות אלה מניחות את ה־YAML למעלה; **קריטריון הצלחה** לפני מעבר לשלב הבא מפורט בכל שרשרת.

### 1) סטודנט מתחיל סוכן WhatsApp מאפס

| שלב | סקיל | פלט ביניים חייב |
|-----|------|------------------|
| 1 | `wa-setup` | `.env` עם Green API, webhook נכנס, אימות הודעה דו־כיוונית |
| 2 | `wa-characterize` | `spec.json` מאושר (קהל, ידע, כלים) |
| 3 | `wa-build` | ריפו רץ מקומית, טון מאושר |
| 4 | `wa-deploy` | שירות חי ב־Render, webhook Green API מחובר |

**למה כך:** אי־אפשר לבנות או לפרוס בלי אפיון קפוא, ואי־אפשר לאפיין בלי חיבור WA.

### 2) בוט חי — "שוכח" או reminders נעלמים

| שלב | סקיל | הערה |
|-----|------|------|
| 1 | `wa-maintain` (אופציונלי) | לוודא שזו לא רגרסיה בקוד או ב־prompt |
| 2 | `wa-persistence` | בחירת מסלול A/B/C לפי תקציב וסקייל |

**למה כך:** `wa-persistence` מניח `wa-deploy`; אם הבעיה היא באג לוגי, `wa-maintain` קודם חוסך מיגרציה מיותרת.

### 3) יכולות נוספות לבוט פרודקשן

| שלב | סקיל | הערה |
|-----|------|------|
| 1 | `wa-connect` | **כלי אחד** לכל הפעלה; אם צריך יומן + מייל — שתי ריצות נפרדות עם redeploy ביניים |
| 2 | `wa-maintain` | אימות end-to-end אחרי כל כלי |

**למה כך:** `wa-connect` מוגדר מפורשות כ־one tool per invocation.

### 4) מסמך עברי + ניסוח פרומפט (דומיינים נפרדים)

| שלב | סקיל | הערה |
|-----|------|------|
| 1 | `prompt-mastermind` | אם חסר מבנה או שפת פלט לסוכן אחר |
| 2 | `hebrew-document-generator` | רק אחרי שפורמט ותוכן המסמך ברורים |

**למה כך:** אין תלות טכנית בין הסקילים; השרשרת היא לוגית — קודם כוונון הניסוח, אחרי כן יצירת המסמך.

### 5) שירות לקוחות ישראלי (לא בוט WA)

- ריצה בודדת: `israeli-customer-support-automator` — בלי שרשרת wa-* אלא אם המשתמש מפורשות קושר CRM לבוט שכבר קיים.

**למה כך:** הסקיל מציין במפורש שלא לבניית צ׳אטבוט ולא ל־WhatsApp API כתחליף לשירות לקוחות גנרי.
