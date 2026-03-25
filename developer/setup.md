# Developer Setup Guide

## Prerequisites

- Node.js 18+ (LTS recommended)
- npm 9+

## Installation

```bash
git clone https://github.com/GalMoussan/portfolio.git
cd portfolio
npm install
```

## Development

```bash
npm run dev
```

Opens at [http://localhost:3000/lander](http://localhost:3000/lander)
(Note: `basePath: "/lander"` is set in `next.config.ts` — all routes are prefixed)

## Build

```bash
npm run build
npm run start
```

## Lint

```bash
npm run lint
```

## Project Structure

See [Architecture Overview](../architecture/overview.md) for full directory breakdown.

## Key Configuration

| File | Purpose |
|------|---------|
| `next.config.ts` | Sets `basePath: "/lander"` for deployment routing |
| `tailwind.config.ts` | Tailwind configuration |
| `tsconfig.json` | TypeScript config with `@/` path alias for project root |
| `app/globals.css` | Tailwind directives + base styles |

## Adding Content

All content is data-driven. To update the site:

- **About text** — Edit `data/about.ts` (array of paragraph strings)
- **Experience** — Edit `data/experience.ts` (add/modify `ExperienceItem` entries)
- **Projects** — Edit `data/projects.ts` (add/modify `ProjectItem` entries)
  - Add project screenshots to `public/images/projects/`
- **Social links** — Edit `data/socials.ts`

## Deployment

Deployed automatically on push to `main` via Vercel.
No environment variables required — fully static.
