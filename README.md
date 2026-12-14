# The Orators Society

> Official web platform for **The Orators Society** at Scaler School of Technology — built around kinetic typography, WebGL shaders, and a Supabase-backed event and legacy archive.

**Live Site:** https://orators-society.vercel.app

---

## Overview

The Orators Society web platform serves as the society's digital showcase, archive, and event hub. It pairs dark editorial visual design with smooth inertial scrolling, interactive shaders, and a managed event/gallery backend.

## Key Features

- **Editorial Landing & Philosophy:** Kinetic typography, scroll-triggered sections, and WebGL shader backgrounds (`Grainient` via OGL) alongside custom cursor and click-spark interactions.
- **Event Archive & Spotlight (`/archive`):** Browse past, live, and upcoming society events with interactive detail modals and live promotional banners.
- **Legacy & Leadership (`/legacy`):** Dedicated showcase of society founders, core team members, and milestones across cohorts.
- **Gallery (`/gallery`):** High-resolution event photography accelerated by an edge-cached media pipeline.
- **Registrations & Admin Console (`/admin`):** Manage society events, legacy records, and registrations backed by Supabase.
- **Edge Image CDN (`cloudflare-worker.js`):** Optional Cloudflare Worker proxy in front of Supabase Storage with immutable 1-year edge caching headers.

## Tech Stack

- **Frontend:** React 19, Vite, React Router v7, Tailwind CSS
- **Motion & Graphics:** Framer Motion, GSAP, Lenis (smooth scroll), OGL (WebGL)
- **Backend & Storage:** Supabase (`@supabase/supabase-js`), Google Drive API, Cloudflare Workers

## Project Structure

```text
orators-society/
├── public/                 # Static assets, core member portraits, logos
├── src/
│   ├── components/
│   │   ├── layout/         # Navbar, Footer, PageLayout, ArchitecturalGrid
│   │   ├── sections/       # HorizontalCatalog, TimelineSection
│   │   └── ui/             # Modals, Grainient shader, ClickSpark, SmoothCursor
│   ├── context/            # DataContext (Supabase + local fallback data)
│   ├── data/               # Founders, events, philosophy, spotlight, timeline
│   ├── pages/              # HomePage, ArchivePage, LegacyPage, GalleryPage, AdminPage
│   └── utils/              # supabaseClient.js, googleDrive.js
├── cloudflare-worker.js    # Edge CDN proxy for Supabase Storage buckets
├── vercel.json             # Vercel SPA routing configuration
└── package.json
```

## Quick Start

```bash
npm install
npm run dev      # Start Vite development server
npm run build    # Production build
npm run lint     # Run ESLint
```

### Environment Variables

Create a `.env` file in the project root:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
VITE_GOOGLE_DRIVE_API_KEY=your_google_drive_api_key
VITE_CDN_BASE_URL=your_cloudflare_worker_cdn_url   # Optional
```

## Contact

- **Email:** orators@sst.scaler.com
- **LinkedIn:** https://www.linkedin.com/showcase/orators-sst/
- **Instagram:** https://www.instagram.com/orators.sst
