# claude-limit-shield

A specialist survival and execution skill engineered for **Claude Free & Pro tiers** (5-hour rolling quota windows, extended thinking budgets, and long multi-file coding/research sessions), also compatible with OpenCode, Antigravity, and Gemini.

## The Problem It Solves

1. **Exponential Quota Burn**: Claude re-processes full chat history + attachments on every turn. Long chats silently drain 5x-10x more quota per message.
2. **Pre-Deliverable Cutoffs**: Extended thinking and sequential tool checks exhaust limits *before* `.md`, `.docx`, or `.zip` files are actually written.
3. **Broken Fresh-Chat Transitions**: Moving to a new chat often leaves behind uploaded photos, audio, fonts, or verified specs, forcing extra search turns and immediate re-limits.

## Ecosystem Structure

```text
claude-limit-shield/
├── SKILL.md                                  # Core Claude survival rules & router
├── README.md                                 # Public documentation & install guide
└── references/
    ├── handoff-and-asset-manifest.md         # CHECKPOINT + ASSET_MANIFEST + HANDOFF_LANJUT
    ├── claude-quota-economics.md             # Rolling window & context multiplier mechanics
    └── pre-flight-and-triage.md            # Pre-Flight Split & First-Turn Reference Map
```

## Installation

- **Claude Code / Claude App**: Place `claude-limit-shield/` in `.claude/skills/claude-limit-shield/` or upload the folder in Claude's Skill settings.
- **OpenCode / Antigravity / Gemini**: Import the `claude-limit-shield/` folder as a custom skill.

## Pair With

Use alongside **`lean-excellence`** for maximum cross-agent engineering rigor on heavy-duty, zero-budget projects.
