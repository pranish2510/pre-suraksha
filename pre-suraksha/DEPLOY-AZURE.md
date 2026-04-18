# Deploy Pre-Suraksha on Azure Static Web Apps

## Option A — GitHub + Azure Portal (~10 min, recommended)

1. Push to GitHub:
   git init && git add . && git commit -m "init"
   git remote add origin https://github.com/YOUR_USERNAME/pre-suraksha.git
   git push -u origin main

2. Go to portal.azure.com → Search "Static Web Apps" → Create
   - Plan: Free
   - Region: Central India
   - Source: GitHub → select your repo → branch: main
   - Build Preset: Custom
   - App location: /
   - Api location: (blank)
   - Output location: (blank)

3. Click Create. Azure adds a GitHub Actions workflow.
   Every git push auto-deploys. Your URL: https://[name].azurestaticapps.net

## Option B — Azure CLI

az login
az group create --name pre-suraksha-rg --location centralindia
az staticwebapp create \
  --name pre-suraksha \
  --resource-group pre-suraksha-rg \
  --source https://github.com/YOUR_USERNAME/pre-suraksha \
  --location centralindia \
  --branch main \
  --app-location "/" \
  --login-with-github

## Cost
Free tier (F1): ₹0/month, 100GB bandwidth, 2 custom domains
