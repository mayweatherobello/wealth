# Build Your Wealth - Plain HTML/CSS/JS Version

This is a converted plain HTML, CSS, and JavaScript version of the original React + Vite project. It maintains all the original design and functionality without any framework dependencies.

## 📁 Project Structure

```
build-your-wealth-plain/
├── index.html          # Main HTML file with all content
├── css/
│   └── styles.css      # All CSS styles with responsive design
├── js/
│   └── main.js         # All JavaScript functionality
└── assets/
    └── (Place your images here)
```

## ✨ Features

- **Fully Responsive Design** - Works perfectly on mobile, tablet, and desktop
- **Mobile Menu Toggle** - Hamburger menu for mobile devices
- **Smooth Scrolling** - Smooth navigation between sections
- **Animated Elements** - Fade-up animations on scroll
- **Active Navigation** - Highlights current section in navbar
- **No Dependencies** - Pure HTML, CSS, and JavaScript (no frameworks required)
- **Accessibility** - Semantic HTML and keyboard navigation
- **Performance** - Optimized for fast loading and smooth interactions

## 🚀 How to Use

### Option 1: Direct File Opening
Simply open `index.html` in your browser.

### Option 2: Local Server (Recommended)
For better compatibility and to avoid CORS issues with images, use a local server:

**Python 3:**
```bash
python -m http.server 8000
```
Then open `http://localhost:8000` in your browser.

**Python 2:**
```bash
python -m SimpleHTTPServer 8000
```

**Node.js (with http-server):**
```bash
npm install -g http-server
http-server
```

## 📝 Customization

### Colors
Edit the CSS variables at the top of `css/styles.css`:
```css
:root {
    --primary: #1e2a4a;        /* Navy Blue */
    --accent: #d4a574;         /* Gold */
    --background: #faf9f7;     /* Cream */
    /* ... more colors ... */
}
```

### Fonts
The fonts are loaded from Google Fonts:
- **Serif:** Playfair Display (headings)
- **Sans-serif:** Inter (body text)

### Content
Edit the content directly in `index.html`:
- Update text in sections
- Change email and phone numbers
- Modify WhatsApp and Calendly links
- Update social links

### Images
Replace image paths in the HTML:
1. Place your images in the `assets/` folder
2. Update image `src` attributes in `index.html`
3. Update the hero background in CSS if needed

## 🔗 Important Links to Update

In `index.html`, update these links with actual values:

1. **Email:** `hello@buildyourwealth.com`
2. **Phone:** `+254700000000`
3. **WhatsApp:** `https://wa.me/254700000000`
4. **Calendly:** `https://calendly.com/buildyourwealth`

## 📱 Responsive Breakpoints

- **Mobile:** < 480px
- **Tablet:** 480px - 768px
- **Desktop:** > 768px

## ♿ Accessibility Features

- Semantic HTML structure
- Keyboard navigation support
- Skip to main content link
- Proper heading hierarchy
- ARIA labels where needed
- Color contrast compliance

## 🎨 Customizable CSS Classes

### Buttons
- `.btn` - Default button
- `.btn-gold` - Primary gold button
- `.btn-hero` - Large hero button
- `.btn-hero-outline` - Outlined hero button
- `.btn-outline` - Outlined button

### Sections
- `.container-width` - Max-width container
- `.section-padding` - Standard section padding
- `.section-header` - Section title styling
- `.section-label` - Section label styling
- `.section-title` - Section title styling
- `.section-subtitle` - Section subtitle styling

## 🔧 JavaScript Functions

The `js/main.js` file includes:

1. **Mobile Menu Toggle** - Opens/closes mobile navigation
2. **Header Scroll Effect** - Adds shadow on scroll
3. **Smooth Scrolling** - Smooth anchor link navigation
4. **Intersection Observer** - Card animations on scroll
5. **Active Navigation** - Highlights current section
6. **Keyboard Navigation** - Close menu with Escape key
7. **Year Auto-update** - Footer year updates automatically

## 📊 Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Android)

## 🎯 Performance Tips

1. **Optimize Images:** Compress images before adding to `assets/`
2. **Minify CSS:** Use CSS minifiers for production
3. **Minify JS:** Use JavaScript minifiers for production
4. **Lazy Loading:** Images will lazy load by default
5. **Cache Busting:** Add version numbers to CSS/JS files if needed

## 🚀 Deployment

### Option 1: GitHub Pages
1. Create a GitHub repository
2. Push the files
3. Enable GitHub Pages in repository settings
4. Your site will be available at `username.github.io/repo-name`

### Option 2: Netlify
1. Connect your GitHub repository
2. Select the repository
3. Leave build settings empty (no build needed)
4. Deploy

### Option 3: Vercel
1. Connect your GitHub repository
2. Select the repository
3. Framework preset: "Other"
4. Deploy

### Option 4: Traditional Web Host
1. Upload files via FTP/SFTP
2. Make sure `index.html` is in the root directory
3. Ensure all relative paths are correct

## ⚙️ Server Configuration

For `.htaccess` (Apache servers):
```apache
<IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteRule ^ index.html [QSA,L]
</IfModule>
```

## 📞 Support

For questions about this conversion:
1. Check the original sections in HTML
2. Review CSS variables for styling
3. Examine JS functions for interactions
4. Test responsive design on different devices

## 📄 License

This is a converted version of the original React project. Maintain the same license as the original.

## ✅ Checklist Before Launch

- [ ] Update all contact information
- [ ] Replace placeholder images with real ones
- [ ] Test on mobile devices
- [ ] Test on different browsers
- [ ] Update meta description in HTML
- [ ] Setup analytics if needed
- [ ] Test all links (email, phone, calendly, whatsapp)
- [ ] Optimize images for web
- [ ] Setup SSL certificate for HTTPS
- [ ] Add custom domain
- [ ] Setup email forwarding

---

**Happy coding! 🎉**
