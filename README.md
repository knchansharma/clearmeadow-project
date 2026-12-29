# Clearmeadow Clinic — Modern Healthcare Website

A clean, modern, fully responsive one-page medical clinic website built with **React** and **Vite**, using a calm white, blue, and green healthcare palette.

## What's Included

- Custom SVG brand logo & favicon
- Responsive sticky navigation bar with mobile menu drawer
- Hero section with clinic photography, introduction, and **Book a Visit** CTA
- Highlights strip (board-certified team, same-day visits, diagnostics, new patients)
- About section with care philosophy and clinic metrics
- **6 Medical Services** with icons, highlights, visit durations, and one-click booking pre-fill
- Care team section with credentials and languages spoken
- 3-step patient visit flow & sample patient testimonials
- Live **Open Now / Closed** clinic timings widget + address, phone & directions link
- Working **Web3Forms** contact form (`name`, `phone`, `email`, optional `service`, `message`) with validation and spam honeypot protection
- **Google Analytics 4 (GA4)** visitor & event tracking (loaded safely only when configured)
- Ready for **GitHub + Vercel** automatic deployments (`vercel.json`, `.gitignore`, `.env.example`)

## Environment Variables

Never commit real keys to GitHub. Copy `.env.example` to `.env.local` for local testing, and add these exact variable names in **Vercel → Project Settings → Environment Variables** for production:

| Variable | Purpose |
|---|---|
| `VITE_WEB3FORMS_ACCESS_KEY` | Free access key from [web3forms.com](https://web3forms.com) |
| `VITE_GA_MEASUREMENT_ID` | Free GA4 Measurement ID (e.g. `G-XXXXXXXXXX`) from [analytics.google.com](https://analytics.google.com) |

## Quick Local Commands

```bash
npm install      # Install dependencies
npm run dev      # Start local preview server
npm run build    # Build production bundle into dist/
npm run preview  # Preview the production build locally
```

## Beginner Setup Guide

Read [SETUP_GUIDE.md](./SETUP_GUIDE.md) for friendly, step-by-step instructions on setting up Web3Forms, Google Analytics 4, GitHub, and Vercel automatic deployment for free.

## Customizing Clinic Details

All fictional clinic details (name, phone number, email, address, hours, services, doctors, testimonials) live in one file:

- `src/config/clinicConfig.js`
