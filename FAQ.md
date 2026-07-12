# Frequently Asked Questions

**Status:** Draft v0.1.0 — This document is informative.

Answers below follow the [Core Principles](docs/core-principles.md) and the
[Terminology](docs/terminology.md).

## Is Rights Layer a product, a service, or a blockchain project?

No. Rights Layer is a **conceptual specification** — a public standard for
expressing rights across domains. It is not a product, a library, a service,
a platform, or a blockchain project, and it does not depend on any of those
(Principles P1 and P9). Anyone may implement it with any technology, or with
none beyond paper and prose.

## Does it replace existing registries or rights-management systems?

No. Rights Layer is **a layer, not a system of record** (Principle P2).
Land registries, licensing registers, share registers, and policy systems
each remain the authoritative system of record for their own domain. Rights
Layer defines a structure for **referencing into** those systems — Sources,
Evidence Sources, Proof References — never copies that claim authority over
them.

## Why are rights binary (existing or not existing)? Where do "kinds of rights" go?

By design, a Right is treated as existing or not existing, and Rights Layer
does not build industry taxonomies of rights (Principle P3). The variety
lives in **Actions**: what can be done by exercising the Right (*use*,
*sell*, *drive*, *examine*, *vote*, …), each with its own per-Action
**Eligibilities** — each exactly one requirement, answered by a verifiable
Boolean **Eligibility Response** presented from outside the layer
(Principle P4). This keeps the core small and lets every domain express its
specifics without fragmenting the model.

## Why is there no Context in the core?

Because a catch-all container for time, place, purpose, session,
environment, or "judgment material" would be interpreted differently by
every implementer, and Principle P0 requires the core to eliminate exactly
that kind of interpretive ambiguity. A core Context would also blur the
authenticity boundary: material of unstated origin and unverifiable
handling would sit next to verifiable facts inside the model. So the core
contains no Context (normative requirement NR-14 in the
[Data Model](docs/data-model.md)). Whatever material an issuer needs to
evaluate a requirement is gathered and assessed **outside** the layer; only
the Boolean Eligibility Response, verifiably issued, enters the model.
Profiles may still carry environmental information via `extensions`. Note
that the **JSON-LD context** (`@context`) is an unrelated serialization
mechanism and remains part of the specification.

## Why are Eligibility Responses Boolean, with no "unknown" or "pending"?

Because a requirement, once stated as exactly one requirement, is either
satisfied or not — and every intermediate value (`unknown`, `pending`,
`indeterminate`, `notEvaluated`) turns out to describe the state of an
institution or an implementation, not an answer to the requirement.
Communication failures, reviews in progress, and timeouts are institutional
or implementation states; they are not values of a Response. The core
therefore admits only `true` and `false`, and the absence of a Response
means the Eligibility is simply **unanswered** (normative requirement NR-8)
— in which case no Decision is established. Absence must not be coerced
into either `false` or `true`.

## Who can issue an Eligibility Response?

Any identifiable entity: a person, a legal person, a public body, an
industry body, a system, an AI, a certification service — the core does not
restrict issuer kinds. What matters is not who the issuer is but that the
Response is **verifiable**: it must be verifiably attributable to its
legitimate issuer (authenticity) and provide a means to establish that it
has not been altered after issuance (integrity) — normative requirement
NR-9. The mechanism for that verifiability (signatures, credentials,
authenticated channels, institutional infrastructure, …) is deliberately
unconstrained (NR-10). How the issuer evaluated the requirement is outside
Rights Layer entirely.

## How is this different from access control or OAuth-style authorization?

Access-control and authorization frameworks decide and enforce *permissions
to perform operations in a technical system*, typically here and now. Rights
Layer expresses *legally or institutionally recognized rights* — grounded in
Sources such as statutes, contracts, registrations, and judgments — and is
**descriptive, not enforcing** (Principle P7): it does not authenticate
subjects, authorize requests, or enforce decisions. An authorization system
can consume Rights Layer expressions as input, and can describe its own
decisions in Rights Layer vocabulary, but the two occupy different layers.
See [Comparison with Existing Standards](docs/comparison.md) for a fuller
treatment.

## Do I need DIDs, verifiable credentials, or any other specific technology?

