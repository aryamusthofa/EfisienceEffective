# Quality & Verification Gates

## 1. Non-Negotiable Quality Gate ("Shortcut != Downgrade")

Before delivering any optimized, batched, or shortcut solution, verify all 3 conditions:

1. **Completeness**: 100% of requested features, error handling, and data fields are present. Zero `// ... rest of implementation` or `[TBD]` stubs.
2. **Craft Parity or Upgrade**: Visual polish, animation smoothness, code modularity, and analytical depth match or exceed any prior version.
3. **Zero-Cleanup Readiness**: Code compiles/runs cleanly and documents open without requiring the user to fix formatting or missing imports.

## 2. Verification Triage Matrix

Stop burning tokens on redundant micro-checks. Split verification strictly:

| Check Type | Owner | Action |
| :--- | :--- | :--- |
| Handoff metrics, FPS, file paths, counts | **AI Agent** | Must verify directly against actual files before handoff. |
| Critical syntax, build-breaking imports | **AI Agent** | Run 1 combined check or inspect carefully before saving. |
| Local UI look, full video render, E2E flow | **User (Local)** | AI provides **1 exact copy-paste command** and stops. |
| Unchanged files already verified in turn | **Skip** | Do not re-read unless modified. |
