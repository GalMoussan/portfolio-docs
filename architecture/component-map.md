# Component Map

## Component Tree

```
RootLayout (app/layout.tsx)  [server]
└── Home (app/page.tsx)       [server]
    └── Spotlight              [client — 'use client']
        ├── <a> skip-to-content link
        └── <div> max-w-screen-xl layout
            ├── <header> sticky left column
            │   ├── <h1> Gal Moussan
            │   ├── <h2> Tech Lead & Full-Stack Developer
            │   ├── <p> tagline
            │   ├── Nav          [client — 'use client']
            │   └── SocialIcons  [server]
            └── <main id="content"> scrollable right column
                ├── <section id="about">
                │   └── about.map(paragraph => <p>)
                ├── <section id="experience">
                │   ├── experience.map(item => ExperienceItem)  [server]
                │   └── <a> View Full Résumé
                ├── <section id="projects">
                │   ├── projects.map(project => ProjectCard)   [server]
                │   └── <a> View Full Project Archive
                └── <footer> built-with attribution
```

## Component Details

### `Spotlight` (client)
- Wraps entire page
- Tracks `onMouseMove` at the root container level
- Maintains a `ref` to a fixed overlay `<div>`
- Updates overlay `background` style directly (no state update = no re-render)
- Overlay is `z-30`, `pointer-events-none`, `fixed inset-0`

### `Nav` (client)
- Rendered inside the sticky left header
- Hidden on mobile/tablet (`hidden lg:block`)
- Observes `#about`, `#experience`, `#projects` with `IntersectionObserver`
- `rootMargin: '0px 0px -60% 0px'` — fires when section enters top 40% of viewport
- Active link gets `w-16` indicator line + `text-slate-200`

### `ExperienceItem` (server)
- Receives one `ExperienceItem` object as prop
- Renders date range, role, company link, description, and tag chips
- Hover state: card gets `bg-slate-800/50` via `group-hover/item`

### `ProjectCard` (server)
- Receives one `ProjectItem` object as prop
- Renders project image, name (with arrow icon), description, and tag chips
- Image links to project URL with `target="_blank"`

### `SocialIcons` (server)
- Iterates over `socials` array
- Renders SVG icons for GitHub, LinkedIn, and Twitter
- Each icon is an `<a>` with `aria-label`
