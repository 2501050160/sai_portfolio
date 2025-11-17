# Sai Praveen - Portfolio Website

A modern, responsive portfolio website showcasing IoT projects, achievements, and professional experience.

## Features

- ✨ Beautiful animated background with floating orbs and particles
- 🎯 Organized project sections: Unique, Main, and Mini Projects
- 🖼️ Interactive project image preview on hover
- 📱 Fully responsive design
- ⚡ Smooth animations and transitions
- 🎨 Modern glassmorphism UI design

## Project Structure

```
├── index.html          # Main HTML file
├── styles.css          # All styles and animations
├── assets/            # Assets folder
│   └── achievements/  # Achievement images
├── CNAME              # Custom domain configuration
└── README.md          # This file
```

## GitHub Pages Setup

### Step 1: Create GitHub Repository

1. Go to [GitHub](https://github.com) and create a new repository
2. Name it `portfolio` or `saipraveen-portfolio` (or any name you prefer)
3. Make it **public** (required for free GitHub Pages)
4. Initialize with a README (optional)

### Step 2: Upload Files to GitHub

**Option A: Using GitHub Web Interface**
1. Click "Add file" → "Upload files"
2. Drag and drop all your project files
3. Commit the changes

**Option B: Using Git Command Line**
```bash
# Navigate to your project folder
cd "C:\Users\saipr\Desktop\To do list generator"

# Initialize git (if not already done)
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit - Portfolio website"

# Add your GitHub repository as remote (replace YOUR_USERNAME and REPO_NAME)
git remote add origin https://github.com/YOUR_USERNAME/REPO_NAME.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** tab
3. Scroll down to **Pages** section (left sidebar)
4. Under **Source**, select **Deploy from a branch**
5. Select **main** branch and **/ (root)** folder
6. Click **Save**

Your site will be available at: `https://YOUR_USERNAME.github.io/REPO_NAME/`

## Custom Domain Setup (saipraveen.live)

### Step 1: Configure DNS Records

Go to your domain registrar (where you purchased saipraveen.live) and add these DNS records:

**For Apex Domain (saipraveen.live):**
```
Type: A
Name: @
Value: 185.199.108.153
TTL: 3600

Type: A
Name: @
Value: 185.199.109.153
TTL: 3600

Type: A
Name: @
Value: 185.199.110.153
TTL: 3600

Type: A
Name: @
Value: 185.199.111.153
TTL: 3600
```

**For WWW Subdomain (www.saipraveen.live):**
```
Type: CNAME
Name: www
Value: YOUR_USERNAME.github.io
TTL: 3600
```

**Note:** Replace `YOUR_USERNAME` with your actual GitHub username.

### Step 2: Add CNAME File to Repository

The `CNAME` file is already created in this repository with:
```
saipraveen.live
www.saipraveen.live
```

Make sure this file is committed and pushed to your GitHub repository.

### Step 3: Configure GitHub Pages Custom Domain

1. Go to your repository **Settings** → **Pages**
2. Under **Custom domain**, enter: `saipraveen.live`
3. Check **Enforce HTTPS** (this will be available after DNS propagates)
4. Click **Save**

### Step 4: Wait for DNS Propagation

- DNS changes can take 24-48 hours to propagate
- You can check DNS propagation at: https://www.whatsmydns.net/
- Once propagated, your site will be available at `https://saipraveen.live`

## Updating Your Website

After making changes to your files:

```bash
# Add changes
git add .

# Commit
git commit -m "Description of changes"

# Push to GitHub
git push
```

GitHub Pages will automatically rebuild your site (usually takes 1-2 minutes).

## Troubleshooting

### Domain Not Working?
1. Verify DNS records are correct
2. Wait 24-48 hours for DNS propagation
3. Check if CNAME file is in the root of your repository
4. Ensure GitHub Pages is enabled in repository settings

### Images Not Loading?
1. Check image paths are correct
2. Ensure images are uploaded to GitHub
3. Use absolute URLs for external images

### HTTPS Not Available?
- Wait for DNS to fully propagate
- GitHub will automatically enable HTTPS once DNS is configured
- This can take up to 24 hours

## Support

For GitHub Pages documentation: https://docs.github.com/en/pages

For custom domain setup: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site

---

**Built with ❤️ by Dasari Sai Praveen**

