<div align="center">

<img src=".github/assets/brand/banner.png" alt="Project Links: A static links homepage for the studio&#x27;s public project sites." width="100%">



<!-- vet-brand-kit:start -->
<p align="center">
  <img src=".github/assets/brand/logo.svg" alt="Studio Links Directory logo" width="60" height="60">
</p>

<p align="center">
  <a href="https://mjyoke1111.github.io/links/"><img src=".github/assets/brand/btn-live.svg" alt="Open Directory"></a>
  <a href="https://www.mjyoke1111.biz.id/"><img src=".github/assets/brand/btn-portfolio.svg" alt="Portfolio Hub"></a>
  <a href="SECURITY.md"><img src=".github/assets/brand/btn-security.svg" alt="Security"></a>
</p>
<!-- vet-brand-kit:end -->
<br>

<img src=".github/assets/logo.svg" alt="Project Links logo" width="72" height="72">

# Project Links

**A static links homepage for the studio's public project sites.**

<a href="https://mjyoke1111.github.io/links/"><img alt="live: mjyoke1111.github.io/links" src="https://img.shields.io/badge/live-mjyoke1111.github.io%2Flinks-2ea44f?style=flat-square"></a> <a href="LICENSE"><img alt="licence: Apache-2.0" src="https://img.shields.io/badge/licence-Apache--2.0-7fd3b4?style=flat-square"></a>
<a href="LICENSE"><img src="https://img.shields.io/github/license/mjyoke1111/links?style=for-the-badge&color=A78BFA&label=License" alt="License"></a>
<a href="https://github.com/mjyoke1111/links/stargazers"><img src="https://img.shields.io/github/stars/mjyoke1111/links?style=for-the-badge&color=FBBF24&label=Stars" alt="GitHub Stars"></a>
<a href="https://github.com/mjyoke1111/links/network/members"><img src="https://img.shields.io/github/forks/mjyoke1111/links?style=for-the-badge&color=38BDF8&label=Forks" alt="GitHub Forks"></a>
<a href="https://buymeacoffee.com/mjyoke1111"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=071222&labelColor=0B192E" alt="Buy Me a Coffee"></a>

<a href="https://mjyoke1111.github.io/links/"><b>Live site</b></a>

</div>


<!-- vet-poster:start -->
<p align="center">
  <img src=".github/assets/brand/poster.png" alt="Studio Links Directory architecture overview" width="100%">
</p>
<!-- vet-poster:end -->

## Overview

Project Links is a single static page that points to every public project site: the AI Model Reviewer, AI Game Studio, JevLab and the Free AI Model Hunter directory, each with a one-line note on what it is and what has been checked. It is served from GitHub Pages with no build step.

## Screenshots

<p align="center"><img src=".github/assets/screenshot-site.jpg" alt="The live links page" width="100%"><br><sub>The live links page</sub></p>

## Documentation

A static links homepage for public project sites.

