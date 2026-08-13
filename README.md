# Terra — Dashboard

A single-file web dashboard for **Terra, an AI pentester with persistent memory**. It surfaces
Terra's engagements as *runs*: each run has a pivot timeline (P1→P11), a set of validated
findings, and the remediation PR each finding opened — the "we don't just detect, we remediate"
story, plus the persistent-memory angle where one Atlas `failure_modes` memory carries a run
across the host→cloud wall that stalls the same model cold.

## What's here

- `index.html` — the entire app. Vanilla HTML/CSS/JS, no frameworks, no build step, no network calls.
  - **Overview** tab — derived summary stats, recent runs, findings-by-severity bars, top ATT&CK
    techniques, and the "1 memory crossed the host→cloud wall" callout.
  - **Runs** tab — a table of all runs; each row opens a **run detail** view with the pivot
    timeline, the validated findings paired to their PRs (issue ↔ PR), and a memory side-note.
  - Working light/dark theme toggle (persists to `localStorage`, defaults to light).
- `assets/` — self-hosted Geist / Geist Mono fonts + `fonts.css`.
- `favicon.svg`, `vercel.json`.

## Design system

This dashboard **matches the `rangeforge-dashboard` design system** 1:1 — same CSS custom-property
theming (warm-stone neutrals, teal `--accent-data`, square `--radius:0`, 14px card gaps, tabular
`.mono`), same app shell (sticky sidebar, sticky topbar with `DEMO` badge), and the same component
vocabulary (`.card`, `.stat`, `.badge`, `.att`, tables, `.side-card`). Severity is a **separate**
semantic scale (CRITICAL red / HIGH orange / MEDIUM yellow) so it reads at a glance and never
collides with the teal accent.

## Preview locally

```sh
cd terra-dashboard
python3 -m http.server 8000
# open http://localhost:8000
```

(A static server is needed so the self-hosted fonts in `assets/` load with correct paths.)

## Deploy

Deploy via **Vercel** — `vercel.json` is already configured (`framework: null`, `cleanUrls`,
long-lived cache headers on `/assets/fonts/*`):

```sh
vercel        # preview
vercel --prod # production
```

---

Built at the **MongoDB Persistent Context Sprint Hackathon, Aug 13 2026** — all code new work.
