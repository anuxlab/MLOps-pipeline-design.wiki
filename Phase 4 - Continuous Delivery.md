# Phase 4 — Continuous Delivery

## Objective

Take an eligible candidate artifact, validate its origin and integrity, create a versioned registry entry and update an environment pointer.

## Technical sequence

1. Discover an eligible candidate from a completed CT workflow.
2. Download the candidate artifact.
3. Read its manifest/provenance metadata.
4. Validate source workflow/run identity and required fields.
5. Compute SHA-256 over the model bytes.
6. Compare the computed digest with the expected digest.
7. Create a versioned registry directory/archive.
8. Update the selected environment pointer (dev, staging or prod).
9. Upload registry and diagnostic artifacts.

## Model versioning

The registry version is a unique identifier for a model package. An environment pointer is a separate piece of state that selects which version is active for that environment. This separation supports promotion and rollback concepts.

## SHA-256

The SHA-256 digest is calculated over the exact model artifact bytes. If the file changes, its digest should change. Matching digests show byte-level consistency between the checked artifact and the recorded value.

A digest is not proof of model quality or full data lineage. Provenance metadata and policy checks are also required.

## Hosted validation

Run `42175951737`:
- Automatically selected Phase 3 run `42175857188`.
- Candidate artifact: `phase3-candidate-42175857188-1`.
- Source commit: `25bca6d6f4d00b558e55439845e79c44e9f07d3b`.
- 33 tests passed.
- Version: `v20261106T064109Z-fabb90fb`.
- Environment pointer: `dev`.
- Model SHA-256: `5ef0716ea4de7c1d477ac14dbdfd0aedd94cf0c443497aafce7ed3f69e0ff3ad`.
- Registry artifact ID: `13482543311`.
- Archive/checksum matched.

## Scope boundary

This is a filesystem registry simulation packaged as a GitHub Actions artifact. It is not MLflow Registry, Azure ML Registry, Vertex AI Model Registry or a live deployment target.
