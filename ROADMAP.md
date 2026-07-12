# Roadmap

**Status:** Draft v0.1.0 — This document is informative.

This roadmap describes the intended phases of the Rights Layer
Specification. It is a statement of direction, not a commitment to dates.
All normative changes along the way go through the
[RFC Process](docs/rfc-process.md); versioning follows the policy in
[GOVERNANCE.md](GOVERNANCE.md).

## Phase 1 — v0.1: Draft publication (current)

- Publish the initial draft: core principles, terminology, conceptual
  model, data model, schema, examples, and project documents.
- Open the repository for public discussion, issues, and RFCs.
- Establish the lightweight governance described in
  [GOVERNANCE.md](GOVERNANCE.md).

## Phase 2 — v0.2: Community review and profiles refinement

- Incorporate community review of the core model and terminology.
- Refine the **profiles mechanism**: how domains extend Rights Layer with
  domain-specific vocabulary (Actions, Eligibility requirement
  vocabularies, extension properties) without changing core semantics
  (Principle P10).
- Prototype a **validator CLI** (beyond generic JSON Schema tooling:
  cross-entity semantic checks such as the Decision all-`true` rule and
  Response 1:1 binding).
- Resolve the highest-priority ambiguities found in v0.1.

## Phase 3 — v0.5: Conformance, validator, first SDKs

- Define what it means to conform to the specification and publish a
  **conformance test suite** (technology-neutral: test expressions and
  expected interpretations, not a product).
- Release the **reference validator** (hosted and CLI) built on the
  conformance suite.
- First **SDKs**: Python and TypeScript, with Rust, Java, and Go to follow
  as community capacity allows. SDKs are conveniences, never requirements:
  conformance remains defined over documents only (Principle P1).
- Publish additional **use-case profiles** for further domains, developed
  with practitioners in those domains.

## Phase 4 — v1.0: Stable specification

Criteria for declaring v1.0 (numbers to be fixed by RFC before the release):

- at least **N independent implementations** (independent codebases by
  independent parties) successfully expressing rights with the
  specification;
- those implementations together covering at least **M distinct domains**
  (e.g., land, licences, insurance, corporate shares);
- a completed and resolved **security and privacy review** of the
  specification text (threat and misuse considerations for expressions and
  references — the specification itself remains descriptive per Principle
  P7);
- no unresolved objections from Last Call on the v1.0 release RFC.

## Later — possible standards-body submission

After v1.0 stabilizes, the community may decide to submit the specification
to a formal standards body. No body has been selected and the option is
deliberately kept open; see [GOVERNANCE.md](GOVERNANCE.md).

## Open questions

Tracked across phases; each will be resolved via issues and, where
normative, RFCs:

1. **License.** Decided (2026-07-12): CC BY 4.0 for specification text,
   CC0 1.0 for machine-readable artifacts and examples; see
   [LICENSE.md](LICENSE.md) and [docs/license-guide.md](docs/license-guide.md).
2. **Namespace dereferencing.** The project domain `rights-layer.org` is
   registered and the namespace URI `https://rights-layer.org/ns/v0` is
   final; serving dereferenceable term documentation and the JSON-LD
   context at that URI is pending.
3. **Governance maturation.** Maintainer succession, a fuller code of
   conduct, and possibly a technical steering structure as the community
   grows.
4. **Controlled vocabularies per domain (profiles).** How far the project
   should curate shared vocabularies of Actions and Eligibility
   requirements per domain, versus leaving them entirely to profile
   authors.
5. **Representation and delegation modeling.** Expressing that one Subject
   exercises an Action on behalf of another (agency, proxy, guardianship,
   power of attorney). Currently handled via profiles; whether it enters
   the core model is open.
6. **Conformance testing.** The precise definition of conformance classes
   (producers, consumers, profiles) and the shape of the test suite.
