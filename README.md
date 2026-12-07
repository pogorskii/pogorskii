# Hey, I'm Stas 👋

**I make games, and the engines, servers and tools behind them.**

For years I shipped full-stack web apps with Laravel, Vue and React. In late 2026 I turned the same skills on games: three playable titles in five weeks, across Unity, Unreal and my own Rust engine.

[Website](https://pogorskii.com) · [itch.io](https://pogorskii.itch.io) · [X](https://x.com/pogorskii) · [LinkedIn](https://www.linkedin.com/in/pogorskii/)

<a href="https://opengame.io/g/7mxkiuyh2i">
  <img src="assets/coilheart-stormbeast.jpg" alt="Coilheart: a party fights the Ancient Stormbeast in a crystal cavern" width="100%">
</a>

<sub>Coilheart pre-alpha: the Ancient Stormbeast expedition.</sub>

## 🎮 Games

### Coilheart · [play in the browser](https://opengame.io/g/7mxkiuyh2i)

A teslapunk MMORPG where you build an inventor and pilot a brass walker across storm-scarred wilds. My entry for OpenGame Jam #1, in pre-alpha.

- **Shared world for up to 16 players**, with an authoritative server and a solo mode that runs the same simulation in the browser when the server is out of reach.
- **Real MMO systems**: quests, expeditions with boss fights, crafting, equipment, mail, Tab targeting and modular characters with wardrobes.
- **Its own authoring tools**: a content workbench, a quest editor that previews save migrations, and a scenario runner that plays authored routes with the regular character controller.
- Started on TypeScript and Three.js, now moving onto **Honk**, my own engine (below).

### Honk Engine

A native Rust game engine, extracted from Coilheart. One codebase gives a desktop development window, a native authoritative server and a WebAssembly build for players, all sharing the same scene, renderer and WGSL shaders.

`Rust` `wgpu` `WebGPU` `WebAssembly` `ECS` `authoritative server` `asset cooking` `audio`

<table>
<tr>
<td width="50%" valign="top">

<a href="https://pogorskii.itch.io/cerebronline"><img src="assets/cerebronline.jpg" alt="Cerebronline key art: a salvage camp, a mech and a neon city on the horizon"></a>

## 🧰 Tools I built along the way

- **Gamedev framework**: everything one game teaches that the next can reuse. Agent skills, research, playbooks and project templates for Unreal, Blender and quest design.
- **Blender bridge**: an extension that pulls purchased assets from a 3D marketplace straight into an open Blender scene. OAuth sign-in, signed downloads, no dependencies, Blender 3.0 and newer.
- **AI-assisted 3D pipeline**: concept to game-ready mesh through generation, cleanup, retopology, UVs, baking and rigging, driven from code.

## 🌐 Full-stack web

Still my day job, and the reason my game servers stay up.

- **[ReleaseNexus](https://releasenexus.com)**: tracks movies, TV shows and games in one place, with LLM recommendations and instant search across 100,000+ titles. Laravel, Inertia, Vue, PostgreSQL, Redis, Meilisearch.
- **3D asset marketplace**: credit-based store with subscriptions and billing. Laravel API, Nuxt frontend, PostgreSQL with pgvector.
- **Real-time research platform** (NDA): questionnaire builder, strict anonymization and live updates over WebSockets. Laravel, Vue, Reverb.
- **[WIITCO](https://github.com/pogorskii/wiitco-app)**: release-date tracker in Next.js, kept fresh by a [Go API](https://github.com/pogorskii/wiitco-db-api) and cron workers.

## 🛠️ Toolbox

| | |
|---|---|
| **Games** | Rust, wgpu, WebGPU, WebAssembly, Unreal Engine 5 (C++), Unity (C#), Three.js, Rapier, Blender |
| **Backend** | Laravel, PHP, Node.js, NestJS, Go, PostgreSQL, MySQL, Redis, WebSockets |
| **Frontend** | Vue, Nuxt, React, Next.js, TypeScript, Tailwind CSS |
| **Ops** | Docker, Linux, Caddy, Nginx, DigitalOcean, AWS, Vercel |

---

📍 Based in Georgia · 💼 Open to game and web projects · ✉️ Reach me through [pogorskii.com](https://pogorskii.com)
