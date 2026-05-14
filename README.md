# Agent skills (local + GitHub)

ספריית סקילים ל-Cursor ולסוכנים.

## מחשב מקומי

התיקייה כבר אצלך בדיסק. ב-Cursor: הוסף לרשימת הסקילים את הנתיב המלא ל־`SKILL.md` של כל סקיל (למשל `.../agent-orchestrator/SKILL.md`).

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
