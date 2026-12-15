<!-- ===== THEME-AWARE HERO BANNER ===== -->
<!-- GitHub automatically shows dark.svg in dark mode and light.svg in light mode -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="dark_v3.svg">
  <source media="(prefers-color-scheme: light)" srcset="light_v3.svg">
  <img alt="Pallav Dholariya" src="light_v3.svg">
</picture>

<!-- ===== VISITOR COUNTER (Phase 7a) ===== -->
<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Shivala-08&label=Profile%20Views&color=00E5FF&style=for-the-badge" alt="Profile views" />
</p>

## Identity

<h2 align="center">AI/ML Engineer · Systems Builder · Open Source</h2>

<p align="center">
  Curious enough to learn anything.<br>
  Disciplined enough to ship.
</p>

<p align="center">
  Computer Science student interested in software engineering,<br>
  open-source ecosystems, and AI/ML.<br>
  I enjoy building systems, investigating technical problems,<br>
  and turning ideas into working implementations.<br>
  Currently exploring software supply chain security through<br>
  <a href="https://github.com/Shivala-08/bear-research">BEAR Mini Research</a>.
</p>

<p align="center">
  🟢 <strong>OPEN TO SOFTWARE ENGINEERING · OPEN-SOURCE · AI/ML INTERNSHIPS</strong>
</p>

<p align="center">
  <a href="resume.pdf">Resume</a> ·
  <a href="https://www.linkedin.com/in/pallavdholariya/">LinkedIn</a> ·
  <a href="https://github.com/Shivala-08">GitHub</a> ·
  <a href="mailto:pallavdholariya@gmail.com">Email</a> ·
  <a href="https://portfolio-v3-sooty-nine.vercel.app/">Portfolio</a>
</p>

<br>

<!-- Section rule, recoloured to the arc-reactor palette (Phase 3) -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/divider.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/divider-light.svg">
    <img alt="" src="assets/divider-light.svg" width="100%">
  </picture>
</p>

## 🔬 Featured Research — BEAR Mini Research

### Exploring Inherited Software Supply Chain Risk

An independent research prototype investigating whether projects with good repository-level
security practices still inherit risk from weakly maintained or vulnerable dependencies.

