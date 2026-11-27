# aeo-expert-guide

## Sources (checked 2026-11-24)

- **Live:** `C:\Projects\aeo-expert-guide`, branch `master`. No other copy on this PC.
- **Runs today:** Sources in `src/guide/*.md` and `src/checklist.yaml`. `build.py` rebuilds `out/` (guide and checklist as HTML, PDF, MD).
- **Frozen:** None.
- **Rule:** see `C:\Projects\AGENTS.md`, "Sources". New copy, branch or frozen file: add it to `~/.claude/old-copies.json` and to this block in the same step.

## Git rules (standard)

Set by Rey on 2026-11-28. The same block is in every repo under `C:\Projects`.
Change it in all repos at once, never in one repo only.

- Repo type: notes
- Deploy branch: none

1. Run `git pull --rebase` before you start.
2. Commit when a change is done. Write a short, plain message that says what changed.
3. Push:
   - **notes** repo: push after each commit.
   - **code** repo: push after each commit. Before you push to the deploy branch, ask Rey.
   - **client-data** repo: commit and push only when Rey asks. When you finish, say what changed and stop.
4. Never force push. Never rewrite commits that are already pushed. On a conflict, stop and tell Rey.
5. Never commit secrets (`.env`, keys, tokens) or a file over 50 MB. Large files go to Google Drive.
6. To save and upload by hand, run `sync.bat`.

<!-- client-comms-rules:start -->
## Client communication rules
Follow these rules for every message, reply, brief or summary written for Rey or for a client.
@client-comms-rules.md
<!-- client-comms-rules:end -->
