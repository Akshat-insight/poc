# Advanced Configuration Examples

This file contains advanced configurations for Azure Static Web Apps.

## Using Different Build Presets

If GitHub Actions doesn't auto-detect your setup, you can manually configure it.

### Example: Custom Build Configuration

In Azure Portal → Settings → Build Configuration:

```yaml
App build command: dotnet publish -c Release -o ./dist src/Web/Web.csproj
Output location: dist/wwwroot
```

---

## API Configuration Examples

### Example 1: Connect to External API

If your backend is hosted separately, update your frontend API calls:

**Current (won't work):**
```javascript
fetch('/api/products')
```

**Updated (for external backend):**
```javascript
const API_BASE = 'https://your-api.azurewebsites.net';
fetch(`${API_BASE}/api/products`)
```

### Example 2: CORS Configuration for Backend

If backend is on App Service, configure CORS:

```csharp
// In PublicApi Startup
services.AddCors(options =>
{
    options.AddPolicy("AllowStaticWebApp", builder =>
        builder.WithOrigins("https://your-static-app.azurestaticapps.net")
               .AllowAnyMethod()
               .AllowAnyHeader());
});

app.UseCors("AllowStaticWebApp");
```

---

## Advanced staticwebapp.config.json Examples

### Example 1: Fallback Routes with Regex

```json
{
  "routes": [
    {
      "route": "/api/*",
      "rewrite": "https://your-backend-api.azurewebsites.net/api/*",
      "statusCode": 200
    },
    {
      "route": "/*",
      "serve": "/index.html",
      "statusCode": 200
    }
  ],
  "responseOverrides": {
    "404": {
      "rewrite": "/404.html",
      "statusCode": 404
    }
  }
}
```

### Example 2: Environment-Specific Routes

```json
{
  "routes": [
    {
      "route": "/index.html",
      "headers": {
        "Cache-Control": "no-cache"
      }
    },
    {
      "route": "/*.{css,js}",
      "headers": {
        "Cache-Control": "max-age=31536000"
      }
    }
  ]
}
```

### Example 3: Custom Error Pages

```json
{
  "responseOverrides": {
    "400": {
      "rewrite": "/errors/400.html",
      "statusCode": 400
    },
    "404": {
      "rewrite": "/errors/404.html"
    },
    "403": {
      "rewrite": "/errors/403.html"
    },
    "401": {
      "redirect": "/login",
      "statusCode": 302
    }
  }
}
```

---

## GitHub Actions Workflow Customizations

### Example 1: Deploy Only on Specific Changes

```yaml
on:
  push:
    branches:
      - main
    paths:
      - 'src/Web/**'
      - '.github/workflows/azure-static-web-app-deploy.yml'
```

### Example 2: Add Environment Variables

```yaml
env:
  DOTNET_VERSION: '8.0.x'
  BUILD_CONFIG: 'Release'

steps:
  - name: Build Web App
    run: |
      cd src/Web
      dotnet publish -c ${{ env.BUILD_CONFIG }} -o ${{ github.workspace }}/build/output
```

### Example 3: Multiple Environments (Staging/Production)

```yaml
name: Deploy to Azure Static Web Apps

on:
  push:
    branches:
      - main
      - staging

jobs:
  build_and_deploy:
    runs-on: ubuntu-latest
    steps:
      # ... build steps ...

      - name: Deploy to Production
        if: github.ref == 'refs/heads/main'
        uses: Azure/static-web-apps-deploy@v1
        with:
          azure_static_web_apps_api_token: ${{ secrets.AZURE_STATIC_WEB_APPS_API_TOKEN_PROD }}

      - name: Deploy to Staging
        if: github.ref == 'refs/heads/staging'
        uses: Azure/static-web-apps-deploy@v1
        with:
          azure_static_web_apps_api_token: ${{ secrets.AZURE_STATIC_WEB_APPS_API_TOKEN_STAGING }}
```

---

## Optimization Tips

### 1. Enable CDN Caching

In Azure Portal → Static Web App → Settings → Caching:

```json
{
  "routes": [
    {
      "route": "/*.{jpg,jpeg,png,gif,svg,webp}",
      "headers": {
        "Cache-Control": "max-age=31536000, immutable"
      }
    },
    {
      "route": "/*.{css,js}",
      "headers": {
        "Cache-Control": "max-age=31536000"
      }
    }
  ]
}
```

### 2. Gzip Compression

Enabled by default, but verify in portal settings.

### 3. Image Optimization

Before deployment, optimize images:

```bash
# Using ImageMagick
convert large-image.png -quality 85 optimized-image.jpg

# Using built-in tools
dotnet publish -c Release /p:PublishTrimmed=true
```

---

## Authentication with Azure AD

If you need to protect your static app:

### Using Azure Static Web Apps Auth

```json
{
  "auth": {
    "identityProviders": {
      "azureActiveDirectory": {
        "userDetailsClaim": "oid",
        "registration": {
          "openIdIssuer": "https://login.microsoftonline.com/{TENANT_ID}/v2.0",
          "clientIdSettingName": "AZURE_CLIENT_ID",
          "clientSecretSettingName": "AZURE_CLIENT_SECRET"
        }
      }
    }
  },
  "routes": [
    {
      "route": "/admin/*",
      "allowedRoles": ["admin"]
    }
  ]
}
```

---

## Monitoring and Diagnostics

### Enable Application Insights

1. Go to Static Web App → Settings → Monitoring
2. Create or link Application Insights resource
3. View telemetry in Azure Portal

### GitHub Actions Debugging

Add debug logging to workflow:

```yaml
- name: Enable Debug Logging
  run: |
    echo "::group::Debug Information"
    dotnet --version
    pwd
    ls -la
    echo "::endgroup::"
```

---

## Troubleshooting Checklist

- [ ] `staticwebapp.config.json` is in repository root
- [ ] GitHub Actions workflow file is in `.github/workflows/`
- [ ] `.NET` project builds locally: `dotnet build`
- [ ] Deployment token is added to GitHub secrets
- [ ] Output folder path in workflow matches actual build output
- [ ] Browser cache is cleared (Ctrl+Shift+Delete)
- [ ] Check Azure Portal Activity Log for deployment errors
- [ ] Review GitHub Actions run logs for build failures

---

## References

- [Static Web Apps Configuration Docs](https://learn.microsoft.com/en-us/azure/static-web-apps/configuration)
- [GitHub Actions for SWA](https://learn.microsoft.com/en-us/azure/static-web-apps/github-actions-workflow)
- [Azure Static Web Apps Best Practices](https://learn.microsoft.com/en-us/azure/static-web-apps/best-practices)
- [Networking with Static Web Apps](https://learn.microsoft.com/en-us/azure/static-web-apps/networking)
