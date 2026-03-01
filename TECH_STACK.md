# Sarvadhnya Layouts - Tech Stack & Architecture

## Tech Stack

### Frontend
- **HTML5** - Semantic structure
- **Tailwind CSS** (CDN) - Utility-first styling
- **Vanilla JavaScript** - Interactions & animations

### Form Handling
- **Web3Forms** - Contact form submission
  - No backend required
  - Email notifications
  - Spam protection
  - Free tier: 250 submissions/month

### Animation Libraries
- **AOS (Animate On Scroll)** - Scroll animations
- **Swiper.js** - Image galleries & sliders

### Media Hosting
- **Cloudinary** - Images & videos (Free: 25GB storage, 25GB bandwidth/month)

### Hosting
- **GitHub Pages** - Static site hosting

### Additional Tools
- **Google Maps Embed API** - Location maps
- **WhatsApp Business API** - Click-to-chat

---

## CDN Links

### Tailwind CSS
```html
<script src="https://cdn.tailwindcss.com"></script>
```

### AOS (Animate On Scroll)
```html
<link href="https://unpkg.com/aos@2.3.1/dist/aos.css" rel="stylesheet">
<script src="https://unpkg.com/aos@2.3.1/dist/aos.js"></script>
```

### Swiper.js
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/swiper@11/swiper-bundle.min.css">
<script src="https://cdn.jsdelivr.net/npm/swiper@11/swiper-bundle.min.js"></script>
```

---

## Web3Forms Setup

1. Sign up at: https://web3forms.com
2. Get your Access Key
3. Add to form:
```html
<input type="hidden" name="access_key" value="YOUR_ACCESS_KEY_HERE">
```

---

## Performance Optimizations

- Lazy loading images
- Compressed media via Cloudinary
- Minified CSS/JS (optional)
- Mobile-first responsive design
- Fast CDN delivery

---

## SEO Strategy

- Semantic HTML5 tags
- Meta tags (title, description, OG tags)
- Structured data (JSON-LD)
- Image alt attributes
- Location-based keywords
- Sitemap.xml
- robots.txt

---

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)