**Repository:** [BEAR Mini Research](https://github.com/Shivala-08/bear-research) · [Research reports](https://github.com/Shivala-08/bear-research/tree/main/reports) · [GUAC notes](https://github.com/Shivala-08/bear-research/blob/main/GUAC.md) · [Methodology](https://github.com/Shivala-08/bear-research#h-experimental-methodology)

### Research Stack

- **OpenSSF Scorecard** — repository security assessment
- **Syft** — SBOM generation (SPDX + CycloneDX)
- **OSV-Scanner** — vulnerability identification
- **GUAC** — supply-chain graph ingestion and enrichment
- **Python** — data normalization and analysis

### Preliminary Experiment

| Metric | Result |
|---|---:|
| Repositories analyzed | 11 |
| Ecosystems | npm, PyPI |
| Package records | 2,633 |
| Unique PURLs | 2,210 |
| Vulnerability records | 482 |
| Unique OSV identifiers | 364 |
| Passing unit tests | 39 |

### Research Questions

1. Which Scorecard security checks fail most frequently?
2. Do well-scored projects inherit risks from their dependencies?
3. Are multiple projects relying on the same weak or vulnerable packages?

### What Is Actually Implemented

- Pinned-checkout collection, Scorecard, Syft, and OSV-Scanner runs: 44/44 commands
  succeeded on the saved snapshot.
- Normalization, PURL mapping, coverage accounting, and the three research tables, with
  missing data kept separate from failing data.
- GUAC graph layer: 11/11 SBOMs ingested locally, 6,803 `IsDependency` edges and
  36 `HasSourceAt` rows exported after deps.dev enrichment.
- Direct vs. transitive classification for 8 of 11 repositories. 1,871 of 2,631 package
  rows stay `UNKNOWN` where no dependency root was identifiable — reported, not hidden.
- 39 `unittest` tests covering the parser, mapping, GUAC, and dependency-graph paths.

**Status:** Exploratory research prototype. The sample is small (11 repositories) and not
statistically representative. Vulnerability counts are *collected OSV records*, not proof
of exploitability. Full dependency-depth coverage is uneven across repositories, and the
`UNKNOWN` bucket is not a random sample.

> This is an independent experiment inspired by the OpenSSF BEAR mentorship project.
> It is **not** an official OpenSSF project, deliverable, or endorsed implementation.

<br>

---

## 🔨 Currently Building

| Project | Focus |
|---|---|
| 🔬 BEAR Research | Software supply chain security |
| 🚀 Deploy Forge | Git-backed deployment infrastructure |
| 🌐 The Skynet | Custom WebGL + performance engineering |
| 🧩 Context Transfer | macOS menu bar · portable LLM context cards |

> Building → measuring → breaking → fixing → shipping.

<br>

---

## 📊 Selected Engineering Results

| Project | Measurement | Result |
|---|---|---:|
| The Skynet | 3D renderer bundle | **883 KB → 24.9 KB** |
| Deploy Forge | Local production build | **~15s** |
| Context Transfer | Token compression | **18.4k → 2.1k tokens · 89% smaller** |
| BEAR Research | Package records analyzed | **2,633** |

> Each number above is reproducible from the linked repository. The BEAR figure counts
> collected package records in a convenience sample, not ecosystem-wide coverage.

<br>

---

## 🚀 Featured: Deploy Forge — Git-Backed Deployment Infrastructure

### Why I Built It
I got tired of repeating the manual compile loop: `clone` → `install` → `build` → `copy` → `commit` → `push` → `deploy` for static site prototypes. Traditional serverless applications (like Next.js deployed on Vercel) have read-only filesystems and runtimes that cannot compile arbitrary code. I built Deploy Forge to move this process out of the application request lifecycle.

### Pipeline Flow
```text
GitHub Repository
       │
       ▼
[Deploy Forge API] ──(repository_dispatch)──► [GitHub Actions Runner]
                                                       │
                                                       ▼
                                            [Isolated Build Zone]
                                            - Clone external repo
                                            - npm install && npm build
                                                       │
                                                       ▼
                                            [Path Rewriter Script]
                                            - sed absolute URLs
                                                       │
                                                       ▼
                                            [Git Commit & Push Back]
                                                       │
                                                       ▼
                                            [Vercel Auto-Redeploy]
                                                       │
                                                       ▼
                                                   Live URL
```

### Engineering Challenges & Path Rewriting
When static sites are built, assets like scripts and styles default to absolute references:
```html
<script src="/main.js">
```
When served on a platforms sub-path (`/sites/{id}/`), these references break. Deployed sites must run under sub-path directories without manual configuration.

The pipeline handles this by executing a recursive regex rewording pass on the built HTML and CSS assets inside the runner before pushing back:
```bash
find "public/sites/${SITE_ID}" -name "*.html" -exec \
  sed -i "s|href=\"/|href=\"${BASE_PATH}/|g; s|src=\"/|src=\"${BASE_PATH}/|g" {} \;
```

### Tradeoffs
Using Git commits back to the main repository provides version history and simple persistence for free. However, Vercel must redeploy the DeployForge platform for every new commit, introducing a `30–60s` deployment propagation delay.

* **Status:** `🟢 PRODUCTION`
* [View Source](https://github.com/Shivala-08/deploy-forge) · [Live Demo](https://deploy-forge-4klc.vercel.app)
* [Architecture Docs](https://github.com/Shivala-08/deploy-forge/blob/main/docs/architecture.md) · [Security Model](https://github.com/Shivala-08/deploy-forge/blob/main/docs/security.md) · [Failure Modes](https://github.com/Shivala-08/deploy-forge/blob/main/docs/failure-modes.md) · [Benchmarks](https://github.com/Shivala-08/deploy-forge/blob/main/docs/benchmarks.md)

<br>

---

## 🌐 The Skynet — Custom WebGL Portfolio OS

An interactive browser-based operating system designed to display my technical work while keeping bundle payloads minimal.

### From Library User → Systems Builder
The site's main hero section featured a 3D point network representing a neural graph. Originally loaded via `three.js` and `React Three Fiber`, it introduced an `883 KB` JavaScript chunk and caused blocking rendering frames on mobile.

I deleted the framework dependencies and wrote a dedicated GPU renderer (`mini-renderer.ts`, ~500 lines) that executes WebGL draw calls directly, dropping 3D bundle cost from **883 KB to 24.9 KB** (a **97% reduction**).

### Rendering Flow
```text
Mouse Drag / Scroll Input
          │
          ▼
 [Interaction Layer] ──(raycast hit-test)──► [Matrix Math (mini-math.ts)]
                                                      │
                                                      ▼
                                            [WebGL MiniRenderer]
                                            - Perspective camera
                                            - Shaded mesh instancing
                                            - Per-vertex point cloud
                                                      │
                                                      ▼
                                                 Framebuffer
```

### Engineering Details & Transform Bug
* **Shader Gradients:** Avoided multi-material overhead by baking the color-grade function directly into the point/line fragment shaders.
* **Transform Bugs:** During development, camera raycast picking failed. Debugging revealed an incorrect column-major matrix transposition inversion in the math loop. I resolved it by correcting the row-column indices in `Mat4.invert`.

* **Status:** `🟢 PRODUCTION`
* [View Source](https://github.com/Shivala-08/The-skynet) · [Live Demo](https://pallav-os.vercel.app)
* [Performance Docs](https://github.com/Shivala-08/The-skynet/blob/main/docs/performance.md) · [Rendering Docs](https://github.com/Shivala-08/The-skynet/blob/main/docs/RENDERING.md)

<br>

---

## 🧩 Context Transfer — Portable Context for Any AI Conversation

A native macOS menu bar app that turns any LLM or application conversation into a portable context card you can paste into a new session to resume work. Menu-bar only (no Dock icon), zero third-party dependencies — SwiftUI + AppKit with `URLSession` for all HTTP.

### Why I Built It
Starting a new AI session means re-explaining the whole problem: the goal, every decision made so far, the constraints, the current state. It's lost the moment you close the window. Context Transfer makes that context portable — select the conversation in any app (browser, editor, chat, notes), press `⌘⇧X`, and swap it for a structured card with **Goal**, **Key Decisions**, **Constraints & Preferences**, **Current State**, **Resources & Links** (copied verbatim), and **Open Questions** — tight bullets meant as the first message in a fresh session.

### Capture Flow
```text
Select text in any app
        │
        ▼
⌘⇧X  ── global hotkey, re-recordable, collision-checked
        │
        ▼
[CaptureService]
 - exclusion-list check first (never captures from 1Password / Keychain Access)
 - save clipboard; read selected text via Accessibility API, else synthetic ⌘C
 - poll NSPasteboard changeCount every ~20ms (≤500ms) — no fixed sleeps
 - restore original clipboard after extraction
        │
        ▼
[ExtractionBackend]  ── Ollama (local, default, 8K window)  ── or  ──  Anthropic claude-sonnet-4-6 (key in Keychain)
        │   structured card; validation: malformed output retried once, then flagged
        ▼
[Floating non-activating panel]  ── near cursor; Esc / click-away / Copy
        │   18.4k → 2.1k tokens · 89% smaller
        ▼
Paste into a new session
```

### Engineering Details & Tradeoffs
* **Clipboard-safe capture:** a flat 100–150ms sleep after a synthetic copy is a guess — slow apps silently leave stale clipboard content, fast apps waste time. The hotkey instead polls `NSPasteboard.changeCount` every ~20ms for up to ~500ms and only proceeds when the copy actually lands, then restores the original clipboard (`string` + `changeCount`).
* **Silent hotkey collisions:** `NSEvent`'s global monitor doesn't fail loudly when another app already owns a combo — it just never fires, which looks like a silent bug. Mitigated with an unusual default (`⌘⇧X`), a re-recordable picker, and a "Test hotkey" check in Settings.
* **Sandbox tradeoff:** synthesizing `Cmd+C` via `CGEvent` and hosting a global hotkey monitor both require capabilities App Sandbox blocks — so the app ships sandbox-disabled (the same distribution model as Raycast/Alfred), and must be Developer ID-signed + notarized rather than distributed via the Mac App Store. A signed `.dmg` is planned.
* **Two interchangeable backends:** a single `ExtractionBackend` protocol with two implementations — **local Ollama** (default: private, free, explicit 8K context window) and **cloud Anthropic** (`claude-sonnet-4-6`, API key stored in the macOS Keychain). Data transmits only when a cloud backend is explicitly configured.
* **Measured result:** every capture reports original vs. card token estimate (`~4` chars/token heuristic); Full / Balanced / Minimal compression levels control how much survives — e.g. **18.4k → 2.1k tokens · 89% smaller**.

* **Status:** `🟢 PRODUCTION`
* [View Source](https://github.com/Shivala-08/context-shifter) · [Site](https://context-transfer.vercel.app)
* [PRD](https://github.com/Shivala-08/context-shifter/blob/main/docs/PRD.md) · [TRD](https://github.com/Shivala-08/context-shifter/blob/main/docs/TRD-v2.md) · [Build Manual](https://github.com/Shivala-08/context-shifter/blob/main/docs/BUILD_MANUAL-v2.md) · [Release Notes](https://github.com/Shivala-08/context-shifter/blob/main/docs/RELEASE_NOTES_v0.1.0.md)

<br>

---

## 🧠 Engineering Principles

**01 — Constraints before architecture**
Understand the actual limitation before choosing the solution.

**02 — Smallest useful system first**
Build enough to prove the idea before expanding the abstraction.

**03 — Measure before optimizing**
No performance claim without a measurement.

**04 — Optimize the bottleneck**
Don't rewrite the world because one component is slow.

**05 — Ship → observe → iterate**
A deployed system teaches more than an unfinished abstraction.

<br>

---

## 🛠 Technical Stack

### Languages
Python · JavaScript · TypeScript · SQL · Bash

### Security & Research
OpenSSF Scorecard · Syft · OSV-Scanner · SBOM (SPDX, CycloneDX) · PURLs

### Backend & Data
FastAPI · PostgreSQL · Supabase · REST APIs · JSON

### Frontend
React · Next.js · Tailwind CSS · HTML · CSS · Framer Motion · Lenis

### Infrastructure
Docker · GitHub Actions · Vercel · Cloudflare · Linux

### Tools
Git · GitHub · VS Code · Claude Code · Antigravity IDE

<br>

---

## 📈 GitHub Activity

<div align="center">

<!-- Streak — full width · cyan structure, gold flame -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=Shivala-08&hide_border=true&background=05060A&stroke=00E5FF&ring=00E5FF&fire=FFC857&currStreakLabel=00E5FF&sideLabels=8892A6&currStreakNum=F8FAFC&sideNums=F8FAFC&dates=4E5868&titleColor=00E5FF&card_width=1180" />
  <img width="100%" src="https://streak-stats.demolab.com/?user=Shivala-08&hide_border=true&background=FFFFFF&stroke=0891B2&ring=0891B2&fire=A16207&currStreakLabel=0891B2&sideLabels=64748B&currStreakNum=0F172A&sideNums=0F172A&dates=94A3B8&titleColor=0891B2&card_width=1180" alt="Streak" />
</picture>

<br>

<!-- Stats — center width · icons carry the gold emphasis -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats-eight-theta.vercel.app/api?username=Shivala-08&show_icons=true&count_private=true&include_all_commits=true&hide_rank=true&hide_border=true&title_color=00E5FF&icon_color=FFC857&text_color=8892A6&bg_color=05060A&card_width=500" />
  <img width="60%" src="https://github-readme-stats-eight-theta.vercel.app/api?username=Shivala-08&show_icons=true&count_private=true&include_all_commits=true&hide_rank=true&hide_border=true&title_color=0891B2&icon_color=A16207&text_color=64748B&bg_color=FFFFFF&card_width=500" alt="GitHub Stats" />
</picture>

<br>

<!-- ===== ACTIVITY RADAR (generated by .github/scripts/generate_radar.py) ===== -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Shivala-08/Shivala-08/projects/radar.svg" />
  <img width="60%" src="https://raw.githubusercontent.com/Shivala-08/Shivala-08/projects/radar-light.svg" alt="GitHub activity radar — commits, issues, pull requests, reviews, repositories" />
</picture>

<br>

<!-- ===== CONTRIBUTION REACTOR CORE (generated by .github/scripts/generate_reactor.py) =====
     Replaces the third-party 3D isometric graph. Same 53-week calendar, but the volume is a
     heat ring (cyan = active week, gold = peak week, graphite = quiet week) around a live core:
     emitters from the plate rim, a dashed counter-rotating ring, a week-boundary dial, and a
     14s sensor sweep that never crosses the number. Peak week, active weeks, average and
     longest daily run are read out around it, plus a measured language mix.
     Header names the instrument; the Stark reference is a caption line. -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Shivala-08/Shivala-08/projects/reactor.svg" />
  <img width="78%" src="https://raw.githubusercontent.com/Shivala-08/Shivala-08/projects/reactor-light.svg" alt="Contribution reactor core — 53 weeks of contribution volume as a heat ring, with peak week, active weeks, average per active week and longest daily run" />
</picture>

<br>

<!-- ===== CONWAY'S GAME OF LIFE ===== -->
<img src="https://raw.githubusercontent.com/Shivala-08/Shivala-08/output/scripts/game-of-life/dist/game-of-life.svg" alt="Contribution grid — Conway's Game of Life" />

</div>

<br>

<!-- ===== CODING QUOTE (Phase 7b) ===== -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=dark&border=false&backgroundColor=05060A&quoteColor=8892A6&authorColor=00E5FF&symbolColor=00E5FF" />
    <img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=light&border=false&backgroundColor=FFFFFF&quoteColor=64748B&authorColor=0891B2&symbolColor=0891B2" alt="Coding quote" />
  </picture>
</p>

<!-- ===== RANDOM DEV JOKE (Phase 7c · static badge service) ===== -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://readme-jokes.vercel.app/api?bgColor=%2305060A&borderColor=%2300E5FF&qColor=%2300E5FF&aColor=%23FFC857&textColor=%238892A6" />
    <img src="https://readme-jokes.vercel.app/api?bgColor=%23FFFFFF&borderColor=%230891B2&qColor=%230891B2&aColor=%23A16207&textColor=%2364748B" alt="Random dev joke" />
  </picture>
</p>

<br>

---

## 🧪 Other Builds

<div align="center">
  <img width="100%" src="https://raw.githubusercontent.com/Shivala-08/Shivala-08/projects/projects.svg" alt="Featured Projects Grid" />
</div>

<div align="center">

| Project | Role | Status | Links |
| --- | --- | --- | --- |
| `BEAR Research` | Solo | 🟡 Research | [Repo](https://github.com/Shivala-08/bear-research) |
| `Deploy Forge` | Solo | 🟢 Live | [Repo](https://github.com/Shivala-08/deploy-forge) · [🔗 Live Demo](https://deploy-forge-4klc.vercel.app) |
| `The Skynet` | Solo | 🟢 Live | [Repo](https://github.com/Shivala-08/The-skynet) · [🔗 Live Demo](https://pallav-os.vercel.app) |
| `Omnitrix OS` | Solo | 🟢 Live | [Repo](https://github.com/Shivala-08/ben-10-os) · [🔗 Live Demo](https://ben-10-os.vercel.app) |
| `CineVault` | Solo | 🟢 Live | [Repo](https://github.com/Shivala-08/cinevault) · [🔗 Live Demo](https://cinevault-eight-red.vercel.app) |
| `Context Transfer_` | Solo | 🟢 Live | [Repo](https://github.com/Shivala-08/context-shifter) · [🔗 Site](https://context-transfer.vercel.app) |

</div>

<br>

### 🟢 Omnitrix OS
* **Problem:** Build a highly interactive, responsive 3D dashboard representation of the Omnitrix interface.
* **Build:** Utilized Next.js, Three.js, and GSAP timeline choreography with custom Web Audio synthesis.
* **Result:** Achieved steady `116fps` render speed on mobile and desktop devices.
* [Repo](https://github.com/Shivala-08/ben-10-os) · [Demo](https://ben-10-os.vercel.app)

### 🎬 CineVault
Full-stack movie discovery application built on the TMDB API — infinite trending feed, a mood board for recommendations, trailer modals, and a locally persisted watchlist.
* [Repo](https://github.com/Shivala-08/cinevault) · [Demo](https://cinevault-eight-red.vercel.app)

<br>

---

## Lab Notes

Things I'm currently trying to understand:
* **Software Supply Chain Security:** Inherited dependency risks, SBOM analysis, repository security posture, and vulnerability correlation.
* **Dependency Graphs:** Understanding package relationships, transitive dependencies, and shared weak points.
* **Data Provenance in Research:** Making every metric in BEAR traceable to a saved artifact, and keeping "missing" separate from "failing."
* **RAG Chunking Strategy:** How retrieval quality changes with dynamic semantic boundary chunking vs. fixed-token limits.
* **RAG Evaluation:** Finding repeatable, automated retrieval metrics (Recall/MRR) to measure pipeline shifts without relying on "it feels good."
* **GPU Context Underneath Frameworks:** Understanding how vertex/index buffers and shaders bind to OpenGL/WebGL contexts without rendering abstractions.
* **Process Isolation:** How self-hosted build engines can safely isolate user-submitted scripts during compilation phases.

<br>

---

## 🤝 Let's Build Something

I'm looking for opportunities to work on real engineering problems across software systems, open-source, AI/ML, developer infrastructure, and performance-focused applications.

If you're building something interesting, I'd love to hear about it.

**Pallav Dholariya**

<div align="center">

[**💼 LINKEDIN**](https://www.linkedin.com/in/pallavdholariya/) &nbsp;•&nbsp; [**🐙 GITHUB**](https://github.com/Shivala-08) &nbsp;•&nbsp; [**✉️ EMAIL ME**](mailto:pallavdholariya@gmail.com)

</div>

> 🟢 Open to Software Engineering, Open-Source, and AI/ML Internship opportunities.
