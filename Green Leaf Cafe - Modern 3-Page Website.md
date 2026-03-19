# Green Leaf Cafe - Modern 3-Page Website

A sexy, modern 3-page website for Green Leaf Cafe with a catchy menu section. Built with pure HTML, CSS, and JavaScript—no build tools or dependencies required. Perfect for showcasing a cafe's brand, menu, and contact information.

## 📋 Project Overview

This website features a modern, elegant design with a green and cream color scheme. It includes three main pages:

1. **Home Page** - Hero section with about us and specialties showcase
2. **Menu Page** - Catchy menu section with filtering by category (Coffee, Food, Desserts)
3. **Contact Page** - Contact information and inquiry form

### Design Philosophy: Sexy & Modern

The design emphasizes:

- **Modern Elegance**: Clean layouts with sophisticated typography
- **Nature-Inspired**: Green color palette reflecting the cafe's name
- **Interactive**: Smooth animations and engaging menu filtering
- **Responsive**: Mobile-first design for all devices
- **User-Friendly**: Intuitive navigation and clear information hierarchy

## 🎨 Design System

### Color Palette

| Color | Hex | Usage |
|-------|-----|-------|
| Primary Green | `#2D5016` | Main brand color - headers, accents |
| Light Green | `#4CAF50` | Buttons, highlights, hover states |
| Accent Green | `#81C784` | Secondary accents |
| Warm Brown | `#8B6F47` | Warm tones for sophistication |
| Cream | `#F5F1E8` | Background, light sections |
| Dark | `#1A1A1A` | Text, dark elements |
| White | `#FFFFFF` | Cards, clean sections |

### Typography

- **Display**: Playfair Display (serif) - Elegant, premium headlines
- **Body**: Poppins (sans-serif) - Modern, readable body text
- **Font Weights**: 300, 400, 500, 600, 700

### Spacing System

- `--spacing-xs`: 0.5rem (8px)
- `--spacing-sm`: 1rem (16px)
- `--spacing-md`: 1.5rem (24px)
- `--spacing-lg`: 2rem (32px)
- `--spacing-xl`: 3rem (48px)
- `--spacing-2xl`: 4rem (64px)

## 📁 File Structure

```
greenleaf-cafe/
├── index.html          # Main HTML file (3 pages)
├── styles.css          # Complete CSS stylesheet
├── script.js           # JavaScript interactivity
└── README.md           # This file
```

## 🚀 Quick Start

### 1. Open the Website

Simply open `index.html` in your web browser. No server or build tools required.

```bash
# On macOS
open index.html

# On Windows
start index.html

# On Linux
xdg-open index.html
```

### 2. Deploy to Web

You can host this website on any static hosting service:

- **Netlify**: Drag and drop the folder
- **GitHub Pages**: Push to a repository
- **Vercel**: Connect your repository
- **AWS S3**: Upload all files
- **Any web server**: Copy files to your server

## 📱 Responsive Design

The website is fully responsive and optimized for:

- **Desktop**: 1200px and above
- **Tablet**: 768px to 1199px
- **Mobile**: Below 768px

All sections adapt gracefully to smaller screens with adjusted typography and layouts.

## ✨ Features

### Home Page

- **Hero Section** - Full-screen background image with headline and CTA
- **About Section** - Company story with three feature highlights
- **Specialties Section** - Showcase of main offerings (Coffee, Pastries, Salads)

### Menu Page

- **Menu Tabs** - Filter by category: All, Coffee, Food, Desserts
- **Menu Items** - 12 items with images, descriptions, and prices
- **Add to Cart** - Interactive buttons with notifications
- **Smooth Filtering** - Animated transitions between categories

### Contact Page

- **Contact Information** - Location, phone, email, hours
- **Contact Form** - Name, email, message fields with validation
- **Responsive Layout** - Two-column layout on desktop, single on mobile

### General Features

- **Navigation** - Sticky navbar with mobile hamburger menu
- **Page Transitions** - Smooth fade-in animations between pages
- **Scroll Animations** - Elements fade in as they enter viewport
- **Parallax Effect** - Hero image moves with scroll
- **Form Validation** - Contact form with real-time validation
- **Notifications** - Toast notifications for user feedback

## 🎯 Customization Guide

### Change Colors

Edit the CSS variables in `styles.css` (lines 1-30):

```css
:root {
    --primary-green: #2D5016;    /* Change primary color */
    --light-green: #4CAF50;      /* Change accent color */
    --cream: #F5F1E8;            /* Change background */
    /* ... other variables ... */
}
```

### Update Cafe Information

Edit text in `index.html`:

