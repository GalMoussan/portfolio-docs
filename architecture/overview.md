# System Overview

## Architecture Pattern

Single-page static Next.js application. No backend, no database — all data is static TypeScript.
Client components are used only for interactivity (spotlight effect, nav active state).

## Directory Structure

```
portfolio/
├── app/
│   ├── favicon.ico
│   ├── globals.css          # Global Tailwind base + custom scrollbar/selection styles
│   ├── layout.tsx           # Root layout — metadata, Inter font, body styles
│   └── page.tsx             # Single page — About, Experience, Projects sections
├── components/
│   ├── ExperienceItem.tsx   # Renders one work experience card (server component)
│   ├── Nav.tsx              # Sticky left nav with IntersectionObserver (client)
│   ├── ProjectCard.tsx      # Renders one project card (server component)
│   ├── SocialIcons.tsx      # GitHub/LinkedIn/Twitter icon links (server component)
│   └── Spotlight.tsx        # Mouse-driven radial gradient overlay (client)
├── data/
│   ├── about.ts             # Array of biography paragraph strings
│   ├── experience.ts        # ExperienceItem[] — 5 work roles
│   ├── projects.ts          # ProjectItem[] — 6 featured projects
│   └── socials.ts           # Social[] — GitHub, LinkedIn, Twitter
├── public/
│   ├── images/projects/     # Project screenshot PNGs (6 images)
│   └── resume.pdf           # Downloadable resume (122KB)
├── next.config.ts           # basePath: "/lander"
├── tailwind.config.ts
└── tsconfig.json
```

## Rendering Model

- `app/layout.tsx` — server component, sets HTML metadata
- `app/page.tsx` — server component, renders all sections by mapping over data arrays
- `components/Spotlight.tsx` — `'use client'` — handles `onMouseMove` to update fixed overlay gradient
- `components/Nav.tsx` — `'use client'` — uses IntersectionObserver to track active section

## Deployment

- Platform: Vercel
- Base path: `/lander` (configured in `next.config.ts`)
- Output: Static (no server-side runtime needed)
