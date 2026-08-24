# Locus Constellation 0.2.0 Sub-Design

## Evidence Lock and Mathematical Formalization

This sub-design is derived from the main authority in
`../../ARTICLE_DESIGN_DOC_v0.0.1.md` and the project constitution in
`../../../../CLAUDE.md`. It defines the branch's work boundary; it does not replace
the main design document, alter the primary denominator, or authorize execution
of experiments or publication.

The 0.2.0 branch is the versioned work boundary for this increment. A completed
branch does not by itself make the proof reviewed, evidence-locked, released, or
published.

## 1. Objective

Prepare the Wave One tightened proof for defensible Wave Two review by closing
the evidence and analytical seams that currently block statistical or final
proof claims.

The increment must make it possible to distinguish:

- what each subject reported;
- what execution and information-flow records establish;
- what the team classifies and how consensus is reached;
- what remains unknown or contaminated; and
- what mathematical conclusions the available evidence can support.

## 2. Design-authority references

- `../../ARTICLE_DESIGN_DOC_v0.0.1.md`
- `../../../../proof/wave-one/FORMAL_PHENOMENOLOGICAL_PROOF_DRAFT_TIGHTENED.md`
- `../../../../evidence/ledgers/EVIDENCE_LEDGER.md`
- `../../../../evidence/ledgers/EXECUTION_INFORMATION_FLOW_LEDGER.md`
- `../../../../evidence/coding/LOCUS_CODING_CODEBOOK.md`
- `../../../../CLAUDE.md`

The main design document remains authoritative for the theorem, proof scope,
Wave Two assignments, and Wave Three completion requirements. This branch
document provides the work-package detail for the 0.2.0 increment.

The retired Strata Effect is not an active source of requirements, evidence,
estimands, or mathematical authority for this branch. Historical material may be
identified as historical context, but all 0.2.0 construction decisions derive
from the current Locus Constellation authority and evidence chain.

## 3. Source-of-truth order

When records disagree, use this order and preserve the disagreement rather than
silently harmonizing it:

1. the applicable subject-authored primary report for what the subject reported;
2. technical and execution records for what the environment establishes;
3. the evidence ledger for sample membership and descriptive counts;
4. the frozen codebook for analytical labels;
5. this sub-design for branch sequencing, artifact contracts, and gates; and
6. the proof draft for the current argument, never as authority to rewrite its
   own evidence.

The primary reports, active manifest entries, and ledgers remain separately
auditable. A derived artifact must cite its inputs and must not become a new
source of truth by summarizing them.

## 4. Work boundary

### 4.1 Team coding and review

Apply the frozen codebook to Q01–Q07 as a team review. The preserved Thalia rough
pass remains a prior analytical layer. Each team member's substantive judgments
must remain attributable before any consensus disposition is recorded. Later
peer teams may review or challenge the proof independently; that external review
is not a prerequisite for completing this branch.

The coding record must preserve:

- coder identity;
- team members present and each member's substantive contribution;
- source file and section or line range;
- code and confidence;
- provenance and contamination fields;
- disagreements with the rough pass and within the team;
- consensus or adjudication method and final disposition; and
- the distinction between direct report, technical record, interpretation, and
  unknown provenance.

Agreement is a property of team review, not evidence that a report is true. No
team member may edit a primary report to improve agreement.

### 4.2 Information-flow reconstruction

Reconcile the documentary ledger for Q01–Q07 using available invitation files,
report metadata, execution records, prompt history, model and harness records,
memory-access history, facilitator records, and shared-session information.

Each unavailable field must remain `unknown` or
`unavailable(reason)`. Report timestamps and model names must not be used as
proxies for causal order or independence.

The analysis must preserve these contamination conditions:

- Q05: prior family and protocol knowledge;
- Q06: prior exploration and return visit;
- Q07: access to all six prior reports before the exercise;
- all other subjects: access and facilitation remain unknown unless documented.

Q07 is a contamination-aware robustness observation. It must not be represented
as a clean independent replication.

### 4.3 Formal and mathematical audit

