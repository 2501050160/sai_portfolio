# Deployment Guide - saipraveen.live

## Quick Setup Checklist

- [ ] Create GitHub repository
- [ ] Upload all files to GitHub
- [ ] Enable GitHub Pages in repository settings
- [ ] Configure DNS records at domain registrar
- [ ] Add CNAME file to repository
- [ ] Wait for DNS propagation (24-48 hours)
- [ ] Enable HTTPS in GitHub Pages settings

## Detailed Steps

### 1. GitHub Repository Setup

1. **Create Repository**
   - Go to https://github.com/new
   - Repository name: `portfolio` (or your preferred name)
   - Visibility: **Public** (required for free GitHub Pages)
   - Click "Create repository"

2. **Upload Files**
   - Use GitHub web interface or Git commands
   - Ensure `CNAME` file is included
   - Ensure `index.html` is in root directory

3. **Enable GitHub Pages**
   - Repository → Settings → Pages
   - Source: Deploy from a branch
   - Branch: `main` / `master`
   - Folder: `/ (root)`
   - Save

### 2. Domain DNS Configuration

At your domain registrar (GoDaddy, Namecheap, etc.):

**Add A Records (for saipraveen.live):**
```
A    @    185.199.108.153
A    @    185.199.109.153
A    @    185.199.110.153
A    @    185.199.111.153
```

**Add CNAME Record (for www.saipraveen.live):**
```
CNAME    www    YOUR_USERNAME.github.io
```

Replace `YOUR_USERNAME` with your GitHub username.

### 3. GitHub Pages Custom Domain

1. Repository → Settings → Pages
2. Custom domain: `saipraveen.live`
3. Check "Enforce HTTPS" (after DNS propagates)
4. Save

### 4. Verify Setup

1. Check DNS: https://www.whatsmydns.net/#A/saipraveen.live
2. Wait 24-48 hours for full propagation
3. Visit https://saipraveen.live

## Common Issues

**Issue: Domain shows "Not yet provisioned"**
- Solution: Wait for DNS propagation (can take 24-48 hours)

**Issue: HTTPS not available**
- Solution: Wait for DNS to fully propagate, then enable in GitHub settings

**Issue: Site shows 404**
- Solution: Ensure `index.html` is in root directory and GitHub Pages is enabled

**Issue: CNAME file not working**
- Solution: Ensure file is named exactly `CNAME` (uppercase) and is in root directory

## Testing Locally

Before deploying, test locally:

1. Open `index.html` in browser
2. Or use a local server:
   ```bash
   # Python
   python -m http.server 8000
   
   # Node.js
   npx serve
   ```

## Maintenance

- Keep repository public for free GitHub Pages
- Update files and push to GitHub for automatic deployment
- Check GitHub Pages status in repository Settings → Pages

