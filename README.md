# PharmaVisionMesh

**Machine-vision quality inspection for pharmaceutical products and packaging, with traceable evidence for human quality review.**

PharmaVisionMesh explores how visual-inspection evidence can support quality review across pharmaceutical products and packaging. The product direction brings together controlled inspection recipes, model/version change control, per-unit and batch-level traceability, computerized-system validation, and QA disposition authority.

This repository currently contains the inherited engineering baseline and product-discovery documentation. It does **not** establish an implemented, validated, or deployed pharmaceutical inspection system.

## Product intent

The intended inspection record should make it possible to reconstruct what was inspected, under which controlled recipe and model version, what candidate result was produced, and what evidence was available for subsequent review.

The model output is an **inspection result candidate**. It is not, by itself, a quality disposition or authorization to take a physical or production action.

## Core design areas

- **Controlled inspection recipes:** define and identify the inspection configuration used for a run; exact fields, approval and effective-date rules remain to be specified.
- **Model change control:** preserve model identity and version context and make changes reviewable and traceable.
- **Per-unit and batch traceability:** connect individual inspection records to the relevant batch context without assuming an established data schema.
- **Reproducible inspection evidence:** retain enough provenance to understand and reconstruct the basis of an inspection result, subject to a defined retention and integrity policy.
- **Measurement and computerized-system validation:** define intended use, validation evidence, measurement methods, and change impact before operational reliance.
- **QA review and disposition:** keep authorized quality personnel responsible for final review and disposition under applicable site procedures.

## Safety and authority boundaries

An inspection result candidate does not independently authorize:

- physical rejection or diversion of a product;
- release or rejection of a batch;
- stopping, restarting, or changing a production line.

Any such action would require separate validated controls, explicit authorization, and applicable site procedures. No automatic actuation or autonomous QA disposition is claimed.

This repository makes no claim of GMP compliance, regulatory clearance, validated state, production readiness, defect-detection accuracy, or a particular false-accept/false-reject rate.

## Current status

The work in this repository is documentation and product discovery. It does not modify production models, inspection recipes, datasets, line controls, or regulated operating procedures. No production line or manufacturing site is represented by the public examples.

See [product overview](docs/product-overview.md), [capability scope](docs/capability-scope.md), [inspection evidence and traceability](docs/inspection-evidence-and-traceability.md), and the [execution specification](docs/EXECUTION-SPECIFICATION.md).

## Product documentation

- [Product overview](docs/product-overview.md)
- [Capability scope and exclusions](docs/capability-scope.md)
- [Inspection evidence and traceability](docs/inspection-evidence-and-traceability.md)
- [QA review and disposition authority](docs/qa-review-and-disposition.md)
- [Hypothesized workflows](docs/user-journeys.md)
- [Product discovery questions](docs/product-discovery-questions.md)
- [Execution specification](docs/EXECUTION-SPECIFICATION.md)
- [Documentation index](docs/product-documentation-index.md)
- [Product positioning](docs/project-positioning.md)

## Repository engineering baseline

The inherited engineering baseline and agent-work governance remain available while product requirements are discovered.

- The canonical public Agent Skills catalog is at [.agents/skills/README.md](.agents/skills/README.md).
- Repository-specific agent guidance is in [AGENTS.md](AGENTS.md).
- The inherited Pending Work recovery contract is documented in [docs/architecture/pending-work-recovery.md](docs/architecture/pending-work-recovery.md); it describes repository engineering workflow, not a pharmaceutical inspection capability.
- The Gateway operation-routing contract is documented in [docs/gateway-operation-routing.md](docs/gateway-operation-routing.md). The central Gateway uses an Issue Inbox; the authenticated GitHub integration can create and read Issues for request transport, so the absence of a dedicated Gateway tool is not a tooling blocker: the ordinary authenticated GitHub integration is the transport, while Gateway Actions execute the registered privileged operation.
- The original template README and positioning are preserved at [docs/bootstrap-template-reference.md](docs/bootstrap-template-reference.md) and [docs/bootstrap-template-positioning.md](docs/bootstrap-template-positioning.md).

## Public-data discipline

Use synthetic inspection examples only. Do not publish patient information, product-lot or batch identifiers, manufacturing-site details, proprietary process parameters, confidential quality records, or production images. Define data classification, retention, access, and validation controls before introducing real operational data.

## License

This repository is licensed under the MIT License. See [LICENSE](LICENSE).
