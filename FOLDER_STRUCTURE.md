# Sarvadhnya Layouts - Folder Structure

```
sarvadhnya-layouts/
│
├── index.html                 # Main homepage
│
├── assets/
│   ├── css/
│   │   ├── style.css         # Custom styles (overrides)
│   │   └── animations.css    # Custom animations
│   │
│   ├── js/
│   │   ├── main.js           # Main JavaScript
│   │   ├── form.js           # Web3Forms handling
│   │   ├── gallery.js        # Swiper gallery init
│   │   └── animations.js     # AOS & scroll effects
│   │
│   ├── images/
│   │   ├── logo/
│   │   │   ├── logo.png
│   │   │   └── logo-white.png
│   │   │
│   │   ├── hero/
│   │   │   ├── hero-bg.jpg
│   │   │   └── hero-video.mp4
│   │   │
│   │   ├── projects/
│   │   │   ├── project-1/
│   │   │   │   ├── layout-plan.jpg
│   │   │   │   ├── gallery-1.jpg
│   │   │   │   └── gallery-2.jpg
│   │   │   │
│   │   │   ├── project-2/
│   │   │   └── project-3/
│   │   │
│   │   ├── gallery/
│   │   │   ├── drone-1.jpg
│   │   │   ├── drone-2.jpg
│   │   │   └── site-photos/
│   │   │
│   │   ├── icons/
│   │   │   ├── legal.svg
│   │   │   ├── location.svg
│   │   │   ├── growth.svg
│   │   │   └── support.svg
│   │   │
│   │   └── misc/
│   │       ├── favicon.ico
│   │       └── og-image.jpg
│   │
│   └── videos/
│       ├── hero-video.mp4
│       └── drone-footage.mp4
│
├── components/               # Reusable HTML snippets (optional)
│   ├── header.html
│   ├── footer.html
│   └── cta-buttons.html
│
├── docs/                    # Documentation
│   ├── BRD.md
│   ├── TECH_STACK.md
│   └── DEPLOYMENT.md
│
├── .gitignore
├── README.md
├── sitemap.xml
└── robots.txt
```

---

## File Descriptions

### Root Files
- **index.html** - Main landing page with all sections

### CSS Files
- **style.css** - Custom styles, Tailwind overrides, color theme
- **animations.css** - Custom keyframe animations

### JavaScript Files
- **main.js** - Navigation, smooth scroll, mobile menu
- **form.js** - Web3Forms integration & validation
- **gallery.js** - Swiper slider initialization
- **animations.js** - AOS initialization & custom scroll effects

### Image Organization
- **logo/** - Brand logos (color & white versions)
- **hero/** - Hero section backgrounds
- **projects/** - Project-specific images (organized by project)
- **gallery/** - General site gallery images
- **icons/** - SVG icons for features
- **misc/** - Favicon, OG images, etc.

---

## Notes

1. **Cloudinary Integration**: Upload heavy images/videos to Cloudinary and reference URLs in HTML
2. **Single Page**: All sections in index.html (no multi-page needed)
3. **Mobile-First**: Design for mobile, then scale up
4. **Git Ignore**: Add large files to .gitignore, use CDN links instead

---

## Deployment Checklist

- [ ] Push to GitHub repository
- [ ] Enable GitHub Pages (Settings > Pages)
- [ ] Set source to main branch
- [ ] Add custom domain (optional)
- [ ] Test all forms
- [ ] Verify WhatsApp links
- [ ] Check mobile responsiveness
- [ ] Run Lighthouse audit
- [ ] Submit sitemap to Google Search Console
