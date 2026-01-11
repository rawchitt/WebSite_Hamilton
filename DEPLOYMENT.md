# Deployment Guide for Vercel

This guide will help you deploy your Lewis Hamilton website to Vercel.

## Prerequisites

1. A [Vercel account](https://vercel.com/signup) (free)
2. [Git](https://git-scm.com/) installed on your computer
3. A [GitHub](https://github.com/) account (recommended)

## Method 1: Deploy via GitHub (Recommended)

### Step 1: Initialize Git Repository (if not already done)

```bash
cd "c:\Clubs AND Chapters\Vinnovate Project\Website_Project"
git init
git add .
git commit -m "Initial commit - Lewis Hamilton website"
```

### Step 2: Create GitHub Repository

1. Go to [GitHub](https://github.com/new)
2. Create a new repository (e.g., `lewis-hamilton-website`)
3. **Do NOT** initialize with README, .gitignore, or license
4. Copy the repository URL

### Step 3: Push to GitHub

```bash
git remote add origin https://github.com/YOUR_USERNAME/lewis-hamilton-website.git
git branch -M main
git push -u origin main
```

### Step 4: Deploy on Vercel

1. Go to [Vercel Dashboard](https://vercel.com/dashboard)
2. Click **"Add New Project"**
3. Click **"Import Git Repository"**
4. Select your GitHub repository
5. Configure project:
   - **Framework Preset**: Other
   - **Root Directory**: `./` (leave as default)
   - **Build Command**: Leave empty or use `echo 'Static site'`
   - **Output Directory**: Leave empty or use `./`
6. Click **"Deploy"**

Your site will be live in ~30 seconds! 🎉

## Method 2: Deploy via Vercel CLI

### Step 1: Install Vercel CLI

```bash
npm install -g vercel
```

### Step 2: Login to Vercel

```bash
vercel login
```

### Step 3: Deploy

Navigate to your project directory and run:

```bash
cd "c:\Clubs AND Chapters\Vinnovate Project\Website_Project"
vercel
```

Follow the prompts:
- Set up and deploy? **Y**
- Which scope? Select your account
- Link to existing project? **N**
- Project name? `lewis-hamilton-website` (or your choice)
- In which directory is your code located? `./`

### Step 4: Deploy to Production

```bash
vercel --prod
```

## Method 3: Drag & Drop (Quickest)

1. Go to [Vercel Dashboard](https://vercel.com/dashboard)
2. Click **"Add New Project"**
3. Drag and drop your project folder
4. Wait for deployment to complete

**Note**: This method doesn't support automatic updates when you make changes.

## Post-Deployment

### Custom Domain (Optional)

1. Go to your project in Vercel Dashboard
2. Click **"Settings"** → **"Domains"**
3. Add your custom domain
4. Follow DNS configuration instructions

### Environment Variables (If needed in future)

1. Go to **"Settings"** → **"Environment Variables"**
2. Add any API keys or secrets
3. Redeploy for changes to take effect

### Automatic Deployments

When using GitHub integration:
- Every push to `main` branch = Production deployment
- Every pull request = Preview deployment

## Troubleshooting

### Issue: 404 on page refresh
**Solution**: The `vercel.json` file handles this with proper routing.

### Issue: Assets not loading
**Solution**: Ensure all paths in HTML/CSS/JS are relative (no leading `/` for local files).

### Issue: CORS errors
**Solution**: Vercel automatically handles CORS for static sites.

## Your Deployment URLs

After deployment, you'll get:
- **Production URL**: `https://your-project-name.vercel.app`
- **Preview URLs**: Unique URL for each deployment

## Updating Your Site

### Via GitHub:
```bash
git add .
git commit -m "Update content"
git push
```
Vercel will automatically redeploy!

### Via CLI:
```bash
vercel --prod
```

## Support

- [Vercel Documentation](https://vercel.com/docs)
- [Vercel Support](https://vercel.com/support)

---

**Ready to deploy?** Choose your preferred method above and follow the steps! 🚀
