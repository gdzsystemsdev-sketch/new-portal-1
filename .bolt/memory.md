# Project memory

## Product intent & audience

- "Mini Cookies" Agency Admin Portal — internal admin dashboard for a talent/creator agency; not public-facing.
- Built incrementally, section by section. Dashboard is the only completed page; the other 8 are deliberate empty scaffolding to be populated later.

## Brand personality & voice

- Minimalist, modern dark-mode SaaS aesthetic; crisp and understated rather than decorative.
- Wordmark "Mini Cookies." with the trailing period accented in pink.

## Visual design & UX direction

- Palette: pure black (#000000) canvas; elevated cards #0A0A0A / #111111 with thin subtle borders; deep pink (#FF1493) accent reserved for active nav states, active pills, highlights; white (#FFFFFF) primary text; muted gray (#888888) secondary labels.
- Box-based card layout, generous spacing, rounded corners.
- Top bar: brand logo far left; 9 `NavLink` items (pink active state) center/left; "Meetings" button (opens cross-page slide-over; closes via backdrop or X) and Logout button far right. Responsive across mobile → desktop.
- Placeholder pages: title + 1-line subtitle + 2 empty dark container cards.

## Decisions, constraints & rationale

- Stack: Vite + React, Tailwind classes, lucide-react icons, `@/` path alias (per `.bolt/prompt` global instructions).
- Routing via React Router (`react-router-dom`); each page is its own file in `src/pages/`.
- Routes/nav order: Dashboard `/dashboard`, Statistics `/statistics`, Payouts `/payouts`, Schedule `/schedule`, Staff `/staff`, Onboarding `/onboarding`, Competitions `/competitions`, Library `/library`, Tasks `/tasks`. `/` redirects to `/dashboard`; unknown routes fall back to dashboard. Direct URL access works.
- Dashboard (`Dashboard.tsx`) is locked as complete: KPI cards, All Models grid, Creator Profile slide-over drawer — do not alter.
- Meetings is a persistent top-bar control (slide-over), not a nav page.
- Avoid adding data or features to placeholder pages until the user populates each section.

## Open questions & assumptions

- Logout is currently a placeholder; no authentication flow exists.
- Meetings slide-over content beyond placeholder boxes is undetermined.
- Functionality of Statistics, Payouts, Schedule, Staff, Onboarding, Competitions, Library, and Tasks is undefined — to be specified per section in future turns.