```html
<!-- Update cafe name -->
<span>Green Leaf</span>

<!-- Update contact info -->
<p>123 Green Street, Nature City, NC 12345</p>
<p>(555) 123-4567</p>
<p>hello@greenleafcafe.com</p>

<!-- Update hours -->
<p>Mon-Fri: 7am - 8pm<br>Sat-Sun: 8am - 9pm</p>
```

### Update Menu Items

Edit menu items in `index.html`:

```html
<div class="menu-item" data-category="coffee">
    <div class="item-image">
        <img src="image-url.jpg" alt="Item name">
    </div>
    <div class="item-content">
        <h3>Item Name</h3>
        <p>Item description</p>
        <div class="item-footer">
            <span class="price">$X.XX</span>
            <button class="btn-small">Add</button>
        </div>
    </div>
</div>
```

### Change Images

Replace image URLs in `index.html`. Update the `src` attributes:

```html
<img src="your-image-url.jpg" alt="Description">
```

### Modify Fonts

Update Google Fonts link in `index.html` (line 8):

```html
<link href="https://fonts.googleapis.com/css2?family=YourFont:wght@400;700&display=swap" rel="stylesheet">
```

Then update CSS variables in `styles.css`:

```css
--font-display: 'YourFont', serif;
```

### Add New Menu Items

1. Add a new `menu-item` div with the desired category
2. Include image, name, description, price, and button
3. The filtering will automatically work

### Add New Pages

1. Create a new page div with `id` and `class="page"`
2. Add a nav link with `data-page` attribute
3. Add styling in `styles.css`
4. JavaScript page navigation will handle the rest

## 🔧 JavaScript Features

### Included Functions

- **Page Navigation**: Switch between Home, Menu, Contact pages
- **Menu Filtering**: Filter menu items by category
- **Mobile Menu**: Hamburger menu for mobile devices
- **Form Validation**: Contact form validation with notifications
- **Add to Cart**: Interactive menu item buttons
- **Scroll Animations**: Elements fade in as they enter viewport
- **Parallax Effect**: Hero image moves with scroll
- **Smooth Scrolling**: Anchor links scroll smoothly

### Adding New Interactions

Add event listeners in `script.js`:

```javascript
document.addEventListener('click', function(e) {
    if (e.target.classList.contains('your-class')) {
        // Your code here
    }
});
```

## 📊 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🎬 Animation Details

### Transitions

- **Fast**: 0.3s (hover effects)
- **Slow**: 0.6s (entrance animations)

### Effects

- **Fade In**: Elements appear with opacity transition
- **Slide Up**: Elements slide up while fading in
- **Scale**: Cards and images scale on hover
- **Parallax**: Hero image moves at different speed

## 📞 Contact Information

**Green Leaf Cafe**
- Location: 123 Green Street, Nature City, NC 12345
- Phone: (555) 123-4567
- Email: hello@greenleafcafe.com
- Hours: Mon-Fri 7am - 8pm | Sat-Sun 8am - 9pm

## 🔐 Security

- No external dependencies or vulnerabilities
- All content is static
- No form submissions to external servers (form is client-side only)
- Safe for any hosting environment

## 📝 License

This website is created for Green Leaf Cafe. All rights reserved.

## 🤝 Support & Maintenance

### Common Tasks

**Update Menu**
- Edit menu items in the menu section
- Add or remove categories
- Update prices and descriptions

**Change Branding**
- Modify colors in CSS variables
- Update logo/icon in navigation
- Change fonts in Google Fonts link

**Update Contact Info**
- Edit address, phone, and email
- Change business hours
- Update form fields

**Performance Optimization**
- Compress images before uploading
- Minify CSS and JavaScript if needed
- Use CDN for image hosting

## 🎨 Social Media Integration

The website is ready for social media integration. Add social media links to the footer:

```html
<a href="https://instagram.com/greenleafcafe" target="_blank">
    <i class="fab fa-instagram"></i>
</a>
```

## 📈 SEO Optimization

The website includes:

- Semantic HTML structure
- Meta tags for social sharing
- Responsive viewport settings
- Optimized image alt text
- Proper heading hierarchy

## 🌟 Tips for Best Results

1. **Use High-Quality Images**: Replace placeholder images with professional cafe photos
2. **Keep Menu Updated**: Regularly update menu items and prices
3. **Optimize Images**: Compress images to improve loading speed
4. **Mobile Testing**: Test on various devices to ensure responsiveness
5. **Accessibility**: Ensure all images have descriptive alt text
6. **Performance**: Monitor page load times and optimize as needed

---

**Version**: 1.0  
**Last Updated**: March 2024  
**Built with**: HTML5, CSS3, JavaScript (Vanilla)

Enjoy your Green Leaf Cafe website! ☕🌿
