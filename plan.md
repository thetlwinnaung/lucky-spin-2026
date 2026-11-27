# Ko Thet Solar — Implementation & Design Plan

## Scope

Build a real corporate website for Ko Thet, a Myanmar commercial solar installer founded in 2024 with 100+ completed projects across residential, commercial, shop, warehouse, and school sites. The site will be a React/Express/tRPC/Drizzle Webdev project with a managed MySQL database, public marketing pages, a savings estimate flow, owner-only lead management, and CSV export.

## Implementation approach

- Frontend: React + Wouter + Tailwind CSS, with page routes `/`, `/estimate`, and `/admin`.
- Backend: tRPC procedures for savings calculation, lead creation, owner lead listing, and CSV export. Public estimate results are calculated deterministically from address/building type/monthly bill; lead rows persist the submitted address, estimate, UTM source, contact details, and timestamps.
- Database: extend `drizzle/schema.ts` with a `solarLeads` table and add query helpers in `server/db.ts`; run the checked-in migration through the project database workflow.
- Owner access: preserve the starter Manus OAuth/session flow and require `ctx.user.role === "admin"` for admin procedures. The owner is promoted by the existing `OWNER_OPEN_ID` path when available.
- Notifications: on lead creation, send a compact owner-only notification through the platform runtime API; notification failure is logged but does not fail the lead submission.
- Maps: use the platform Maps proxy for geocoding and a satellite static map URL. The estimate page displays a live address map when geocoding succeeds and a clear fallback state when it does not.
- Runtime: declare the platform-managed `pnpm dev` process on port 3000 and serve `public/manus-routes.json` with all page routes.

## Design direction

### Style candidates

- Corporate energy editorial — probability 0.08
- Technical field-report modernism — probability 0.06
- Premium infrastructure journal — probability 0.05

Chosen: **Corporate energy editorial**.

### Design Movement

A restrained infrastructure editorial system: asymmetrical content bands, oversized section numerals, field photography, and thin construction-like dividers.

### Core Principles

1. Credibility before novelty: dense proof points, project specifics, licences, and operational detail.
2. Precision in every surface: square cards, 1px rules, disciplined spacing, no decorative effects.
3. Warm clarity: white space and deep green hierarchy with amber reserved for decisions.
4. Field realism: installation photography, crew moments, warehouse roofs, and map-led estimating.

### Color Philosophy

Deep green `#0F3D2E` anchors trust, technical competence, and long-term stewardship. White keeps the site architectural and legible. Amber `#F2A900` is used only for actions and live decision moments such as estimating and requesting a site assessment. Ink and muted green-grey support long reading without introducing competing brand colors.

### Layout Paradigm

Long horizontal editorial bands with off-axis content: a full-bleed hero, an overlapping white estimate panel, split proof sections, and project stories that alternate image and data. Avoid a repetitive centered card grid.

### Signature Elements

- A thin amber rule or index number that labels major sections.
- Data-led project bands with `kW`, savings, and payback treated like engineering annotations.
- Dense footer and utility bar that make the company feel operationally established.

### Interaction Philosophy

Interactions should feel like a site assessment workflow: short, direct, and low-friction. Dropdown navigation reveals clear service groupings, the hero CTA moves into the estimate flow, and estimate inputs update the result without theatrics. Buttons are square and purposeful; focus states use a visible amber outline.

### Animation

Use only short opacity/translate reveals for section entry and subtle image zoom on project hover. No gradients, parallax, glowing effects, looping hero video, or excessive motion. Respect reduced-motion preferences.

### Typography System

IBM Plex Sans throughout. Use 12–13px uppercase utility labels with letter-spacing, 16–18px body copy, 36–64px headlines, and tabular/semibold numerals for system sizes and savings. Keep line lengths editorial and left aligned.

### Brand Essence

**Positioning:** Myanmar commercial solar systems engineered for dependable savings, delivered by a local team that stays accountable after commissioning.

Personality: measured, capable, accountable.

### Brand Voice

Headline example: “Solar infrastructure for the way Myanmar works.”
CTA example: “See your savings.”

### Wordmark & Logo

Use a compact custom wordmark treatment: “KO THET” in spaced uppercase with a small amber vertical energy bar at the left, paired with “SOLAR” as a smaller subline. It reads like an established engineering contractor, not a consumer app.

### Signature Brand Color

Deep green `#0F3D2E`.

## Page structure

- `/`: utility bar, main nav with dropdowns, hero, estimate panel, solutions, industries, figures, case studies, financing, dated news, and dense footer.
- `/estimate`: address/building type/monthly bill form; satellite map; system-size, yearly savings, and payback result; site-assessment form.
- `/admin`: authenticated owner-only lead table with filters, key lead fields, estimate details, UTM source, and CSV download.

## Project structure

- `client/src/pages/Home.tsx`: marketing homepage sections and navigation.
- `client/src/pages/Estimate.tsx`: savings calculator, map preview, and lead form.
- `client/src/pages/Admin.tsx`: owner-only dashboard and CSV export action.
- `client/src/components/SiteChrome.tsx`: reusable header/footer/navigation.
- `client/src/lib/estimate.ts`: shared estimate display types and formatting.
- `server/routers.ts`: public estimate, lead submission, and owner admin procedures.
- `server/db.ts`: lead insert/list queries.
- `drizzle/schema.ts`: users + solar leads schema.
- `drizzle/`: migration history.
- `public/manus-routes.json`: page route manifest.
- `public/assets/`: generated installation photography.

## Delivery

Run diagnostics, apply migrations, verify the managed dev runtime, inspect the home/estimate/admin pages, run typecheck/build, and commit the finished implementation to the canonical remote for the Webdev checkpoint. Publication remains off unless explicitly requested.