[Open the hub](https://mjyoke1111.github.io/links/)

### Projects

- [Portfolio Hub](https://www.mjyoke1111.biz.id/): main overview of finished work and live counts across projects.
- [Free AI Model Hunter](https://free-ai-model-hunter.vercel.app/): provider access directory. Terms and availability need current provider checks.
- [AI Model Reviewer](https://mr.mjyoke1111.biz.id/): creative-output gallery and recorded run details. Judge scores are provisional, not a universal ranking.
- [AI Game Studio](https://games.mjyoke1111.biz.id/): browser games and build records. Device support varies.
- [JevLab](https://jev.lab.mjyoke1111.biz.id/): experiment methods and recorded-answer replays.
- [Labs Hub](https://lab.mjyoke1111.biz.id/): measured agent-evaluation labs hub.
- [DSH WorkBuddy Pro](https://mjyoke1111.github.io/dsh-workbuddy-pro/): multi-account DeepSeek Harness provider with `rust/wbpro-fast` N-API v3 acceleration (5.03× SSE, 382 dual-mode tests).
- [DSH Feather (`dsh-Go`)](https://mjyoke1111.github.io/dsh-Go/): lightweight multi-platform client (`v3.1.0`, 12.10 MB APK, >3,100× C11/SIMD SSH crypto, `rust/feather-fast` C-ABI).
- [G Photos Ultimate](https://mjyoke1111.github.io/gphotos-ultimate/): Morphe patch bundle for Google Photos 8.0.0–8.4.0 with 174.72× SHA-1 hex and 531 automated checks.
- [X Enhanced](https://mjyoke1111.github.io/x-enhanced/): focused `v4.2.0` Morphe bundle (`79` stock-first patches for X `12.48–12.51`) with master `Auto-translate everywhere`, instant translation, Post Filter v3, Mount/Clone, and 813 verified tests.
- [MJYOKE Morphe Patches](https://mjyoke1111.github.io/mjyoke-morphe-patches/): unified `v4.3.0` stock-first Morphe source (`101` patches: `79` X Enhanced + `22` G Photos Ultimate) with `rust/morphe-audit-fast` (27.09×).
- [GitHub Pages Open-Source Hub](https://mjyoke1111.github.io/): root hub and `llms.txt` for all public repositories, harness plugins, and Morphe bundles.

Links were updated on 17 December 2026. Availability can change, and a live page does not guarantee every feature or claim; read each project's own evidence before relying on it. See [SECURITY.md](SECURITY.md) to report issues.

### Local preview

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000`. This is a static HTML/CSS site with an original SVG mark and no runtime dependency, account, API key or model call. External project links open in a new tab.

### Scope

This repository publishes the hub only. It does not publish the linked products' source or grant rights to their content. Keep keys, credentials and private files out of this repository. Review each project's own evidence and limitations before relying on it.

## What's new

Highlights, newest first:

- Added `X Enhanced` (`v4.2.0`) and `MJYOKE Morphe Patches` (`v4.3.0`) GitHub Pages sites to `index.html` and `README.md` (17 December 2026)

- Added Rust-accelerated DeepSeek Harness (`DSH WorkBuddy Pro`, `DSH Feather`), `G Photos Ultimate`, and the root GitHub Pages open-source hub to `index.html` and `README.md` (15 December 2026)

- Add Apache-2.0 licence; update README licence section and badge (`d1266a1`)
- docs: professional README homepage with banner, logo and badges (`5dcd667`)
- docs: point links to custom domains (`45d6df6`)

## Install

There is no build step and nothing to install. Clone the repository and preview it locally (see [Local preview](#local-preview)):

```bash
git clone https://github.com/mjyoke1111/links.git
cd links
python3 -m http.server 8000 --bind 127.0.0.1
```

## Usage

- **Visit:** the live page is at [mjyoke1111.github.io/links](https://mjyoke1111.github.io/links/).
- **Add or edit a project:** change its entry in `index.html` (name, link and one-line note), preview locally, then open a pull request. GitHub Pages republishes the page once the change is merged.
- **How it fits together:** see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Tech stack

| Layer | Technology |
|---|---|
| Site | Static HTML and CSS |
| Hosting | GitHub Pages |

## Contributing

This is a studio repository maintained by its owner and the studio's agents. Open an issue to report a problem or suggest a change; for code or content changes, open a pull request from a feature branch against the default branch with a short description of what changed and how it was checked. Keep secrets, tokens and personal data out of commits (every change is scanned with gitleaks).


## Support

<p align="center">
  If <strong>Project Links</strong> saves you time, consider supporting ongoing development:
</p>
<p align="center">
  <a href="https://buymeacoffee.com/mjyoke1111" target="_blank" rel="noopener noreferrer">
    <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" height="48">
  </a>
</p>
## Licence

Licensed under the [Apache License, Version 2.0](LICENSE). Copyright 2026 mjyoke1111; see [NOTICE](NOTICE).

<div align="center"><sub>Part of the <a href="https://www.mjyoke1111.biz.id">mjyoke1111</a> studio.</sub></div>
