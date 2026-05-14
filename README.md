# Agent skills (local + GitHub)

ספריית סקילים ל-Cursor ולסוכנים.

## שיחה חדשה / פרויקט אחר

- **במאגר `agent-skills`:** ה־rule `.cursor/rules/agent-orchestrator.mdc` (`alwaysApply: true`) נטען מחדש בכל שיחת Agent — אין צורך לעשות משהו ידנית.
- **בפרויקטים אחרים:** תלוי ב-Cursor אם סורק את `~/.cursor/skills` (ה־junction שיצרנו). אם הסוכן לא מציע את הסקיל — ציין במפורש בבקשה "השתמש בסקיל agent-orchestrator" או הוסף rule/הגדרה בפרויקט הזה.
- **תמיד:** לפני ניתוב, הסוכן צריך לקרוא את `references/catalog.md` מהעותק של הסקיל (גם בשיחה חדשה אין "זיכרון" של קטלוג קודם).

## Cursor — חיבור אוטומטי (כבר הוגדר אצלך)

| רמה | מה נוצר |
|-----|---------|
| **מאגר `agent-skills`** | `.cursor/rules/agent-orchestrator.mdc` עם `alwaysApply: true` — כשפותחים את המאגר הזה, האורקסטרטור פעיל. |
| | `AGENTS.md` — הנחיות לסוכן על המאגר. |
| **משתמש (כל הפרויקטים)** | Junction: `C:\Users\LENOVO\.cursor\skills\agent-orchestrator` → תיקיית הסקיל האמיתית, כדי ש-Cursor יוכל לטעון את **agent-orchestrator** כסקיל גלובלי. |

אם Cursor לא מציג את הסקיל: **Cursor Settings → Features → Agent / Skills** (לפי הגרסה שלך) וודא שסקילים מהתיקייה `~/.cursor/skills` נסרקים.

## GitHub — דחיפה ראשונה

מאגר יעד מוגדר מקומית כ־**origin**: `https://github.com/zionbag-ops/agent-skills.git`  
(אם בחרת שם מאגר אחר ב-GitHub: `git remote set-url origin https://github.com/zionbag-ops/שם-המאגר.git`)

1. ב-GitHub: **New repository** בשם `agent-skills` תחת המשתמש `zionbag-ops`, **בלי** README — מאגר ריק.
2. בטרמינל:

```bash
cd ~/.agents/skills
git push -u origin main
```

אם עדיין אין `origin` (מחשב אחר אחרי clone בלבד):

```bash
git remote add origin https://github.com/zionbag-ops/agent-skills.git
git push -u origin main
```

אם GitHub דורש auth — HTTPS + PAT, או הגדר SSH והשתמש ב־`git@github.com:zionbag-ops/agent-skills.git`.

## שכפול במחשב אחר

התיקייה `wa-whatsapp-agent` היא **submodule** (מאגר נפרד). כדי למשוך גם אותה:

```bash
git clone --recurse-submodules https://github.com/zionbag-ops/agent-skills.git
```

אם כבר עשית `git clone` בלי:

```bash
cd agent-skills && git submodule update --init --recursive
```

## agent-orchestrator

ניתוב ובחירת סקילים לפי קטלוג: `agent-orchestrator/SKILL.md` + `agent-orchestrator/references/catalog.md`.
