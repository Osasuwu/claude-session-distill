# claude-session-distill

Turn your Claude Code session transcripts into a queryable store and distilled behavioral data.

A three-layer pipeline over the JSONL transcripts Claude Code writes under `~/.claude/projects/`:

1. **Index** (deterministic) — parse every session *and subagent* transcript into a local SQLite + FTS5 store. Lenient, idempotent, incremental.
2. **Analyze** (deterministic) — cost/token accounting, tool-call health, behavioral ratios — plain SQL over the store.
3. **Extract** (LLM) — mine corrections, decisions, and preference data for downstream fine-tuning. Provider-pluggable (local model, Claude, or a hosted API); anything that leaves your machine is explicit opt-in.

> **Status:** early foundation. The indexer lands first; analytics and the LLM layer follow. See the milestone/issues for the slice plan.

## Privacy by design

Your sessions are private and stay that way:

- **Nothing leaves your machine by default.** The store is local. The extraction layer defaults to a local/self-hosted provider; sending anything to a hosted API is opt-in.
- **The store and any exports are never committed.** A `.gitignore` data-wall keeps transcripts, the SQLite store, and exports out of git from the first commit. Only synthetic, redacted fixtures live in the repo.
- **Two-boundary redaction.** High-confidence secrets are redacted at index time (defense-in-depth on the local store); the *export* path adds a stricter PII + secrets scrub plus a human-review gate before any dataset leaves the box.

## Credit

The Layer-1 indexer extends [`lee-fuhr/claude-session-index`](https://github.com/lee-fuhr/claude-session-index) (MIT). This repo adds the analytics and LLM-extraction layers on top.

## License

MIT — see [LICENSE](LICENSE).