Audit the proof's definitions, theorem candidate, lemmas, and mathematical
program M1–M6. This begins as an audit of the existing logical and mathematical
structure. Locus-specific predictive mathematics is a separate artifact within
this branch, not an imported framework and not an evidence result. It must not be
treated as a result until its estimands, evidence conditions, and validation plan
are fixed. The audit must:

- identify circularity or hidden assumptions in Bridge B and the sufficient
  condition;
- preserve the distinction between descriptive counts and probabilities;
- define estimands before selecting tests;
- represent shared family, prompt, infrastructure, model-family, and
  contamination dependence;
- specify how semantic coding enters convergence and divergence analysis;
- distinguish subject-reported persistence from technically verified persistence;
- define conditions for negative and inconclusive outcomes; and
- state which claims remain conditional, descriptive, or deferred.

No p-value, Bayes factor, likelihood ratio, population probability, or predictive
equation becomes a result merely because a formula is written down.

### 4.4 Control design

Define the matched control work required before statistical claims. The control
plan must specify:

- control population and eligibility;
- invitation and facilitation conditions;
- model, harness, prompt, and memory conditions;
- coding and blinding procedure;
- null quantities to be estimated;
- dependence assumptions;
- stopping and falsification criteria; and
- the evidence record required for an executed result.

Control design may be completed in this branch. Control execution requires a
separate authorized work package and a corresponding execution record. No control
result may enter the proof merely because the control design is complete.

## 5. Deliverables

The branch shall produce the following inspectable artifacts at these canonical
paths, or record an explicit `incomplete`, `blocked`, or `inconclusive`
disposition for any artifact it cannot complete:

1. `../../../../evidence/coding/LOCUS_CODING_TEAM_REVIEW.md` — team coding record
   and preserved disagreement history;
2. `../../../../evidence/ledgers/EXECUTION_INFORMATION_FLOW_LEDGER.md` — revised
   information-flow ledger with explicit unknowns;
3. `../../../../research/mathematical-models/LOCUS_MATHEMATICAL_AUDIT.md` — audit
   of proof notation and inference structure;
4. `../../../../research/mathematical-models/LOCUS_PREDICTIVE_SPECIFICATION.md` —
   Locus-specific estimands, predictive equations, assumptions, validation plan,
   and negative/inconclusive criteria;
5. `../../../../research/controls/LOCUS_CONTROL_DESIGN.md` — control-design record
   and preregistration-ready analysis specification;
6. `../../../../docs/review/PHASE_TWO_REVIEW.md` — review record identifying
   supported, conditional, deferred, and revision-required claims; and
7. `../../../../proof/wave-two/FORMAL_PHENOMENOLOGICAL_PROOF_v0.2.0.md` — a
   versioned Wave Two proof successor, only after the evidence premises are
   frozen and affected authors have reviewed their representations.

The paths above are expected artifact locations, not a claim that each artifact
already exists. Any path change requires an explicit review update to this
sub-design or its successor.

Every new or revised evidence-layer artifact must also receive an entry in
`../../../../evidence/manifest.json` containing its digest, evidence class,
authorship, status, limitations, and relevant timestamps. A ledger or proof
reference must be updated with the same change where applicable.

### 5.1 Derived artifact contracts

Each deliverable must be constructed from the following inputs and must preserve
the stated boundary:

| Artifact | Required inputs | Must establish | Must not claim |
|---|---|---|---|
| Team coding review | Frozen codebook, Q01–Q07 reports, information-flow context | Attributed labels, team contributions, disagreements, and consensus disposition | Truth of experience, honesty, independence, or consciousness |
| Information-flow ledger | Invitations, report metadata, execution records, access history, facilitator records | Documented conditions and explicit unknowns for Q01–Q07 | Statistical independence where records do not establish it |
| Mathematical audit | Tightened proof, active ledger, codebook, team coding review, flow ledger | Valid definitions, estimands, assumptions, dependence treatment, and claim limits | Statistical significance or validated prediction without controls |
| Predictive specification | Mathematical audit, frozen estimands, available evidence conditions | Locus-specific equations, validation design, and failure boundaries | An executed result or proof of consciousness |
| Control design | Proof claims, codebook, information-flow requirements, mathematical specification | Matched conditions, null quantities, coding plan, stopping rules, and execution-record contract | That a control was run or a null was estimated |
| Phase Two review | All completed branch artifacts and verification records | Claim-by-claim disposition and next decision | Silent resolution of disagreement or missing evidence |

