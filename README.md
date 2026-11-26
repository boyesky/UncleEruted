Uncle Eruted Photography

A portfolio and booking website for Uncle Eruted Photography, a photography brand based in Ibadan, Nigeria. The site presents the photographer's work, services and background, and lets visitors get in touch by phone, WhatsApp, email, Instagram or a contact form.

Features
Home with a hero section, an auto-playing portfolio slider (pauses on hover) and a services overview
About with a typewriter headline, a brand story and a work profile
Services with a short list of services and a detailed breakdown of each one
Portfolio as a grid of square covers; clicking a cover opens a full-screen gallery for that section, with arrows, thumbnails and keyboard support
Contact with a form (sent through EmailJS), click-to-call, WhatsApp, email and Instagram links, and an embedded map
Fully responsive layout for phones, tablets and desktops
Scroll animations (AOS) and accessible controls (labelled icon buttons, keyboard navigation in the gallery)

Tech stack
Purpose Library
UI React
Build tool Vite
Styling Tailwind CSS
Routing react-router-dom
Home slider react-slick, slick-carousel
Scroll animations AOS
Typewriter headline react-simple-typewriter
Contact form email @emailjs/browser
Icons react-icons
Getting started

Prerequisites
Node.js 18 or newer
npm
Install and run
bash
npm install
npm run dev

The app runs at the local address Vite prints in the terminal.

Build for production
bash
npm run build
npm run preview # optional: preview the production build locally
Environment variables

The contact form uses EmailJS. Create a .env file in the project root:

env
VITE_EMAILJS_PUBLIC_KEY=your_public_key
VITE_EMAILJS_SERVICE_ID=your_service_id
VITE_EMAILJS_TEMPLATE_ID=your_template_id

Your EmailJS template should use these field names, which match the form inputs:

Template variable Form field
user_name Your Name
user_email Your Email
contact_number Contact Number
message Message

Restart the dev server after changing .env. Do not commit the file; add .env to .gitignore.

Project structure
src/
├── assets/ # Images (portfolio photos, hero backgrounds, logo)
├── data/
│ └── portfolioSections.js # Portfolio sections, images collected from assets by filename
├── components/
│ └── GalleryViewer.jsx # Full-screen gallery for one portfolio section
├── utils/ # Shared pieces: Nav, ServiceCard, ServiceCol, PortSwipe (slider)
└── ... # Page sections and pages (see below)

Page sections are small components that the pages are built from:

Area Sections
Home HeroSection, Portfolios (slider) , Services
About AboutHero, AboutSec, AboutProfile
Services ServHero, ServiceList, ServiceCon
Portfolio PortHero, Portfolio
Contact ConHero, ContactMe
Shared Footer

Folder names for the section components may differ in your project; the imports use ../utils and ../assets, so they sit next to those folders.

Managing portfolio photos

Portfolio images are loaded automatically from src/assets by their filename, using Vite's import.meta.glob in src/data/portfolioSections.js. Name each file with a prefix and a number, with no spaces:

Prefix Portfolio section Example
H Portraits H1.jpg
W Weddings W1.jpg
B Birthdays B1.jpg
C Outreach and Brands C1.JPEG
F Fashion F1.jpg
P Food and Product P1.jpg
Pr Events Pr1.jpg
The first image (number 1) of each section is its square cover.
Any extension works (.jpg, .JPEG, .png).
To add a photo, drop the next number into src/assets (for example H7.jpg). It appears in the gallery with no code change.
Avoid names like H3 copy.jpg or H-3.jpg; they will not sort correctly.
To add a new section, add a prefix pattern and an entry in src/data/portfolioSections.js.
Customising
Brand colour: #ae44cb (purple), used for headings and buttons throughout.
Fonts: font-poppins, font-patrickHand, font-bungee and font-redaction are defined in the Tailwind config; add new fonts the same way (Google Fonts link in index.html, then a fontFamily entry).
Contact details: phone, WhatsApp, email and Instagram links are in ContactMe.jsx and Footer.jsx. Update both when they change.
Service text: edit the ServiceCard / ServiceCol props in Services.jsx and ServiceList.jsx. In ServiceCard, text containing _ is shown as a bulleted list (one bullet per _).
Responsive design conventions

The site is built mobile-first with Tailwind's breakpoints: sm (640px), md (768px) and lg (1024px).

Prefer min-h-\* over fixed h-[...vh] heights on sections that contain text, so content can grow on small screens instead of overflowing into the next section.
Scale large headings with breakpoints (for example text-5xl sm:text-7xl) so long words fit on 320px-wide phones.
Test at roughly 320px, 375px, 768px, 1024px and 1440px wide, and in landscape on a phone.
Hover-only effects (such as the portfolio cover titles) use [@media(hover:hover)] so touch devices still see them.
Scripts
Command What it does
npm run dev Start the development server
npm run build Create a production build
npm run preview Preview the production build locally
Deployment

Any static host works (Netlify, Vercel, Cloudflare Pages, GitHub Pages). Build with npm run build, publish the dist folder, and add the three VITE*EMAILJS*\* variables in the host's environment settings. If the site uses client-side routing, configure the host to serve index.html for all routes.

Contact

Uncle Eruted Photography, Ibadan, Nigeria Instagram: @uncleeruted_photography
