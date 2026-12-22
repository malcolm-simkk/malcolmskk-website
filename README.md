# Malcolm Sim — Personal Website

Personal website for Malcolm Sim, a Network Computing undergraduate at Universiti Malaysia Sarawak (UNIMAS), mathematics tutor and chess coach.

**Live site:** https://malcolmskk.com/ (also available at https://malcolmskk.pages.dev/)

## Pages

- Home: Silk & Champagne introduction, highlights, featured project, research and lessons
- About: education, interests and experience
- Services: mathematics tutoring and chess coaching
- Tutoring: school, pre-university and Competitive Mathematics (including Kangaroo Math and IMONST)
- Coaching: chess coaching and playing/coaching experience
- Research: wireless networks, traditional cryptography and post-quantum cryptography
- Projects: aligned text links to projects and hackathons, newest first. Photos are on the individual project pages
- Project pages (sarawak-earth-detectives.html, startupbuddy.html, guardagent.html): photos, full description, tools and links for each project
- Contact: public contact details and social profiles
- Guided enquiry: prepares a tutoring or coaching message locally and opens Malcolm’s WhatsApp chat with the message prefilled

## Images

The homepage uses images/silk-wave-light.webp and images/silk-wave-dark.webp. All pages share Silk & Champagne typography, links, buttons and device, light and dark themes.

Web-sized photos live in `images/` (metadata removed, two sizes each for `srcset`). Original photos are kept outside this repository. `images/malcolm-sim-portfolio.jpg` is the 1200×627 link preview image used by LinkedIn and other sites (Open Graph tags on the homepage).

The collectible-figure portraits (`images/figure-*.webp`: formal on Home and Research, semi-formal on Home, Services, Tutoring and Chess coaching, casual on Home and Projects, overall on Home and About) and Momo the cat mascot (`images/momo-*.webp`: calm, happy, alert, sleepy) have transparent backgrounds. Momo naps on the footer line of every page and wakes up on hover; he also appears on About, Contact and the `404.html` page, which uses root-relative links so it works at any missing path.

The site icon is the 3D gold ribbon on dark plum: `images/apple-touch-icon.png` and `images/site-icon-{192,512}.png` (listed in `site.webmanifest`), with tighter, brighter crops for browser tabs (`images/site-icon-{16,32,48,96}.png`).

## Run locally

This is a static HTML, CSS and JavaScript site. No installation or build step is required.

With Python installed, run from this directory:

```sh
python -m http.server 8000
```

Then visit http://localhost:8000.

## Deployment

The live website is hosted on Cloudflare Pages. Upload the files in this directory as a static project; no build command is needed. The _headers file supplies Cloudflare security headers.

This repository does not configure automatic deployments. Updating it alone does not update the live Cloudflare site.

## Design

- Silk & Champagne palette
- Light, dark and device appearance settings
- Responsive layouts
- Custom flowing m + integral SVG monogram
- No analytics or external JavaScript dependencies

The appearance preference is saved in browser local storage. Public email addresses and profile links are intentionally included on the contact page.

## Guided enquiry privacy

Enquiry answers stay in page memory until the visitor chooses Continue to WhatsApp. The message is then passed to WhatsApp through a click-to-chat link, and the visitor reviews it and presses Send themselves. The website does not save enquiry answers or send messages automatically. The phone number is used in the WhatsApp enquiry link but is not displayed on the contact page.
