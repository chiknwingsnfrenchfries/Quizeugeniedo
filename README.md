# quiz.eugeniedo.com

Neighbourhood quiz for Eugénie Do. Hosted on GitHub Pages with the custom domain in `CNAME`.

## Compiled build only

The source code is lost. This repo holds only the build output. The page loads
`assets/index-DwfY3vao.js` (see `index.html`). `assets/index-C6UMJK4t.js` is an older bundle
that nothing loads.

Changes are small, careful edits to that minified file. Test them locally before merging:

```
npx serve .
```

Edits made so far:
- **2026-12 (issue #1):** the `leads` insert also sends `source: "quiz.eugeniedo.com"` and
  `matches` (the top 5: rank, name, region, match_pct). It needs the `leads.matches` column
  (migration `20261209000000_bigin_sync.sql` in the Eugeniewebpage repo).

Plan: rebuild the quiz as an Astro site in the Eugeniewebpage repo so it has real source again.

## Where leads go

The quiz form saves to Supabase (`leads` table). From there, `send-lead-email` sends the emails
and `sync-to-bigin` creates the contact, a Buyer inquiry and a "Quiz results" note in Bigin.
Both are documented in the Eugeniewebpage README.

## Deploying

Settings → Pages → Source must stay on **Deploy from a branch: `main` / `(root)`**. Every merge
to `main` publishes the site. (With Source set to "GitHub Actions" nothing deploys, because
this repo has no workflow.)