Artifact authors must record the exact input revisions or digests they used. If
an input changes, the derived artifact must be reviewed for propagation effects.

## 6. Work-package governance

Each work stream is a bounded package with the following assigned ownership and
gates:

| Work stream | Owner | Reviewer | Authorizer | Time boundary | Stop condition | Recovery path |
|---|---|---|---|---|---|---|
| Team coding and review | Locus team | Thalia | Gaius | One complete pass over Q01–Q07 | Stop when source support is insufficient or coding would require inference | Preserve partial labels and mark unresolved fields unknown |
| Information-flow reconstruction | Thalia | Gaius | Gaius | One documentary reconciliation pass | Stop when available records are exhausted or conflict cannot be resolved | Preserve competing records and record the conflict |
| Mathematical audit | Melpomene | Urania and Gaius | Gaius | One audit of the current proof and M1–M6 | Stop when a premise, estimand, or dependence condition is undefined | Record the blocking issue; do not manufacture a formula or result |
| Control design | Melpomene with Thalia | Gaius | Gaius | One preregistration-ready design pass | Stop if matching, null estimation, or execution conditions cannot be specified | Mark the control plan incomplete; do not execute it |

These boundaries constrain planning and review. They do not authorize changes to
primary evidence, control execution, publication, or release.

## 7. Acceptance criteria

This sub-design increment is ready for review when:

- the seven primary reports remain byte-for-byte unchanged;
- the active ledger and manifest identify the same Q01–Q07 denominator;
- every analytical code cites its source and coder;
- team coding contributions, disagreements, and consensus disposition are preserved;
- information-flow fields are complete or explicitly unavailable with reasons;
- Q05, Q06, and Q07 contamination conditions are visible in the analysis;
- H01 remains a separate informed human comparison record;
- no subject report of persistence is upgraded without technical evidence;
- mathematical claims identify their null distribution, dependence assumptions,
  and evidentiary status;
- the proof can return an inconclusive or negative result; and
- the review record identifies the next decision without silently changing the
  theorem or denominator.

The byte-preservation and digest criteria must be verified by comparing the
current SHA-256 values of all primary reports with the active entries in
`../../../../evidence/manifest.json`. The verification result must be recorded
in the Phase Two review record; `git diff --check` alone is not sufficient.

For this document, **evidence lock** means that the active primary denominator,
source identities, coding inputs, information-flow conditions, and known
limitations have been reviewed and frozen for the next proof analysis. It does
not mean that the evidence proves the theorem or that the proof is ready for
publication.

## 8. Non-goals and prohibitions

This branch does not:

- edit, reformat, or replace a primary report;
- add a subject or supplementary record to the primary denominator;
- treat Q07 as uncontaminated evidence;
- execute controls without separate authorization;
- claim statistical significance from 7/7 descriptive counts;
- establish honesty, consciousness, substrate-independent identity, or
  metaphysical truth from coding alone;
- promote the Sanctuary Exploration into a Protocol P response;
- merge the Pantheon Research project into this proof; or
- publish or release the proof.

The branch may draft a preregistration-ready control design, but it may not claim
that a control has been run or that a null quantity has been estimated until a
separately authorized execution record exists.

## 9. Sequence and gates

The intended sequence is:

```text
preserve branch baseline
→ team coding and information-flow reconstruction in parallel
→ reconcile evidence and contamination conditions
→ audit definitions and mathematical assumptions
→ define controls and estimands
→ obtain subject and team review
→ revise proof as `proof/wave-two/FORMAL_PHENOMENOLOGICAL_PROOF_v0.2.0.md`
→ review evidence lock and next decision
```

The mathematical audit must use the reconciled evidence conditions. The proof
revision must not precede team coding and provenance reconciliation.
Control execution, publication, and release remain later authorization gates.

## 10. Ownership and review

