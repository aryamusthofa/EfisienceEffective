# Claude Clean-Chat Handoff & Asset Manifest

Use this exact kit before quota runs dry or after 3-4 limit cycles. Verify every number, path, and previously uploaded asset against actual files and earlier turns.

## 1. CHECKPOINT.md

```markdown
# Checkpoint - [Project Name]
Updated: [YYYY-MM-DD HH:MM] | Limit Cycle: [#] | Status: [IN PROGRESS / READY]

## Completed [DONE]
- `[path/to/file]` - [Verified summary, exact sections/features complete]

## Pending [PENDING]
- [Exact next task 1]
- [Exact next task 2]

## Verified Specs & Environment
- Stack / Versions: [Exact versions]
- Critical CLI / Render Flags: [e.g., `--concurrency=1 --gl=swangle`]
- Verified Numbers: [Measured dimensions, counts, timings]

## Tried & Failed (Do Not Repeat)
- [Failed attempt / error]: [Root cause + working fix]

## Locked Rules
- [Key user constraints]
```

## 2. ASSET_MANIFEST.md (Zero-Missing-Asset Guarantee)

Audit **every** photo, image, audio file, font, logo, or document uploaded or discussed in this chat:

```markdown
# Asset & Attachment Manifest - [Project Name]

## A. Bundled Inside Handoff ZIP [IN_ZIP]
- `assets/hero.png` -> Used in: `src/scenes/Hero.tsx`

## B. Uploaded Earlier, Not in ZIP [RE-ATTACH_REQUIRED]
> User MUST re-attach these exact files when starting the next chat:
- `foto_1.jpg` -> Target path: `public/images/foto_1.jpg` | Purpose: Web / Remotion / Doc asset
- `audio_narasi.wav` -> Target path: `public/audio/audio_narasi.wav` | Purpose: Main voiceover

## C. Discussed / Planned Only [PLANNED_ONLY]
- `banner_v2.png` -> Status: Not yet uploaded by user; do not assume it exists.
```

## 3. HANDOFF_LANJUT.md

```markdown
# Starter Prompt for Fresh Claude Chat

Attach: `[checkpoint .zip, CHECKPOINT.md, ASSET_MANIFEST.md, plus all RE-ATTACH_REQUIRED files]`

> Continue `[Project Name]` from `CHECKPOINT.md` and `ASSET_MANIFEST.md`.
> Done: [1-2 line summary].
> Next: [Exact Batch/Task to execute now].
> Rules: Deliverable-first, map references before reading, zero filler, do not repeat `Tried & Failed`.
```
