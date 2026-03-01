# Quick Setup Guide

## ✅ Folder Structure Created!

Your project is now set up with Navy+White theme.

## 📁 Structure Overview
```
✓ index.html - Main website (ready to view)
✓ assets/css/ - Styles with Navy+White theme
✓ assets/js/ - All JavaScript files
✓ assets/images/ - Organized image folders
✓ assets/videos/ - Video folder
```

## 🚀 Next Steps

### 1. View the Website
Simply open `index.html` in your browser to see the basic structure.

### 2. Set Up Web3Forms
1. Go to https://web3forms.com
2. Sign up and create a form
3. Copy your Access Key
4. Replace `YOUR_WEB3FORMS_ACCESS_KEY` in `index.html` (line 115)

### 3. Update WhatsApp Number
In `index.html` (line 149), replace `919876543210` with your actual number:
```html
https://wa.me/91XXXXXXXXXX
```

### 4. Add Your Content
- **Logo**: Add to `assets/images/logo/`
- **Hero Image/Video**: Add to `assets/images/hero/`
- **Project Images**: Add to `assets/images/projects/project-1/`, etc.
- **Gallery**: Add to `assets/images/gallery/`

### 5. Upload to Cloudinary (Optional)
For better performance:
1. Sign up at https://cloudinary.com
2. Upload images/videos
3. Replace local paths with Cloudinary URLs

### 6. Initialize Git & Deploy
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin YOUR_GITHUB_REPO_URL
git push -u origin main
```

Then enable GitHub Pages in repository settings.

## 🎨 Theme Colors (Navy+White)
- Primary: #1E3A8A (Navy Blue)
- Secondary: #FFFFFF (White)
- Accent: #3B82F6 (Light Blue)

## 📝 To Customize
1. Edit content in `index.html`
2. Modify colors in `assets/css/style.css`
3. Add project details in Projects section
4. Add gallery images

## 🔗 Important Links
- Web3Forms: https://web3forms.com
- Cloudinary: https://cloudinary.com
- Tailwind Docs: https://tailwindcss.com/docs
- GitHub Pages: https://pages.github.com

## ✨ Features Included
✓ Responsive navigation
✓ Smooth scrolling
✓ Mobile menu
✓ Contact form with Web3Forms
✓ WhatsApp integration
✓ AOS animations
✓ Navy+White theme
✓ SEO-ready structure
