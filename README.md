# Fenix Integrasi WordPress Theme

A professional dark-themed WordPress theme for Fenix Integrasi Internasional, built for the IT solutions & software development industry.

## Requirements
- WordPress 6.0+
- PHP 8.0+

## Installation
1. Upload the `fenix-theme` folder to `/wp-content/themes/`
2. Activate the theme in WordPress Admin → Appearance → Themes
3. Go to Settings → Reading → set Homepage to "A static page" → select your front page
4. Go to Appearance → Customize to configure Hero text, contact info, etc.

## Asset Structure
Place your images inside `assets/images/` with these filenames:

### Hero & Sections
- `hero-main.jpg` — Hero section right-side image (600×500px)
- `about-team.jpg` — About section image (600×450px)
- `why-us.jpg` — Why choose us image (480×600px)

### Product Screenshots
- `product-piara.jpg` — Piara product screenshot (400×225px)
- `product-laku.jpg` — Laku product screenshot (400×225px)
- `product-wms.jpg` — WMS product screenshot (400×225px)

### Portfolio Images
- `portfolio-sankara.jpg` — Portfolio item (600×338px)
- `portfolio-wirasena.jpg` — Portfolio item (600×338px)
- `portfolio-farson.jpg` — Portfolio item (600×338px)
- `portfolio-simplypetshop.jpg` — Portfolio item (600×338px)

### Client Logos (32px height, transparent PNG recommended)
- `client-sankara.png`
- `client-wirasena.png`
- `client-yobi.png`
- `client-farson.png`
- `client-trachila.png`
- `client-simplypetshop.png`
- `client-petkit.png`
- `client-unair.png`

## Customization
Go to Appearance → Customize → Fenix Theme Options to configure:
- Hero section text & CTAs
- Contact information

## Theme Files
```
fenix-theme/
├── style.css              # Main stylesheet + theme metadata
├── functions.php          # Theme setup, enqueue, AJAX handlers
├── index.php              # Fallback template
├── header.php             # Site header & navigation
├── footer.php             # Site footer
├── front-page.php         # Homepage template (all sections)
├── README.md              # This file
└── assets/
    ├── css/               # (extra CSS if needed)
    ├── js/
    │   └── main.js        # Navigation, animations, form handler
    └── images/            # Place all images here
```

## Contact Form
The contact form uses WordPress AJAX. Make sure:
- WordPress mail is configured (or use WP Mail SMTP plugin)
- The form will send to the email in fenixintegrasi@gmail.com by default
- You can override the recipient email in functions.php or via WP options

## Color Palette
- Primary: #E8A045 (amber/gold)
- Background Dark: #0D0D0D
- Card Background: #161616
- Text Primary: #F5F5F0
- Text Secondary: #A0A0A0
