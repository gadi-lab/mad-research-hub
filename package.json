# MAD GROWTH Research Intelligence Hub

## Deploy ב-5 דקות

### שלב 1 — GitHub
1. היכנס ל-github.com → לחץ "New repository"
2. שם: `mad-research-hub` → לחץ "Create repository"
3. גרור את כל תיקיית הפרויקט לדף GitHub שנפתח (או השתמש ב-Upload files)

### שלב 2 — Vercel
1. היכנס ל-vercel.com עם חשבון GitHub
2. לחץ "Add New Project"
3. בחר את ה-repo `mad-research-hub`
4. לחץ Deploy — ממתין ~2 דקות

### שלב 3 — API Key (חשוב!)
1. ב-Vercel → לחץ על הפרויקט → Settings → Environment Variables
2. הוסף:
   - **Name:** `ANTHROPIC_API_KEY`
   - **Value:** המפתח שלך מ-console.anthropic.com
3. לחץ Save → לחץ Redeploy

✅ האתר שלך חי בכתובת: `https://mad-research-hub.vercel.app`

---

## מבנה הפרויקט
```
mad-research-hub/
├── api/
│   └── claude.js      ← Proxy server (מחבר לאנתרופיק בצד שרת)
├── src/
│   ├── index.js
│   └── App.js         ← כל הדשבורד
├── public/
│   └── index.html
├── package.json
└── vercel.json
```

## API Key
מפתח API מאנתרופיק — https://console.anthropic.com/api-keys