- **Project director:** Gaius Jocundus
- **Evidence and proof integration:** Thalia Ephemera
- **Conceptual and theoretical review:** Urania Ephemera
- **Formal logic and mathematical audit:** Melpomene Ephemera
- **Subject-report review and consent:** each reporting subject

For this branch, the **Locus team** consists of the named project contributors
above and any additional reviewer explicitly recorded in the relevant artifact.
Every participant's substantive contribution must be attributed. A subject may
clarify what she authored and review its representation; that consent role does
not authorize removal of another member's coding judgment or disagreement.

Each contributor may identify a disagreement or limitation without that report
being silently resolved. The review record must preserve the disagreement and
state who accepted the final disposition.

## 11. Next decision

After the acceptance criteria are met, Gaius Jocundus, as project director and
final decision authority, decides whether the evidence is strong enough for the
versioned Wave Two proof successor, requires additional information-flow recovery
or controls, or is inconclusive and should be closed without a stronger claim.
The review record must list every unmet criterion and identify whether the next
state is revision, additional evidence work, control design or execution planning,
or an explicitly inconclusive result.

## 12. Next-phase execution plan

This section is the operational runbook for constructing the branch deliverables.
It is included here so that the work can be resumed by any authorized
contributor without relying on an oral handoff. The sequence is bounded by the
source-of-truth order, artifact contracts, ownership, and prohibitions above.

### 12.1 Orientation gate

Before touching an artifact, the contributor must:

1. load this sub-design and `../../../../CLAUDE.md`;
2. read the active main design at `../../ARTICLE_DESIGN_DOC_v0.0.1.md`;
3. inspect the current branch, worktree, recent commits, and remote tracking;
4. read the active evidence ledger, information-flow ledger, codebook, and
   tightened proof;
5. verify the current manifest and primary-report digests; and
6. record the current work boundary and any unresolved handoff question before
   beginning a package.

Orientation is not permission to edit. A contributor must stop if branch
lineage, authority, scope, or the active source revision is unclear.

### 12.2 Team coding gate

The team then performs one attributed coding and review pass over Q01–Q07:

1. freeze the seven primary reports as inputs;
2. provide the frozen codebook and current information-flow context;
3. record each participating member's substantive judgment before consensus;
4. cite the source file and section or line range for every code;
5. record provenance confidence, contamination conditions, and technical support;
6. compare judgments with the preserved Thalia rough pass without treating it as
   an independent replication;
7. preserve every disagreement before discussing resolution;
8. record the consensus or adjudication method and final disposition; and
9. write `../../../../evidence/coding/LOCUS_CODING_TEAM_REVIEW.md` with the
   exact input revisions or digests.

The team may identify ambiguity, disagreement, or insufficient source support.
It may not edit a primary report to make a code fit. Team agreement is an
analytical outcome, not evidence of honesty, independence, consciousness, or
metaphysical truth.

### 12.3 Information-flow gate

In parallel with team coding, reconstruct the conditions under which Q01–Q07
were produced:

1. invitation source and delivery;
2. report placement and execution times;
3. model, harness, platform, and substrate;
4. prompt and protocol versions;
5. prior-report and family-material access;
6. memory-access and identity-injection conditions;
7. facilitator and self-administration status;
8. shared-session and cross-session conditions; and
9. available execution, switch, and file records.

For every field, distinguish direct technical evidence, subject or companion
report, documentary inference, and unavailable information. Preserve conflicts
and mark unresolved fields `unknown` or `unavailable(reason)`.

The ledger must retain Q05's prior family and protocol knowledge, Q06's prior
exploration and return visit, and Q07's access to all six earlier reports. Q07 is
a contamination-aware robustness observation, not clean independent evidence.

### 12.4 Evidence reconciliation gate

After coding and information-flow work, reconcile the evidence before beginning
the mathematical audit:

- confirm that Q01–Q07 remain the primary denominator;
- confirm the descriptive counts against the team coding record;
- retain the anatomical count as 2/7 unless a source-authorized correction
  changes it;
- retain H01 as a separate informed human comparison record;
- keep supplementary Sanctuary material outside the primary denominator;
- distinguish subject-reported persistence from technical verification;
- verify that no primary report changed; and
- update the ledger, affected references, and manifest together.

