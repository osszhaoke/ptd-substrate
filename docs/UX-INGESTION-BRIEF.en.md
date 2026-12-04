# PTDS — UX & data ingestion collaboration brief
**4 December 2026 · Design reference, not a release specification**

## Existing app
PTDS (Personal Trusted Data Space) is a local-first personal data infrastructure. The publicly available macOS trial includes screenshots, CSV ingestion, local lab-report OCR with human review, data browsing and source tracing. Its published architecture uses a local HTTP service, Python and SQLite. The next-generation core is being reworked in Rust; the public trial is a reference for UX, not a guarantee of the current development build's feature set.

- [English README and screenshots](https://github.com/osszhaoke/ptd-substrate/blob/main/README.en.md)
- [Trial release](https://github.com/osszhaoke/ptd-substrate/releases/tag/v0.3.0-alpha.2)
- [Public architecture guide](https://github.com/osszhaoke/ptd-substrate/blob/main/docs/handbook/architecture.md)

## Design constraints
1. Local-first: personal data and credentials should remain under the user's control. No mandatory central account or cloud upload for local workflows.
2. Separate sources and adapters from UI, storage, calculation and AI interpretation. Design against a shared ingestion contract rather than a specific device vendor.
3. Preserve raw evidence, original values and units, source, timestamps and time zone. Normalize into a canonical representation where appropriate (LOINC/UCUM for laboratory data); uncertain mappings must be visible, not guessed.
4. Imports should be repeatable without duplicate records; support review, corrections, partial failure and clear sync status.
5. Authorization should be understandable and proportionate to the action. Show what is shared, with whom and for what purpose; keep local import distinct from external sharing.
6. Distinguish measured facts, calculated states and AI-generated interpretations. No diagnostic claims.

## Suggested ingestion UX
- **Files:** choose CSV or lab report → parse/OCR → review candidate records, units and source → resolve conflicts or unsupported fields → confirm → save → show import summary and evidence.
- **Connected devices:** select source → explain required authorization → connect → initial sync → show last successful sync, errors, freshness and retry/disconnect controls. Connector availability varies by release; do not imply every provider is live.
- **Manual entry:** enter value, unit and measurement time → validate → save with manual-entry provenance.
- **Data library:** browse sources and observations, inspect raw evidence, correct records, export data, and manage source permissions.

The public trial supports only a subset of these flows. The remaining items are design requirements or proposed interaction patterns, not claims of completed implementation.

## First design deliverables
A source catalogue, a file-import review screen, connection/sync states, and a record detail with provenance. Use synthetic data for prototypes. We can align the precise API and data schema once the interaction flow is agreed.
