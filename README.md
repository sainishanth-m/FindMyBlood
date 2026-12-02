<div align="center">

# FindMyBlood

**Find your match. Give hope.**

A fast, lightweight blood donor discovery and management web application that connects patients in need with compatible blood donors, city availability, and a donor dashboard—ready for instant static Vercel deployment.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=111)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Vercel](https://img.shields.io/badge/Deploy-Vercel-000000?logo=vercel&logoColor=white)](https://vercel.com/)

[Features](#what-findmyblood-does) · [Product Preview](#product-preview) · [Quickstart](#quickstart) · [Pages](#pages)

</div>

![FindMyBlood landing page](docs/screenshots/landing-desktop.jpg)

## What FindMyBlood does

FindMyBlood connects compatible blood donors and recipients with a clean, responsive interface and zero backend setup required.

- **Blood donor search (`need-blood.html`)** — Search and filter compatible blood donors by blood group and location
- **Donor registration (`donate.html`)** — Register as a blood donor with contact details, blood group, and availability
- **Donor dashboard (`dashboard.html`)** — View profile information, toggle availability status, track total donations, lives saved, next eligible donation date, achievement badges, and recent donation history
- **Cities coverage (`cities.html`)** — Explore supported cities and local blood bank/donor availability
- **Command palette navigation** — Quick-jump across pages (`Home`, `Cities`, `Need Blood`, `Donate`, `Dashboard`) from anywhere in the app
- **Zero-config Vercel deployment** — Ships as static HTML, CSS, and JavaScript with `vercel.json` clean URLs

## Product preview

![FindMyBlood donor dashboard](docs/screenshots/dashboard.png)

## How it works

```mermaid
flowchart LR
    A[Landing Page] --> B[Need Blood: Search Donors]
    A --> C[Donate: Register as Donor]
    A --> D[Cities Coverage]
    A --> E[Donor Dashboard]
    E --> F[Toggle Availability & Track History]
    B --> G[Connect with Compatible Match]
```

## Stack

- **Markup & Styling:** HTML5, CSS3 (modular stylesheets in `css/` including responsive mobile layout)
- **Interactivity:** Vanilla JavaScript (`js/`), reusable UI components (`components/`), structured donor data (`data/`)
- **Hosting:** Vercel static hosting configured via `vercel.json` (`cleanUrls: true`)

## Quickstart

### 1. Clone the repository

```bash
git clone https://github.com/sainishanth-m/FindMyBlood.git
cd FindMyBlood
```

### 2. Run locally

Serve the project folder with any static HTTP server (for example, VS Code Live Server or Python/Node):

```bash
npx serve .
```

Or open `index.html` directly in your browser.

## Deploy on Vercel

Import the repository on [Vercel](https://vercel.com/) and deploy—`vercel.json` enables `cleanUrls` and routes `/` to `/index.html` with no build step required.

## Pages

- `/index.html` — Landing page with hero, FAQs, and quick actions
- `/cities.html` — Supported cities directory
- `/need-blood.html` — Search and filter compatible blood donors
- `/donate.html` — Donor registration form
- `/dashboard.html` — Donor profile, availability toggle, donation stats, and recent history

## Repository layout

```text
assets/                  Images, videos, and media assets
components/              Shared UI components (navbar, command palette, footer)
css/                     Stylesheets including mobile-layout.css
data/                    Donor and city datasets
docs/screenshots/        Application screenshots
js/                      Client-side scripts and interactivity
vercel.json              Vercel cleanUrls and routing configuration
```

## Author

Built by **M. Sai Nishanth** ([sainishanth.online](https://sainishanth.online)).
