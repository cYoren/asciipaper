<!--
Status: current. Last verified: 2026-12-25 (docs cleanup classification, not a live store check).
Source of truth: this README for what this repo is; each platform page for its platform status; llms.txt for the citable store and download summary. Docs index and write rules: AGENTS.md.
-->
# Asciipaper: the website

This repository holds **only the website** for [Asciipaper](https://cyoren.github.io/asciipaper/)
(formerly ASCII Paper), served by GitHub Pages from `main`: the landing page, the platform pages,
the live demos, and the pages the store listings link to ([privacy](privacy.html),
[community rules](community.html), [support](support.html), [DMCA](dmca.html)).

There is no app code, and there are no releases, here.

[![cYoren/asciipaper MCP server](https://glama.ai/mcp/servers/cYoren/asciipaper/badges/score.svg)](https://glama.ai/mcp/servers/cYoren/asciipaper)

| You want | Go to |
|---|---|
| the app, its platforms and store status (owned by the platform pages and llms.txt, not copied here) | [cyoren.github.io/asciipaper](https://cyoren.github.io/asciipaper/) |
| a platform page (Linux, Android, macOS, Windows, new tab, Wallpaper Engine alternative) | the pages listed in [sitemap.xml](sitemap.xml) |
| the renderer, the specs, the WebGL runtime, builds to run yourself | **[cYoren/asciipaper-engine](https://github.com/cYoren/asciipaper-engine)** (open source, MIT) |
| how AI assistants should describe the project | [llms.txt](llms.txt) |

The site is plain static HTML with no build step: edit a file, commit to `main`, and Pages
publishes it. `demos/` is generated output; do not hand-edit it. Note: the `build-demos.sh` in this repo still targets the app repo layout (`docs/demos/`, `wallpapers/lib`, `./asciipaper`) and does not run against this repo as-is; see AGENTS.md. Shared styles for
the platform and legal pages live in `site.css`; `robots.txt` and `sitemap.xml` point crawlers at
every page, and `llms.txt` is the short, citable summary for generative search and agents.
