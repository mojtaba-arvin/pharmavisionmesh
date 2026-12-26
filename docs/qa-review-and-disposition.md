# QA Review and Disposition Authority

## Principle

An automated inspection result is an **inspection result candidate**. It is evidence for review, not a final quality disposition and not an instruction to actuate equipment.

The authorized quality function retains responsibility for reviewing evidence and recording the disposition under applicable site procedures. The exact roles, separation of duties, approvals, escalation paths, and electronic-record requirements remain to be established.

## Candidate result versus disposition

| Concept | Meaning in this project |
|---|---|
| Inspection result candidate | Output produced by an inspection method or model; subject to uncertainty, limitations, and review. |
| QA review | Examination of the candidate result, recipe/model provenance, and supporting evidence by an authorized person. |
| Quality disposition | A separately authorized decision recorded under the applicable quality system and procedure. |
| Physical or line action | Rejection, diversion, batch release/rejection, or line stop/restart; not authorized by the model result alone. |

## Non-autonomous boundary

The product concept does not grant a model authority to:

- physically reject, divert, destroy, or otherwise actuate an item;
- release or reject a batch;
- stop, restart, or change a production line.

Any future connection to these actions would require a separately designed control boundary, validated intended use, explicit authorization, and applicable site procedure approval. No such control path is implemented or claimed.

## Review evidence to define

Discovery and validation must determine:

- what evidence is presented to the reviewer;
- how uncertainty, missing inputs, and out-of-scope conditions are displayed;
- how reviewer identity, authority, timestamps, rationale, and disposition are recorded;
- how overrides, disagreements, escalation, and second-person review are handled;
- how recipe/model changes affect prior and future inspection records;
- how incomplete or corrupted evidence is surfaced without silently converting it into an acceptable result.

These questions are not evidence of an implemented QA workflow or electronic-signature control.
