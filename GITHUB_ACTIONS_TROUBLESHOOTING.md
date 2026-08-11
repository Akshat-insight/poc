# 🔍 Troubleshooting: GitHub Actions Failed But Site is Live

## Understanding This Situation

**What happened:**
- ✅ Static Web App resource created successfully
- ✅ Files deployed and site is LIVE
- ⚠️ GitHub Actions workflow showed an error

**Why this happens:**
- Azure Static Web Apps can fail a GitHub Actions step BUT still deploy
- The deployment itself succeeded, but a secondary step failed
- This is actually common and usually not a critical issue

---

## 🔧 How to Check What Failed

### Step 1: View GitHub Actions Logs

1. Go to your GitHub repository
2. Click **"Actions"** tab
3. Click the most recent workflow run
4. Scroll down to see which step failed
5. Click the failing step to expand it

### Common Failures (and fixes below)

---

## 🐛 Common Issues & Fixes

### Issue 1: Build Step Failed
**Error**: `dotnet publish failed`

**Cause**: Build configuration issue

**Fix**:
```powershell
# Test locally first
cd src/Web
dotnet clean
dotnet build -c Release
dotnet publish -c Release -o ./publish
```

If this fails locally, fix the error, then:
```
git add .
git commit -m "Fix build issue"
git push origin main
```

---

### Issue 2: Deploy Step Failed (But Site Still Deployed)
**Error**: `Azure Static Web Apps deploy failed`

**Why Site Still Works**: Azure deployed the files but had an issue closing the workflow

**Fix Options**:

**Option A: Check Deployment Token**
1. Azure Portal → Your Static Web App
2. Settings → Configuration
3. Copy **Deployment Token**
4. GitHub → Settings → Secrets → Update `AZURE_STATIC_WEB_APPS_API_TOKEN`
5. Push an empty commit:
```powershell
git commit --allow-empty -m "Retry deployment"
git push origin main
```

**Option B: Update Workflow File**
```yaml
# Replace in .github/workflows/azure-static-web-app-deploy.yml:
- name: Build And Deploy
  uses: Azure/static-web-apps-deploy@v1
  with:
    azure_static_web_apps_api_token: ${{ secrets.AZURE_STATIC_WEB_APPS_API_TOKEN }}
    repo_token: ${{ secrets.GITHUB_TOKEN }}
    action: "upload"
    app_location: "src/Web/bin/Release/net8.0/publish/wwwroot"
    output_location: ""
    skip_app_build: true
```

---

### Issue 3: .NET Version Mismatch
**Error**: `dotnet command not found` or version error

**Fix**: Update workflow to specify .NET version
```yaml
- name: Setup .NET
  uses: actions/setup-dotnet@v3
  with:
    dotnet-version: '8.0.x'
```

---

### Issue 4: App Location Path Wrong
**Error**: `Could not find app to upload`

**Fix**: Verify path in workflow matches your project
```yaml
app_location: "src/Web/bin/Release/net8.0/publish/wwwroot"
# Should be the actual output path from dotnet publish
```

---

## ✅ Verify Your Site is Actually Working

### Step 1: Test the Live URL
1. Get URL from Azure Portal
2. Open in browser
3. Check:
   - [ ] Page loads
   - [ ] Images display
   - [ ] CSS styling works
   - [ ] JavaScript functions work
   - [ ] Press F12 (console) - any critical errors?

### Step 2: Check for Common Issues
```
Common Problems:
❌ 404 errors = routing issue (check staticwebapp.config.json)
❌ No styling = CSS path issue
❌ API errors = backend not deployed (expected)
❌ Blank page = content not deployed correctly
```

---

## 🔧 Common Workflow Fixes

### Fix 1: Correct Workflow File

Replace entire `.github/workflows/azure-static-web-app-deploy.yml` with:

