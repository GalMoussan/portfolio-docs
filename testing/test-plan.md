# Test Plan

## Current State

No tests exist in the codebase. The project is a static Next.js site with no backend logic,
making most test categories low-risk but not zero-risk.

## Recommended Test Coverage

### Unit Tests (Vitest + React Testing Library)

Priority: Medium

| Test | Component/File | What to Verify |
|------|---------------|----------------|
| Spotlight renders overlay div | `Spotlight.tsx` | Overlay div is present with correct classes |
| Nav renders all 3 sections | `Nav.tsx` | "About", "Experience", "Projects" links render |
| Nav active state | `Nav.tsx` | Active section gets `text-slate-200` class |
| ExperienceItem renders all fields | `ExperienceItem.tsx` | dateRange, role, company, description, tags |
| ProjectCard renders all fields | `ProjectCard.tsx` | name, image, description, tags render |
| SocialIcons renders all 3 links | `SocialIcons.tsx` | GitHub, LinkedIn, Twitter links present |
| About data has 4 paragraphs | `data/about.ts` | Array has 4 non-empty strings |
| Experience data has 5 entries | `data/experience.ts` | Array has 5 items, all with required fields |
| Projects data has 6 entries | `data/projects.ts` | Array has 6 items, all with required fields |

### E2E Tests (Playwright)

Priority: Low-Medium

| Test | What to Verify |
|------|---------------|
| Page loads at `/lander` | 200 status, title matches metadata |
| All 3 sections visible | `#about`, `#experience`, `#projects` exist in DOM |
| Resume PDF link present | `<a href="/lander/resume.pdf">` exists |
| GitHub profile link present | Link to `https://github.com/GalMoussan` |
| Nav links scroll to sections | Click "Experience" nav → `#experience` in view |
| Project cards link to URLs | Each project card `<a>` has valid `href` |
| Mobile layout renders | Viewport 375px — single column, section banners visible |

## Setup Instructions (Not Yet Implemented)

```bash
# Install test deps
npm install -D vitest @vitejs/plugin-react @testing-library/react @testing-library/jest-dom
npm install -D playwright @playwright/test

# Run unit tests
npx vitest

# Run E2E tests (requires running dev server)
npm run dev &
npx playwright test
```
