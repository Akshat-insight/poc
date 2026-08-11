# eShopOnWeb → Azure Static Web Apps - Quick Start

## ✅ What's Been Prepared for You

Your project is now ready to deploy to **Azure Static Web Apps**! Here's what we've created:

### 1. **staticwebapp.config.json** 📝
   - **Location**: Root of repository
   - **Purpose**: Configures routing, MIME types, and SPA fallback behavior
   - **Features**: 
     - Automatic routing fallback for single-page app navigation
     - Proper MIME types for fonts (.woff, .woff2, .eot, .ttf, .svg)
     - Asset caching exclusions

### 2. **GitHub Actions Workflow** 🚀
   - **Location**: `.github/workflows/azure-static-web-app-deploy.yml`
   - **Purpose**: Automates build and deployment to Azure
   - **Triggers**: On push to `main` branch
   - **Process**:
     1. Installs .NET 8.0
     2. Builds the Web project
     3. Publishes to Azure Static Web Apps
     4. Handles pull request previews

### 3. **Azure Deployment Guide** 📚
   - **Location**: `AZURE_DEPLOYMENT_GUIDE.md`
   - **Purpose**: Step-by-step instructions for Azure Portal setup
   - **Includes**:
     - How to create Static Web App resource
     - GitHub connection setup
     - Configuration steps
     - Troubleshooting tips
     - Architecture recommendations

---

## 🚀 Next Steps - Deploy to Azure Portal

### Quick Summary:
1. **Push code to GitHub** (if not already)
2. **Go to [Azure Portal](https://portal.azure.com)**
3. **Create Static Web App resource** (follow AZURE_DEPLOYMENT_GUIDE.md)
4. **Connect GitHub repository**
5. **GitHub Actions automatically builds and deploys** ✨

### For Detailed Instructions:
👉 **Open: `AZURE_DEPLOYMENT_GUIDE.md`** in your repository

---

## 📋 Project Structure

```
eShopOnWeb/
├── src/
│   ├── Web/                    ← Frontend assets (wwwroot)
│   ├── PublicApi/              ← Backend API (deploy separately)
│   ├── BlazorAdmin/            ← Admin interface
│   └── ...
├── staticwebapp.config.json    ← ✨ NEW: Azure config
├── AZURE_DEPLOYMENT_GUIDE.md   ← ✨ NEW: Deployment guide
├── .github/
│   └── workflows/
│       └── azure-static-web-app-deploy.yml  ← ✨ NEW: CI/CD
└── ...
```

---

## ⚠️ Important Notes

### What Gets Deployed
- **Static frontend content** from `src/Web/wwwroot/`
  - HTML, CSS, JavaScript
  - Images, fonts
  - Static assets

### What Doesn't Get Deployed
- Backend C# code (Razor Pages won't render)
- Database connections
- Server-side logic

### For Full-Stack App
If you need the backend API too:
1. Deploy **PublicApi** to **Azure App Service**
2. Deploy **Database** to **Azure SQL Database**
3. Configure CORS between services
4. Update API endpoints in frontend to point to backend

---

## 🔑 Required Secrets

When you create the Static Web App in Azure Portal:
- Azure will generate a **Deployment Token**
- Add it to GitHub as secret: `AZURE_STATIC_WEB_APPS_API_TOKEN`
- GitHub Actions workflow will use it automatically

---

## 💡 Tips for Success

1. **Test Locally First**
   ```bash
   cd src/Web
   dotnet build
   dotnet publish -c Release
   ```

2. **Check Build Logs**
   - GitHub → Actions tab → View workflow runs
   - Look for any build errors

3. **Browser Console**
   - After deployment, check browser console (F12) for errors
   - Static Web Apps can't host backend, so API calls may fail initially

4. **Staging URLs**
   - GitHub Actions creates preview URLs for pull requests
   - Perfect for testing before production

---

## 📞 Support Resources

- [Azure Static Web Apps Documentation](https://learn.microsoft.com/azure/static-web-apps/)
- [GitHub Actions Integration](https://learn.microsoft.com/azure/static-web-apps/github-actions-workflow)
- [Configuration Reference](https://learn.microsoft.com/azure/static-web-apps/configuration)

---

## 🎯 Recommended Next Steps

After deploying the frontend:

1. **Deploy Backend API**
   - Create Azure App Service for PublicApi
   - Deploy to SQL Database

2. **Connect Frontend to Backend**
   - Update API endpoints in frontend code
   - Configure CORS

3. **Add Custom Domain**
   - In Static Web App settings
   - Point your domain to Azure

4. **Enable Monitoring**
   - Azure Application Insights
   - GitHub Actions alerts

---

**Ready to deploy? Follow AZURE_DEPLOYMENT_GUIDE.md now! 🚀**
