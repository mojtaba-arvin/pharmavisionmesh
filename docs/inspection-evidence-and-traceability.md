# Inspection Evidence and Traceability

## Purpose

The intended record is a reproducible account of an inspection event. It should connect the item-level observation with the controlled context and the later review, without treating a model result as a final quality decision.

## Evidence dimensions to specify

The following are design requirements to resolve, not an existing schema or implemented data model.

| Evidence dimension | Questions the future specification must answer |
|---|---|
| Inspection identity | What uniquely identifies an inspection event and how are retries or repeated inspections distinguished? |
| Unit and batch context | Which approved identifiers connect a unit-level record to its batch, and how are rework, split, or aggregation events represented? |
| Recipe provenance | Which recipe identifier, version, approval state, and effective period applied at inspection time? |
| Model provenance | Which model identity/version and associated runtime/configuration produced the candidate result? |
| Input provenance | Which image or sensor inputs are in scope, how are they referenced, and what integrity checks are required? |
| Candidate result | What result category, confidence/uncertainty, reason codes, and limitations can be recorded without implying final disposition? |
| Review history | Which authorized reviewer examined the evidence, what decision was recorded, and which procedure governed it? |
| Time and sequence | Which timestamps, clocks, ordering, and synchronization guarantees are required? |
| Integrity and retention | How are records protected against alteration, retained, exported, and made available for audit or investigation? |

## Reproducibility

A future inspection record should make it possible to determine the exact recipe and model versions in effect. The required level of input retention, deterministic replay, image retention, and software-environment capture remains an open validation and data-governance decision.

A record that contains only a final label is not sufficient evidence for the intended reviewability objective. The exact minimum evidence set must be defined through intended-use analysis and validation.

## Unit-to-batch traceability

Unit-level inspection records should be related to a batch context using identifiers approved by the relevant quality system. The identifier format, serialization source, handling of duplicate or missing identifiers, and reconciliation rules have not been selected.

Do not publish actual batch identifiers, product-lot information, manufacturing-site data, production images, or quality records in this public repository. Use synthetic fixtures only.

## Data governance questions

Before real data is introduced, define data classification, lawful and contractual basis, access roles, retention/deletion, backup, export, auditability, integrity, and incident handling. No privacy, security, retention, or compliance architecture is currently established.
