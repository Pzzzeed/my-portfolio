# Plan — my-portfolio (phases)

> Owner: Tech Lead (update when a phase completes) + Seed (decides when to open a new phase)
> Workers read only — day-to-day tasks live on GitHub issues, not here

## Phase 1 — Safety net and broken things

- **Prerequisites:** brief and plan merged to `develop`; `develop` branch, GitHub issues and Actions available
- **Exit criteria:** CI green on every PR; the contact form rejects empty and invalid input; every menu link reaches its section; the first screen at 390x844 shows name, role and Resume; `npm audit --omit=dev` reports no high or critical; Seed merges the release PR
- [ ] CI, Vitest and Testing Library; Vite 4 → 7, Node 22 pinned
- [ ] Remove the 3D ball, the Three.js stack and unused 3D files
- [ ] Remove the map, sweetalert, React Router and the catch-all rewrite
- [ ] Fix duplicate ids, headings, menu button, links and touch targets
- [ ] Contact: labels, validation, inline status, email and LinkedIn links
- [ ] Fix typos, dead links and outdated labels

## Phase 2 — Ledger theme and content (blocked by Phase 1)

- **Prerequisites:** Phase 1 released; Seed confirmed all copy; sample screenshots for shop-ledger and Restaurant POS, screenshots for the other two projects
- **Exit criteria:** four projects visible without hover or click; all motion works with keyboard, touch and reduced motion; framer-motion and react-tilt removed; design review has no impact-3 item open; Seed merges the release PR
- [ ] Design tokens and page order: Hero, Projects, Experience, Tech, About, Contact
- [ ] Ledger hero: static role, three actions, printed receipt
- [ ] GSAP setup with one reduced-motion fallback
- [ ] Projects: Accounting System (whole system, React + Firebase), shop-ledger, Restaurant POS (whole system), Neatly Hotel (team project: backend, database, Stripe), with stack strips
- [ ] Experience newest first (Yarrow since Aug 2023); shorter About

## Phase 3 — Speed and SEO (blocked by Phase 2)

- **Prerequisites:** Phase 2 released; final hero design for the preview image
- **Exit criteria:** first load under 1 MB transferred; link preview shows title, description and image; `robots.txt` and `sitemap.xml` are real files; unknown URLs return 404; Seed merges the release PR
- [ ] Compress, resize and lazy-load images
- [ ] Title, description, canonical (www.peeranatp.com), Open Graph
- [ ] `robots.txt`, `sitemap.xml`, 404 page

## Phase 4 — Future ideas (Seed picks)

- [ ] React 19 upgrade

## Rules

- Opening a new phase = Seed approval only; the Lead runs the pre-flight check (prerequisites exist) before proposing it
- Issues are sequenced by dependency; `blocked-by: #N` issues are assigned only after the blocker merges
- When a phase completes, the Lead updates this file (via PR) and summarizes to Seed
- Day-to-day task details live on GitHub issues, not here
