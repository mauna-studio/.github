# Mauna Studio

**A studio for blocky animation, rendering and video, built to work hand in hand with Claude.**

Mauna Studio is part of **[Mides Projects](https://github.com/Mides-Projects)**. It grew out of Mauna, the
renderer and production suite behind Mides' trailers, banners, shorts and Blockbench models, and turns it into
a full program for a team: model, animate, light, render and edit in one place, by hand or with AI.

## What we are building

| Area | What it does |
|---|---|
| **Studio** | The desktop app: Model, Scene, Animate, Render and Edit sections, with Claude built in |
| **Engine** | The renderer and formats: worlds, characters, rigs, models, light, sound and video compositing |
| **Server** | Accounts through Mides profiles, shared projects, live presence, the render queue and the brain |
| **Brain** | What Mauna has learned: references, lessons, recipes and taste, the same on every machine |
| **Web** | The team panel: who is working, access and roles, render queue and activity |

## Principles

- **One API for people and AI.** Every edit is a small operation that the app, Claude (through MCP) and the
  command line use alike, so work by hand and work with Claude mix freely.
- **Mauna learns.** Every reference, correction and approval goes into the brain, and lessons that repeat become
  automatic checks.
- **Fast renders.** The same engine draws the live viewport and the final frame, and reuses work between
  frames instead of starting over.
- **Access by invitation.** Only Mides profiles with Mauna access can sign in.

## Repositories

| Repository | Contents |
|---|---|
| `mauna` | Engine, Studio app, server, render worker, SDK and MCP, command line, tools and API contracts |
| `mauna-web` | The team panel |
| `mauna-cerebro` | The brain: references, lessons, recipes and guides |

Repositories are private. Access is managed by Mides Projects.

---

Mauna Studio is not affiliated with Mojang or Microsoft. No game assets are stored or distributed: they are read
at runtime from each user's own copy of the game.
