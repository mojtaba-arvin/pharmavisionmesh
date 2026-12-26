# Product Discovery Questions

## Intended use and product boundary

- Which pharmaceutical product and packaging inspection scenarios are in scope?
- What is the precise intended use and what decisions must remain outside the system?
- Which inspection conditions, defect categories, and operating limits are relevant?
- Is the intended role advisory, decision-support, or another explicitly bounded function?

## Stakeholders and authority

- Which roles own recipe definition, model approval, validation, QA review, and final disposition?
- Which separation-of-duties rules apply?
- Which decisions require a second reviewer or formal quality approval?
- Which existing quality system remains authoritative?

## Inspection recipes and model changes

- What fields identify an inspection recipe?
- How are recipe versions approved, made effective, superseded, and retired?
- How are model artifacts, runtime dependencies, configuration, and training/evaluation provenance identified?
- What change classes require revalidation or additional measurement?
- What is the controlled rollback procedure?

## Traceability and evidence

- Which system provides unit and batch identifiers?
- How are duplicate, missing, corrected, or reworked identifiers handled?
- Which input images or sensor evidence must be retained, and for how long?
- What is the minimum reproducible inspection record?
- What integrity, audit, export, and retention requirements apply?

## Measurement and computerized-system validation

- What is the intended-use statement and risk assessment?
- Which representative samples and reference adjudications are authorized for validation?
- Which performance measures and acceptance limits are justified by the intended use?
- How are false accepts, false rejects, uncertainty, and out-of-distribution conditions evaluated?
- Which validation lifecycle, documentation, and change-control expectations apply at the deployment site?

No numerical thresholds, accuracy targets, or validation methods are assumed in this repository.

## Integration and operations

- Which cameras, line controls, manufacturing systems, or quality systems—if any—must be integrated?
- Which system is authoritative for inspection configuration and final disposition?
- What hosting, availability, backup, recovery, and support model is required?
- What is the authorized boundary between software output and physical equipment control?

## Data protection and rights

- Which data is personal, proprietary, regulated, or otherwise restricted?
- What lawful and contractual basis permits collection, processing, storage, and reuse?
- Which access, retention, deletion, backup, and incident controls are required?
- Which synthetic fixtures can safely represent the required cases in public tests?

## Acceptance and release

- What evidence is required before a capability can be called implemented?
- What independent measurement and validation evidence is required before operational use?
- Who authorizes site acceptance and production deployment?
- How will product software tests be distinguished from computerized-system validation?
