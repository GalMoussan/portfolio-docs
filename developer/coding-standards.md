# Coding Standards

## General

- TypeScript strict mode throughout
- Functional components only — no class components
- Server components by default; add `'use client'` only when browser APIs are needed
- Tailwind CSS utility classes only — no custom CSS files except `globals.css`
- No runtime data fetching — all content lives in `data/*.ts` static files

## Component Rules

- One component per file
- File name matches component name (PascalCase)
- Props typed with inline interface or imported interface
- No default props — use TypeScript default parameters if needed

## Data Layer Rules

- All data files in `data/` export typed constants
- Interfaces exported from the same file as the data
- No mutations — treat data arrays as immutable

## Naming Conventions

| Item | Convention | Example |
|------|-----------|---------|
| Components | PascalCase | `ProjectCard.tsx` |
| Data files | camelCase | `about.ts` |
| CSS classes | Tailwind utilities only | `text-slate-200 font-bold` |
| Interfaces | PascalCase + `Item` suffix | `ProjectItem`, `ExperienceItem` |

## Accessibility

- All `<a>` elements have `aria-label` when icon-only
- Images have descriptive `alt` text via the `imageAlt` field in data
- Skip-to-content link present at top of page
- Nav uses `aria-label="In-page jump links"`
- Sections use `aria-label` attributes

## Performance

- No heavy client-side libraries
- Images are static PNGs in `public/` (Next.js automatic optimization applies)
- Spotlight effect updates DOM style directly (no React state) to avoid re-renders
- IntersectionObserver cleaned up in `useEffect` return function
