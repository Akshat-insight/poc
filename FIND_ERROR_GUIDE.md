# How to Find & Share GitHub Actions Error

## 🎯 Quick Steps to Find the Error

### Step 1: Go to GitHub
```
URL: https://github.com/YOUR_USERNAME/eShopOnWeb-main
```

### Step 2: Click Actions Tab
![Description: Top of repo page, click "Actions"]

### Step 3: Click Latest Workflow Run
- Should show "azure-static-web-app-deploy" or similar
- Click on it

### Step 4: Look for Failed Step
The workflow shows steps:
```
✅ Checkout code
✅ Setup .NET  
✅ Build Web App
❌ Build And Deploy  ← This might have failed
✅ or ⚠️ or ❌
```

### Step 5: Click Failed Step to Expand
Click the step with ❌ or ⚠️

### Step 6: Read Error Message
You'll see detailed logs. Look for:
- **Error**: [Red text showing what went wrong]
- **Stack trace**: [Detailed technical info]

---

## 📋 What to Tell Me

When you find the error, tell me:

1. **Which step failed?**
   - [ ] Checkout
   - [ ] Setup .NET
   - [ ] Build
   - [ ] Deploy
   - [ ] Other: ___

2. **What does the error say?** (Copy exact text)
   - Error: _______________________

3. **Does your site work in browser?**
   - [ ] Yes, loads perfectly
   - [ ] Mostly works, some issues
   - [ ] Doesn't work, 404 errors
   - [ ] Blank/nothing loads

4. **Can you see any warning symbols?**
   - ⚠️ Yellow warning
   - ❌ Red error
   - 📋 Both

---

## 🚀 Common Scenarios

### Scenario 1: Yellow ⚠️ (Warning)
**Meaning**: Non-critical issue
**Action**: Site is fine, ignore or fix

### Scenario 2: Red ❌ (Error) + Site Works
**Meaning**: Error in workflow but deployment succeeded
**Action**: Try the fixes below

### Scenario 3: Red ❌ (Error) + Site Down
**Meaning**: Deployment actually failed
**Action**: Need to debug more

---

## Quick Fixes to Try First

### Fix 1: Regenerate Token (Most Common)
```
1. Azure Portal → Static Web App → Settings
2. Click "Manage deployment token"
3. Copy new token
4. GitHub → Settings → Secrets → AZURE_STATIC_WEB_APPS_API_TOKEN
5. Paste new token
6. Go back to repo, click Actions
7. Click "Re-run failed jobs"
```

### Fix 2: Retry Deployment
```powershell
# In PowerShell at repo root:
git commit --allow-empty -m "Retry deployment"
git push origin main
```

### Fix 3: Update Workflow (If Path Wrong)
Check `.github/workflows/azure-static-web-app-deploy.yml`:
```yaml
# Should be:
app_location: "src/Web/bin/Release/net8.0/publish/wwwroot"

# If different, fix it
```

---

## 📸 Screenshots Help

If possible, copy the error text you see in GitHub Actions:

1. Select the error text
2. Right-click → Copy
3. Paste it when asking for help

---

## 💬 What to Say

**Good example:**
```
The GitHub Actions workflow failed at the "Build And Deploy" step.
Error: "AZURE_STATIC_WEB_APPS_API_TOKEN not found"
The site IS live and working though.
```

**Gives me everything needed to help!**

---

## 🆘 Need Help Right Now?

Tell me:
1. GitHub URL to your repo
2. The exact error message (copy/paste)
3. Whether your site loads in browser (yes/no)

---

**Bottom line: Even with the error, your site is LIVE. That's success!** 🎉
