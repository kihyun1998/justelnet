## Agent skills

### Issue tracker

Issues are tracked in GitHub Issues for `kihyun1998/justelnet` (via the `gh` CLI). See `docs/agents/issue-tracker.md`.

### Triage labels

The five default role labels. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` + `docs/adr/` at the repo root (created lazily). See `docs/agents/domain.md`.

### thegraph

What this project is and which outside sources it is built against. See `docs/agents/thegraph.md`.

## Territory map

The map is [docs/map/README.md](docs/map/README.md): one note per area of what the system does, with what each change moves and why it is shaped as it is.

- **Read before the change:** in `read-it`, before a design is committed (or before designing any change), open the territory the change lands in and walk its `## Blast radius` and `## Cross-cutting invariants`.
- **Write after it:** in `sweep`, once the change lands, update every note it falsified; the hub's `grill-map synced at` line is advanced by `grill-map`.
- **Promotion:** when a fix reveals a fact, ask "does this hold at every site that shares the same assumption?" — if yes, the fix lands with an invariant note.

## Comments

A comment is one of: a license header; behaviour forced by an outside dependency, platform, vendor or protocol we cannot reshape (Rust's `SAFETY:` on `unsafe` is one); a tool directive; a doc comment on a public API; an issue or RFC link for a constraint the code cannot express. Nothing else: a surprise in our own code is fixed, not explained. A measured value, an outside constraint and the reason behind a design judgement go to the territory note under `docs/map/`. Where none seems to hold it, search the folder and the code symbol first; only then start a new note, named for what the system does there, not for the file. A workaround's reason goes nowhere: the workaround is fixed. History goes to the commit message. Comments written before this rule may still carry what the map keeps: never delete one whose content the map does not yet hold — move it there first.

The refactoring standard is `docs/agents/refactoring.md`; `check-it`'s refactoring reviewer reads it.
