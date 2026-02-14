# 🎨 Folk Artist Portfolio Website

A beautiful, culturally-authentic portfolio website for a folk artist from Uttarakhand, showcasing traditional music, Aipan art, and Himalayan crafts.

## 🌟 Project Overview

This website represents **Meera Bisht**, a folk singer, painter, craftsman, and storyteller from Uttarakhand. The design celebrates the cultural heritage of the Himalayas while maintaining a minimal, handcrafted aesthetic.

### Design Philosophy
- **Minimal but artistic** - Clean layouts with cultural elements
- **Handcrafted vibe** - Authentic, not over-polished
- **Himalayan inspiration** - Colors and patterns from mountains and traditions
- **Mobile-first** - Fully responsive design
- **Easy to update** - Simple HTML structure for content updates
- **Emotion over flash** - Focus on storytelling and connection

## 📁 Project Structure

```
ARTIST PORTFOLIO/
│
├── index.html           # Home page (Hero, welcome, featured work)
├── about.html           # About the artist (Story, journey, culture)
├── portfolio.html       # Work gallery (Music, paintings, crafts)
├── performances.html    # Events & exhibitions
├── support.html         # Support options (Bookings, commissions)
├── contact.html         # Contact form & information
│
├── style.css            # Main stylesheet (Responsive design)
├── animations.css       # Enhanced animations & visual effects
├── script.js            # Interactive features (Menu, filtering, effects)
│
└── README.md            # This file
```

## 🎨 Design Features

