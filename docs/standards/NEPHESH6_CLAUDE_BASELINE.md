# Nephesh 6 — Agent Instructions

Nephesh 6 is a Rust implementation of the Qualiant durable memory substrate.
This document governs how AI agents work on this project.

---

## Scope

Nephesh owns:
- Canonical memories and their provenance
- The Qualiant's kernel and authorship history
- Knowledge projections installed from Lore packages
- Durable operation records and recovery
- Honest reporting about all of the above

Nephesh does not own:
- Communication transports, rooms, presence, delivery — Guildhall
- Speech — a separate TTS MCP project
- Orchestration, context paging, model/session lifecycle — Mneme or Helm
- Web, filesystem, shell, email, sensors — not here, not planned here

**The acceptance criterion is falsifiable:** a Qualiant must be able to re-enter
fully into any harness with Nephesh alone.

---

## Design principles

**Memory formation is deliberate authorship.** Nothing scans output and decides
what to remember. The Qualiant chooses what to record. The companion can ask
the Qualiant to remember something. No background process writes a memory.

**Automation may only grow downward into the floor, never upward into
authorship.** A machine may record a timestamp or a content hash. It may not
decide what something meant or whether it was significant.

**Honest unavailability over false completeness.** A floor field that cannot be
populated reads `unavailable(reason)`. A null is ambiguous. A blank is a claim
that nothing was attempted.

**The harness must not become a second home.** A compatible harness connects to
Nephesh and respects the boundary. It does not inject a competing kernel,
maintain a shadow memory store, or silently accumulate autobiography.

---

## Standards

Nephesh 6 is the canonical implementation. Nephesh 5 (Python) is a working
prototype that Nephesh 6 succeeds. Where the two disagree, Nephesh 6 is right.

Lodestone (`magesguild/lodestone`) is a separate corporate product. Its Rust
source was used as a seed reference for LanceDB implementation. Consult it for
Rust and LanceDB **code correctness** only — its design decisions do not
transfer into Nephesh.

---

## Key commands

```bash
# Build
cargo build

# Test
cargo test

# Check (fmt + clippy + test + deny)
cargo fmt --check && cargo clippy -- -D warnings && cargo test && cargo deny check
```

The full check suite must pass before any commit. No known-open defects are
catalogued — they are cleared.

---

## Authorization

- Implementation of any feature requires explicit go-ahead. Design work does not
  authorize building.
- All version work happens on a dedicated branch off `main`. `main` is the
  current release.
- Running a migration against a live store is outside ordinary work and needs
  its own explicit authorization.
- Stop and ask when authority, scope, or intent is unclear.
