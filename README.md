# Rights Layer Specification

**Status: Draft v0.1.0 — not yet released. Nothing here is final.**

Rights Layer is an open, public specification for expressing **rights** in a
common conceptual layer across society's institutions — government, healthcare,
construction, education, real estate, insurance, finance, software licences,
memberships, subscriptions, shares, copyright, patents, national
qualifications, driving licences, and more.

日本語版は [README.ja.md](README.ja.md) を参照してください。

## What Rights Layer is

Every institution manages rights in its own data model. Rights Layer does
**not** replace any of them. It defines a **common conceptual layer** in which
any right can be expressed the same way:

> A **Right**, held by a **Subject** and grounded in **Sources**, is exercised
> through **Actions**. Each Action has zero or more **Eligibilities** — each
> exactly one requirement — answered one-to-one by Boolean, verifiable
> **Eligibility Responses** issued outside the layer. When all Responses are
> `true`, a **Decision** is established; the **Exercise** records the fact of
> actual performance, in an append-only history of **Events**.

```mermaid
flowchart LR
    S[Source] --> R[Right] --> A[Action] --> E["Eligibility 0..n"] --> ER["Eligibility Response 1:1"] --> D[Decision] --> X[Exercise] --> XE[Exercise Event]
```

Key design positions:

- A Right is ultimately **existing or not existing**. Kinds live in
  **Actions**, not in taxonomies of rights.
- **One Eligibility is exactly one requirement**; an Action needing ten
  requirements has ten Eligibilities.
- Each Eligibility is answered by at most one **Boolean Eligibility
  Response** (`true` / `false`; no intermediate values — absence means
  unanswered), issued outside the layer and verifiable in **authenticity and
  integrity**. The verification mechanism is not prescribed.
- A **Decision** is established only when every Eligibility of the Action
  has exactly one verifiable Response and all are `true` (AND only).
- The core model contains **no Context**: evaluation material, environment
  data, and evaluation logic live outside the layer.
- Every Right references at least one **Source** (statute, contract,
  registration, judgment, administrative act, inheritance, qualification,
  ordinance). Rights Layer references sources; it never restates or replaces
  them.
- The present is explained by **history**: append-only Events.

## What Rights Layer is not

- Not a product, a library, or a service.
- Not a system of record — existing registries and systems stay authoritative.
- Not an enforcement, authentication, or trust mechanism.
- Not tied to any vendor, product, cloud, database, authentication method,
  blockchain, or security technology (see [Core Principles](docs/core-principles.md)).

## Documents

| Document | Purpose |
|---|---|
| [Introduction](docs/introduction.md) | Motivation, scope, how to read |
| [Terminology](docs/terminology.md) | Normative definitions |
| [Conceptual Model](docs/conceptual-model.md) | The model and diagrams |
| [Core Principles](docs/core-principles.md) | Rules that govern the spec itself |
| [Data Model](docs/data-model.md) | Entities, properties, conformance |
| [JSON Schema](schema/rights-layer.schema.json) | Machine-readable validation |
| [JSON-LD Context](context/rights-layer.jsonld) | Graph/RDF interoperability |
| [Example API Draft](docs/api-draft.md) | Non-normative interface sketch |
| [Examples](docs/examples.md) / [examples/](examples/) | Validated JSON examples |
| [Use Cases](docs/use-cases/index.md) | Seven domains, one model |
| [Architecture](docs/architecture.md) | The layer among systems |
| [Security Considerations](docs/security-considerations.md) | Threats and obligations |
| [Privacy Considerations](docs/privacy-considerations.md) | Personal data guidance |
| [Interoperability](docs/interoperability.md) | Working with other standards |
| [Comparison](docs/comparison.md) | OAuth, VC, DID, ODRL, XACML, … |
| [Governance](GOVERNANCE.md) / [RFC Process](docs/rfc-process.md) | How changes are made |
| [Contributing](CONTRIBUTING.md) | How to participate |
| [Roadmap](ROADMAP.md) / [Changelog](CHANGELOG.md) | Where this is going |
| [License](LICENSE.md) / [License Guide](docs/license-guide.md) | CC BY 4.0 (text), CC0 1.0 (schema, context, examples) |
| [FAQ](FAQ.md) | Common questions |

## Use cases

The same model expresses: [driving licences](docs/use-cases/driving-licence.md),
[medical practice](docs/use-cases/healthcare.md),
[construction](docs/use-cases/construction.md),
[insurance](docs/use-cases/insurance.md),
[real estate](docs/use-cases/real-estate.md),
[shares](docs/use-cases/shares.md), and
[subscriptions](docs/use-cases/subscription.md).

## Status and license

This is a **draft**. The project domain is `rights-layer.org`, and the
namespace URI `https://rights-layer.org/ns/v0` is final.

The specification text is licensed under **CC BY 4.0**; the JSON Schema,
JSON-LD context, and examples are dedicated to the public domain under
**CC0 1.0** — see [LICENSE.md](LICENSE.md). The comparison that led to this
choice is preserved in the [License Guide](docs/license-guide.md).

## Citation

See [CITATION.cff](CITATION.cff).
