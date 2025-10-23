Aladdin Advisory Services - Website package
==========================================

Files included:
- index.html, about.html, services.html, investments.html, contact.html
- assets/css/style.css
- assets/js/main.js
- assets/images/*.svg (logo + placeholders)

Two modes:
1) STATIC: host these files as-is on GitHub Pages, Netlify, or Vercel.
   - Contact form will open the user's mail client (mailto fallback).
2) FUNCTIONAL (Formspree): configure a free form endpoint to make the contact form send to your email.
   Steps to enable Formspree:
   - Sign up at https://formspree.io and create a new form.
   - Replace the form action in contact.html (line with action="https://formspree.io/f/your_form_id_here")
     with the endpoint Formspree gives you (e.g. https://formspree.io/f/mayvlkqj).
   - Optionally configure form options in Formspree dashboard (email, autoresponder, etc.).

Hosting (quick):
- GitHub Pages: create a new repo, upload files, enable Pages from main branch (root).
- Netlify: drag-and-drop the folder into Sites > New Site from Git > Or drag the folder to the deploy area.
- Vercel: create a new project and import the repo, or use "vercel --prod" from CLI (if you use the repo).

Contact and placeholders:
- The address and phone were embedded per your input.
- Replace hello@aladdin-advisory.com in contact.html with your real contact email if you want mailto fallback to target it.

Enjoy — the zip file is next to this README.
