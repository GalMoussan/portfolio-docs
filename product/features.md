# Features

## Implemented (v1.0)

### Mouse Spotlight Effect
- Radial gradient follows cursor across the entire page
- Uses `fixed` positioning so it tracks correctly during scroll
- Implemented via direct DOM style mutation (no state re-renders)
- Color: `rgba(29, 78, 216, 0.15)` — subtle blue tint

### Active Section Navigation
- Sticky left-column navigation visible on `lg` breakpoint and above
- IntersectionObserver detects which section is in viewport
- Active link shows extended indicator line (`w-16`) and bright text (`text-slate-200`)
- Inactive links animate to active state on hover

### About Section
- Four-paragraph biography
- Military background (IDF officer), tech career, personal interests

### Experience Section
- 5 work roles from 2021 to present
- Each card: date range, role, company (linked), description, tech tag chips
- "View Full Résumé" link opens `public/resume.pdf` in new tab

### Projects Section
- 6 featured projects with screenshot thumbnails
- Each card: image, project name (linked), description, tech tag chips
- "View Full Project Archive" links to GitHub profile

### Social Icons
- GitHub, LinkedIn, Twitter links in left column footer
- SVG icons with accessible `aria-label`

### Responsive Layout
- Mobile/tablet: single-column, sticky section header banners
- Desktop (`lg`): two-column split (48% sticky header / 52% scrollable content)

### Accessibility
- Skip-to-content link
- Section `aria-label` attributes
- Image alt text on all project thumbnails
- Keyboard-navigable links

## Planned (Phase 2)

| Feature | Priority | Notes |
|---------|----------|-------|
| Contact section / email CTA | High | Currently no way to contact directly from the page |
| OG image and social meta tags | High | Missing `og:image` — unfurls poorly on social media |
| Analytics | Medium | Vercel Analytics or Plausible for traffic insights |
| Light/dark mode toggle | Low | Currently dark-only |
| Blog / writing section | Low | For technical articles |
