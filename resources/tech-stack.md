# Tech Stack

## Core

| Layer | Technology | Version | Notes |
|-------|-----------|---------|-------|
| Framework | Next.js | 16.1.6 | App Router, static output |
| UI Library | React | 19.2.3 | |
| Language | TypeScript | ^5 | Strict mode |
| Styling | Tailwind CSS | ^3.4.19 | Utility-first, dark theme |
| Font | Inter | via rsms.me CDN | Variable font |

## Build & Tooling

| Tool | Version | Notes |
|------|---------|-------|
| Node.js | 18+ | Required |
| ESLint | ^9 | `eslint-config-next` |
| PostCSS | ^8.5.8 | Tailwind processing |
| Autoprefixer | ^10.4.27 | CSS vendor prefixes |

## Deployment

| Service | Purpose |
|---------|---------|
| Vercel | Hosting + CI/CD (auto-deploy on push to main) |
| GitHub | Source control |

## No Runtime Dependencies

The site has no:
- Database
- API server
- Authentication
- Environment variables
- External API calls at runtime

All content is compiled into the static bundle at build time from `data/*.ts` files.

## Browser APIs Used

| API | Component | Purpose |
|-----|-----------|---------|
| `MouseEvent` | `Spotlight.tsx` | Track cursor position |
| `IntersectionObserver` | `Nav.tsx` | Detect active section in viewport |
