# Changelog

All notable changes to the Rights Layer Specification are documented in this
file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the specification adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
as described in [GOVERNANCE.md](GOVERNANCE.md).

## [0.1.0-draft] - Unreleased

### Added

- Initial draft of all core documents:
  - Core Principles (`docs/core-principles.md`)
  - Terminology (`docs/terminology.md`)
  - Conceptual Model (`docs/conceptual-model.md`)
  - Data Model (`docs/data-model.md`)
  - Schema (`schema/`) and examples (`examples/`)
  - RFC Process (`docs/rfc-process.md`)
  - Project documents: `GOVERNANCE.md`, `CONTRIBUTING.md`, `ROADMAP.md`,
    `FAQ.md`, `AUTHORS.md`, `CITATION.cff`
- Core Principle **P0**: a standard layer preserves extensibility while
  eliminating interpretive ambiguity in its core concepts.
- The **Eligibility Response** concept: a single Boolean answer to exactly
  one Eligibility, presented from outside the layer, bound one-to-one to
  its Eligibility, and verifiable in authenticity and integrity
  (mechanism-neutral).
- Normative requirements **NR-1 to NR-15** in the Data Model.
- Core event types `EligibilityResponseIssued` and `DecisionEstablished`.
- License applied (2026-07-12): **CC BY 4.0** for specification text,
  **CC0 1.0** for the JSON Schema, JSON-LD context, and examples
  (`LICENSE.md`, `LICENSES/`).

### Changed (during the unreleased draft's final design revision)

- **Context removed from the core model** (NR-14). The core contains no
  catch-all container for evaluation material, environment, purpose, or
  session; gathering evaluation material and evaluating requirements are
  responsibilities outside the layer. ("JSON-LD context" / `@context` is an
  unrelated serialization mechanism and is unaffected.)
- **Eligibility narrowed to exactly one requirement** (NR-1) — never a
  condition set, group, state, process, or logic. Fields are now
  `requirement` (human-readable, required) and `requirementRef` (optional
  URI to the requirement's authoritative external definition); the former
  `criteriaRef` and `evidenceTypes` fields no longer exist.
- **Decision redefined as establishment-only** (NR-11, NR-12): a Decision
  exists only when every Eligibility of the Action has exactly one
  verifiable `true` Response. The `permit`/`deny`/`indeterminate` result
  values and the `DecisionIssued` event type no longer exist; there is no
  negative Decision. Decision fields are now `actionRef`, `rightRef`,
  `responseRefs`, `requestRef`, `establishedBy`, `establishedAt`.
- **Exercise now requires `decisionRef`** (NR-13): it records the fact that
  the Action was actually performed after its Decision was established,
  with no automatic institutional effect.
