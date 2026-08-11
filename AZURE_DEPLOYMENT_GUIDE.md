# Azure Static Web Apps Deployment Guide - eShopOnWeb

## Step-by-Step Instructions to Deploy to Azure Portal

### Prerequisites
- Azure subscription active
- GitHub account with your repository
- Code changes committed and pushed

---

## Step 1: Create Static Web App in Azure Portal

### 1.1 Navigate to Azure Portal
1. Go to [Azure Portal](https://portal.azure.com)
2. Sign in with your Azure account
3. Click **"+ Create a resource"** button

### 1.2 Search and Create
1. Search for **"Static Web App"**
2. Click on **"Static Web App"** from Microsoft
3. Click **"Create"**

### 1.3 Fill in Basic Information
| Field | Value |
|-------|-------|
| **Subscription** | Select your subscription |
| **Resource Group** | Create new or select existing (e.g., `eShopOnWeb-rg`) |
| **Name** | `eshoponweb-static` (or your preferred name) |
| **Plan** | Free (sufficient for testing) or Standard (for production) |
| **Region** | Select closest to your location (e.g., `East US`, `West Europe`) |

---

## Step 2: Connect GitHub Repository

### 2.1 GitHub Authentication
1. Click **"Sign in with GitHub"**
2. Authorize Azure Static Web Apps to access your repositories
3. Select your **Organization/Account**

### 2.2 Select Repository
1. Find and select your **eShopOnWeb** repository
2. Select **Branch**: `main` (or your deployment branch)

---

## Step 3: Configure Build Details

### 3.1 Build Presets
- **Build Presets**: `.NET`
- **App location**: `src/Web`
- **Output location**: Leave empty (will auto-detect `bin/Release/net8.0/publish/wwwroot`)

### 3.2 Custom Configuration
If prompted for custom build settings:
```
App location: src/Web
Output location: (leave empty)
```

---

## Step 4: Review and Create
1. Click **"Review + Create"**
2. Verify all settings
3. Click **"Create"**

Azure will create the resource and automatically trigger the first deployment.

---

## Step 5: Configure API Token (If Needed)

After creation, Azure provides an **API token**:

1. Go to **Settings → Configuration**
2. Copy the **Deployment Token**
3. Add to GitHub repository as secret:
   - Go to GitHub Repo → **Settings → Secrets and variables → Actions**
   - Click **"New repository secret"**
   - Name: `AZURE_STATIC_WEB_APPS_API_TOKEN`
   - Value: Paste the token from Azure

---

## Step 6: Monitor Deployment

### 6.1 GitHub Actions
1. Go to your GitHub repository
2. Click **"Actions"** tab
3. Watch the workflow run
4. Deployment should complete in 2-5 minutes

### 6.2 Azure Portal
1. Go to your Static Web App resource
2. Click **"Overview"**
3. View the **URL** of your deployed app
4. Example: `https://eshoponweb-static-abc123.azurestaticapps.net`

---

## Step 7: Test Your Deployment

1. Click the **URL** in Azure Portal overview
2. Your eShopOnWeb static content should load
3. Check browser console for any API errors (expected if backend isn't deployed)

---

## Step 8: Configure Custom Domain (Optional)

1. In Static Web App resource → **Custom domains**
2. Click **"Add"**
3. Enter your custom domain
4. Follow DNS configuration instructions
5. Verify domain ownership

---

## Troubleshooting

### Build Failures
- Check **GitHub Actions** logs for errors
- Verify all dependencies are installed
- Ensure `src/Web/Web.csproj` builds locally: `dotnet build`

### 404 Errors
- Check `staticwebapp.config.json` routing configuration
- Verify `wwwroot` folder has content after build
- Clear browser cache and try again

### API Endpoint Errors
- Static Web Apps cannot host backend APIs
- Configure API calls to external backend URL
- Use CORS configuration in backend if needed

### Slow Performance
- Consider upgrading from Free to Standard plan
- Enable CDN caching in Azure
- Optimize image sizes in wwwroot

---

## Next Steps

### For Production Deployment:
1. **Upgrade Plan**: Change from Free to Standard
2. **Custom Domain**: Add your domain name
3. **HTTPS**: Auto-enabled by Azure (*.azurestaticapps.net or custom domain)
4. **Backend API**: Deploy backend services separately (App Service, API Management, etc.)
5. **Environment Variables**: Configure staging/production slots

### For Full-Stack Deployment:
If you want to deploy the entire application (backend + database):
- Deploy **PublicApi** project to **Azure App Service**
- Deploy **SQL Database** to **Azure Database for SQL Server**
- Deploy **Web** frontend to **Static Web Apps**
- Configure CORS between services

---

## Important Notes

⚠️ **This deployment hosts ONLY static assets** (HTML, CSS, JS, images from wwwroot)
- Razor Pages won't render dynamically
- Backend APIs must be hosted separately
- For dynamic content, consider Azure App Service instead

📝 **Recommended Architecture**:
```
Static Web Apps (Frontend HTML/CSS/JS)
        ↓
    API Calls ↓
Azure App Service (Backend .NET API)
        ↓
Azure SQL Database (Data)
```

---

## Documentation Links
- [Azure Static Web Apps Docs](https://learn.microsoft.com/en-us/azure/static-web-apps/)
- [GitHub Actions for Static Web Apps](https://learn.microsoft.com/en-us/azure/static-web-apps/github-actions-workflow)
- [Static Web App Configuration](https://learn.microsoft.com/en-us/azure/static-web-apps/configuration)