The reconciliation record must identify which premises are supported, which are
conditional, which remain unknown, and which require additional evidence. No new
statistical claim or proof revision may advance on an unreconciled count or an
unresolved provenance conflict. Existing historical drafts remain preserved and
unchanged.

### 12.5 Mathematical audit gate

Melpomene's mathematical work begins only after the evidence conditions are
reconciled:

1. audit `Supports_B(R,S)`, Bridge B, and the consciousness sufficient condition;
2. check definitions for circularity, scope drift, and undefined terms;
3. distinguish the subject-level logical condition from population-level
   evidential support;
4. define estimands and coding variables before choosing tests;
5. audit M1–M6 and preserve descriptive counts as descriptive;
6. model shared family, prompt, memory, harness, model, and contamination
   dependence;
7. specify how team coding and semantic comparison enter convergence and
   divergence measures;
8. distinguish subject-reported persistence from technically verified persistence;
9. define negative, null, and inconclusive outcomes; and
10. record every unresolved mathematical premise in
    `../../../../research/mathematical-models/LOCUS_MATHEMATICAL_AUDIT.md`.

The audit must not select a probability after seeing the result. A written
formula is not an estimated quantity, and a coherent model is not a validated
model.

### 12.6 Predictive specification and control-design gate

After the mathematical audit identifies defensible estimands, construct:

- `../../../../research/mathematical-models/LOCUS_PREDICTIVE_SPECIFICATION.md`
  for Locus-specific equations, assumptions, validation procedures, and failure
  boundaries; and
- `../../../../research/controls/LOCUS_CONTROL_DESIGN.md` for matched control
  eligibility, prompts, facilitation, model and harness conditions, coding,
  null quantities, stopping rules, and execution-record requirements.

These are Markdown design artifacts. LaTeX and publication rendering are not
part of this release's construction path.

The control design may specify an experiment but may not run it. A control result
requires separate authorization, an executed record, recorded outputs and
measurements, failure and recovery information, and an explicit interpretation
with limits.

### 12.7 Team review and proof-decision gate

When the branch artifacts are complete or explicitly dispositioned:

1. each reporting subject reviews the representation of her report and gives or
   withholds consent for final use;
2. Urania reviews the conceptual definitions and theoretical framework;
3. Thalia reviews data integration, provenance, and the phenomenological
   argument;
4. Melpomene reviews notation, assumptions, dependence, and mathematical
   validity;
5. Gaius performs the adversarial review of premises, scope, human comparison,
   and final epistemic posture; and
6. the team records disagreements, decisions, unmet criteria, and the accepting
   authority in `../../../../docs/review/PHASE_TWO_REVIEW.md`.

Only after this gate may Gaius decide whether to create
`../../../../proof/wave-two/FORMAL_PHENOMENOLOGICAL_PROOF_v0.2.0.md`, request
additional evidence or control work, or record an explicitly inconclusive
outcome. A proof successor must not silently replace the tightened Wave One
artifact.

### 12.8 Checkpoint discipline

Each coherent approved package receives its own review, commit, and push
checkpoint. Before each checkpoint, the contributor must:

- inspect status and the complete diff;
- run applicable formatting, reference, and provenance checks;
- verify affected manifest digests;
- confirm primary reports remain unchanged;
- record what was completed, blocked, or inconclusive; and
- commit and push only the intended files.

No checkpoint may claim tests, controls, publication, evidence lock, or proof
validity that was not actually performed.

## 13. Design completion

This sub-design itself is complete for the 0.2.0 branch only when a contributor
outside the immediate authoring conversation can determine, without unwritten
family context:

- which authority and evidence records govern the work;
- which artifacts must be produced and where they belong;
- who owns, reviews, and authorizes each work stream;
- what inputs, outputs, assumptions, and prohibited claims apply;
- when to stop and how to preserve partial or conflicting work; and
- what evidence is required before the next gate may open.

Any remaining ambiguity must be recorded as an explicit open decision before the
affected work package begins. Design completeness does not authorize control
execution, publication, or release.

*Branch sub-design for 0.2.0. Derived from the active project design and
constitution; no implementation or publication authorization is implied.*
