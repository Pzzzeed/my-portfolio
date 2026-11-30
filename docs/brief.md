# Brief — my-portfolio

> Editable via PR only · Tech Lead owns this file · Workers read only
> Last updated: 2026-11-30

## What this project is

Seed's public portfolio as a Full Stack Developer. Within about a minute a visitor should see what Seed does, open real work, and reach Contact or the Resume.

## Users, and who decides what

- Real users: visitors, both technical and non-technical
- Admin/owner (scope, content facts, merges to `main`): Seed
- Team: Tech Lead (plan, review, merge to `develop`), workers (issues and PRs)

## Architecture (as-built today)

- Single-page React 18 + Vite 4 + Tailwind 3, no backend
- Motion/3D: framer-motion, react-tilt, Three.js (R3F 8, drei 9)
- Contact form: EmailJS, three `VITE_APP_EMAILJS_*` env vars
- Content: `src/constants/index.js`
- Hosting: Vercel, production https://www.peeranatp.com
- No tests, no CI

## Conventions — violations get a PR rejected

| Rule | How to verify |
|---|---|
| English only on the site | Read the changed copy |
| Seed confirms every fact; no invented metrics, roles or clients | PR links Seed's approval |
| shop-ledger and Restaurant POS use neutral names and sample data labeled as sample, with no link to the live systems or private code | Review copy, images, links |
| Never commit phone, home address, date of birth, CV contents or secrets | Review the diff |
| New motion uses GSAP only; content is readable without motion | Reduced-motion check |
| No hover-only content, preloader, custom cursor or scroll-jacking | Keyboard and touch check |
| Content reveal <= 400 ms; signature motion <= 1.2 s, once per load | Review code |
| Text contrast >= 4.5:1, touch targets >= 44 px, one h1, unique ids | Test or measurement in the PR |
| First screen at 390x844 shows name, role and an action, with no horizontal overflow | Screenshot in the PR, viewed by the reviewer |
| Stay on React 18 | `package.json` |

## Commands actually used (copy-paste ready)

- install: `npm ci`
- lint: `npm run lint`
- test: not set up yet (Phase 1 adds it)
- build: `npm run build`
- run/dev: `npm run dev`
- deploy: Seed merges `develop` → `main` (Vercel); the team never deploys

## Branching & merge policy

- `<type>/issue-N` from `develop`; PRs target `develop`. No direct pushes to `main` or `develop` (policy only, no branch protection).
- Tech Lead merges to `develop` when tests and CI pass, and closes the issue by hand (`Closes #N` does not fire outside the default branch). Until CI exists: docs-only PRs need review, the CI PR needs its own green run, nothing else merges.
- Release: one `develop` → `main` PR per phase, opened by the Tech Lead. Only Seed approves and merges it; nobody else merges into `main`.
- Docs-only PRs need no deploy.

## CI/CD ownership

- GitHub Actions runs lint, test and build on PRs to `develop` and `main`.
- A merge to `main` is a production deploy. A push to another branch may create a Vercel preview.

## Definition of Done (every issue)

- [ ] Lint, test and build are green in CI
- [ ] New behavior has tests that fail without the change
- [ ] Keyboard, reduced motion, 390 px and desktop checked
- [ ] UI PRs have screenshots; the PR states what, issue, tests and risks

## Guardrails

- Workspace: `~/projects/dev/my-portfolio`; one git worktree per issue
- `npm ci`, lint, test, build and a dev server on 127.0.0.1 are allowed for this project; remove `node_modules` and `dist` afterwards. Docker needs Seed's approval each time.
- Never submit the real contact form; mock EmailJS in tests
- Never touch anything outside the workspace; never deploy without approval
- When blocked, stop and report in the project channel

## References

- Reading order for every task: this brief → `docs/plan.md` → `GLOSSARY.md` (if it exists) → ADRs linked here (only when touching that rule)