No. Rights Layer is **identifier-neutral and proof-neutral** (Principle P1).
Subjects and Objects are identified by identifiers of any scheme; a Proof
Reference may point to a paper record locator, a signed document, a registry
lookup, or any other mechanism the governing system provides. Implementations
MAY use decentralized identifiers, verifiable credentials, or any other
technology — the specification neither requires nor privileges any.

## Can I extend it for my industry?

Yes — through **profiles and extension points** (Principle P10). A profile
adds domain-specific vocabulary (Actions, Eligibility requirement
vocabularies, extension properties) without changing the meaning of core
terms, so a conforming
expression remains interpretable by any consumer that knows only the core
specification. Refinement of the profiles mechanism is a focus of v0.2 (see
[ROADMAP.md](ROADMAP.md)).

## Who decides changes to the specification?

Changes are decided in public under [GOVERNANCE.md](GOVERNANCE.md): lazy
consensus by default, maintainer vote as fallback. Every normative change —
terminology, conceptual model, data model, schema — goes through the
[RFC Process](docs/rfc-process.md), and no change that violates an unamended
Core Principle can be accepted.

## What license is the specification under?

The specification text is licensed under **CC BY 4.0**; the JSON Schema, the
JSON-LD context, and the examples are dedicated to the public domain under
**CC0 1.0**, so implementers can embed them freely without attribution. See
[LICENSE.md](LICENSE.md) for the applied terms and the
[License Guide](docs/license-guide.md) for the comparison behind the choice.

## Is a Rights Layer expression legally binding?

No. Rights Layer **expresses** rights; it does not create, transfer, or
enforce them (Principle P7). Legal effect stays with the **Sources** — the
statute, contract, registration, judgment, or administrative act on which a
Right is grounded — and with the systems of record and Authorities that
govern them (Principles P2 and P5). An expression is a description that
points to where the legally effective facts live.

## How do I express delegation or representation (acting on behalf of someone)?

In the current draft, delegation and representation (agency, proxy,
guardianship, power of attorney) are expressed **via profiles**: a domain
profile can model the representative's entitlement as a Right with
appropriate Actions, Eligibilities, and Sources (e.g., the instrument of
appointment as a Source). Whether representation enters the **core model**
is an open roadmap item (see [ROADMAP.md](ROADMAP.md)) and will be resolved
through the RFC Process.

## Is Rights Layer a DRM (digital rights management) system?

No. DRM systems **enforce** restrictions technically — they control copying,
playback, or access. Rights Layer **describes** rights: what exists, on what
basis, with which requirements, and what has happened (Principle P7). A
Rights Layer expression never blocks anything. Enforcement, if any, is the
business of the systems that consume expressions, and nothing in the
specification requires or assumes it.

## Can Rights Layer describe AI-training permissions?

Yes, with the same model as everything else. A dataset licence is a Right
grounded in a contract Source; `train-model`, `evaluate`, or `redistribute`
are Actions; conditions like "the use is non-commercial research" are
Eligibilities, each answered by a verifiable Boolean Response from an
identifiable issuer (e.g., the dataset publisher). What Rights Layer does
**not** do is decide whether the requirement is met — evaluation always
happens outside the layer (NR-15).

## Is it ready for production use?

The specification is a **v0.1 draft**: the model is complete, validated, and
stable enough to prototype against, but normative details may change until
v1.0 (see [ROADMAP.md](ROADMAP.md)). Breaking changes go through the public
[RFC Process](docs/rfc-process.md) and are recorded in the
[Changelog](CHANGELOG.md). From v1.0, backward compatibility is guaranteed
under semantic versioning.

## How do I validate a Rights Layer document?

With any JSON Schema draft 2020-12 validator against
[`schema/rights-layer.schema.json`](schema/rights-layer.schema.json) — for
example `check-jsonschema --schemafile schema/rights-layer.schema.json
your-document.json`. Cross-entity semantic rules (the Decision all-`true`
rule, Response one-to-one binding) are defined in the
[Data Model](docs/data-model.md) and are the target of the planned reference
validator (see [ROADMAP.md](ROADMAP.md)).

## Are there SDKs?

Not yet — Python, TypeScript, Rust, Java, and Go SDKs are planned (see
[ROADMAP.md](ROADMAP.md)), and contributions are welcome. The specification
is deliberately usable without any SDK: documents are plain JSON and the
schema is CC0, so any language's standard JSON tooling is enough to produce
and consume conforming expressions.
