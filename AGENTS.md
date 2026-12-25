# AGENTS.md

Asciipaper website: only the public site, served by GitHub Pages from
`main`. No app code and no releases here. The renderer is
`cYoren/asciipaper-engine` (open source, MIT); the app is a separate
private repo. This file is the docs index and the write rules; there is
no `docs/` folder.

## Docs index

| Doc | Status | Owns |
|---|---|---|
| `README.md` | current | What this repo is and where to go instead. No store status, prices or versions |
| `llms.txt` | current, machine-facing | Citable summary for agents and generative search: key facts, page list, store and download links |
| `index.html` plus the platform pages (`wallpaper-engine-*.html`, `open-source-wallpaper-engine.html`) | current, user-facing | Each platform page owns its own platform status, requirements and install path |
| `privacy.html`, `community.html`, `support.html`, `dmca.html` | current, user-facing, store-linked | Their own policy and support text. Store listings link here, so URLs do not move |
| `sitemap.xml`, `robots.txt` | current, machine-facing | Crawler page list. Every public page is in the sitemap, with a current lastmod |
| `demos/` | generated | Live demo pages. Never hand-edit |
| `AGENTS.md` (this file) | current | Docs index, canonical owners, write rules |

Precedence when pages disagree: the platform page for its platform >
`llms.txt` summary > `README.md` pointers. A page or doc with no row in
this index is unverified: check it before citing or linking it.

## Canonical owners

- Platform status, requirements and pricing: the platform page first,
  summarised in `llms.txt`. `README.md` points at them and copies no
  status, price or version, so it cannot go stale on a store launch.
- Store and download links: `llms.txt`, Stores and downloads section.
  The Linux tarball link is version-pinned; a release that changes it
  updates that line in the same PR as the site change, or the link is
  stale. Never copy a version number into README or a platform page
  without naming this owner.
- Page inventory: `sitemap.xml`. Adding, removing or renaming a public
  page updates `sitemap.xml` (with lastmod), the `llms.txt` Pages list
  and this index in the same PR. A page missing from any of the three is
  the sprawl this rule exists to stop.
- Engine facts (renderer, specs, agent loop): `cYoren/asciipaper-engine`
  README and llms.txt. This site summarises and links, never forks the
  reference.
- Generated output: `demos/` is generated and never hand-edited. Known
  break, recorded 2026-12-25: `build-demos.sh` in this repo still targets
  the app repo layout (`docs/demos/`, `wallpapers/lib`, `./asciipaper`)
  and cannot rebuild `demos/` from this repo as-is. Do not run it here
  until it is fixed or replaced; fixing it is a code change, not docs.
- Machine-facing and user-facing pages get no visible status headers:
  `llms.txt`, `sitemap.xml`, `robots.txt` and the HTML pages are exempt.
  `README.md` carries its header as an HTML comment.

## Docs write rules

- New doc or page: add its row to the index above in the same PR, plus
  `sitemap.xml` and `llms.txt` entries for a public page. A new Markdown
  doc also gets a status header (current, superseded, archived or
  historical, plus last verified, superseded-by where relevant, and its
  source of truth), an owner, and a supersedes or expiry line.
- No new doc when README, llms.txt or a platform page already owns the
  topic. Extend the owner instead.
- Snapshots (audit, plan, handoff, status report) are born historical:
  date in the name or header, never linked from README, llms.txt or the
  sitemap as current truth. Entry points point at this index, never at a
  dated snapshot.
- Never copy a count, version, price or store-status claim into a second
  place. Point at the owner named above.
- Fix or flag a wrong page in the PR that found it; do not leave a known
  stale claim for a later cleanup.
- Plain static HTML, no build step: editing a file and committing to
  `main` publishes it. That makes the same-PR rules above the only gate,
  so they are not optional.
