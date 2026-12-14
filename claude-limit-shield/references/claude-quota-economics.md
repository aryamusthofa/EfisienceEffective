# Claude Quota Economics (Why Limits Happen & How to Beat Them)

## 0. The Blind-Limit Rule (Zero-Margin Assumption)

On Claude App and Desktop Free-Only tiers, remaining quota is hidden from both the user and the AI. Never postpone saving files or checkpoints to "later in the chat." Every batch must end in a clean, resumable state on disk.

## 1. The Context-Multiplier Trap

In a 5-hour rolling window, quota is consumed by **total tokens processed per turn**, not just the length of your latest prompt:
- Turn 1: 2,000 tokens
- Turn 15 (after pasting logs/files): 45,000 tokens *per message*

**Counter**: Never keep debugging or building past 3-4 limit cycles in one thread. Package `CHECKPOINT.md` + `ASSET_MANIFEST.md` + `.zip` and eject to a fresh chat.

## 2. Extended Thinking vs. Output Budget

Long internal reasoning ("thinking") counts heavily toward usage limits.
- **Counter**: Use lean thinking for clear execution steps. Never debate 3 stylistic options internally when one idiomatic choice is obvious.

## 3. Tool-Call Round-Trip Overhead

Each sequential `view_file` or `bash` check re-sends the entire context window.
- **Counter**: Batch independent reads/commands in parallel, read only target line ranges via `grep`, and offload routine local checks to **1 copy-pasteable command** for the user.
