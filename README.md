<!--
Status: current. Last verified: 2026-12-25 (docs cleanup classification, not a live store check).
Source of truth: this README for what this repo is; each platform page for its platform status; llms.txt for the citable store and download summary. Docs index and write rules: AGENTS.md.
-->
# Asciipaper: live ASCII wallpaper engine for Linux, macOS, Android, Windows and the browser

Asciipaper (formerly ASCII Paper) is a live wallpaper engine drawn in ASCII
characters. If you are looking for a Wallpaper Engine alternative for Linux,
macOS or Android, or an animated ASCII wallpaper for your desktop or browser
new tab, start at [cyoren.github.io/asciipaper](https://cyoren.github.io/asciipaper/):
it has a live demo you can try in the browser, one page per platform, and the
download links. Styles include LEGO, pixel art, voxel, CRT, Game Boy, CMYK
print and Matrix code looks, and you can turn your own photo, GIF or video
into an ASCII wallpaper. Platform status, pricing and download details live
on the platform pages and in [llms.txt](llms.txt), not in this README.

Developers and AI agents who want the renderer itself, to build live ASCII
wallpapers, page backgrounds, videos or stills from GLSL shaders, should use
the open source engine: [cYoren/asciipaper-engine](https://github.com/cYoren/asciipaper-engine)
(MIT).

## This repository: the website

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

## Licence and attribution

This website repository is licensed under the Apache License 2.0 (see
[LICENSE](LICENSE) and [NOTICE](NOTICE)). Copyright 2026 Gustavo Marcelino
(medhub). The Asciipaper renderer in cYoren/asciipaper-engine is licensed
separately under MIT.
