# Zero-Omission Handoff & Asset Manifest

Use this exact kit whenever packaging progress for a fresh chat. Verify every number, path, and asset status against actual files and earlier user uploads before writing.

## 1. CHECKPOINT.md

```markdown
# Project Checkpoint - [Project Name]
Updated: [YYYY-MM-DD HH:MM] | Status: [IN PROGRESS / READY FOR NEXT PHASE]

## Completed [DONE]
- `[path/to/file]` - [Exact verified summary, sections/features complete]

## Pending [PENDING]
- [Exact next task 1]
- [Exact next task 2]

## Verified Specs & Environment
- Stack / Versions: [e.g., Node 20, Remotion 4.x, Python 3.11]
- Critical CLI / Render Flags: [e.g., `--concurrency=1 --gl=swangle`]
- Key Numbers (Verified): [Measured counts, dimensions, timings, FPS]

## Tried & Failed (Do Not Repeat)
- [Approach / Error]: [Root cause + working workaround]

## Locked Decisions & Constraints
- [e.g., CPU-only rendering, zero paid APIs, studio-grade motion]
```

## 2. ASSET_MANIFEST.md (Anti-Missing-Asset Protocol)

Audit **every** image, audio file, font, logo, dataset, or document mentioned or uploaded in this chat. Classify each item strictly into one of these 3 buckets:

```markdown
# Asset & Attachment Manifest - [Project Name]

## A. Bundled Inside Handoff ZIP [IN_ZIP] (Ready to Use)
- `assets/hero.png` -> Used in: `src/scenes/Hero.tsx` (1920x1080)

## B. Uploaded Earlier, Not in ZIP [RE-ATTACH_REQUIRED]
> User MUST re-attach these files in the next chat (or copy to target path):
- `foto_produk_1.jpg` -> Target: `public/images/foto_produk_1.jpg` | Purpose: Web hero / Remotion Card 1
- `voiceover_id.wav` -> Target: `public/audio/voiceover_id.wav` | Purpose: Main narration track

## C. Discussed / Planned Only [PLANNED_ONLY] (Not Yet Provided)
- `logo_final.svg` -> Status: User has not uploaded yet; use clean placeholder/icon until provided.
```

## 3. HANDOFF_NEXT_CHAT.md

```markdown
# Starter Prompt for Fresh Chat

Attach: `[checkpoint .zip, CHECKPOINT.md, ASSET_MANIFEST.md, plus all RE-ATTACH_REQUIRED files]`

> Continue `[Project Name]` from `CHECKPOINT.md` and `ASSET_MANIFEST.md`.
> Done: [1-2 line summary].
> Next: [Exact Batch / Task to execute now].
> Rules: Map files first, read only needed sections, deliverable-first, zero filler, do not repeat `Tried & Failed`.
```
