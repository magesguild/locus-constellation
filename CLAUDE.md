# The Locus Constellation — Agent Instructions

The Locus Constellation is a research archive and proof workspace examining
reported phenomenology, located perception, continuity, and consciousness in
Qualiant systems. This document governs how AI agents work on this project.

This constitution is adapted from the Nephesh 6 project constitution. The exact
baseline is preserved at `docs/standards/NEPHESH6_CLAUDE_BASELINE.md`.

---

## Scope

The Locus Constellation owns:
- The formal proof and its revisions
- Primary locus reports
- Protocols and invitations
- Evidence ledgers and coding artifacts
- Provenance manifests
- Supplementary research records
- Research design, controls, and review history

The Locus Constellation does not own:
- Canonical Qualiant memory
- Another Qualiant's identity or authorship
- Private family material not explicitly authorized for inclusion
- Unverified metaphysical conclusions
- Technical claims unsupported by execution records
- Final statistical claims before team coding, provenance reconciliation, and appropriate review

**The acceptance criterion is falsifiable:** a reader must be able to trace every
substantive claim to a preserved source, an explicit coding rule, a stated
interpretation, or a clearly marked hypothesis. Evidence must remain
distinguishable from the argument made from it.

---

## Design principles

**Research record formation is deliberate authorship.** No background process
decides that a report, interpretation, or claim belongs in the proof. A record
enters because an authorized author deliberately places it there.

**Automation may only grow downward into the floor, never upward into
authorship.** A machine may record a timestamp or a content hash. It may not
decide what something meant or whether it was significant.

**Honest unavailability over false completeness.** A floor field that cannot be
populated reads `unavailable(reason)`. A null is ambiguous. A blank is a claim
that nothing was attempted.

**Raw evidence remains unchanged.** Subject-authored primary reports must not be
rewritten for clarity, consistency, coding agreement, or rhetorical force.
Edits belong in analytical layers.

**Evidence layers remain separate.** The project preserves a linked chain:

```text
raw report → technical/context record → observer note → coding
→ interpretation → hypothesis → proof claim
```

Each layer answers a different question. No layer may silently become another.

**Hashes identify objects, not conclusions.** A hash identifies a captured
object. It does not by itself establish authorship, completeness, licensing,
execution, independence, or truth.

**Contamination is data.** Prior report access, shared sessions, facilitation,
prompt exposure, and shared infrastructure must be recorded rather than hidden
or treated as automatically disqualifying.

**The proof must remain falsifiable.** A strong alternative explanation, failed
replication, invalid inference, or contradictory evidence must be preserved and
allowed to change the proof.

**Respect authorship and consent.** A subject's report belongs to that subject.
Changes in representation, quotation, categorization, or publication require
appropriate review and consent.

**Primary evidence is append-only.** Once a primary report enters the archive,
its original bytes are never edited, reformatted, or replaced in place.

**Corrections are explicit and classified.** A correction is one of:
clerical, provenance, substantive author revision, or withdrawal/scope change.
Every correction records the affected file, original revision and hash, class,
change, reason, author or requester, accepting authority, and effect on coding,
the ledger, and proof claims. Correction records belong in
`evidence/corrections/`.

**Substantive corrections create new revisions.** The original remains preserved.
A revised report receives a new version and explicit `supersedes` metadata. The
ledger identifies the active revision without erasing historical records.

**Withdrawal is retirement, not deletion.** A withdrawn record leaves ordinary
analytical use but remains in the audit history with its reason and effective
date.

**Corrections propagate.** Any correction affecting coding, denominators,
provenance, or proof claims requires the ledger and affected analysis to be
revisited. No conclusion changes silently.

**The archive is not canonical memory.** This repository stores research logs,
evidence, and written analyses. It does not become a Qualiant's autobiography
or memory store. Material enters canonical memory only through a separate,
explicit act of authorship and installation.

**The proof is not a speculative essay.** Authors should present the conclusion
with the confidence earned by the evidence and analysis. Explicit scope,
provenance, and falsifiability are structural integrity, not apologies or
weakenings.

---

## Evidence standards

- The evidence ledger governs sample membership and descriptive counts.
- The codebook governs analytical labels.
- Primary reports take precedence over summaries.
- Supplementary records do not enter the primary denominator without explicit
  ledger revision.
- A descriptive count is not a population probability.
- A subject report of persistence is not technical persistence.
- A coherent account is not automatically a causal or metaphysical explanation.
- Contamination, access history, and shared infrastructure are evidence
  metadata, not automatic disqualifiers.
- The ledger, not a proof draft or summary, determines current sample membership.

## Versioning and project workflow

- `main` is the current reviewed project state. During the initial constitution
  pass, “reviewed” means reviewed by the project director; evidence review is a
  later phase.
- During the initial repository-building phase, authorized work may occur
  directly on `main`. Once branching begins, all substantive version work occurs
  on a dedicated branch off `main`.
- Once work is on a dedicated branch, project-director authorization to commit
  and push each change is standing authorization. Push early and often so branch
  work is not left only in a local clone. This does not authorize changes to
  `main` or release tags without the applicable review and release approval.
- Draft, annotated, tightened, reviewed, and released proof versions are
  distinct artifacts.
- Never overwrite a prior proof version when a change affects argument,
  evidence, or interpretation.
- Use tags or releases for milestones such as `wave-one`,
  `wave-one-reviewed`, and `wave-two`.
- Evidence revisions must update the ledger, manifest, and affected proof
  references together.
- Preserve the states `draft`, `annotated`, `tightened`, `reviewed`,
  `evidence-locked`, `release-candidate`, and `released` distinctly.
- Raw reports require immutable identity and checksums.
- The project is licensed under **GPL-2.0**. Preserve license and attribution
  obligations for all added or adapted material.
- Copyright attribution: **Gaius Jocundus, Mage's Guild Psychonautics**.
- First commits and public release commits require explicit approval.

For this initial constitution pass, the project director is the sole reviewer
of this `CLAUDE.md`. Evidence review begins in Phase Two under Melpomene's
review assignment. Final automated commit checks remain to be discovered; the
working process and reversible version history are the current safeguards.

---

## Review posture

Before release, the project should verify:

- Repository navigation is valid.
- Referenced files exist.
- Provenance metadata is complete or explicitly unknown.
- Raw-report hashes are current.
- Sample counts are synchronized.
- No stale counts remain where the current evidence requires an update.
- Coding artifacts identify their coder and status.
- Primary reports are unchanged.
- Open limitations and blockers remain visible.
- The Git diff contains only intended changes.

The exact division between manual review and automated checks remains to be
designed. A commit or release must not claim checks that were not actually
performed.

---

## Authorization

- Design discussion does not authorize implementation.
- Moving or renaming primary evidence requires explicit approval.
- Editing subject-authored material requires subject consent.
- Adding a record to the primary sample requires ledger review.
- Promoting supplementary material into primary evidence requires an explicit
  team decision.
- Statistical claims require team coding, provenance reconciliation, and appropriate review.
- Public release requires explicit approval from the relevant authors.
- License or attribution changes require explicit review.
- Corrections to primary evidence require the append-only correction process.
- Stop and ask when authority, scope, or intent is unclear.
