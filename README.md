# Agent skills (local + GitHub)

ספריית סקילים ל-Cursor ולסוכנים.

## מחשב מקומי

התיקייה כבר אצלך בדיסק. ב-Cursor: הוסף לרשימת הסקילים את הנתיב המלא ל־`SKILL.md` של כל סקיל (למשל `.../agent-orchestrator/SKILL.md`).

## GitHub — דחיפה ראשונה

1. ב-GitHub: **New repository** (למשל `agent-skills`), בלי README — מאגר ריק.
2. בטרמינל:

```bash
cd ~/.agents/skills
git remote add origin https://github.com/YOUR_USER/YOUR_REPO.git
git push -u origin main
```

(החלף `YOUR_USER/YOUR_REPO`. אם GitHub דורש auth — השתמש ב־HTTPS + PAT או ב־SSH.)

## שכפול במחשב אחר

התיקייה `wa-whatsapp-agent` היא **submodule** (מאגר נפרד). כדי למשוך גם אותה:

```bash
git clone --recurse-submodules https://github.com/YOUR_USER/YOUR_REPO.git
```

אם כבר עשית `git clone` בלי:

```bash
cd YOUR_REPO && git submodule update --init --recursive
```

## agent-orchestrator

ניתוב ובחירת סקילים לפי קטלוג: `agent-orchestrator/SKILL.md` + `agent-orchestrator/references/catalog.md`.
