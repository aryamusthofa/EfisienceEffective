# AI Efficiency Skills: `lean-excellence` & `claude-limit-shield`

> **Stop hitting AI rate limits halfway through your work.**  
> **Get studio-grade, zero-fluff results on Free-Only / \$0 setups.**

[![Free-Only Friendly](https://img.shields.io/badge/Budget-%240%20Free--Only%20Ready-brightgreen)](#free-only-reality-check)
[![Cross-Agent](https://img.shields.io/badge/Agents-Claude%20%7C%20Gemini%20%7C%20OpenCode%20%7C%20Cursor-blue)](#setup--installation)
[![Zero-Omission Handoff](https://img.shields.io/badge/Handoff-CHECKPOINT%20%2B%20ASSET__MANIFEST-red)](#key-features-why-this-works)

---

## Quick Navigation

- [What Are These Skills?](#what-are-these-skills)
- [Repository Structure](#repository-structure)
- [Setup & Installation](#setup--installation)
- [How to Use (Trigger Examples)](#how-to-use-trigger-examples)
- [Free-Only Reality Check & Limits](#free-only-reality-check)
- [Pro Tips & What to Watch Out For](#pro-tips--what-to-watch-out-for)
- [BONUS: Copy-Paste Global Custom Instructions (Priority #1)](#bonus-copy-paste-global-custom-instructions)
- [About the Developer & Support](#about-the-developer--support)

---

## What Are These Skills?

When you build serious projects on free-tier AI (20+ page web apps, multi-minute Remotion videos, deep research reports, or large codebases), AI assistants usually fail in 3 ways:

1. **They talk too much and waste tokens** (greetings, repeating your prompt, over-checking tiny details).
2. **They run out of limit BEFORE giving you the file** (burning quota in "thinking" and getting cut off right before creating your `.md`, `.zip`, or code).
3. **They break when you move to a new chat** (forgetting photos, audio, or fonts you uploaded earlier, forcing you to search and re-upload everything).

This repository gives you **two specialized skills** in one place—built in **Plain English**, lightweight to load, and engineered for maximum output per token:

| Skill | Best For | Core Superpower |
| :--- | :--- | :--- |
| **`lean-excellence`** | **Any AI Agent** (Gemini, Claude, OpenCode, Antigravity, Cursor, Codex) | Universal heavy-duty engine for \$0/free-only builds, modular chunking, surgical file reading, and studio-grade quality. |
| **`claude-limit-shield`** | **Claude Free & Pro** (also works in OpenCode, Antigravity, Gemini) | Beats Claude's 5-hour rolling window, stops thinking-budget loops, and forces clean `.md` + `.zip` handoffs every 3-4 limits. |

---

## Repository Structure

Both skills live in **separate folders** so you can import either one—or both together—into any AI agent:

```text
.
├── README.md                                        # You are here (Repo Guide + Bonus Prompts)
├── lean-excellence/                                 # [Skill 1] Universal Agentic Engine
│   ├── SKILL.md                                     # Core rules (lightweight, fast to load)
│   ├── README.md                                    # Skill-specific overview
│   └── references/
│       ├── handoff-and-asset-manifest.md            # CHECKPOINT + 3-Tier ASSET_MANIFEST
│       ├── free-only-heavy-duty-playbook.md         # Blueprints: 20+ page apps, Remotion, docs
│       └── quality-and-verification-gates.md        # Quality Gate & Verification Triage
└── claude-limit-shield/                             # [Skill 2] Claude Quota Survival Specialist
    ├── SKILL.md                                     # Hard Claude anti-limit rules
    ├── README.md                                    # Skill-specific overview
    └── references/
        ├── handoff-and-asset-manifest.md            # Clean-Chat Eject + ASSET_MANIFEST
        ├── claude-quota-economics.md                # How Claude's 5-hour window & context work
        └── pre-flight-and-triage.md                 # Pre-Flight Split & First-Turn Reference Map
```

> **Why `references/` folders?**  
> Putting templates and deep playbooks in `references/` keeps `SKILL.md` tiny. Your AI **only reads `references/` when needed**—saving massive tokens on normal chats.

---

## Key Features (Why This Works)

- **Blind-Limit Survival & Deliverable-First**: Free-Only apps hide remaining quota from both you and the AI. The AI treats every heavy batch as potentially the last turn—writing `.md`, `.zip`, code, and `CHECKPOINT.md` *first* so zero work is lost if a silent limit hits right after.
- **Pre-Flight Split**: Heavy tasks (>3 files, >10 sources, multi-scene builds) are automatically split into safe batches (`Batch A = working core + checkpoint`).
- **First-Turn Reference Map**: When you drop 5-15 files into a fresh chat, the AI indexes filenames and topics in 5-10 lines first—reading only what is needed instead of dumping everything into memory.
- **3-Tier `ASSET_MANIFEST.md` (Zero Missing Assets)**: Every photo, audio, font, or doc from an old chat is tracked as:
  - `IN_ZIP` (already inside the handoff `.zip`)
  - `RE-ATTACH_REQUIRED` (exact files you must re-upload in the new chat)
  - `PLANNED_ONLY` (not uploaded yet, so the AI won't hallucinate it)
- **Verification Triage**: The AI verifies critical math, specs, and handoff numbers, and gives you **1 exact command** to run local checks yourself instead of wasting turns looping.
- **Quality Gate ("Shortcut != Downgrade")**: Saving tokens never means lazy code (`// ... rest`) or ugly templates. Quality must match or beat expectations.

---

## Setup & Installation

Click your platform below to expand the exact setup steps:

<details>
<summary><strong>1. Claude App / Claude Code (Skills)</strong></summary>

1. Download or clone this repository.
2. **Claude Code (CLI / Project)**: Copy `lean-excellence/` and `claude-limit-shield/` into your project's `.claude/skills/` folder:
   ```text
   your-project/.claude/skills/lean-excellence/
   your-project/.claude/skills/claude-limit-shield/
   ```
3. **Claude Web / Mobile App**: Upload each skill folder (zipped) or `SKILL.md` in **Settings -> Capabilities -> Skills** (or inside a **Claude Project**).
4. *(Recommended)* Also paste the [Bonus Custom Instructions](#bonus-copy-paste-global-custom-instructions) into **Settings -> Profile -> Personal preferences**.

</details>

<details>
<summary><strong>2. Gemini (Skills / Gems / Saved Info)</strong></summary>

1. Open **Skills** (or **Gems**) and import/upload both `lean-excellence/` and `claude-limit-shield/` folders.
2. *(Optional)* Paste the [Bonus Custom Instructions](#bonus-copy-paste-global-custom-instructions) into **Saved Info** so Gemini applies these rules automatically on every chat.

</details>

<details>
<summary><strong>3. Cursor / OpenCode / Antigravity / Windsurf / Codex</strong></summary>

1. Copy both folders into your workspace skills directory (e.g., `.skills/` or `.agent/skills/`).
2. Or copy the **AGENTS.md / .cursorrules** snippet from the [Bonus Section](#bonus-copy-paste-global-custom-instructions) into the root of your project repository.

</details>

<details>
<summary><strong>4. ChatGPT (Custom Instructions / GPTs)</strong></summary>

ChatGPT does not load multi-file `SKILL.md` folders natively on free accounts—simply paste the **ChatGPT Custom Instructions** block from the [Bonus Section](#bonus-copy-paste-global-custom-instructions) into **Settings -> Personalization -> Custom Instructions**.

</details>

---

## How to Use (Trigger Examples)

Once installed, trigger the skills naturally in **English** or **Indonesian**:

- **General Efficiency**:
  - *"Use `lean-excellence`: build this feature cleanly, zero fluff, deliverable first."*
  - *"Hemat token, langsung inti, tanpa basa-basi: buatkan struktur modular untuk project ini."*
- **Claude Heavy Work / Near Limit**:
  - *"Activate `claude-limit-shield`: map these reference files first, execute Batch A, and prepare `CHECKPOINT.md` + `ASSET_MANIFEST.md`."*
  - *"Sebelum kena limit, bungkus progres ke `.zip`, `CHECKPOINT.md`, dan `ASSET_MANIFEST.md`."*
- **Starting a Fresh Clean Chat**:
  - Upload your `.zip`, `CHECKPOINT.md`, `ASSET_MANIFEST.md`, and any `RE-ATTACH_REQUIRED` files, then paste the starter prompt from `HANDOFF_NEXT_CHAT.md`.

---

## Free-Only Reality Check

### Can you really build serious projects for \$0 (Internet + Device Only)?

**Yes—100% possible.** With smart modularization, you can build:
- **20+ page production web apps** (Next.js / Vite / Astro + free-tier DB/auth)
- **1 to 30+ minute Remotion / Three.js videos** (rendered locally on CPU with chunked scripts)
- **Full academic papers, research reports, & automation scripts**

### Honest Limits & What to Watch Out For

1. **Free-tier AI has hard rate & context limits** (especially Claude's 5-hour rolling window). No prompt can magically give unlimited free tokens—these skills **stretch your quota 3x-5x further** and protect your progress before you hit the wall.
2. **Long chats get exponentially expensive**: Every reply re-sends the whole chat history. **Always switch to a fresh chat after 3-4 limit cycles** using the handoff kit.
3. **Local hardware matters for rendering/builds**: On CPU-only laptops, render long Remotion videos in chunks (`--concurrency=1 --gl=swangle`) and join them with `ffmpeg`.
4. **Consistency beats speed**: Massive projects succeed when you finish **one clean batch at a time** instead of forcing everything into one giant prompt.

---

## Pro Tips & What to Watch Out For

- **Never start a fresh chat with 10+ files without mapping first**: Tell the AI *"Map filenames first, read only what Batch A needs."*
- **Always check `ASSET_MANIFEST.md` before closing an old chat**: Make sure every photo, logo, or audio file you uploaded earlier is either inside the `.zip` or listed under `RE-ATTACH_REQUIRED`.
- **Don't let the AI over-verify tiny things**: If you can run `npm run dev` or `python main.py` yourself in 5 seconds, let the AI skip 5 rounds of internal checking.
- **Stop circular thinking**: If an AI starts repeating itself or giving vague excuses, eject immediately with `CHECKPOINT.md` and move to a fresh chat.

---

## BONUS: Copy-Paste Global Custom Instructions

> **Why use this?**  
> Sometimes an AI ignores optional skills—or you are using a platform (like ChatGPT) without skill folders. Paste the text below into **Personalization / Custom Instructions / Saved Info** to lock these rules as **Priority #1** on every single chat.

<details>
<summary><strong>Click to Copy: Universal Master Instructions (Claude / ChatGPT / Gemini)</strong></summary>

```text
PRIORITY #1 OPERATING RULE (NON-NEGOTIABLE):
Always execute with maximum token efficiency, zero fluff, and studio-grade quality:

1. ZERO BASA-BASI: Start immediately with the answer, code, or deliverable. Never greet, restate my prompt, announce what you are about to do, or add closing offers.
2. BLIND-LIMIT & DELIVERABLE-FIRST: Remaining free-tier quota is hidden from both of us—treat every heavy turn as potentially the last. Write/generate actual files + CHECKPOINT.md FIRST before any commentary so zero work is lost if a limit hits right after.
3. PRE-FLIGHT SPLIT: For heavy tasks (>3 files, >10 sources, multi-scene videos, 20+ page apps), split into atomic batches (Batch A = working core + CHECKPOINT.md) so work finishes cleanly before hitting limits.
4. SURGICAL CONTEXT: When given multiple files, map filenames + 1-line topics first, then read only needed sections. Batch tool calls in parallel. Never loop redundant checks—verify critical specs/math, and give me 1 exact command for local checks.
5. QUALITY GATE: Shortcuts must never downgrade quality. Keep 100% of features, zero "// ... rest" placeholders, and free-only/open-source defaults.
6. ZERO-OMISSION HANDOFF: Before context bloats or every 3-4 limit cycles, output CHECKPOINT.md (with Tried & Failed log + verified specs), ASSET_MANIFEST.md (classifying all media/uploads as IN_ZIP, RE-ATTACH_REQUIRED, or PLANNED_ONLY), HANDOFF_NEXT_CHAT.md, and a .zip bundle.

If `lean-excellence` or `claude-limit-shield` skills are installed, load and prioritize them first on complex tasks.
```

</details>

<details>
<summary><strong>Click to Copy: Coding Agents (`AGENTS.md` / `.cursorrules` / OpenCode / Antigravity)</strong></summary>

```markdown
# Agent Operating Contract (Priority #1)

- **Skills First**: Load `lean-excellence` (and `claude-limit-shield` if running on Claude) before starting multi-step tasks.
- **Deliverable-First**: Write code/files before explanations. Keep chat summaries to 2-5 lines.
- **Free-Only & Modular**: Default to zero-cost, open-source, local-first tools. Build modularly (3-4 routes or 1-2 scenes per batch) for 20+ page apps or multi-minute Remotion videos.
- **Surgical Reads**: Grep/inspect line ranges before reading large files in full. Batch independent tool calls.
- **Quality Gate**: Zero `// ... rest` placeholders, zero regressions, ready to run out of the box.
- **Clean Handoff**: Maintain `CHECKPOINT.md`, `ASSET_MANIFEST.md` (`IN_ZIP` / `RE-ATTACH_REQUIRED` / `PLANNED_ONLY`), and `Tried & Failed` logs so fresh chats resume with zero lost files.
```

</details>

---

## About the Developer & Support

Built by **Arya Musthofa Roja** (**Armuzz** / **Armuzz Dev**)  
Full-Stack Web & Mobile Developer | Code-Based Video Creator (Remotion & Three.js)  
Informatics Engineering Student at UNSIQ | Wonosobo, Central Java, Indonesia

> **Message from the Creator:**  
> *"You don't need expensive paid subscriptions to build serious, production-grade software, videos, or research. With discipline, modular thinking, and zero-waste workflows, a standard device and an internet connection are more than enough."*

### Support This Project

If these skills saved your quota, rescued a broken handoff, or helped you ship a project for free:
- **Star this repository** on GitHub so more free-only builders can find it.
- **Donate (QRIS - Seikhlasnya)**: *Coming soon — QRIS link/image will be added here in a future update.*
