# Free-Only Heavy-Duty Execution Playbook

How to build massive, production-grade projects using only free-tier AI, open-source tools, internet, and a standard local device.

## 1. 20+ Page / Feature Production Web Apps

- **Architecture First**: Define a shared `types/`, `lib/`, and `components/ui/` core in Batch 1 before building individual pages.
- **Batching Rule**: Build 3-4 cohesive routes/features per batch + update `CHECKPOINT.md`. Never attempt all 20 pages in one turn.
- **Zero-Cost Stack**: Prefer static/hybrid frameworks (Next.js, Vite + React, Astro), free auth/DB tiers (Supabase, SQLite/Turso, local JSON), and CSS/Tailwind utilities over paid component libraries.

## 2. Long-Form Remotion / Three.js Videos (1 to 30+ Minutes)

- **Scene-per-File Modularity**: Isolate every scene (`Scene01Hook.tsx`, `Scene02Core.tsx`) with a centralized `timeline.config.ts` holding frame offsets and beat timestamps.
- **Memory & CPU Survival**: Wrap Three.js geometries/materials/textures in `useMemo` and dispose on unmount. Include CPU-safe render flags (`--concurrency=1 --gl=swangle` or chunked segment rendering + `ffmpeg` concat).
- **Audio-Visual Lock**: Lock beat/SFX timestamps in a JSON/TS manifest before animating so motion never drifts off-beat.

## 3. Deep Research, Academic Docs & Creator Scripts

- **Outline-First**: Lock the exact section structure and verified source list before drafting prose.
- **Section-by-Section Materialization**: For 10+ section reports, write sections 1-4 directly into the `.md`/`.docx` file, verify all numbers against sources, and mark `[Sections 1-4 DONE, 5-10 PENDING]` in `CHECKPOINT.md`.
- **Zero-Hallucination Rule**: Every statistic, quote, or benchmark must trace directly to a retrieved source or measured file.
