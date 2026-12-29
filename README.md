<a href="https://matsoto.dev">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/header-light.png" />
    <img src="assets/header-dark.png" alt="MATS, Software Engineer · AI, with Dólar Blue Bolivia and MCP Packet Tracer" width="100%" />
  </picture>
</a>

**I'm Mateo Soto Gareca, a software engineer working with AI, based in Santa Cruz, Bolivia.** I design, ship and run systems built together with coding agents, and I check what they produce before it reaches anyone. I build tools that let AI agents drive real software (Packet Tracer, SketchUp, Blender, a GPU), and I run a production website and API that I have kept up since 2024.

**Open to remote roles (full-time or part-time) and freelance projects.** [Portfolio](https://matsoto.dev) · [LinkedIn](https://www.linkedin.com/in/mateo-andres-soto-gareca/) · Email: [mateoandres2208@gmail.com](mailto:mateoandres2208@gmail.com) · [a2024111556@estudiantes.upsa.edu.bo](mailto:a2024111556@estudiantes.upsa.edu.bo)

## How I work

- **Agents write a lot of the code; I own the result.** Every change ships with evidence: tests, a reproduction or a measurement. The AI's own report doesn't count.
- **I run what I build.** For each production deploy, the new build is tested before it replaces the old one, and the previous build is kept for a rollback. When something breaks, I write down the cause, the fix and how to verify it.
- **A failure never overwrites good data.** If a source goes down, the last verified value stays and is shown with its timestamp. A missing value is never replaced with a guess.
- **Docs change with the code.** If a pull request changes how something works, it isn't done until the documentation says the same thing.

## Flagship

<p align="center">
  <a href="https://github.com/Mats2208/MCP-Packet-Tracer"><img src="https://matsoto.dev/og/mcp-packet-tracer-en.jpg" alt="MCP Packet Tracer project cover with a network topology in the background" width="48%" /></a>
  <a href="https://www.dolarbluebolivia.click"><img src="https://matsoto.dev/og/dolar-blue-bolivia-en.jpg" alt="Dólar Blue Bolivia project cover featuring the exchange-rate dashboard" width="48%" /></a>
</p>

**[MCP Packet Tracer](https://github.com/Mats2208/MCP-Packet-Tracer)** · Describe a network in plain language: an AI designs it, validates it and builds it inside Cisco Packet Tracer, then checks it with ping. 476 stars and 39 forks, more than 15,000 release downloads, and about 6,800 downloads from [PyPI](https://pypi.org/project/packet-tracer-mcp/) in the last month. Network engineers [Simone Spinedi](https://www.youtube.com/watch?v=daJhmwXAKEI) and [Ryan's Routing Table](https://www.youtube.com/watch?v=_dhgNZWzLPA) made videos about it. [Site](https://www.mcpnetwork.top/) · [Case study](https://matsoto.dev/work/mcp-packet-tracer)

**[Dólar Blue Bolivia](https://www.dolarbluebolivia.click)** · Bolivia's parallel exchange-rate tracker and the first Google result for "dolar blue bolivia", built and run by me since 2024. It reads exchanges, P2P markets, banks and the central bank around the clock, and serves a public API that other sites use. It averaged about 1.8 million page views a month from November 2025 to October 2026. I run all of it: Linux server, API and background jobs, server-side rendered site, bots, and fintech sponsors. [Case study](https://matsoto.dev/work/dolar-blue-bolivia)

## Open-source contributions

Fixes I sent to tools I use. Each one starts from a bug I could reproduce.

**Merged**
- **[opencode #66546](https://github.com/anomalyco/opencode/pull/66546)** (233k stars) · The macOS app shipped Electron's stock executable UUID and never declared Local Network use, so it couldn't reach an OpenCode server on the LAN. Each build now gets its own UUID plus the Local Network prompt text. I verified it on a signed build on macOS, and the team reviewed and merged it.
- **[HyperFrames #8923](https://github.com/heygen-com/hyperframes/pull/8923)** (106k stars) · A `--start`/`--end` render returned the whole film's length instead of the clip's. Reviewed and approved by the team.
- **[mcp-for-blender #444](https://github.com/ahujasid/mcp-for-blender/pull/444)** (39k stars) · On Blender 5, installed as an extension, the add-on crashed because Blender removes `bl_info` after loading it. It now reads its version from a constant.
- **[midulive](https://github.com/midudev/midulive/commit/5530fcf)** (800+ stars, [midudev](https://github.com/midudev)'s macOS streaming app) · A destination never went live when its RTMP server rejected the legacy `releaseStream` or `FCPublish` calls. The repo only takes pull requests from collaborators, so I reported it in [issue #2](https://github.com/midudev/midulive/issues/2) with a tested fix, and midudev landed my commit as is.
- **[lian-li-linux #152](https://github.com/sgtaziz/lian-li-linux/pull/152)** · Wired HydroShift II support in an open-source Linux fan and RGB controller: raw fan duty, no more blank LCD, and a shutdown deadlock fixed.

**Shipped by the team**
- **[opencode #66545](https://github.com/anomalyco/opencode/pull/66545)** (233k stars) · Auto tabs now hide inside Herdr.app panes. The team shipped the same fix in their batch PR [#66841](https://github.com/anomalyco/opencode/pull/66841), citing mine, and the reporter [confirmed it](https://github.com/anomalyco/opencode/issues/66537) on a real Herdr.app.
- **[Playwright #44402](https://github.com/microsoft/playwright/pull/44402)** (102k stars) · The browser extension lost a tab when Chrome detached it twice within a few seconds. The team's bot reproduced the bug and confirmed my fix passed its tests; the team then shipped its own fix in [#44568](https://github.com/microsoft/playwright/pull/44568).

**In review**
- **[Tauri #16787](https://github.com/tauri-apps/tauri/pull/16787)** (113k stars) · On macOS, restarting an app pinned to the Dock opened a second, unpinned tile, because the new instance started while the old one was still alive. The fix waits for the old process to exit before relaunching, as agreed with a maintainer in [issue #16449](https://github.com/tauri-apps/tauri/issues/16449).
- **[ComfyUI #18005](https://github.com/Comfy-Org/ComfyUI/pull/18005)** (151k stars) · "Load Image (from Outputs)" picked up `Thumbs.db` and videos as if they were images.

## Recent work

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Mats2208/qwen-image-local"><img src="https://raw.githubusercontent.com/Mats2208/qwen-image-local/main/assets/banner.jpg" alt="Qwen Image Local banner" width="100%" /></a>
<br/><strong><a href="https://github.com/Mats2208/qwen-image-local">Qwen Image Local</a></strong><br/>
<sub>Type a prompt or drop up to 10 photos and Qwen-Image-2.1 renders it on a 12 GB GPU in about 35 s. Desktop app and CLI, with an honest benchmark against gpt-image-2. 22 stars, 18 forks.</sub>
</td>
<td width="50%" valign="top">
<a href="https://mats2208.github.io/sketchup-mcp-plomada/"><img src="https://raw.githubusercontent.com/Mats2208/sketchup-mcp-plomada/main/web/public/og.jpg" alt="Plomada website: a two-storey house built in SketchUp by its Ruby scripts" width="100%" /></a>
<br/><strong><a href="https://mats2208.github.io/sketchup-mcp-plomada/">Plomada</a></strong> · <a href="https://github.com/Mats2208/sketchup-mcp-plomada">Code</a><br/>
<sub>Your agent reads a drawing or a brief, writes the building in Ruby inside SketchUp, then looks at it, measures it and corrects it. New in 0.8: a Ruby kit for walls, roofs and stairs, and a website (in Spanish).</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Mats2208/voxel-factory"><img src="https://raw.githubusercontent.com/Mats2208/voxel-factory/main/docs/media/hero.webp" alt="Voxel Factory banner with a robot, a cat and other voxel characters on a keyboard" width="100%" /></a>
<br/><strong><a href="https://github.com/Mats2208/voxel-factory">Voxel Factory</a></strong><br/>
<sub>Ask your agent for "a robot and a cat arguing over the keyboard" and get back a vertical MP4 with 3D voxel characters, voices, lip sync and subtitles, rendered in Blender.</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Mats2208/studio-motion-v2"><img src="https://raw.githubusercontent.com/Mats2208/studio-motion-v2/master/demo/banner.png" alt="Studio Motion v2 banner" width="100%" /></a>
<br/><strong><a href="https://github.com/Mats2208/studio-motion-v2">Studio Motion v2</a></strong><br/>
<sub>Swap the voice-over and the whole ad re-times itself: every word, cut and 2D↔3D match lands on the voice. 8 Blender shots, 4 voices, 0 3D re-renders.</sub>
</td>
</tr>
</table>

## More projects

- **[HyprDesk](https://github.com/HyprDesk/hyprdesk)** · One agent plans while the others work in parallel, each in its own Git worktree. Four workers built its landing page in 75 minutes.
- **[PacketSmith](https://github.com/Mats2208/packetsmith)** · Terminal client for MCP Packet Tracer that draws the topology beside the conversation. [npm](https://www.npmjs.com/package/packetsmith)
- **[Sociedad Cruceña de Pediatría](https://scpediatria.com)** · Public website and admin panel for a medical society, in production with Astro, .NET and PostgreSQL.
- **[Audio Transcriber STT](https://github.com/Mats2208/Audio-Transcriber-STT)** · Audio, video or YouTube to transcript, notes and Q&A, with faster-whisper on your own GPU.
- **[ScanToSketchUp](https://github.com/Mats2208/ScanToSketchUp)** · Scan a room with an iPhone and get editable geometry in SketchUp.
- **[DeriBot](https://derivabot.matsoto.dev)** and **[EDOLab](https://github.com/Mats2208/EDO-FRONTEND)** · Math tutors from university: step-by-step multivariable derivatives, and ODEs solved with Euler and RK4.

**Stack** · Python · TypeScript · Rust · C# · Swift · SQL · FastAPI · .NET · Astro · React · Tauri · PostgreSQL · Docker · Linux · MCP

**Education** · Systems Engineering at UPSA, Santa Cruz, Bolivia (2024–2028, expected).

## GitHub activity

<p align="center">
  <a href="https://gitranks.com/profile/Mats2208">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://gitranks.com/badge/user/Mats2208/tier.svg?theme=dark">
      <img src="https://gitranks.com/badge/user/Mats2208/tier.svg?theme=light" alt="Mats2208 tier on GitRanks">
    </picture>
  </a>
  <a href="https://gitranks.com/profile/Mats2208">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://gitranks.com/badge/user/Mats2208/rank.svg?theme=dark">
      <img src="https://gitranks.com/badge/user/Mats2208/rank.svg?theme=light" alt="Mats2208 rank by stars on GitRanks">
    </picture>
  </a>
  <a href="https://gitranks.com/profile/Mats2208/country">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://gitranks.com/badge/user/Mats2208/rank.svg?scope=country&amp;theme=dark">
      <img src="https://gitranks.com/badge/user/Mats2208/rank.svg?scope=country&amp;theme=light" alt="Mats2208 rank by stars in Bolivia on GitRanks">
    </picture>
  </a>
  <a href="https://gitranks.com/profile/Mats2208">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://gitranks.com/badge/user/Mats2208/rank.svg?ranking=contributions&amp;theme=dark">
      <img src="https://gitranks.com/badge/user/Mats2208/rank.svg?ranking=contributions&amp;theme=light" alt="Mats2208 rank by contributions on GitRanks">
    </picture>
  </a>
  <a href="https://gitranks.com/profile/Mats2208">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://gitranks.com/badge/user/Mats2208/month.svg?theme=dark">
      <img src="https://gitranks.com/badge/user/Mats2208/month.svg?theme=light" alt="Mats2208 stars this month on GitRanks">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://gitranks.com/profile/Mats2208"><img src="https://gitranks.com/badge/user/Mats2208/profile-card.svg" alt="Mats2208 on GitRanks: rank by stars, contributions, country and Python" width="49%" /></a>
  <a href="https://github.com/Mats2208?tab=overview"><img src="assets/commit-activity.svg" alt="Monthly public commits in my repositories and in community and organization repositories" width="49%" /></a>
</p>

<p align="center">
  <a href="https://gitranks.com/profile/Mats2208">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://gitranks.com/badge/user/Mats2208/count-chart.svg?theme=dark">
      <img src="https://gitranks.com/badge/user/Mats2208/count-chart.svg?theme=light" alt="Mats2208 on GitRanks: stars on own repositories, last 24 months" width="98%">
    </picture>
  </a>
</p>

<sub>Numbers as of December 15, 2026. Sources: GitHub API (stars, forks, release downloads), pypistats.org and npm (package downloads), Google Analytics 4 (page views) and Google Search Console (search position, checked in October 2026). GitRanks badges update daily.</sub>