```yaml
name: Azure Static Web Apps CI/CD

on:
  push:
    branches:
      - main
  pull_request:
    types: [opened, synchronize, reopened, closed]
    branches:
      - main

jobs:
  build_and_deploy_job:
    if: github.event_name == 'push' || (github.event_name == 'pull_request' && github.event.action != 'closed')
    runs-on: ubuntu-latest
    name: Build and Deploy Job
    steps:
      - uses: actions/checkout@v3
        with:
          submodules: true

      - name: Setup .NET
        uses: actions/setup-dotnet@v3
        with:
          dotnet-version: '8.0.x'

      - name: Restore dependencies
        run: dotnet restore

      - name: Build
        run: dotnet build -c Release --no-restore

      - name: Publish
        run: dotnet publish src/Web -c Release -o ${{ github.workspace }}/publish

      - name: Upload Artifacts
        uses: actions/upload-artifact@v3
        with:
          name: build-artifacts
          path: ${{ github.workspace }}/publish/wwwroot

      - name: Deploy to Azure Static Web Apps
        id: builddeploy
        uses: Azure/static-web-apps-deploy@v1
        with:
          azure_static_web_apps_api_token: ${{ secrets.AZURE_STATIC_WEB_APPS_API_TOKEN }}
          repo_token: ${{ secrets.GITHUB_TOKEN }}
          action: "upload"
          app_location: "${{ github.workspace }}/publish/wwwroot"
          output_location: ""
          skip_app_build: true
          skip_api_build: true

  close_pull_request_job:
    if: github.event_name == 'pull_request' && github.event.action == 'closed'
    runs-on: ubuntu-latest
    name: Close Pull Request Job
    steps:
      - name: Close Pull Request
        id: closepullrequest
        uses: Azure/static-web-apps-deploy@v1
        with:
          azure_static_web_apps_api_token: ${{ secrets.AZURE_STATIC_WEB_APPS_API_TOKEN }}
          action: "close"
```

Then push:
```powershell
git add .github/workflows/azure-static-web-app-deploy.yml
git commit -m "Fix GitHub Actions workflow"
git push origin main
```

---

## 🎯 Step-by-Step Debugging

### Step 1: Check GitHub Actions Logs
```
1. GitHub repo → Actions tab
2. Click latest workflow run
3. Expand "Build and Deploy Job"
4. Look for red ❌ or yellow ⚠️
5. Read the error message
```

### Step 2: Check Azure Deployment Status
```
1. Azure Portal → Your Static Web App
2. Click "Deployments"
3. Check status of latest deployment
4. Click to view details
```

### Step 3: Test App Locally
```powershell
cd src/Web
dotnet build -c Release
dotnet publish -c Release -o ./publish

# Check if wwwroot has content
Get-ChildItem ./bin/Release/net8.0/publish/wwwroot
# Should show index.html, css/, js/, etc.
```

### Step 4: Verify Configuration Files
```
1. Check staticwebapp.config.json exists in root
2. Check .github/workflows/azure-static-web-app-deploy.yml exists
3. Verify app_location path is correct
```

---

## 💡 Quick Fixes (Most Common)

### Fix #1: Regenerate Deployment Token
```
Azure Portal → Static Web App → Settings → Configuration
Copy token → GitHub → Settings → Secrets → AZURE_STATIC_WEB_APPS_API_TOKEN
```

### Fix #2: Retry Deployment
```powershell
git commit --allow-empty -m "Retry deployment"
git push origin main
```

### Fix #3: Update .NET Version
In workflow file:
```yaml
dotnet-version: '8.0.x'  # Make sure this is correct
```

### Fix #4: Check Paths
In workflow file, verify:
```yaml
app_location: "src/Web/bin/Release/net8.0/publish/wwwroot"
# Must match your actual build output
```

---

## 🚀 The Good News

✅ **Your site IS live and working**
✅ **Files are deployed to Azure**
✅ **The workflow issue is likely minor**
✅ **Easy to fix and retry**

---

## 📋 Verification Checklist

After you fix the workflow:

- [ ] GitHub Actions shows green checkmark
- [ ] Azure Portal shows "Succeeded" status
- [ ] Site loads in browser without 404
- [ ] CSS/styling displays correctly
- [ ] Images load properly
- [ ] Browser console has no critical errors

---

## ❓ What to Check First

1. **Most common**: Deployment token expired or wrong
   - Fix: Regenerate token in Azure Portal

2. **Second most common**: App location path incorrect
   - Fix: Verify `app_location` matches actual output

3. **Third most common**: .NET version mismatch
   - Fix: Update to dotnet-version: '8.0.x'

---

## 🎉 Remember

Even though GitHub Actions shows an error, **your app is live and working**.

The error is likely:
- ✅ A workflow warning (not critical)
- ✅ An authentication token issue (easily fixed)
- ✅ A path configuration issue (easily fixed)

**None of these affect your live site.**

---

## Next Steps

1. **Check GitHub Actions logs** to see specific error
2. **Apply appropriate fix** from options above
3. **Push a new commit** to retry workflow
4. **Verify green checkmark** in GitHub Actions
5. **Confirm site still works** in browser

---

**Would you like help with any specific error message from GitHub Actions?**
