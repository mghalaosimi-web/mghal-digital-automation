# M.GH.AL Digital Automation — Product Evolution Roadmap
# خارطة تطور المنتج المستقل

**Status:** Planning only. No source rewrite or architecture change is included in this documentation batch.  
**Schedule:** No approved due dates were found. Every target date is `TBD — Awaiting Owner Confirmation`. Effort ranges are estimates, not commitments.

| Phase | Deliverable | Dependencies | Acceptance criteria | Effort estimate | Target date |
|---|---|---|---|---:|---|
| 0. Provenance baseline | File-level upstream map and commit baseline | Repository history and upstream checkout | Every inherited module has a source reference and snapshot SHA | 2–4 days | TBD — Awaiting Owner Confirmation |
| 1. Legal inventory | SBOM and license report, notices/submodule review | Phase 0; legal specialist | Direct/transitive dependencies and submodule licenses documented; AGPL/ISC discrepancy resolved with evidence | 3–7 days | TBD — Awaiting Owner Confirmation |
| 2. Current architecture assessment | Runtime and deployment topology report | Isolated test environment; no production changes | Each app/service has a responsibility map, Node runtime metadata is aligned (package engines / CI / Volta), and startup/build evidence is independently verified | 1–2 weeks | TBD — Awaiting Owner Confirmation |
| 3. Domain boundaries | Target architecture and domain/API contracts | Phases 0–2 | Inherited, modified, and new modules separated in an approved architecture decision record | 1–2 weeks | TBD — Awaiting Owner Confirmation |
| 4. Independent module pilot | One genuinely original module with provenance record | Phase 3; license decision | Original source, tests, API contract, data ownership, and dependencies documented; legal review confirms intended boundary | 2–4 weeks | TBD — Awaiting Owner Confirmation |
| 5. Progressive product evolution | Incremental independent workflows | Phase 4; acceptance criteria | Each workflow has tests, security review, data migration plan, and no unlicensed upstream copying | 4–8 weeks | TBD — Awaiting Owner Confirmation |
| 6. Security and reliability | Threat model, integration tests, performance baseline | Stable candidate architecture | Authentication, tenant isolation, secrets, rate limits, webhook validation, and failure recovery tested | 2–4 weeks | TBD — Awaiting Owner Confirmation |
| 7. Release and distribution | Versioning, SBOM, source offer and license package | Phases 1, 5, 6; legal approval | Release artifacts, notices, Corresponding Source process, and commercial terms pass legal review | 2–3 weeks | TBD — Awaiting Owner Confirmation |

## Component classification policy

Every source file or module included in a future release must be classified as:
- **Original Open-Source Components**
- **Modified Upstream Components**
- **Independently Developed Components**
- **New Original Modules**
- **Third-Party Dependencies**

## Commercial model gate

AGPL-3.0 permits commercial use but preserves copyleft obligations for covered works. A proprietary or exclusive license cannot be asserted over AGPL-derived code merely by renaming or reorganizing it. A future commercial model requires a documented component boundary, complete dependency license inventory, source-compliance workflow, and specialist open-source/IP legal review.

## Out of scope for this batch

No refactoring, code rewrite, dependency update, migration, production deployment, environment-variable change, repository-setting change, or license replacement.
