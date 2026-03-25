# Known Issues

## Open Issues

### KI-001 — Missing OG / Social Meta Tags
- **Severity**: Medium
- **Area**: SEO / Discoverability
- **Description**: `app/layout.tsx` only sets `title` and `description` metadata. There is no `og:image`, `og:url`, `twitter:card`, or `twitter:image`. The site unfurls poorly when shared on social media or messaging apps.
- **Fix**: Add `openGraph` and `twitter` fields to the `metadata` export in `app/layout.tsx`. Create a 1200x630 OG image and place it in `public/`.
- **Status**: OPEN

### KI-002 — Company URLs Not Linked
- **Severity**: Low
- **Area**: Content / UX
- **Description**: All `companyUrl` values in `data/experience.ts` are set to `'#'` (placeholder). Clicking company names in the Experience section does not navigate anywhere useful.
- **Fix**: Update `companyUrl` in `data/experience.ts` for each role with the actual company website URL.
- **Status**: OPEN

### KI-003 — Project GitHub Links Are Generic
- **Severity**: Low
- **Area**: Content
- **Description**: The Roguelite game and AI Animation Prompt Library projects have `url: 'https://github.com/GalMoussan'` — pointing to the general GitHub profile rather than specific repos. If the repos are public, update to direct repo URLs.
- **Status**: OPEN

### KI-004 — No Contact Method on Page
- **Severity**: Medium
- **Area**: UX / Conversion
- **Description**: There is no email address, contact form, or contact section on the page. Visitors who want to reach out have no path other than social links (LinkedIn, GitHub, Twitter).
- **Fix**: Add a Contact section or at minimum an email `<a href="mailto:...">` link.
- **Status**: OPEN

### KI-005 — basePath /lander Inconsistency
- **Severity**: Low
- **Area**: Configuration
- **Description**: `next.config.ts` sets `basePath: "/lander"`. The `url` in `data/projects.ts` for the Personal Portfolio entry points to `https://galmoussan.github.io` (no `/lander`). The correct live URL with the base path should be verified and updated.
- **Status**: OPEN

### KI-006 — No Test Coverage
- **Severity**: Low
- **Area**: Quality
- **Description**: The project has no unit, integration, or E2E tests. Given the static nature of the site this is low risk, but component rendering tests and a basic E2E smoke test would prevent regressions.
- **Fix**: Add Vitest for component unit tests and Playwright for a basic E2E smoke test.
- **Status**: OPEN

## Resolved Issues

### KI-RES-001 — Spotlight Did Not Follow Cursor on Scroll
- **Resolved in**: `2da0b7f`
- **Description**: Spotlight overlay was `absolute` so it tracked relative to the document, not the viewport. After scrolling, the gradient drifted out of sync with the cursor.
- **Resolution**: Changed overlay `<div>` className from `absolute` to `fixed`.

### KI-RES-002 — Incorrect Social Profile URLs
- **Resolved in**: `367c3ae`
- **Description**: GitHub and LinkedIn URLs in `data/socials.ts` were placeholder or incorrect values.
- **Resolution**: Updated to `https://github.com/GalMoussan` and `https://www.linkedin.com/in/galmoussan97/`.
