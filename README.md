# CVcraft.pk — AI CV Builder

## Project Structure
```
cvcraft/
├── api/
│   └── generate-cv.js   ← Secure backend (API key yahan)
├── index.html           ← Frontend site
├── vercel.json          ← Vercel config
└── README.md
```

## Deploy Karne Ka Tarika

### Step 1 — GitHub Pe Upload Karo
1. github.com pe naya repository banao
2. Naam rakho: `cvcraft`
3. Sari files upload karo

### Step 2 — Vercel Pe Deploy Karo
1. vercel.com pe jao
2. "Add New Project" karo
3. GitHub se `cvcraft` repo select karo
4. Deploy dabao

### Step 3 — API Key Daalo (IMPORTANT)
1. Vercel dashboard mein jao
2. Project → Settings → Environment Variables
3. Naya variable banao:
   - Name:  ANTHROPIC_API_KEY
   - Value: sk-ant-... (tumhari key)
4. Save karo
5. Redeploy karo

### Step 4 — Live!
Vercel tumhe ek free domain dega:
`cvcraft.vercel.app`

---
## Support
WhatsApp: 0340-0587497
