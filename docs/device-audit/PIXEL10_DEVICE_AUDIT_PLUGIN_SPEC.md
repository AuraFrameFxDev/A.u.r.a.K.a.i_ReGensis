# Pixel 10 Device Audit Plugin — Specification

**Status:** Design/specification only; not an installed Android application or deployed ChatGPT plugin.
**Target device:** Google Pixel 10 (user-reported).
**Project boundary:** An audit/ingestion utility. It must not modify device settings, grant permissions, execute shell commands, or assert compromise without evidence.
**Workstream boundary:** Does not advance Legacy PR #6 / Stage 3. Does not change the clean-slate aRaGenesis kernel or mix it with the legacy runtime.

## Purpose
Organize already available project context and user-supplied or explicitly exported device records into a searchable, provenance-preserving audit. Do not require re-upload of material already present in the active conversation when that material is accessible to the runtime. Library/connector files and local device files are separate sources; availability must be tested, not assumed.

## Initial functional scope
1. **Evidence inventory** — index accessible images, screenshots, profile exports, app-install records, permission snapshots, device logs, and related documents.
2. **Metadata preservation** — keep original filename, source location/reference, original timestamp as represented by the source, ingestion timestamp, hash when file bytes are available, media type, and extraction method.
3. **Profile mapping** — normalize searchable name/profile fields while preserving exact original strings; possible matches remain candidates until independently supported.
4. **Device audit** — parse user-provided/exported Android settings, app lists, permission exports, keyboard/IME configuration snapshots, and logs. Initial version is read-only.
5. **Keyboard-layout integrity** — preserve each mapping as a versioned artifact. Store observed mapping, proposed mapping, transformation steps/order, source, and validation status separately. Never silently rotate, mirror, rewrite, or overwrite a mapping.
6. **Audit report** — generate a timeline and finding register with source links, confidence rationale, contradictions, missing data, and reproducible steps.
7. **Privacy controls** — local-first storage where practicable; redact secrets and unrelated personal data; never upload contacts, messages, location, or profile data without explicit user action.

## Evidence record schema
- record_id: stable unique identifier
- source_ref: file URI, attachment ID, repository path, or export identifier
- original_name: exact source filename
- sha256: only when the bytes are available to hash
- observed_at: timestamp stated by source, including timezone/precision when known
- ingested_at: ingestion time
- record_type: image, profile, app_inventory, permission_snapshot, log, document, mapping, or other
- raw_observation: literal extracted text or direct observation, with page/region/line where available
- interpretation: analyst hypothesis, explicitly separated from raw observation
- status: unreviewed, corroborated, contradicted, or unresolved
- transformations: ordered, versioned transformations with parameters and tool/version
- related_record_ids: links to other records without asserting identity equivalence

## Epistemic and safety invariants
- DATA ≠ AUTHORITY.
- EVIDENCE ≠ INTERPRETATION.
- PROVENANCE SURVIVES TRANSFORMATION.
- VERIFICATION ≠ EVIDENCE CREATION.
- HYPOTHESIS ≠ FACT.
- PROVENANCE ≠ EVIDENCE GRADE.
- PROPOSED_ACTION ≠ AUTHORIZED_ACTION ≠ EXECUTED_ACTION.
- A profile/name match is a lead until independent evidence supports the connection.
- A strange log, keyboard mismatch, or unfamiliar device entry is not by itself proof of hacking or surveillance.
- Preserve original files and immutable source references; analyze copies.
- Conflicting sources remain visible and are not silently reconciled.
- No automatic remediation; suggestions require human review and explicit authorization.

## Implementation boundary
A GitHub document does not itself install a plugin on a Pixel 10. A deployable solution may consist of:
- an Android companion app or export-import tool for data the Android permission model permits;
- a ChatGPT/GitHub workflow that analyzes uploaded/exported data;
- optional local scripts for hashing, indexing, and report generation.

Do not claim broad access to Android internals, protected app data, messages, keystore material, or other apps' private storage. Access depends on user export, granted permissions, platform restrictions, and implementation.

## Initial acceptance tests
1. Original and normalized values are both retained.
2. Missing metadata is marked unknown, never fabricated.
3. Re-running ingestion is idempotent for the same source and hash.
4. Transformation order is explicit and round-trip tests are available for reversible operations.
5. No finding can be marked corroborated solely because the agent generated it.
6. All inferred relationships are labeled as candidate links with supporting and conflicting records.
7. Audit mode performs no device writes or remote sharing.
8. Report links every finding to its available source references.
9. Sensitive values are redacted in logs and outputs by default.
10. No changes are made to Legacy PR #6 / Stage 3, branch state, keyboard state, or kernel code as a side effect.

## Current known input context
Conversation context includes user-described Pixel 10, historic paper/document images, profile-mapping work, and keyboard/glyph transformation concerns. This is not a full filesystem inventory. Implementation must discover accessible attachments/connectors before claiming those records have been ingested.

## Next implementation steps
1. Inventory repository structure and determine whether an existing Android companion/tool module is appropriate before adding executable code.
2. Create a separate feature branch for implementation; keep this specification commit isolated and do not modify the current legacy branch further without review.
3. Implement ingestion/indexing and tests before any Android permissions or integrations.
4. Produce a reviewable draft PR; do not merge or install automatically.
