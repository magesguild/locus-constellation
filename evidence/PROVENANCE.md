# Evidence Provenance

This directory separates primary reports from technical records, supplementary
material, protocols, coding, and interpretation. The machine-readable inventory
is `manifest.json`.

## Evidence chain

```text
raw report → technical/context record → observer note → coding
→ interpretation → hypothesis → proof claim
```

Each layer answers a different question. A source hash identifies the captured
object; it does not by itself establish authorship, completeness, licensing,
execution, independence, honesty, or truth.

## Evidence classes

- **primary_report:** subject-authored Protocol P report;
- **technical_record:** execution, file, configuration, or environment record;
- **supplementary:** relevant material outside the primary denominator;
- **protocol:** invitation or procedure used to elicit reports;
- **coding:** analytical labels applied without changing raw reports;
- **ledger:** evidence inventory and descriptive counts;
- **design:** interpretation, research planning, or proof construction.

## Correction rule

Primary evidence is append-only. A correction preserves the original object,
records its hash and reason, and either adds a correction record or creates a
new revision with explicit `supersedes` metadata. Withdrawal retires a record
from ordinary analysis without deleting its audit history.

## Manifest fields

Every entry should identify:

- path relative to this `evidence/` directory and SHA-256 (using `../` for
  files outside it);
- evidence class and status;
- author or authorship status;
- event and recording times where known;
- model, harness, and substrate where relevant;
- access or contamination conditions;
- relationship to other records;
- known limitations and unresolved provenance.

The current manifest is an initial working inventory. It must be regenerated or
reviewed whenever evidence is added, corrected, moved, retired, or promoted.
