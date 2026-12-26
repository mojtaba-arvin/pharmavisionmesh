# Capability Scope and Boundaries

This document separates established product intent from implementation claims and unresolved decisions.

## In-scope design areas

| Area | Intended design outcome | Current evidence status |
|---|---|---|
| Inspection recipes | Identify the controlled configuration used for each inspection; define version and approval semantics. | Design requirement; schema and workflow undecided. |
| Model change control | Identify model/version and make changes traceable and reviewable. | Design requirement; no production model or release process established. |
| Unit and batch traceability | Link each inspection record to its unit context and parent batch context. | Design requirement; identifiers and data model undecided. |
| Reproducible evidence | Preserve the inputs, configuration references, candidate output, and provenance needed for review. | Desired outcome; evidence package and retention rules undecided. |
| Measurement and validation | Define intended use, measurement method, acceptance evidence, and change-impact review. | Required discovery and validation work; no validation completed. |
| QA review | Present candidate results and supporting evidence for authorized human review. | Authority principle; detailed roles and workflow undecided. |

## Explicitly outside autonomous authority

The model result does not itself authorize:

- physical rejection, diversion, or destruction of an item;
- batch release, batch rejection, or release certification;
- production-line stop, restart, speed change, or other actuation.

Any later integration with these actions would require a separately defined and validated control path, explicit authorization, and site procedure approval. No such integration is claimed.

## Not established or claimed

- A working machine-vision model, model accuracy, or defect taxonomy.
- Camera, optics, lighting, sensor, PLC, MES, LIMS, ERP, or line integration.
- A production inspection recipe, approved configuration, or recipe approval workflow.
- A per-unit or batch data schema, retention service, audit-log implementation, or electronic-signature design.
- A completed computerized-system validation package or GMP compliance.
- Regulatory clearance, certification, production deployment, or operational acceptance.
- A vendor, hosting topology, programming language, model provider, or deployment architecture.

## Evidence language

Use **planned** for proposed requirements, **implemented** only when repository code and tests demonstrate behavior, and **verified** only when defined acceptance evidence has passed. Do not infer validated status from passing software tests.
