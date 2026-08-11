# 🚀 Quick Reference: Azure Static Web Apps Deployment

## Timeline: ~30 Minutes to Live

```
Step 1: Commit (5 min) → Step 2: Azure Setup (10 min) → Step 3: Deploy (2-5 min) → Test (5 min)
```

---

## STEP 1: COMMIT FILES TO GITHUB (5 minutes)

### Visual Studio Method (Fastest)
```
1. Press Ctrl+0, Ctrl+G  (or View → Git Changes)
2. Click "Stage All"
3. Type: Add Azure Static Web Apps configuration
4. Click "Commit All"
5. Click "Push"
```

### PowerShell Method
```powershell
cd C:\Users\DELL\Downloads\eShopOnWeb-main\eShopOnWeb-main
git add .
git commit -m "Add Azure Static Web Apps configuration"
git push origin main
```

✅ **Result**: Files on GitHub, Actions tab shows workflow running

---

## STEP 2: CREATE AZURE STATIC WEB APP (10 minutes)

### In Azure Portal:
```
1. Go to portal.azure.com
2. Click "+ Create a resource"
3. Search: "Static Web App"
4. Click Create

CONFIGURATION:
├── Subscription: [Your subscription]
├── Resource Group: Create new (eshoponweb-rg)
├── Name: eshoponweb-static
├── Region: Your region (East US, etc)
└── Plan: Free (testing) or Standard (production)

GITHUB CONNECTION:
├── Sign in with GitHub
├── Select: eShopOnWeb repository
├── Branch: main
└── Build Settings:
    ├── App location: src/Web
    ├── Output location: (leave empty)
    └── Click Create
```

✅ **Result**: Azure creates resource, GitHub Actions starts deploying

---

## STEP 3: MONITOR DEPLOYMENT (2-5 minutes)

### GitHub Actions (Real-time logs)
```
Your Repo → Actions Tab → azure-static-web-app-deploy.yml
├── Checkout code
├── Setup .NET 8.0
├── Build Web App
└── Deploy to Azure ✅
```

### Azure Portal (Final status)
```
Your Static Web App Resource
├── Overview
├── Copy URL (e.g., https://eshoponweb-abc123.azurestaticapps.net)
└── View deployment status
```

✅ **Result**: Green checkmark on GitHub Actions + Live URL in Azure

---

## STEP 4: TEST DEPLOYMENT (5 minutes)

```
1. Copy URL from Azure Portal
2. Paste in browser
3. Your app should load ✓
4. Press F12 (browser console)
5. Check for errors (API calls might fail if backend not deployed)
```

✅ **Result**: eShopOnWeb frontend accessible worldwide

---

## 📂 FILE REFERENCE

| File | Purpose | Edit? |
|------|---------|-------|
| `staticwebapp.config.json` | Azure routing config | Only if custom routing needed |
| `.github/workflows/azure-static-web-app-deploy.yml` | Automates deployment | Only if changing build process |
| Documentation | Guides & setup | Reference only |

---

## 🔧 CONFIGURATION SUMMARY

```json
// staticwebapp.config.json
{
  "routes": [
    {
      "route": "/*",
      "serve": "/index.html",      ← SPA routing fallback
      "statusCode": 200
    }
  ],
  "mimeTypes": {
    ".woff": "font/woff",           ← Font MIME types
    ".woff2": "font/woff2",
    ".svg": "image/svg+xml"
  }
}
```

---

## 🚨 COMMON ISSUES & FIXES

| Issue | Cause | Fix |
|-------|-------|-----|
| GitHub Actions fails | .NET not installed | Workflow installs it automatically |
| 404 errors | Static files not deployed | Check wwwroot has content |
| API calls fail | Backend not deployed | Deploy PublicApi separately |
| DNS/domain issues | Custom domain config | Use default *.azurestaticapps.net first |
| Slow performance | Free plan | Upgrade to Standard plan |

---

## 📊 WHAT GETS DEPLOYED

```
✅ Static Assets
├── HTML files
├── CSS stylesheets
├── JavaScript
├── Images & media
└── Fonts

❌ NOT Deployed
├── Razor Pages
├── Backend APIs
├── Database
└── C# server code
```

---

## 🎯 DEPLOYMENT VERIFICATION

After going live, verify:

```
□ GitHub commit appears in repo
□ GitHub Actions workflow succeeded
□ Azure Portal shows deployment
□ Public URL is live
□ App loads in browser
□ Styling looks correct
□ No critical console errors
```

---

## 💡 USEFUL COMMANDS

```powershell
# Check git status
git status

# View commit history
git log --oneline -5

# Push specific files
git add [filename]
git commit -m "message"
git push

# See all branches
git branch -a

# Undo last commit (local only)
git reset --soft HEAD~1
```

---

## 🔑 KEY SECRETS (Auto-configured)

```
GITHUB SECRETS:
├── AZURE_STATIC_WEB_APPS_API_TOKEN  ← Auto-added after Azure creates resource
└── GITHUB_TOKEN                      ← Built-in GitHub secret
```

No manual setup needed - Azure Portal handles this!

---

## 📞 QUICK HELP

| Need | Do This |
|------|---------|
| Git help | Read `HOW_TO_COMMIT.md` |
| Detailed setup | Read `AZURE_DEPLOYMENT_GUIDE.md` |
| Advanced config | Read `ADVANCED_AZURE_CONFIG.md` |
| Full summary | Read `IMPLEMENTATION_SUMMARY.md` |
| GitHub Actions logs | Repo → Actions tab |
| Azure Portal | portal.azure.com → Static Web App resource |

---

## ⏱️ TIME BREAKDOWN

```
Commit files:          5 min  ⏱️
Azure Portal setup:   10 min  ⏱️
Wait for deployment:  2-5 min ⏳
Test & verify:        5 min  ⏱️
─────────────────────────────
TOTAL:            22-30 min  🎉
```

---

## 🎉 SUCCESS = Live App in 30 Minutes!

After Step 4, your eShopOnWeb frontend is **live on Azure** with:
- ✅ Automatic deployments on every GitHub push
- ✅ Global CDN distribution
- ✅ HTTPS/TLS encryption included
- ✅ Preview URLs for pull requests
- ✅ Easy rollback (revert commit)

---

**START HERE**: Open `HOW_TO_COMMIT.md` and begin! 🚀
