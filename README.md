<div align="center">

<img src="assets/banner.svg" width="100%" alt="Arnav Pillay — Full-Stack Developer"/>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=15&duration=2800&pause=1300&color=A1A1AA&center=true&vCenter=true&width=560&height=32&lines=Shipping+Cramr+end-to-end;Building+AI-native+products;Full-stack%3A+UI+to+infra;Exploring+AI-native+product+design" alt="Typing SVG"/>

<br/><br/>

<img src="assets/divider.svg" width="420"/>

</div>

<br/>

## <img src="assets/icons/about.svg" width="18" height="18" style="vertical-align:-3px"/>&nbsp; About

I'm a sophomore at the University of Illinois Urbana-Champaign studying Finance and Data Science — an unusual pairing that turns out to be a decent lens for building products: I care as much about whether something is worth building as how it's built. I build full-stack products end to end — from data model to deployed UI — and I default to weaving AI into the product rather than bolting it on afterward.

Most of what's below came out of hackathons and side projects: a semester's worth of assignments turned into a reason to build a workload engine, a team problem turned into a brand-visibility pipeline, an industrial use case turned into a multi-modal diagnostics assistant built in 36 hours.

I care about software that's legible under the hood — typed, tested, deployed with a real Docker/CI story — not just demo-shaped.

<br/>

<img src="assets/divider.svg" width="420"/>

<br/>

## <img src="assets/icons/focus.svg" width="18" height="18" style="vertical-align:-3px"/>&nbsp; Current Focus

<table>
<tr>
<td width="160"><b>Building</b></td>
<td>Cramr end-to-end — from the Busy Score workload algorithm to the AI study assistant that plans your day.</td>
</tr>
<tr>
<td><b>Exploring</b></td>
<td>How AI-native product design changes what "productivity software" is even supposed to feel like.</td>
</tr>
<tr>
<td><b>Also shipped</b></td>
<td>CAT Sense at HackIllinois 2026 — a multi-modal diagnostics assistant for heavy machinery.</td>
</tr>
</table>

<br/>

<img src="assets/divider.svg" width="420"/>

<br/>

## <img src="assets/icons/projects.svg" width="18" height="18" style="vertical-align:-3px"/>&nbsp; Featured Projects

<br/>

<details open>
<summary><b>CAT&nbsp;Sense</b> — AI diagnostics for heavy machinery&nbsp;&nbsp;<img src="https://img.shields.io/badge/-HACKATHON%20BUILD-e4e4e7?style=flat-square&labelColor=0a0a0a&color=0a0a0a" height="20"/></summary>

<br/>

**Overview**
An AI-powered diagnostic platform for Caterpillar heavy equipment, built at HackIllinois 2026. Field technicians upload images, audio recordings, and sensor readings and get back structured, actionable diagnostics — failure probability, cost estimates, recommended repair actions — through a conversational interface designed for the job site, not a dashboard.

**Problem Solved**
Field technicians have no fast way to turn what they see, hear, and measure on a machine into a structured decision. CAT Sense collapses three input modalities — visual damage, acoustic anomalies, sensor telemetry — into one coherent report instead of three disconnected tools.

**Key Features**
- Multi-turn AI chat that detects intent and embeds live vision/audio/sensor widgets mid-conversation
- Vision: drag-and-drop damage inspection via AWS Rekognition + Gemini, with bounding boxes and repair-priority scoring
- Audio: FFT frequency analysis + Whisper transcription to catch bearing faults and cavitation
- Sensors: 14-day failure-probability model with estimated downtime cost
- Garage: machine registry by CAT PIN with full inspection history (Firebase Firestore)
- RAG-augmented answers grounded in a curated CAT knowledge base
- Multilingual UI (EN/ES/FR/DE) with live translation and ElevenLabs text-to-speech
- Full AI provider fallback chain — Gemini → Claude → OpenAI — plus a demo mode for offline judging

**Tech Stack**
`Next.js 14` · `TypeScript` · `Tailwind CSS` · `Firebase Auth/Firestore` — `FastAPI` · `Pydantic` · `Uvicorn` — `Gemini 2.5 Flash` · `Claude Sonnet 4.6` · `GPT-4o mini` · `Whisper` · `ElevenLabs` — `AWS Rekognition` · `Snowflake` · `Google Maps API`

