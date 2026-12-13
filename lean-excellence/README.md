# lean-excellence

A universal, high-signal agentic skill built for **zero-budget / free-only users** who want maximum execution speed, minimal token burn, and **studio-grade, above-expectation results** across any AI coding or research agent.

## Why This Exists

Most AI agents fail on heavy projects in one of three ways:
1. **Token & Context Bloat**: Reading entire reference packs blindly, repeating prompt context, and looping trivial checks until hitting rate/context limits.
2. **Pre-Deliverable Cutoff**: Spending 80% of the turn on thinking and narration, then getting cut off before generating the actual `.md`, `.zip`, or code files.
3. **Broken Chat-to-Chat Handoffs**: Switching to a fresh chat only to discover that previously uploaded photos, fonts, audio, or verified specs were omitted from the handoff.

`lean-excellence` solves all three using **Progressive Disclosure**: `SKILL.md` stays ultra-lightweight (~90 lines) so it costs almost nothing to load on normal turns, while specialized playbooks in `references/` are loaded strictly on demand.

## Ecosystem Structure

```text
lean-excellence/
├── SKILL.md                                     # Lean core rules & on-demand router
├── README.md                                    # Public documentation & install guide
└── references/
    ├── handoff-and-asset-manifest.md            # CHECKPOINT + ASSET_MANIFEST + Tried & Failed
    ├── free-only-heavy-duty-playbook.md         # Blueprints: 20+ page apps, Remotion, research
    └── quality-and-verification-gates.md        # Quality Gate & Verification Triage matrix
```

## Key Innovations

- **Pre-Flight Split**: Automatically chunks heavy builds into atomic batches (`Batch A = working core + checkpoint`) before hitting limits.
- **First-Turn Reference Map**: Forces a 5-10 line index of attached files before selective reading, saving up to 70% context on fresh chats.
- **3-Tier `ASSET_MANIFEST.md`**: Tracks every asset across chats as `IN_ZIP`, `RE-ATTACH_REQUIRED`, or `PLANNED_ONLY` so zero uploaded files are ever forgotten.
- **Verification Triage**: AI verifies critical math, specs, and core syntax; offloads routine local checks to 1 exact user command.
- **Free-Only Heavy-Duty Scaling**: Built specifically for developers, creators, and students working with only an internet connection and a standard device.

## Installation

- **Claude Code / Claude Skills**: Copy the `lean-excellence/` folder into `.claude/skills/lean-excellence/`.
- **Gemini / Antigravity / OpenCode / Cursor**: Import the `lean-excellence/` directory via your agent's skill manager or reference `SKILL.md` in your project rules.

## Pair With

For Claude Free/Pro 5-hour rolling windows, pair with **`claude-limit-shield`** for Claude-specific quota survival.
