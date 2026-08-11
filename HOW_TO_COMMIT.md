# How to Commit Files to GitHub

## Quick Summary
1. **Stage** files → **Commit** with message → **Push** to GitHub

---

## Option 1: Visual Studio (Easiest) 🎯

### Step 1: Open Git Changes Panel
- Click **View** → **Git Changes** (or press **Ctrl+0, Ctrl+G**)
- A panel opens on the right side

### Step 2: Stage Files
- You'll see all modified files listed
- Click **"+"** next to each file to stage it (or click **Stage All**)
  - Files turn from red to green when staged
  - Or right-click → **Stage**

### Step 3: Add Commit Message
- In the **Commit Message** box at the top, type a message:
  ```
  Add Azure Static Web Apps configuration and deployment automation
  ```

### Step 4: Commit
- Click **Commit All** button (or press **Ctrl+K, Ctrl+C**)
- Files are now committed locally

### Step 5: Push to GitHub
- Click **Push** button (or in Git menu → **Push**)
- Files upload to your GitHub repository

---

## Option 2: Command Line (PowerShell) 💻

Open **PowerShell** in your project folder:

```powershell
# Navigate to your project
cd C:\Users\DELL\Downloads\eShopOnWeb-main\eShopOnWeb-main

# Check status of changes
git status

# Stage all files
git add .

# Or stage specific files
git add staticwebapp.config.json
git add AZURE_DEPLOYMENT_GUIDE.md
git add .github/workflows/azure-static-web-app-deploy.yml
git add AZURE_STATIC_WEB_APP_SETUP.md
git add ADVANCED_AZURE_CONFIG.md

# Verify staged files
git status

# Create commit with message
git commit -m "Add Azure Static Web Apps configuration and deployment automation"

# Push to GitHub (main branch)
git push origin main
```

---

## Step-by-Step Walkthrough (Visual Studio)

### 1️⃣ Open Git Changes
```
Menu: View → Git Changes
```
![Alt text: Git Changes appears on right panel]

### 2️⃣ You'll See This:
```
📋 Changes (Unstaged)
  ├── staticwebapp.config.json
  ├── AZURE_DEPLOYMENT_GUIDE.md
  ├── AZURE_STATIC_WEB_APP_SETUP.md
  ├── ADVANCED_AZURE_CONFIG.md
  └── .github/workflows/azure-static-web-app-deploy.yml
```

### 3️⃣ Click Stage All
- Green checkmark appears next to all files

### 4️⃣ Type Commit Message
```
Add Azure Static Web Apps configuration and deployment automation
```

### 5️⃣ Click "Commit All"

### 6️⃣ Click "Push"
- Files upload to GitHub ✅

---

## Verification

After pushing, verify on GitHub:

1. Go to https://github.com/YOUR_USERNAME/eShopOnWeb-main
2. You should see:
   - New files in repository
   - Latest commit message
   - Timestamp showing when pushed

---

## If You Get Errors

### Error: "Please configure your Git identity"
```powershell
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### Error: "Permission denied"
- Check if GitHub credentials are configured
- You may need to generate a Personal Access Token:
  1. Go to GitHub → Settings → Developer settings → Personal access tokens
  2. Generate new token with `repo` scope
  3. Use token as password when prompted

### Error: "Nothing to commit"
- Files might already be committed
- Run: `git status` to check

---

## Commit Message Tips

Good commit messages help track changes:

✅ **Good:**
```
Add Azure Static Web Apps configuration and CI/CD automation
```

✅ **Also Good:**
```
feat: Add Azure Static Web Apps deployment setup
- Add staticwebapp.config.json for routing config
- Add GitHub Actions workflow for CI/CD
- Add deployment guides and documentation
```

❌ **Avoid:**
```
update
fix stuff
changes
```

---

## See Your Commits

After pushing, view them:

**In Visual Studio:**
- View → Git Repository → Outgoing/Incoming

**On GitHub:**
- Go to your repo → Commits tab

---

## What Happens Next?

After you push to GitHub:
1. ✅ GitHub Actions workflow triggers automatically
2. ✅ Creates preview deployment
3. ✅ You can see build status in repo → Actions tab

---

## Quick Reference

| Action | Visual Studio | Command Line |
|--------|--------------|--------------|
| Stage files | Click **+** or **Stage All** | `git add .` |
| Commit | Click **Commit All** | `git commit -m "message"` |
| Push | Click **Push** | `git push origin main` |
| View status | **Git Changes** panel | `git status` |
| View history | **Git Repository** → **Commits** | `git log` |

---

**Now commit your files and move to Azure Portal! 🚀**