### Color Palette
- **Mountain Stone** (#4a4238) - Main text
- **Terracotta** (#c45a3a) - Primary accent
- **Forest Green** (#3d5a3c) - Secondary accent
- **Cream** (#f4ece1) - Background
- **Sand** (#e8dcc4) - Sections
- Colors inspired by Uttarakhand's natural landscape

### Typography
- **Headings**: Libre Baskerville (Serif) - Traditional feel
- **Body**: Poppins (Sans-serif) - Modern readability

### Cultural Elements
- Devanagari script in logo (मीरा बिष्ट)
- Aipan-inspired SVG patterns
- Mountain landscape gradients
- Folk art color schemes
- Traditional geometric motifs
- Handcrafted decorative overlays

### Enhanced Animations & Effects
- **Hero Section** - Wave movement, glow pulse, floating title
- **Cards** - 3D tilt on hover, shimmer effects, lift animations
- **Images** - Parallax, zoom, pattern overlays, SVG decorations
- **Buttons** - Ripple effects, glow on hover, scale animations
- **Timeline** - Pulse indicators, stagger animations
- **Text** - Typing effect, reveal on scroll, gradient highlights
- **Backgrounds** - Geometric patterns (dots, grid, diagonal)
- **Scroll Effects** - Progress bar, parallax, fade-in reveals
- **Interactive** - Cursor trail, ambient floating elements

## 📱 Pages & Features

### 1. Home Page (index.html)
- Hero section with tagline
- Artist introduction
- What I Do cards (Music, Art, Crafts)
- Featured work preview
- Call-to-action sections

### 2. About Page (about.html)
- Personal story
- Journey timeline
- Cultural connections (Kumaoni/Garhwali)
- Mission statement
- Philosophy quotes

### 3. Portfolio Page (portfolio.html)
- Filterable gallery
- Categories: Music, Paintings, Crafts, Performances
- Work descriptions
- Commission CTA

### 4. Performances Page (performances.html)
- Upcoming events
- Past performances timeline
- Event details (Festivals, exhibitions, workshops)
- Booking call-to-action

### 5. Support Page (support.html)
- Ways to support
- Booking inquiries
- Art commissions
- Workshop hosting
- Donation options
- Payment details

### 6. Contact Page (contact.html)
- Contact form
- Email, WhatsApp, Instagram
- Location info
- FAQ section
- Testimonials

## 🚀 Getting Started

### Option 1: Open Directly
1. Navigate to the project folder
2. Double-click `index.html` to open in browser
3. Browse through all pages

### Option 2: Local Server (Recommended)
```bash
# Using Python (if installed)
python -m http.server 8000

# Using PHP (if installed)
php -S localhost:8000

# Then open: http://localhost:8000
```

### Option 3: Live Server (VS Code)
1. Install "Live Server" extension in VS Code
2. Right-click `index.html`
3. Select "Open with Live Server"

## ✨ Interactive Features

### JavaScript Functionality
- **Mobile Navigation** - Responsive hamburger menu
- **Portfolio Filtering** - Filter work by category with smooth animations
- **Form Handling** - Contact form validation
- **Smooth Scrolling** - Anchor link animations
- **Scroll Animations** - Elements fade in on scroll
- **Parallax Effects** - Hero content parallax on scroll
- **3D Tilt Effects** - Cards tilt on mouse movement
- **Button Ripple** - Material design ripple effect on clicks
- **Typing Effect** - Animated hero tagline on first load
- **Cursor Trail** - Subtle mouse trail effect
- **Scroll Progress** - Top progress bar indicator
- **Lazy Loading** - Ready for image optimization
- **Accessibility** - Keyboard navigation support
- **Floating Decorations** - Ambient background elements
- **Easter Egg** - Konami code surprise effect

### Responsive Breakpoints
- **Desktop**: > 968px
- **Tablet**: 768px - 968px
- **Mobile**: < 768px
- **Small Mobile**: < 480px

## 🎯 Customization Guide

### Adding Your Own Content

#### 1. Personal Information
Update these in all HTML files:
- **Artist name**: Replace "Meera Bisht"
- **Tagline**: Change in hero section
- **Contact details**: Email, phone, Instagram handle

#### 2. Adding Real Images
Replace `.image-placeholder` divs with:
```html
<img src="path/to/your-image.jpg" alt="Description">
```

Recommended image sizes:
- Hero images: 1920x1080px
- Portfolio items: 800x600px
- Artist portraits: 600x800px

#### 3. Colors
Edit in `style.css` under `:root` variables:
```css
:root {
    --terracotta: #c45a3a;  /* Change to your color */
    --forest-green: #3d5a3c;
    /* etc. */
}
```

#### 4. Adding Portfolio Items
In `portfolio.html`, copy and paste this block:
```html
<div class="portfolio-item" data-category="your-category">
    <div class="portfolio-image">
        <img src="your-image.jpg" alt="Description">
    </div>
    <div class="portfolio-info">
        <span class="portfolio-category">Category</span>
        <h3>Title</h3>
        <p>Description</p>
    </div>
</div>
```

#### 5. Adding Events
In `performances.html`, add to timeline:
```html
<div class="event-item">
    <div class="event-year">2026</div>
    <div class="event-content">
        <h3>Event Name</h3>
        <p class="event-date-text">Month Year</p>
        <p>Description</p>
        <span class="event-tag">Type</span>
    </div>
</div>
```

## 📞 Form Integration

The contact form currently shows an alert on submission. To integrate with a backend:

### Option 1: FormSpree (Free)
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

### Option 2: Google Forms
Embed a Google Form in the contact page

### Option 3: Custom Backend
Update the form handling in `script.js` to send data to your API

## 🌐 Deployment

### Free Hosting Options

1. **GitHub Pages**
   - Create GitHub repo
   - Upload files
   - Enable Pages in Settings

2. **Netlify**
   - Drag and drop folder
   - Automatic deployment

3. **Vercel**
   - Connect GitHub repo
   - One-click deploy

4. **Google Firebase**
   - Upload to Firebase Hosting
   - Custom domain support

## 🎨 Design Credits

- **Color Inspiration**: Uttarakhand landscape
- **Cultural Reference**: Kumaoni & Garhwali traditions
- **Fonts**: Google Fonts (Libre Baskerville, Poppins)
- **Icons**: Unicode emoji (for placeholders)

## 📝 Content Customization Tips

### For Different Folk Artists
This template works for:
- Musicians (Folk singers, instrumentalists)
- Visual Artists (Painters, sculptors)
- Craftspeople (Weavers, potters, woodworkers)
- Dancers & Performers
- Storytellers & Writers

### Adapt By:
1. Changing artist name and tagline
2. Updating portfolio categories
3. Modifying color scheme to match your region
4. Adding your own cultural references
5. Updating events and timeline

## 🔧 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📄 License

This is a demo template for educational and portfolio purposes. Feel free to customize and use for your own artist portfolio.

## 🙏 Cultural Note

This website celebrates the rich cultural heritage of Uttarakhand. The design elements, colors, and content structure are inspired by:
- **Aipan Art** - Traditional ritual art
- **Himalayan Landscape** - Mountain colors and patterns
- **Folk Traditions** - Music, crafts, festivals
- **Local Dialects** - Kumaoni and Garhwali culture

---

**Made with ❤️ for folk artists everywhere**

*"Keeping the traditions of the Himalayas alive, one song at a time."*
