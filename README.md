# Pretty Woman by Me · website case study

**Live site:** [prettywomanbyme.com](https://prettywomanbyme.com)  
The source code is private (it is a real business). This repository explains the project: the problem, the decisions and the results.

![Home page](01-home.jpg)

---

## The business
Pretty Woman by Me is my micropigmentation business in Madrid: permanent makeup for lips and brows, brow lamination and correction of old work, as a home service.

## The problem
- Clients found me only by word of mouth and WhatsApp.
- No website, no Google presence, and every booking was a long chat repeating the same questions (price, area, aftercare, whether the treatment was suitable).

## What I built
| Area | What it does |
|---|---|
| **Bilingual website (ES/EN)** | Services, before/after, FAQs and aftercare, in Spanish and English |
| **Booking assistant** | A guided chat that asks for service, area of Madrid and health precautions, then opens WhatsApp with a pre-filled summary or the online calendar. Health answers live only in the browser, nothing is stored |
| **Local SEO** | Pre-rendered pages per area (Pozuelo, Retiro, Salamanca), Schema.org data, geotags, sitemap and one clear brand name everywhere |
| **Google Business Profile** | Profile set up as a home-service business, without a public street address |
| **Continuous improvements** | Copy without technical jargon or promises, removed outdated prices and the physical studio when the business moved to home service |

## Screenshots
| Service areas (local SEO) | Services |
|---|---|
| ![Service areas](02-service-areas.jpg) | ![Services](03-services.jpg) |

**Booking assistant:** guided options, health disclaimer, hand-off to WhatsApp.

![Booking assistant](04-booking-assistant.jpg)

## My role
Business owner and product owner: I defined what the site had to do, wrote and reviewed the content, made the SEO and privacy decisions, and managed the work through pull requests on GitHub (25+ merged). Development was done together with a collaborator and AI coding assistants.

## Tech
React 18 · Vite · server-side pre-rendering · sharp for images · Vercel · GitHub flow (`develop` → `main` via pull requests)

## What I learned
- A website is not the goal: fewer messages per booking and showing up on Google are.
- Privacy by design: health questions are useful to filter clients, but they must never be stored.
- Local SEO works page by page and area by area, not with one generic page.

---
Alison Camelo · [GitHub](https://github.com/AlisonCamelo) · [LinkedIn](https://www.linkedin.com/in/alisoncamelo/)
