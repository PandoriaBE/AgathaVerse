<div align="center">

<a href="https://pandoria.web.id">
  <img src="assets/hero.svg" width="100%" alt="AgathaVerse — Anime · Film · Drama · Novel — one universe"/>
</a>

<br/><br/>

<a href="https://pandoria.web.id"><img src="https://img.shields.io/badge/▶%20LIVE%20DEMO-pandoria.web.id-00ff9c?style=for-the-badge&labelColor=0d1117" alt="Live Demo"/></a>
&nbsp;
<img src="https://img.shields.io/website?url=https%3A%2F%2Fpandoria.web.id&style=for-the-badge&label=STATUS&labelColor=0d1117&up_color=00ff9c&down_color=ff2e88&up_message=ONLINE&down_message=OFFLINE" alt="Status"/>
&nbsp;
<img src="https://img.shields.io/badge/SOURCE-PRIVATE-ff2e88?style=for-the-badge&labelColor=0d1117" alt="Source: private"/>

<br/>

<sub><code>one engine</code> &nbsp;·&nbsp; <code>four realms</code> &nbsp;·&nbsp; <code>zero friction</code></sub>

</div>

<img src="assets/divider.svg" width="100%" alt=""/>

<br/>

> [!NOTE]
> **AgathaVerse** is the backend universe that powers **[Pandoria](https://pandoria.web.id)** —
> a single, fast, mobile-first home for anime, film, drama, and novels, built for Indonesian audiences.
> This repository is a public showcase. The engine source code is private.

<br/>

## ◈ &nbsp;The Four Realms

<div align="center">
  <img src="assets/realms.svg" width="100%" alt="Anime, Film, Drama, Novel"/>
</div>

<table>
<tr>
<td width="25%" valign="top">

**🎴 Anime**

Series, movies, and episodes with rich metadata and instant playback.

</td>
<td width="25%" valign="top">

**🎬 Film**

Live-action cinema, localized for Indonesian viewers.

</td>
<td width="25%" valign="top">

**📺 Drama**

K-Drama and TV series, season by season, episode by episode.

</td>
<td width="25%" valign="top">

**📚 Novel**

Light novels and manhwa with a clean, distraction-free reader.

</td>
</tr>
</table>

<img src="assets/divider.svg" width="100%" alt=""/>

## ◈ &nbsp;Boot Sequence

<div align="center">
  <img src="assets/terminal.svg" width="85%" alt="agathaverse boot sequence"/>
</div>

<img src="assets/divider.svg" width="100%" alt=""/>

## ◈ &nbsp;What Makes It Fast

<table>
<tr>
<td width="50%" valign="top">

### ⚡ Instant by design
Layered caching keeps popular content one hop away, so browsing feels immediate — even on mobile networks.

### 🧬 One universe, many sources
A pluggable provider layer unifies every realm behind one consistent API. Sources can change; the experience never does.

### 💬 Subtitles that speak Indonesian
Subtitles are prepared automatically in Bahasa Indonesia and kept ready for the next viewer.

</td>
<td width="50%" valign="top">

### 🖼️ Light on data
Artwork is optimized on the fly into modern formats — sharp visuals, a fraction of the bytes.

### 🛡️ Hardened core
Authenticated sessions, request throttling, and a minimal, non-root runtime by default.

### 🧪 Contract-tested
Every route is verified against its published specification before it ever reaches production.

</td>
</tr>
</table>

<img src="assets/divider.svg" width="100%" alt=""/>

## ◈ &nbsp;Architecture

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#0d1117','primaryColor':'#0d1117','primaryTextColor':'#00ff9c','primaryBorderColor':'#00ff9c','lineColor':'#00d4ff','fontFamily':'monospace'}}}%%
flowchart LR
    U(["👤 Viewers<br/>Web · Android"]) --> E{{"🛡️ Edge<br/>TLS"}}
    E --> V["🌌 AgathaVerse<br/>Engine"]
    V <--> C[("⚡ Cache")]
    V <--> D[("🗄️ Storage")]
    V --> P["🛰️ Providers"]
```

<p align="center"><sub>Clean architecture · modular monolith · one binary, four realms</sub></p>

<img src="assets/divider.svg" width="100%" alt=""/>

## ◈ &nbsp;Tech Arsenal

<div align="center">

<img src="https://skillicons.dev/icons?i=go,postgres,redis,docker,linux&theme=dark" alt="Go, PostgreSQL, Redis, Docker, Linux"/>

<br/><br/>

| Layer | Stack |
|:--|:--|
| **Engine** | Go — single static binary |
| **Storage** | PostgreSQL |
| **Cache** | In-memory + Redis |
| **Runtime** | Docker · Linux |
| **Contract** | OpenAPI, verified by tests |

</div>

<img src="assets/divider.svg" width="100%" alt=""/>

## ◈ &nbsp;Access

<table>
<tr>
<td>

🔒 &nbsp;**The source code is proprietary and not available in this repository.**

👀 &nbsp;Want to see it in action? Visit **[pandoria.web.id](https://pandoria.web.id)**.

🤝 &nbsp;For collaboration or business inquiries, open an [issue](../../issues) in this repository.

</td>
</tr>
</table>

<br/>

<div align="center">

<img src="assets/footer.svg" width="100%" alt=""/>

<sub>© 2026 AgathaVerse &nbsp;·&nbsp; All rights reserved &nbsp;·&nbsp; <a href="LICENSE">License</a></sub>

</div>
