# DMI Portfolio Website (Static HTML/CSS)

This repository contains a clean, professional-looking **static portfolio website** used in **DevOps Micro Internship (DMI)** Week 1 to practice:
- Linux basics
- Nginx hosting
- Deployment proof / ownership
- Production-style checks

✅ Students deploy this website on an Ubuntu VM using Nginx and keep it live for 24 hours.

---

## Who is this for?
- DMI students (beginner → intermediate)
- Anyone learning how to host a static site with Nginx on Linux

---

## What you will build
A portfolio-style website hosted on:
- **Ubuntu VM**
- **Nginx**
- Accessible via: `http://<public-ip>`

---

## Mandatory Ownership Proof (DMI Rule)
Before you deploy, you MUST edit the footer and add your details:

Original:

```html
<p>Crafted with <span>cloud</span> excellence by Pravin Mishra</p>
```

Add this line (example):

```html
<p><strong>Deployed by:</strong> DMI Cohort 3 | Gift Nkechi Juwe | Group 2 | Week 5 | 05-08-2026</p>
```

✅ This proof must be visible in your browser screenshot submission.

## Footer Requirement (Week 4 — Mini-Sprint)

The site footer displays the site version, deployment date, and author, in the following exact format:
Pravin Mishra Portfolio v1.0 — Deployed on 05 Wed 2026 — By Gift Nkechi Juwe

### How the Date Is Generated

The deployment date is generated automatically using JavaScript. A `<span id="deployDate">` placeholder sits in the footer HTML, and a script fills it in with the current date — formatted as `DD Mon YYYY` — every time the page loads.

<!-- Footer placeholder -->
<span id="deployDate"></span>