**Architecture**
A tab-routed Next.js SPA talks to a typed API client, which hits a FastAPI backend split into route modules (chat, vision, audio, risk, dealers, garage, inspection, translate). A provider-agnostic `llm_service` handles the model fallback chain; separate services own vision, audio analysis, the failure-probability risk engine, RAG retrieval, per-session memory, and dealer lookup — so any one input modality can degrade without taking the others down.

**Challenges**
Getting a 3-provider LLM fallback chain (Gemini → Claude → OpenAI) to behave predictably under hackathon time pressure, fusing three very different input types (image, audio, sensor) into a single coherent report, and building a demo mode robust enough to survive live judging without live API keys.

**Current Status**
Complete hackathon build from HackIllinois 2026 — full feature set implemented end to end.

**Repository:** [github.com/SaiKamalaksha/HackIllinois-2026](https://github.com/SaiKamalaksha/HackIllinois-2026)

</details>

<br/>

<details>
<summary><b>Cramr</b> — an academic command center, not another to-do list&nbsp;&nbsp;<img src="https://img.shields.io/badge/-ACTIVE-e4e4e7?style=flat-square&labelColor=0a0a0a&color=0a0a0a" height="20"/></summary>

<br/>

**Overview**
A full-stack academic command center for college students — deadlines, grades, study time, and workload in one place, with AI woven in where it actually saves time. Live at [cramr-app.vercel.app](https://cramr-app.vercel.app).

**Problem Solved**
Students spread their academic life across Canvas, a calendar app, a notes app, and a grade spreadsheet — none of which agree on how busy they actually are. Cramr replaces the pile of due-date lists with one computed signal for workload, and puts studying, grades, and applications in the same place that signal lives.

**Key Features**
- **Busy Score** — a 0–100 workload gauge computed from remaining hours, urgency, difficulty, and deadline clustering, not just a countdown
- Assignments with full CRUD, subtasks, recurrence, drag-to-reschedule, and a natural-language add bar ("Calc problem set due Friday, 3 hours, hard" → a structured assignment via Gemini)
- Study Timer — Pomodoro sessions linked to assignments, plus a distraction-free Focus Mode
- Grades — weighted components, a what-you-need-on-the-final calculator, GPA tracking, transcript import
- Study Tools — turns pasted notes, uploaded files, or a YouTube transcript into summaries, guides, or flashcards
- Canvas LMS sync, an extracurriculars/applications tracker, and a GitHub-style activity heatmap
- An AI assistant for day-by-day study plans and a weekly debrief
- Installable PWA with offline shell caching

**Tech Stack**
`React 19` · `Vite` · `React Router v6` · `Tailwind CSS` · `Framer Motion` · `TanStack Query` · `Zustand` — `Node.js/Express (ESM)` · `better-sqlite3` · `JWT (bcrypt)` · `Google Gemini API` — `Docker` · `docker-compose`

**Architecture**
A two-service Docker Compose stack: an nginx-served React SPA in front of an Express API, both backed by a persistent SQLite volume. Gemini handles natural-language assignment parsing, study-tool generation, and the AI assistant's day-planning logic.

**Challenges**
Designing a Busy Score formula that feels meaningfully different from a countdown timer — blending urgency, difficulty, and deadline clustering into one number people actually trust. Building a natural-language-to-structured-assignment parser reliable enough to use with real deadlines. Keeping the PWA usable offline while staying in sync with a live SQLite-backed API.

**Current Status**
Actively developed, deployed live — frontend on Vercel, API on Fly.io.

**Repository:** [github.com/arnav-616/cramr](https://github.com/arnav-616/cramr) · **Live:** [cramr-app.vercel.app](https://cramr-app.vercel.app)

</details>

<br/>

<details>
<summary><b>MerchAI</b> — brand visibility tracking for AI answer engines&nbsp;&nbsp;<img src="https://img.shields.io/badge/-TEAM%20PROJECT-e4e4e7?style=flat-square&labelColor=0a0a0a&color=0a0a0a" height="20"/></summary>

<br/>

**Overview**
A Generative Engine Optimization (GEO) and brand-visibility tracking platform, built with the NOBE team — it measures and improves how often a brand actually gets recommended by AI answer engines like Perplexity.

**Problem Solved**
Traditional SEO tells you nothing about how often an AI answer engine recommends your brand versus a competitor's. MerchAI runs a set of real queries against answer engines, extracts brand and entity mentions from the responses, and turns that into a "share of voice" metric a team can track and act on.

**Key Features**
- Share of Voice tracking — runs query sets against answer engines and computes visibility metrics over time
- GEO service workflow — entity-optimization inputs (knowledge graph / structured data guidance), content-engineering recommendations, and exploration of paid amplification via Perplexity Sponsored Questions
- Streamlit dashboard for visibility metrics, plus a CLI pipeline for direct runs

**Tech Stack**
`Python` · `Streamlit` · `Perplexity API` · `Docker` · CI via `ruff` + `mypy` + `pytest` (GitHub Actions)

**Architecture**
A "steel-thread" MVP: a `src/` pipeline queries answer engines, extracts entities and mentions, and computes visibility metrics, surfaced through either the Streamlit dashboard or a direct CLI run. Development is zero-setup by design — if it doesn't work in Docker, it doesn't exist — and every change ships through a PR gated by lint, typecheck, and test CI.

**Challenges**
Reliably extracting brand and entity mentions from unstructured, free-text AI answers across multiple engines. Holding a small team to an engineering-rigorous workflow — typed, linted, tested, PR-only — under hackathon-style time pressure. Scoping a "steel thread" MVP that's genuinely end-to-end instead of a pile of disconnected parts.

**Current Status**
Early-stage, actively developed team project — steel-thread MVP with CI in place.

**Repository:** [github.com/merchai/merchai](https://github.com/merchai/merchai)

</details>

<br/>

<details>
<summary><b>Safestart Website Rebuild</b> — a legacy multi-page site, rebuilt&nbsp;&nbsp;<img src="https://img.shields.io/badge/-COLLABORATIVE-e4e4e7?style=flat-square&labelColor=0a0a0a&color=0a0a0a" height="20"/></summary>

<br/>

**Overview**
A front-end rebuild of a healthcare-focused organization's public website — a multi-page informational site spanning hospitals, pediatric surgery programs, and surgical centers, alongside a blog/news system, built collaboratively.

**Problem Solved**
The original site was a large, legacy multi-page build with scattered assets and no consistent structure. The rebuild reorganizes it into a coherent, maintainable front end while preserving every existing content page.

**Key Features**
- Full informational site: About, News, Blog (with individual post templates), Hospitals directory, Pediatric Surgery info, Surgery Centers directory, Videos gallery
- Signup flow, plus privacy policy and terms-of-use pages
- Image gallery via Unite Gallery, icon system via Font Awesome

**Tech Stack**
`HTML` · `SCSS` / `Less` / `CSS` · `JavaScript` · `Font Awesome` · `Unite Gallery`

**Architecture**
A static, multi-page site organized by content type, with shared CSS/JS/font/icon assets and a dedicated build output directory — no framework, by design, given the content-heavy, mostly-static nature of the pages.

**Challenges**
Rebuilding a large legacy site — a dozen-plus content pages and old solution-file artifacts — into a consistent front end without a framework, without losing any of the existing informational content or page structure.

**Current Status**
Collaborative rebuild — front-end pages complete.

**Repository:** [github.com/Richiedoc11/Safestart-Website-Rebuild](https://github.com/Richiedoc11/Safestart-Website-Rebuild)

</details>

<br/>

<img src="assets/divider.svg" width="420"/>

<br/>

## <img src="assets/icons/stack.svg" width="18" height="18" style="vertical-align:-3px"/>&nbsp; Tech Stack

<table align="center">
<tr>
<td align="center" width="96"><img src="https://cdn.simpleicons.org/typescript/E4E4E7" width="30" height="30"/><br/><sub>TypeScript</sub></td>
<td align="center" width="96"><img src="https://cdn.simpleicons.org/javascript/E4E4E7" width="30" height="30"/><br/><sub>JavaScript</sub></td>
<td align="center" width="96"><img src="https://cdn.simpleicons.org/python/E4E4E7" width="30" height="30"/><br/><sub>Python</sub></td>
<td align="center" width="96"><img src="https://cdn.simpleicons.org/react/E4E4E7" width="30" height="30"/><br/><sub>React</sub></td>
<td align="center" width="96"><img src="https://cdn.simpleicons.org/nextdotjs/E4E4E7" width="30" height="30"/><br/><sub>Next.js</sub></td>
<td align="center" width="96"><img src="https://cdn.simpleicons.org/tailwindcss/E4E4E7" width="30" height="30"/><br/><sub>Tailwind</sub></td>
</tr>
<tr>
<td align="center"><img src="https://cdn.simpleicons.org/nodedotjs/E4E4E7" width="30" height="30"/><br/><sub>Node.js</sub></td>
<td align="center"><img src="https://cdn.simpleicons.org/express/E4E4E7" width="30" height="30"/><br/><sub>Express</sub></td>
<td align="center"><img src="https://cdn.simpleicons.org/fastapi/E4E4E7" width="30" height="30"/><br/><sub>FastAPI</sub></td>
<td align="center"><img src="https://cdn.simpleicons.org/sqlite/E4E4E7" width="30" height="30"/><br/><sub>SQLite</sub></td>
<td align="center"><img src="https://cdn.simpleicons.org/firebase/E4E4E7" width="30" height="30"/><br/><sub>Firebase</sub></td>
<td align="center"><img src="https://cdn.simpleicons.org/docker/E4E4E7" width="30" height="30"/><br/><sub>Docker</sub></td>
</tr>
<tr>
<td align="center"><img src="assets/icons/cloud.svg" width="30" height="30"/><br/><sub>AWS</sub></td>
<td align="center"><img src="https://cdn.simpleicons.org/googlegemini/E4E4E7" width="30" height="30"/><br/><sub>Gemini</sub></td>
<td align="center"><img src="https://cdn.simpleicons.org/anthropic/E4E4E7" width="30" height="30"/><br/><sub>Claude</sub></td>
<td align="center"><img src="assets/icons/ai-node.svg" width="30" height="30"/><br/><sub>OpenAI</sub></td>
<td align="center"><img src="https://cdn.simpleicons.org/vercel/E4E4E7" width="30" height="30"/><br/><sub>Vercel</sub></td>
<td align="center"><img src="https://cdn.simpleicons.org/git/E4E4E7" width="30" height="30"/><br/><sub>Git</sub></td>
</tr>
</table>

<br/>

<img src="assets/divider.svg" width="420"/>

<br/>

## <img src="assets/icons/stats.svg" width="18" height="18" style="vertical-align:-3px"/>&nbsp; GitHub Stats

<table align="center">
<tr>
<td><img src="https://github-readme-stats.vercel.app/api?username=arnav-616&show_icons=true&hide_border=true&bg_color=0A0A0A&title_color=F5F5F7&text_color=A1A1AA&icon_color=71717A&border_radius=10&hide=stars&count_private=true" height="165"/></td>
<td><img src="https://github-readme-stats.vercel.app/api/top-langs/?username=arnav-616&layout=compact&hide_border=true&bg_color=0A0A0A&title_color=F5F5F7&text_color=A1A1AA&border_radius=10&langs_count=8" height="165"/></td>
</tr>
</table>

<img src="https://streak-stats.demolab.com?user=arnav-616&hide_border=true&background=0A0A0A&stroke=27272A&ring=E4E4E7&fire=E4E4E7&currStreakLabel=E4E4E7&sideNums=A1A1AA&currStreakNum=F5F5F7&sideLabels=71717A&dates=52525B&border_radius=10" width="90%"/>

<br/><br/>

<img src="https://github-profile-trophy.vercel.app/?username=arnav-616&theme=gitdimmed&no-frame=true&no-bg=true&column=6&margin-w=10&margin-h=10" width="90%"/>

<br/><br/>

<img src="assets/divider.svg" width="420"/>

<br/>

## <img src="assets/icons/contact.svg" width="18" height="18" style="vertical-align:-3px"/>&nbsp; Contact

<table align="center">
<tr>
<td align="center" width="120">
<a href="https://www.linkedin.com/in/arnav-pillay/"><img src="assets/icons/linkedin.svg" width="26" height="26"/></a><br/><sub><a href="https://www.linkedin.com/in/arnav-pillay/">LinkedIn</a></sub>
</td>
<td align="center" width="120">
<a href="mailto:arnavpil0725@gmail.com"><img src="assets/icons/contact.svg" width="26" height="26"/></a><br/><sub><a href="mailto:arnavpil0725@gmail.com">Email</a></sub>
</td>
</tr>
</table>

<br/>

<sub>Built by hand — no template, no theme.</sub>

</div>
