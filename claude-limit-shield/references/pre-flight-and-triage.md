# Pre-Flight Split & First-Turn Reference Map

## 1. Pre-Flight Split Heuristics

Before starting any turn, check if the task exceeds **1 safe turn budget**:
- Refactoring or creating **>3 files**
- Synthesizing **>10 external sources**
- Generating a **10+ section document** or **multi-minute Remotion video**

If YES:
1. State the 2-3 batch plan in 2 lines.
2. Execute **Batch A (core working deliverable + `CHECKPOINT.md`)** immediately.
3. Stop cleanly before hitting cutoff.

## 2. First-Turn Reference Map (For Multi-File Fresh Chats)

When starting a fresh chat with 5-15 attached files:
1. **Scan headers/filenames first** (output a 5-10 line index of what each file covers).
2. **Verify `ASSET_MANIFEST.md`** to confirm all `RE-ATTACH_REQUIRED` files are present.
3. **Read only the exact sections** needed for Batch A. Leave tangential docs unread until needed.
