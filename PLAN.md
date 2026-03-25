# Portfolio — Architecture Vision & Phase Outline

## Vision

A fast, accessible, single-page portfolio website that showcases Gal Moussan's experience,
projects, and technical depth to prospective employers and collaborators.

## Architecture Summary

- **Framework**: Next.js 16 (App Router) — SSR/SSG, file-based routing, metadata API
- **Rendering**: Static with client components for interactivity (Spotlight, Nav)
- **Styling**: Tailwind CSS 3 utility-first, dark slate theme
- **Data layer**: Static TypeScript files in `data/` — no runtime database
- **Deployment**: Vercel, base path `/lander`

## Phases

### Phase 1 — Foundation (DONE)
Initial project scaffold, layout, sections, data layer, and deployment.

| Task | Description | Status |
|------|-------------|--------|
| T001 | Scaffold Next.js project | DONE |
| T002 | Implement layout and global styles | DONE |
| T003 | Build Spotlight component | DONE |
| T004 | Build Nav component (IntersectionObserver) | DONE |
| T005 | Build About section + data | DONE |
| T006 | Build Experience section + ExperienceItem component | DONE |
| T007 | Build Projects section + ProjectCard component | DONE |
| T008 | Build SocialIcons component | DONE |
| T009 | Populate real resume data (about, experience, socials) | DONE |
| T010 | Add project entries (Portfolio, Bitjourney, TelStudy, Forever, Roguelite, PromptLib) | DONE |
| T011 | Fix spotlight scroll behavior (fixed overlay) | DONE |
| T012 | Fix GitHub and LinkedIn URLs | DONE |
| T013 | Add basePath /lander to next.config.ts | DONE |
| T014 | Upload resume PDF | DONE |

### Phase 2 — Enhancements (PLANNED)
Potential future improvements.

| Task | Description | Status |
|------|-------------|--------|
| T015 | Add contact section / email CTA | PENDING |
| T016 | Add OG image and social meta tags | PENDING |
| T017 | Add analytics (Vercel Analytics or Plausible) | PENDING |
| T018 | Light/dark mode toggle | PENDING |
| T019 | Blog or writing section | PENDING |
