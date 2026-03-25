# Changelog

All notable changes to the Portfolio project. Format: newest first.

---

## [Unreleased]

No unreleased changes.

---

## [1.0.0] — 2025-03-11

### Added
- `feat: add basePath /lander to next.config.ts` (`5ed110b`)
  - Added `basePath: "/lander"` to `next.config.ts` for correct Vercel deployment routing

### Added
- `feat: add Bitjourney and TelStudy to projects section` (`c10bc33`)
  - Added Bitjourney crypto education academy project entry
  - Added TelStudy minimalist quiz tool project entry
  - Added `public/images/projects/bitjourney.png` and `telstudy.png`

### Changed
- `feat: update portfolio with real resume data` (`3a277c4`)
  - Populated `data/about.ts` with real 4-paragraph biography
  - Populated `data/experience.ts` with 5 real work roles (2021–present)
  - Updated `data/socials.ts` with real social profile URLs
  - Added `public/resume.pdf` (122KB)

### Fixed
- `fix: spotlight stays fixed so it follows cursor on scroll` (`2da0b7f`)
  - Changed spotlight overlay from `absolute` to `fixed` positioning
  - Spotlight now correctly follows cursor when page is scrolled

### Fixed
- `fix: update GitHub and LinkedIn URLs with correct links` (`367c3ae`)
  - Updated `data/socials.ts` GitHub URL to `https://github.com/GalMoussan`
  - Updated LinkedIn URL to `https://www.linkedin.com/in/galmoussan97/`

### Added
- `feat: initial portfolio website` (`748599f`)
  - Scaffolded Next.js 16 + React 19 + TypeScript + Tailwind CSS 3
  - Implemented two-column responsive layout
  - Built `Spotlight` component (mouse-driven radial gradient)
  - Built `Nav` component (IntersectionObserver active state)
  - Built `ExperienceItem` component
  - Built `ProjectCard` component
  - Built `SocialIcons` component
  - Added `data/about.ts`, `data/experience.ts`, `data/projects.ts`, `data/socials.ts`
  - Added project screenshot images: portfolio, forever, roguelite, promptlib
  - Skip-to-content accessibility link
  - Footer with tech attribution (Next.js, Tailwind, Vercel, Inter)
