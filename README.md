# Hi, I'm Francesco 👋

I'm an 18-year-old Applied AI Engineer from Italy. I build LLM-powered products, agent tooling, and the full stack behind them, taking them from interface to deployment since 2024.

## Start Here

- 🔎 [DeepScan AI](https://deepscan.traflix.dev): AI-assisted security and launch-readiness audits for public web apps, with plain-language findings from a public HTTPS URL.
- 📚 [Traflix Study](https://study.traflix.dev): turns notes, photos, and text-based PDFs into source-linked flashcards and practice questions.
- 🔄 [Traflix Sharing](https://sharing.traflix.dev): browser-based file and folder transfers between two devices, paired by QR or a temporary code, without an account or server-side file storage.
- 🛸 [DJI RC-N1C Flight Deck](https://github.com/iTzFrancesco/dji-rcn1c-flight-deck): open-source DJI RC-N1C input bridge with USB/Wi-Fi transport for PC and Android flight simulators.
- 🎙️ [Traflix Voice](https://github.com/iTzFrancesco/Traflix-Voice): open-source dictation for Windows and Android. Windows runs a local Parakeet Ultra model on GGUF with automatic GPU or CPU inference, plus optional Groq Cloud; the Android preview uses Groq Cloud.
- 🧠 [Traflix Space](https://github.com/iTzFrancesco/Traflix-Space): an ADE for coordinating multiple projects and agents, with live terminal sessions and workspace-aware Jarvis.
- 🧱 [GigaMC](https://gigamc2.netlify.app): full-stack community platform for tournaments, forums, and staff workflows.

## What I build

Projects that turn messy workflows into focused tools, from LLM features and agent tooling to voice, hardware, and community operations. I focus on local-first architecture, practical UX, and the engineering details that make software reliable from first commit to deployment.

## AI in the loop

Almost all the code I ship is written by agents. I own the part around it: the brief, the boundaries, and the proof that it works. Every change starts as a written brief (the goal, the files it may touch, the check that proves it), kept in the repository so the next session starts from the same picture instead of guessing.

I split the work across Claude Code, Codex and OpenCode. Each one only sees the tools it needs: GitHub, Vercel and Supabase, served through a local MCP server. MacGyver, the supervisor agent, routes the work across sessions and keeps the memory of what each project decided.

I do not read every line, and I do not pretend to. I read the shape of a change: what it touched, how much it grew, whether a test would fail without it. Small commits keep a bad change one revert away. Then the proof: narrow test, lint, build, the route opened in a browser at two widths, and on the live products the logs and telemetry after the deploy. When something breaks, the fix starts from the real behaviour of the app.

Code is the cheapest part of this now. What I spend the day on is the idea and the logic behind it, and the phrase I keep coming back to is antirez's "[control the ideas, not the code](https://antirez.com/news/169)".

## Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=black) ![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white) ![Tauri](https://img.shields.io/badge/Tauri-FFC131?style=flat-square&logo=tauri&logoColor=black) ![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) ![Whisper](https://img.shields.io/badge/Whisper-000000?style=flat-square&logo=openai&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-1f6feb?style=flat-square) ![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white) ![Codex](https://img.shields.io/badge/Codex-000000?style=flat-square&logo=openai&logoColor=white) ![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

## Selected work

### Traflix Streaming

A private streaming platform for films and series, shared with a small invited audience. Metadata comes from TMDB and the player handles HLS across desktop, iPad, Android and LG webOS; when the upstream video source degrades, a proxy with health checks and a fallback path keeps playback running while telemetry shows what viewers actually hit. Accounts, watch history and resume run on Supabase Auth with row-level security. Stack: HTML/CSS/JavaScript, Node.js on Vercel Functions, Express, PostgreSQL/Supabase, Hls.js, Gemini, Sentry, and PostHog.

*Private: the repository and the platform are not public.*

### Agentic Coding Toolkit

The toolbox I run every day with coding agents: a Python MCP server that exposes GitHub, Vercel and Supabase as scoped tools, reusable skills and repository rules that bound what an agent may change, and MacGyver, a supervisor that routes work across sessions and keeps project memory in Markdown. Stack: Python, MCP, Git, GitHub Actions, and PowerShell.

*Private tooling: no public repository.*

### [Traflix Sharing](https://sharing.traflix.dev)

A browser-based utility for moving files and folders between two devices without an account or server-side file storage. Pair by QR or a temporary code, approve the incoming batch, and save the received items. File contents travel over WebRTC; the backend coordinates temporary sessions. Stack: Next.js/TypeScript, WebRTC, Upstash Redis, and Vercel.

### [Traflix Voice](https://github.com/iTzFrancesco/Traflix-Voice)

An open-source dictation app for Windows and Android that turns speech into text in the active app. Windows runs a local Parakeet Ultra model on GGUF with automatic GPU or CPU inference, plus optional Groq Cloud; the Android preview uses Groq Cloud. On Windows, global hotkeys capture speech and paste the transcript into the focused app. Stack: Tauri/Rust, React/TypeScript, Kotlin, and transcribe.cpp.

## Collaboration

I'm open to open-source collaborations, developer tools, and practical AI projects with people who care about shipping reliable software.

**Working on something interesting? Get in touch.**

[Technical portfolio](https://dev.traflix.dev) · [Traflix Agency](https://www.traflix.dev) · [LinkedIn](https://www.linkedin.com/in/francesco-diclaudio-dev) · [GitHub](https://github.com/iTzFrancesco) · [Email](mailto:francesco@traflix.dev) · [Discord](https://discord.com/users/811969190742327326)
