# Quick GitHub Setup Guide

## 🚀 Fast Setup (5 minutes)

### Step 1: Create Repository on GitHub
1. Go to https://github.com/new
2. Repository name: `portfolio` (or any name)
3. Make it **PUBLIC** ✅
4. Click "Create repository"

### Step 2: Upload Files
**Easy Method - Using GitHub Web:**
1. In your new repository, click "Add file" → "Upload files"
2. Drag ALL files from your project folder:
   - `index.html`
   - `styles.css`
   - `CNAME` (important!)
   - `README.md`
   - `assets/` folder (if you have one)
3. Click "Commit changes"

### Step 3: Enable GitHub Pages
1. Go to **Settings** tab in your repository
2. Click **Pages** in left sidebar
3. Under "Source":
   - Select: **Deploy from a branch**
   - Branch: **main** (or master)
   - Folder: **/ (root)**
4. Click **Save**

✅ Your site is now live at: `https://YOUR_USERNAME.github.io/REPO_NAME/`

### Step 4: Connect Your Domain (saipraveen.live)

**At Your Domain Registrar (GoDaddy, Namecheap, etc.):**

Add these DNS records:

**A Records (4 records):**
```
Type: A
Host: @
Value: 185.199.108.153
TTL: 3600

Type: A
Host: @
Value: 185.199.109.153
TTL: 3600

Type: A
Host: @
Value: 185.199.110.153
TTL: 3600

Type: A
Host: @
Value: 185.199.111.153
TTL: 3600
```

**CNAME Record (1 record):**
```
Type: CNAME
Host: www
Value: YOUR_USERNAME.github.io
TTL: 3600
```
*(Replace YOUR_USERNAME with your GitHub username)*

### Step 5: Configure Custom Domain in GitHub
1. Go to repository **Settings** → **Pages**
2. Under "Custom domain", type: `saipraveen.live`
3. Click **Save**
4. Wait 24-48 hours for DNS to propagate
5. After propagation, check **"Enforce HTTPS"**

## ✅ Done!

Your website will be available at:
- `https://saipraveen.live`
- `https://www.saipraveen.live`

## 🔧 Using Git Command Line (Alternative)

If you prefer command line:

```bash
# Navigate to your project folder
cd "C:\Users\saipr\Desktop\To do list generator"

# Initialize git
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit"

# Add GitHub remote (replace with your repo URL)
git remote add origin https://github.com/YOUR_USERNAME/REPO_NAME.git

# Push to GitHub
git branch -M main
git push -u origin main
```

## 📝 Important Notes

1. **CNAME file must be in root directory** - Already created for you ✅
2. **Repository must be PUBLIC** for free GitHub Pages
3. **DNS propagation takes 24-48 hours** - Be patient!
4. **HTTPS will be available** after DNS propagates

## 🆘 Need Help?

- GitHub Pages Docs: https://docs.github.com/en/pages
- Check DNS: https://www.whatsmydns.net/#A/saipraveen.live
- GitHub Support: https://support.github.com

---

**Your portfolio is ready to go live! 🎉**

