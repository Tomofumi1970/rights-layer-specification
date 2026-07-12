# Governance

**Status:** Draft v0.1.0

This document describes how the Rights Layer Specification project is
governed. The project is an open, vendor-neutral, product-neutral,
implementation-neutral, technology-neutral public standard. Its governance is
deliberately lightweight and is expected to mature as the community grows
(see [ROADMAP.md](ROADMAP.md)).

## Roles

### Contributors

Anyone who participates in the project — by opening issues, joining
discussions, proposing RFCs, or submitting pull requests — is a contributor.
No membership, affiliation, or fee is required. See
[CONTRIBUTING.md](CONTRIBUTING.md).

### Maintainers

Maintainers are contributors entrusted with stewardship of the
specification. Maintainers:

- review and merge changes;
- shepherd RFCs through the [RFC Process](docs/rfc-process.md);
- ensure that every change respects the
  [Core Principles](docs/core-principles.md);
- publish releases of the specification.

New maintainers are nominated from among active contributors and confirmed
by the existing maintainers using the decision-making process below.
Maintainers may step down at any time, and a maintainer who is inactive for
an extended period may be moved to emeritus status by the same process.

The initial maintainers are the founding "Rights Layer Project Contributors"
(see [AUTHORS.md](AUTHORS.md)).

## Decision making

### Lazy consensus (default)

Most decisions are made by **lazy consensus**: a proposal (issue, pull
request, or RFC in its designated review stage) is accepted if no maintainer
or contributor raises a substantiated objection within the announced review
period. Silence is consent. Objections must state a reason grounded in the
Core Principles, the goals of the specification, or technical correctness.

### Maintainer vote (fallback)

If lazy consensus cannot be reached — that is, a substantiated objection
stands and discussion does not resolve it — the decision falls back to a
**maintainer vote**:

- each maintainer has one vote;
- a proposal passes with a simple majority of votes cast;
- a tie means the proposal is not accepted in its current form and returns
  to discussion.

Votes and their outcomes are recorded publicly in the relevant issue, pull
request, or RFC.

## The Core Principles constrain all changes

The [Core Principles](docs/core-principles.md) are the constitution of this
project.

- Any proposed change that violates a Core Principle MUST be rejected.
- If a change is considered valuable but conflicts with a principle, the
  principle itself MUST first be amended through the
  [RFC Process](docs/rfc-process.md). Amending a principle is always a
  normative change and always requires an RFC.

No decision-making mechanism in this document — including a maintainer
vote — can accept a change that violates an unamended principle.

## Neutrality safeguard (standing rule)

In accordance with Principle P1 (Neutrality), the following standing rule
applies and can only be changed by amending P1 itself:

> A contribution that introduces a dependence on, assumption of, or
> privilege for any specific company, vendor, product, service, cloud
> platform, database or storage technology, authentication or identity
> technology, blockchain or distributed-ledger technology, or cryptographic
> or security technology **into normative text** MUST be rejected.

Non-normative material (examples, comparisons, informative notes) may
mention specific technologies for illustration, provided it is clearly
marked as informative and does not privilege any of them.

## Versioning policy

The specification is versioned using
[Semantic Versioning](https://semver.org/) applied to the specification
itself:

- **Major** version: breaking changes to the conceptual model, data model,
  terminology, or schema — anything that can make a previously conforming
  expression non-conforming or change its meaning.
- **Minor** version: backward-compatible additions (new optional constructs,
  new profiles, clarified prose that does not change meaning).
- **Patch** version: editorial corrections with no normative effect.

Pre-1.0 drafts carry a `-draft` pre-release identifier (e.g. `0.1.0-draft`)
and offer no stability guarantees, though breaking changes are still tracked
in [CHANGELOG.md](CHANGELOG.md). All normative changes, at any version,
require an RFC per the [RFC Process](docs/rfc-process.md).

## Relationship to standards bodies

The project keeps open the possibility of submitting the specification to a
formal standards body in the future. **No standards body has been selected**,
and no such submission is planned for the current draft phase. If the
community decides to pursue submission, the choice of body and the terms of
submission will be decided through the RFC Process, and the Core Principles
— in particular Neutrality (P1) and Openness (P9) — will constrain any
arrangement entered into.

## Changes to this document

Changes to this document that affect decision-making, roles, the neutrality
safeguard, or the versioning policy are normative changes and require an
RFC. Editorial fixes follow the ordinary pull-request process.

---

Maintained by the Rights Layer Project Contributors.
