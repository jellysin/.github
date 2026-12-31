<!-- markdownlint-disable MD013 MD033 MD041 -->
<!-- A centred header needs inline HTML, a banner image and badge
     lines past 80 columns, so those rules are off for this file.
     The prose below still wraps at 80 where links allow. -->
<div align="center">

  <picture>
    <source media="(max-width: 540px)" srcset="jellysin-phone.png">
    <img src="jellysin-wide.png" alt="JellySin — independent plugins for Jellyfin 12" width="100%">
  </picture>

JellySin builds independent plugins for people who run a Jellyfin 12 server.

[![Release](https://img.shields.io/static/v1?label=release&message=v0.1.1&style=for-the-badge&color=3b82f6&labelColor=111a35)](https://github.com/jellysin/.github/releases) <!-- x-release-please-version -->
[![CI](https://github.com/jellysin/.github/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/jellysin/.github/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/License-EUPL--1.2-3b82f6?style=for-the-badge&labelColor=111a35)](https://github.com/jellysin/.github/blob/main/LICENSE)

  [Plugin repository](https://github.com/jellysin/repo) ·
  [Principles](https://github.com/jellysin/.github/blob/main/docs/principles.md) ·
  [Contributing](https://github.com/jellysin/.github/blob/main/CONTRIBUTING.md) ·
  [Support](https://github.com/jellysin/.github/blob/main/SUPPORT.md) ·
  [Discord](https://discord.gg/xrNmh56vb7)

</div>

**JellySin Last.fm** is available in the plugin catalogue. Trakt is in development. The SnatchArr plugin has no implementation or installable package yet.

## Start here

- **Install the Last.fm plugin:** you need Jellyfin 12.4 or later, as set in
  [plugin.json](https://github.com/jellysin/plugin-lastfm/blob/main/plugin.json).
  In the dashboard, open plugin repositories and add the address below. Install
  **JellySin Last.fm** from the catalogue, then restart Jellyfin.

  ```text
  https://raw.githubusercontent.com/jellysin/repo/main/manifest.json
  ```

- **Configure Last.fm:**
  [plugin-lastfm](https://github.com/jellysin/plugin-lastfm) covers scrobbling,
  favourites, insights, discovery and playlists.
- **Propose a change:**
  [CONTRIBUTING.md](https://github.com/jellysin/.github/blob/main/CONTRIBUTING.md)
  sets out branch, pull request and verification rules.

## Projects

- [**plugin-lastfm**](https://github.com/jellysin/plugin-lastfm) ([docs](https://jellysin.github.io/plugin-lastfm/)) · *released*<br>
  Scrobbling, favourites, insights, discovery and playlists.

- [**plugin-trakt**](https://github.com/jellysin/plugin-trakt) ([docs](https://jellysin.github.io/plugin-trakt/)) · *in development*<br>
  Scrobbling, watched history, ratings, watchlists and lists; no release yet.

- [**plugin-snatcharr**](https://github.com/jellysin/plugin-snatcharr) ([docs](https://jellysin.github.io/plugin-snatcharr/)) · *design stage*<br>
  Plans for connecting Jellyfin to [SnatchArr](https://github.com/lusoris/SnatchArr).

- [**release-helper**](https://github.com/jellysin/release-helper) ([docs](https://jellysin.github.io/release-helper/)) · *released*<br>
  Reproducible packages, verified releases and updates of the plugin repository.

- [**repo**](https://github.com/jellysin/repo) ([docs](https://jellysin.github.io/repo/)) · *released*<br>
  The plugin repository, one address to add in Jellyfin.

- [**release-helper-sandbox**](https://github.com/jellysin/release-helper-sandbox) ([docs](https://jellysin.github.io/release-helper/status/#release-sandbox)) · *test only*<br>
  Tests the release pipeline. **Do not install this plugin or add its test catalogue.**

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'ui-sans-serif, Segoe UI, Helvetica, Arial, sans-serif', 'fontSize': '15px', 'primaryColor': '#111a35', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#3b82f6', 'lineColor': '#3b82f6', 'edgeLabelBackground': '#111a35', 'tertiaryColor': '#0b1020'}}}%%
flowchart TD
  classDef input fill:#0b1020,stroke:#06b6d4,stroke-width:2px,color:#e2e8f0
  classDef step fill:#111a35,stroke:#3b82f6,stroke-width:2px,color:#e2e8f0
  classDef decide fill:#111a35,stroke:#8b5cf6,stroke-width:2px,color:#e2e8f0

  plugins["Plugins<br/>Last.fm: released<br/>Trakt: in development<br/>SnatchArr: design stage"]:::input
  helper["release-helper<br/>reproducible packages"]:::step
  catalogue["repo<br/>plugin repository"]:::step
  jellyfin["Jellyfin 12<br/>plugin catalogue"]:::decide

  plugins -->|releases packaged by| helper
  helper -->|adds a release to| catalogue
  catalogue -->|installs in| jellyfin
```

## Community and licence

- **Names:** **JellySin** combines Jellyfin plus sin, a little temptation for
  your media server; said `JELLY-sin`. Plugins target
  [Jellyfin 12](https://github.com/jellyfin/jellyfin) independently.
- **Contribute:** development happens in public on topic branches with
  Conventional Commit pull requests and squash merges; read
  [CONTRIBUTING.md](https://github.com/jellysin/.github/blob/main/CONTRIBUTING.md).
- **Support:** open bug reports in the affected repository per
  [SUPPORT.md](https://github.com/jellysin/.github/blob/main/SUPPORT.md),
  report vulnerabilities privately per
  [SECURITY.md](https://github.com/jellysin/.github/blob/main/SECURITY.md), or
  join [Discord](https://discord.gg/xrNmh56vb7).
- **Licence:** project code uses the
  [European Union Public Licence 1.2](https://github.com/jellysin/.github/blob/main/LICENSE)
  (EUPL-1.2). plugin-snatcharr is GPL-3.0-or-later because it
  [links against Jellyfin](https://github.com/jellysin/plugin-snatcharr#licence).
  Some files carry another licence, stated in the file or in a LICENSE file
  next to it.

## Standards and governance

- **Code standards:** [HISS-21](https://github.com/jellysin/.github/blob/main/AGENTS.md) and
  [NASA/JPL Power of 10](https://github.com/jellysin/.github/blob/main/docs/principles.md)
  require bounded, deterministic code.
- **Delivery rules:** [Conventional Commits](https://github.com/jellysin/.github/blob/main/CONTRIBUTING.md)
  and release-please drive
  [Releases](https://github.com/jellysin/.github/releases) and
  [CHANGELOG.md](https://github.com/jellysin/.github/blob/main/CHANGELOG.md).

[![CodeQL](https://github.com/jellysin/.github/actions/workflows/codeql.yml/badge.svg?branch=main&event=push)](https://github.com/jellysin/.github/actions/workflows/codeql.yml)
[![OpenSSF Scorecard](https://img.shields.io/badge/OpenSSF-Scorecard-06b6d4?style=for-the-badge&labelColor=111a35)](https://scorecard.dev/viewer/?uri=github.com/jellysin/.github)
[![CodeRabbit](https://img.shields.io/badge/Reviews-CodeRabbit-8b5cf6?style=for-the-badge&logo=coderabbit&logoColor=white&labelColor=111a35)](https://coderabbit.ai)
[![HISS-21](https://img.shields.io/badge/Standards-HISS--21-06b6d4?style=for-the-badge&logo=nasa&labelColor=111a35)](https://github.com/jellysin/.github/blob/main/AGENTS.md)
[![Power of 10](https://img.shields.io/badge/NASA_JPL-Power_of_10-3b82f6?style=for-the-badge&logo=nasa&labelColor=111a35)](https://github.com/jellysin/.github/blob/main/docs/principles.md)
[![Conventional Commits](https://img.shields.io/badge/Commits-Conventional-8b5cf6?style=for-the-badge&logo=conventionalcommits&logoColor=white&labelColor=111a35)](https://github.com/jellysin/.github/blob/main/CONTRIBUTING.md)
