# Growlab Promo | Website (CEO: Farhan Ahmed)

A fast, responsive, multi-page portfolio website for **Farhan Ahmed (ফারহান আহমেদ)**, a freelance digital marketer, web designer, SEO and YouTube SEO specialist from **Gaibandha, Bangladesh**. Built with HTML5, CSS3, JavaScript and Bootstrap 5.

## About Farhan
Freelancing since 2024 and still working today. Farhan helps small businesses, creators and startups grow online. He is known for his polite, soft-spoken and clear client communication.

## Services
Website Design & Development, SEO, YouTube SEO, YouTube Channel Promotion, Social Media Management, Facebook & Instagram Ads, Content Strategy & Copywriting, Analytics & Reporting.

## Pages
| Page | File | Content |
|---|---|---|
| Home | `index.html` | Hero, services, about, projects, skills, process, testimonials, FAQ |
| About | `about.html` | Biography, journey timeline, skills, tools, values |
| Services | `services.html` | All services, inclusions, packages, process, FAQ |
| Portfolio | `portfolio.html` | Filterable projects, results, case study |
| Reviews | `reviews.html` | Client testimonials and ratings |
| Contact | `contact.html` | Appointment form (sends to WhatsApp), contact details, FAQ |

## Folder structure
```
assets/
  css/style.css
  js/main.js
  images/   <- place your 5 images here
index.html  about.html  services.html  portfolio.html  reviews.html  contact.html
```

## Images (add these to `assets/images/` with exact names)
- `Hero section image.png` (home hero)
- `About page section image.jpeg` (home + about)
- `section image.jpg` (home skills + about)
- `page section image.jpg` (call-to-action background)
- `Transparent background section image.png` (services, reviews, contact)
- `logo.svg` is already included (header, footer, favicon)

## WhatsApp integration
Number: **+880 1844-690828**. The contact form builds a message and opens `wa.me/8801844690828`. A floating WhatsApp button appears on every page. To change the number, search for `8801844690828` in the project.

## Customize
Demo content (testimonials, projects, numbers, prices) is placeholder text. Replace it with Farhan's real information.

## Deploy on GitHub Pages
1. Push all files to a repository. 2. Settings > Pages > Deploy from branch `main` (root). 3. Open the published URL.

## Credits
Designed & developed by [YOUR NAME] | [YOUR BRAND NAME]

---
## Update: Growlab Promo rebrand, team and contact system
- **Business name:** Growlab Promo, led by CEO & Founder Farhan Ahmed (Gaibandha, Bangladesh). Header, footer, logo and page titles use the new name.
- **Team:** Farhan Ahmed (CEO), SRM Sami, Alixa Stilla, Jessie Rose, Zeba Z. All are web developers/designers, digital marketers and graphic designers who work with the CEO as co-trainers.
- **Team pages:** `team-farhan-ahmed.html`, `team-srm-sami.html`, `team-alixa-stilla.html`, `team-jessie-rose.html`, `team-zeba-z.html`. A clickable team section appears on every page; `about.html` has the detailed version.
- **New services:** Video Editing, Graphic Design, Music Promotion, Fanbase Growth.
- **Contact form:** "Send message" posts to Formspree (`https://formspree.io/f/mdeejynv`); "Send via WhatsApp" opens WhatsApp (+880 1844-690828) with the same details.
- **Team photos:** Farhan uses `assets/images/Professional_Image_Farhan.jpg`. The other four are demo avatars (`team-srm-sami.svg`, `team-alixa-stilla.svg`, `team-jessie-rose.svg`, `team-zeba-z.svg`). Upload real portrait photos (4:5 ratio is best) and replace the file names in the HTML (search `team-srm-sami.svg`).

---
## Update 3: restructure
- Team members now appear only on `about.html` (CEO section + detailed team cards), with individual profile pages kept.
- Every section shows a small serial number in its corner (automatic via CSS counters).
- `services.html`: 14 services in 3 groups with demo images (`assets/images/svc-*.svg`), goal finder, add-ons, promise.
- `portfolio.html`: demo project images (`proj-*.svg`), case studies, before/after table and the former Reviews page content (`#reviews`).
- `hire.html`: new business-focused hire page. `reviews.html` was removed.
- Images now use underscore names: `Hero_section_image.png`, `About_page_section_image.jpeg`, `section_image.jpg`, `page_section_image.jpg`, `Transparent_background_section_image.png`, `Professional_Image_Farhan_1.jpg`, SRM Sami's photo, and your `logo.svg`.
- Added hover, shadow, zoom and scroll-reveal animations (respects reduced motion).
