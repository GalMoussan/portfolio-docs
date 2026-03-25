# Task Board

## Phase 1 — Foundation

| ID   | Task | Status | Branch / Commit | Notes |
|------|------|--------|-----------------|-------|
| T001 | Scaffold Next.js project | DONE | `b4109b7` initial portfolio website | Next.js 16 + React 19 + TS + Tailwind 3 |
| T002 | Implement layout and global styles | DONE | `b4109b7` | `app/layout.tsx`, `globals.css`, Inter font, slate-900 bg |
| T003 | Build Spotlight component | DONE | `b4109b7` | `components/Spotlight.tsx` — radial gradient on mouse move, fixed overlay |
| T004 | Build Nav component (IntersectionObserver) | DONE | `b4109b7` | `components/Nav.tsx` — 3 sections, active indicator |
| T005 | Build About section + data | DONE | `b4109b7` | `data/about.ts` — 4 paragraphs |
| T006 | Build Experience section + ExperienceItem | DONE | `b4109b7` | `components/ExperienceItem.tsx`, `data/experience.ts` — 5 roles |
| T007 | Build Projects section + ProjectCard | DONE | `b4109b7` | `components/ProjectCard.tsx`, `data/projects.ts` — 6 projects |
| T008 | Build SocialIcons component | DONE | `b4109b7` | `components/SocialIcons.tsx`, `data/socials.ts` — GitHub, LinkedIn, Twitter |
| T009 | Populate real resume data | DONE | `3a277c4` update portfolio with real resume data | Updated about, experience, socials |
| T010 | Add Bitjourney and TelStudy projects | DONE | `c10bc33` add Bitjourney and TelStudy to projects section | Added with images |
| T011 | Fix spotlight scroll behavior | DONE | `2da0b7f` spotlight stays fixed so it follows cursor on scroll | Changed overlay to `fixed` positioning |
| T012 | Fix GitHub and LinkedIn URLs | DONE | `367c3ae` update GitHub and LinkedIn URLs with correct links | Corrected profile URLs |
| T013 | Add basePath /lander to next.config.ts | DONE | `5ed110b` add basePath /lander to next.config.ts | Required for deployment path |
| T014 | Upload resume PDF | DONE | `3a277c4` | `public/resume.pdf` — 122KB |

## Phase 2 — Enhancements (Planned)

| ID   | Task | Status | Notes |
|------|------|--------|-------|
| T015 | Add contact section / email CTA | PENDING | |
| T016 | Add OG image and social meta tags | PENDING | Currently missing og:image |
| T017 | Add analytics | PENDING | Vercel Analytics or Plausible |
| T018 | Light/dark mode toggle | PENDING | |
| T019 | Blog or writing section | PENDING | |
