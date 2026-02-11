# Saif Shipping Website

A modern, professional shipping company website with a distinctive design featuring bold typography, smooth animations, and an industrial-yet-refined aesthetic.

## 🚀 Features

- **Responsive Design** - Works perfectly on desktop, tablet, and mobile
- **Interactive Tracking System** - Real-time shipment tracking with visual timeline
- **Quote Request Form** - Easy-to-use form for getting shipping quotes
- **Service Showcase** - Air Freight, Ground Transport, Ocean Freight, and Warehousing
- **Contact Form** - Direct communication channel with smooth UX
- **Smooth Animations** - Professional animations and transitions
- **SEO Friendly** - Semantic HTML structure

## 📁 Files Included

- `index.html` - Main HTML file with all page content
- `styles.css` - Complete styling with custom design system
- `script.js` - Interactive functionality and animations
- `README.md` - This file with instructions

## 🧪 How to Test Locally

### Option 1: Double-Click (Easiest)
1. Simply double-click the `index.html` file
2. It will open in your default web browser
3. Navigate through the site to test all features

### Option 2: Using a Local Server (Recommended)
Using a local server prevents CORS issues and mimics real hosting:

**Python (if installed):**
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```
Then visit: http://localhost:8000

**Node.js (if installed):**
```bash
npx serve
```

**VS Code:**
1. Install "Live Server" extension
2. Right-click `index.html`
3. Select "Open with Live Server"

## ✏️ How to Modify

### Change Company Name
Edit `index.html` and search for "SAIF" or "Saif" - replace with your company name.

### Change Colors
Edit `styles.css` at the top (CSS Variables section):
```css
:root {
    --primary: #d4af37;        /* Gold - Main brand color */
    --primary-dark: #b8941f;   /* Darker gold */
    --secondary: #1a1a1a;      /* Dark gray/black */
    --accent: #2d5f7e;         /* Blue accent */
}
```

### Change Contact Information
In `index.html`, search for:
- Phone: `+971 4 123 4567`
- Email: `info@saifshipping.com`
- Address: `Business Bay, Dubai, UAE`

### Modify Services
Find the "Services Section" in `index.html` (around line 100) and edit:
- Service titles
- Service descriptions
- Service features

### Update Tracking Demo
In `script.js`, modify the tracking result data (around line 40):
```javascript
// Change origin, destination, dates, etc.
```

## 🌐 How to Host Online

### Option 1: Free Hosting (For Testing)

**Netlify (Recommended):**
1. Go to https://netlify.com
2. Drag and drop all files (or the folder)
3. Get instant free hosting with HTTPS
4. Connect your domain in settings

**Vercel:**
1. Go to https://vercel.com
2. Sign up and import your project
3. Deploy with one click

**GitHub Pages:**
1. Create a GitHub account
2. Create a new repository
3. Upload all files
4. Enable GitHub Pages in settings

### Option 2: Paid Hosting (For Production)

**HostGator / Bluehost / SiteGround:**
1. Purchase hosting plan (~$3-10/month)
2. Get cPanel access
3. Upload files via File Manager or FTP:
   - Upload to `public_html` folder
   - Or upload to a subfolder

**Using File Manager:**
1. Log into cPanel
2. Open "File Manager"
3. Navigate to `public_html`
4. Upload `index.html`, `styles.css`, `script.js`

**Using FTP (FileZilla):**
1. Download FileZilla (free)
2. Get FTP credentials from hosting provider
3. Connect and upload files
4. Upload to `public_html` directory

### Option 3: Connect Your Domain (from Tasjeel)

Once your site is hosted:
1. Log into Tasjeel (tasjeel.ae)
2. Go to your domain management
3. Update nameservers to your hosting provider's nameservers
   - Example for Netlify: `dns1.p01.nsone.net` and `dns2.p01.nsone.net`
   - Your hosting provider will give you specific nameservers
4. Wait 24-48 hours for DNS propagation

## 🎨 Customization Ideas

### Add Your Logo
Replace the SVG logo in the navbar (line 20 of `index.html`) with:
```html
<img src="your-logo.png" alt="Your Company" style="height: 40px;">
```

### Add Real Images
Replace the placeholder image in the About section with real images:
1. Add your image file (e.g., `warehouse.jpg`)
2. In `index.html`, find the About section
3. Replace the SVG placeholder with:
```html
<img src="warehouse.jpg" alt="Our Facility">
```

### Add Google Analytics
Before the closing `</head>` tag in `index.html`, add:
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=YOUR-GA-ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'YOUR-GA-ID');
</script>
```

### Connect Forms to Email
To receive form submissions via email:

**Option 1: FormSubmit (Free)**
Replace the form action in `index.html`:
```html
<form action="https://formsubmit.co/your@email.com" method="POST">
```

**Option 2: EmailJS (Free)**
1. Sign up at https://emailjs.com
2. Follow their integration guide
3. Replace the form handlers in `script.js`

## 📱 Testing Checklist

Before going live, test:
- [ ] All navigation links work
- [ ] Forms submit correctly
- [ ] Tracking system displays results
- [ ] Responsive on mobile (use browser dev tools)
- [ ] All contact information is correct
- [ ] Images load properly
- [ ] No console errors (F12 → Console tab)
- [ ] Test on multiple browsers (Chrome, Firefox, Safari)

## 🔧 Troubleshooting

**Issue: Styles not loading**
- Make sure all files are in the same folder
- Check file names match exactly (case-sensitive)

**Issue: Forms not working**
- Check browser console for errors (F12)
- Ensure JavaScript is enabled

**Issue: Site looks broken on mobile**
- Clear browser cache
- Test on real device, not just browser tools

## 📞 Support

This is a static HTML website, which means:
- ✅ No database required
- ✅ No server-side code
- ✅ Works on any hosting
- ✅ Easy to modify
- ✅ Fast loading
- ✅ Secure

## 🚀 Next Steps

1. **Test locally** - Make sure everything works
2. **Customize content** - Add your real information
3. **Add images** - Replace placeholders with real photos
4. **Choose hosting** - Pick free or paid hosting
5. **Connect domain** - Point your Tasjeel domain to hosting
6. **Go live!** - Share your new website

## 📝 Notes

- All forms currently show alert messages. For production, connect to a backend or email service.
- The tracking system shows demo data. Connect to your real tracking API for live data.
- This is a single-page website. All sections are on one page for better user experience.

---

**Created for: Saif Shipping**  
**Last Updated: February 2026**  

Need help? The code is clean and well-commented for easy modification!
