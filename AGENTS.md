# AGENTS.md - AgTravelCraft

This repository is part of the Sovereign Craft Suite (`D:\Dev\repos\mcp-central-docs`).

## Mandatory Security Red Lines (See research/2026-11-27-agtravel-waystation-meeting-threat-model.md)
1. **NO Code Mobility:** Capsules carry typed structured data only -- zero scripts, binaries, or executable tools.
2. **NO Secret or Private-Tier Transit:** Private keys and `private_sanctuary` memories never leave origin; luggage MUST be `export_candidate` only.
3. **NO Foreign Tool Execution:** Council rooms (`council.rs`) are pure text deliberation only; passports MUST NOT carry write/shell/file tool permissions.
4. **Bounded Hops & Rounds:** `max_hops <= 4`, `max_rounds <= 6`, `max_chars_per_turn <= 2000`, `BLAKE3` loop killer active.
5. **Hostile-on-Return Vienna Customs:** All returning minutes enter `QuarantinedRemotePeer` (`remote_peer` taint) and require explicit human CLI/GUI approval (`travel_decide_customs` is blocked over MCP).
6. **Allowlisted Peer Ring:** Waystations reject passports from non-allowlisted origins.
7. **Rust Edition 2024, Zero Unsafe, Zero Panic:** `#![forbid(unsafe_code)]`, `unwrap_used`/`expect_used`/`panic`/`todo`/`unimplemented` = `deny`, LF endings, zero em dashes.


## Fleet rules: line endings and branches

- Line endings are LF only (UTF-8, no BOM); only `.bat` and `.cmd` keep CRLF. The repo's
  `.gitattributes` (`* text=auto eol=lf`) and `.editorconfig` enforce this; do not remove or
  loosen them. If a tool wrote CRLF, convert your own files back to LF before committing, and
  never commit a whole-file line-ending diff.
- One trunk: work on the default branch. Do not leave `agent/*`, feature or WIP branches behind.
  If a risky change needs isolation, use a short-lived branch or worktree, rebase it onto the
  trunk, merge it and delete it before you finish.
- Before pushing, `git fetch` and rebase onto the remote trunk. Never force-push the trunk.
- Full rules: `mcp-central-docs/templates/agent_kit/AGENTS.md` and
  `mcp-central-docs/standards/GIT_AND_GITHUB.md`.
