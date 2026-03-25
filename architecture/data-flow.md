# Data Flow

## Overview

All data is static. No API calls, no database queries, no build-time fetching.
Data flows from TypeScript files in `data/` into page components at build time.

## Flow Diagram

```
data/about.ts       ─┐
data/experience.ts  ─┤──► app/page.tsx ──► <section id="about">
data/projects.ts    ─┤                 ──► <section id="experience">
data/socials.ts     ─┘                 ──► <section id="projects">
                                       ──► SocialIcons (socials)
```

## Data Shapes

### `about.ts`
```ts
export const about: string[]
// Array of 4 biography paragraphs rendered as <p> tags
```

### `experience.ts`
```ts
export interface ExperienceItem {
  dateRange: string        // e.g. "2024 — Present"
  ariaLabel: string        // Accessible date description
  role: string             // Job title
  company: string          // Company name
  companyUrl: string       // Company website URL
  description: string      // Role description paragraph
  tags: string[]           // Tech stack tags
  links: { label: string; url: string }[]  // Optional related links
}
export const experience: ExperienceItem[]
```

### `projects.ts`
```ts
export interface ProjectItem {
  name: string             // Project display name
  url: string              // Live URL or GitHub link
  description: string      // Project description paragraph
  image: string            // Path to screenshot in /public/images/projects/
  imageAlt: string         // Alt text for accessibility
  tags: string[]           // Tech stack tags
  links: { label: string; url: string }[]  // Optional related links
  stars: number | null     // GitHub star count (null = not tracked)
}
export const projects: ProjectItem[]
```

### `socials.ts`
```ts
export interface Social {
  label: string            // "GitHub" | "LinkedIn" | "Twitter"
  url: string              // Profile URL
}
export const socials: Social[]
```

## Client-Side Interactivity

Two client components handle runtime behavior:

| Component | Trigger | Effect |
|-----------|---------|--------|
| `Spotlight` | `onMouseMove` on root div | Updates `background` style on fixed overlay div |
| `Nav` | `IntersectionObserver` on section elements | Updates `activeSection` state to highlight nav link |
