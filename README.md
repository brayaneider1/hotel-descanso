# El Descanso — Hotel Website

Boutique hotel website built on WordPress with WhatsApp-based reservation system, room gallery, and testimonials management.

---

## Live Demo
🌐 [zippy-opossum-c35630.instawp.site](https://zippy-opossum-c35630.instawp.site)

---

## Stack
- WordPress 6.x + PHP 8.2
- Advanced Custom Fields (ACF)
- Vanilla HTML5 / CSS3 / JavaScript
- WhatsApp Click-to-Chat API (no token, no cost)
- Deploy: InstaWP (staging) · Railway (production)

---

## Features
- Custom Post Types: Habitaciones, Testimonios
- Reservation form → saves to DB → redirects to WhatsApp with pre-filled message
- Room gallery with lightbox
- Admin dashboard for reservation management
- REST API
- 100% parametrizable 

---

## Reservation Flow
```
Guest fills form
       ↓
PHP saves to wp_hotel_reservas
       ↓
WhatsApp URL built with pre-filled message
       ↓
Guest redirected to wa.me → chat opens
       ↓
Hotel confirms availability manually
```

---

## Local Setup
```bash
# 1. Clone repo
git clone https://github.com/brayan/hotel-descanso-wp

# 2. Install LocalWP and create a new site

# 3. Copy wp-content to your local site

# 4. Activate theme from wp-admin

# 5. Done
```


---

## Developed by
[Brayan Esneider](https://latindev.world) · Florencia, Caquetá · 2026
