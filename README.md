# Rights Layer

**One open standard for describing digital rights.**

Rights Layer is an open specification for expressing rights — who holds them,
what they permit, on what basis, under which requirements — in a single,
machine-readable, vendor-neutral model. It applies to digital assets (AI
datasets, software, images, video, 3D models) and to institution-grounded
rights (licences, insurance claims, shares) alike.

**Status: Draft v0.1.0** · [Specification](docs/index.md) ·
[Quick Start](#quick-start) · [Examples](examples/) ·
[日本語 README](README.ja.md)

---

## Why Rights Layer exists

HTTP standardized how machines communicate. OAuth standardized how they
authorize. JSON Schema standardized how they validate data. Each replaced a
landscape of incompatible, product-specific conventions with one neutral,
shared model.

Rights information has no such model. This project exists to define one.

*(These comparisons describe the **role** Rights Layer aims to play — a
shared, neutral layer for one specific concern. They are not a claim of
equivalent adoption.)*

## The Problem

Today, the answer to a simple question — *"may I use this, and on what
basis?"* — is scattered across formats that machines cannot reliably read:

```mermaid
flowchart LR
    subgraph today [Rights information today]
        direction TB
        PDF["PDF licence texts"]
        TOS["Terms-of-service pages"]
        PJ["Product-specific JSON"]
        DB["Internal databases"]
        PAPER["Contracts and registry records"]
    end
    subgraph questions [Questions that need answers]
        direction TB
        Q1["May this dataset train a model?"]
        Q2["May this image be used commercially?"]
        Q3["Who may exercise this claim?"]
        Q4["What is the legal basis?"]
    end
    PDF -.->|manual reading| Q1
    TOS -.->|manual reading| Q2
    PJ -.->|per-product parsers| Q3
    DB -.->|no access| Q4
```

Licences, contracts, terms of use, AI-training permissions, copyright
notices, and commercial-use conditions each live in their own silo, with
their own vocabulary, or in prose only. Every system that needs to know
"what is permitted" builds its own one-off representation. There is no
common, machine-readable model of a right.

## The Solution

Rights Layer defines that common model. Every right, in every domain, is
expressed with the same small set of concepts:

> A **Right**, held by a **Subject** and grounded in **Sources**, is
> exercised through **Actions**. Each Action has zero or more
> **Eligibilities** — each exactly one requirement — answered one-to-one by
> Boolean, verifiable **Eligibility Responses** issued outside the layer.
> When all Responses are `true`, a **Decision** is established; the
> **Exercise** records the fact of actual performance, in an append-only
> history of **Events**.

```mermaid
flowchart LR
    S[Source] --> R[Right] --> A[Action] --> E["Eligibility 0..n"] --> ER["Eligibility Response 1:1"] --> D[Decision] --> X[Exercise] --> XE[Exercise Event]
```

Rights Layer **describes** rights; it does not enforce them. Existing
registries, licence systems, and contracts remain authoritative — Rights
Layer expressions reference them, never replace them.

## Where it fits

| Standard | Purpose |
|---|---|
| HTTP | Communication |
| OAuth | Authorization |
| JSON Schema | Data Validation |
| JSON-LD | Linked Data |
| **Rights Layer** | **Rights Description** |

Rights Layer composes with these rather than competing with them: documents
are plain JSON validated by JSON Schema, optionally interpreted as JSON-LD,
and can flow over any transport under any authorization scheme. See the
[full comparison](docs/comparison.md) with OAuth, Verifiable Credentials,
DID, ODRL, XACML, and ten other standards.

## Features

- **Vendor neutral** — no dependence on any company, product, cloud,
  database, authentication method, blockchain, or security technology.
- **JSON native** — plain JSON documents, validated by a published
  [JSON Schema](schema/rights-layer.schema.json).
- **JSON-LD compatible** — an optional
  [context](context/rights-layer.jsonld) maps every term to a stable IRI for
  linked-data and RDF processing.
- **Machine readable, human readable** — every requirement is a plain-language
  statement paired with structured, Boolean-answerable data.
- **Verifiable by design** — every external answer (Eligibility Response)
  must be verifiable in authenticity and integrity; the mechanism is yours
  to choose.
- **Extensible without ambiguity** — profiles and `extensions` add domain
  vocabulary; core concepts have exactly one meaning
  ([Principle P0](docs/core-principles.md)).
- **Implementation independent** — conformance is defined over documents,
  never over APIs, databases, or architectures.
- **Open standard** — CC BY 4.0 text, CC0 schema and examples, public
  [RFC process](docs/rfc-process.md).

## Use Cases

The same model describes rights over digital assets and institutional
rights. Examples of what each domain expresses:

| Domain | Example Right | Example Actions | Example Eligibility |
|---|---|---|---|
| **AI datasets** | Licence to use a dataset | `train-model`, `evaluate`, `redistribute` | "The use is non-commercial research", "Attribution is given" |
| **Software licences** | Right to use a program | `use`, `modify`, `distribute` | "The copy was lawfully obtained", "Source is disclosed on distribution" |
| **Digital content** | Distribution right for a work | `stream`, `download`, `sublicense` | "The territory is within the licensed region" |
| **Medical data** | Right to process patient records | `analyze`, `share-for-research` | "Consent covering this purpose exists", "Ethics approval is granted" |
| **Patents** | Patent licence | `practice-invention`, `sublicense` | "Royalties are current", "The field of use matches the grant" |
| **Research data** | Right to reuse a dataset | `reproduce-results`, `publish-derived-data` | "The embargo period has ended" |
| **3D models** | Licence to a model | `render`, `3d-print`, `include-in-product` | "The print is for personal use" |
| **CAD** | Right to reuse a design | `manufacture`, `modify-design` | "The design licence covers manufacturing" |
| **Images** | Image licence | `publish`, `use-commercially`, `crop-or-edit` | "The credit line is displayed" |
| **Videos** | Video licence | `broadcast`, `embed`, `excerpt` | "The excerpt is under the licensed duration" |
| **Contracts** | Any contractual entitlement | contract-specific | Clause-specific requirements, answered by the parties |

Seven fully worked, schema-validated examples with narrative walkthroughs:
[driving licences](docs/use-cases/driving-licence.md) ·
[medical practice](docs/use-cases/healthcare.md) ·
[construction](docs/use-cases/construction.md) ·
[insurance](docs/use-cases/insurance.md) ·
[real estate](docs/use-cases/real-estate.md) ·
[shares](docs/use-cases/shares.md) ·
[subscriptions](docs/use-cases/subscription.md)

## Architecture

Rights Layer is a description layer between the systems that hold the truth
and the applications that need it:

```mermaid
flowchart TB
    subgraph sor [Systems of record - authoritative]
        REG["Registries"]
        LIC["Licence systems"]
        CON["Contract repositories"]
    end
    subgraph rl [Rights Layer]
        EXPR["Rights expressions<br/>(JSON, schema-validated)"]
    end
    subgraph ext [External issuers]
        ISS["Eligibility Response issuers<br/>(evaluate requirements, answer true / false)"]
    end
    subgraph apps [Consumers]
        APP1["Applications"]
        APP2["Marketplaces"]
        APP3["Compliance tooling"]
    end
    REG -->|ground| EXPR
    LIC -->|ground| EXPR
    CON -->|ground| EXPR
    ISS -->|verifiable Boolean responses| EXPR
    EXPR --> APP1
    EXPR --> APP2
    EXPR --> APP3
```

Full details: [Architecture](docs/architecture.md) ·
[Conceptual Model](docs/conceptual-model.md) ·
[Data Model](docs/data-model.md)

## Quick Start

Five minutes, no dependencies beyond Python (or any JSON Schema 2020-12
validator).

**1. Get the specification:**

```bash
git clone https://github.com/Tomofumi1970/rights-layer-specification.git
cd rights-layer-specification
```

**2. Validate a worked example:**

```bash
pip install check-jsonschema
check-jsonschema --schemafile schema/rights-layer.schema.json examples/driving-licence.json
```

**3. Describe your own right.** A minimal document — an image licence
permitting commercial use once attribution is confirmed:

```json
{
  "type": "RightsExpression",
  "specVersion": "0.1.0",
  "entities": [
    { "id": "urn:example:subject:me", "type": "Subject" },
    { "id": "urn:example:source:licence-agreement", "type": "Source",
      "sourceKind": "contract", "citation": "Image licence, clause 3" },
    {
      "id": "urn:example:right:image-licence",
      "type": "Right",
      "subjectRef": "urn:example:subject:me",
      "sourceRefs": ["urn:example:source:licence-agreement"],
      "actions": [{
        "id": "urn:example:action:use-commercially",
        "type": "Action",
        "name": "use-commercially",
        "eligibilities": [{
          "id": "urn:example:eligibility:attribution",
          "type": "Eligibility",
          "requirement": "The credit line is displayed with the image."
        }]
      }]
    }
  ]
}
```

Save it, validate it the same way, and read the
[examples guide](docs/examples.md) to see responses, decisions, and
exercises added on top. Start reading the specification at the
[Introduction](docs/introduction.md).

## Validator

A hosted validator and a standalone CLI (beyond generic JSON Schema tools)
are **planned** — see the [Roadmap](#roadmap). Until then, any JSON Schema
draft 2020-12 validator works, as shown in the Quick Start.

## SDKs

Planned, not yet started — contributions welcome
([how to get involved](CONTRIBUTING.md)):

| Language | Status |
|---|---|
| Python | Planned |
| TypeScript | Planned |
| Rust | Planned |
| Java | Planned |
| Go | Planned |

The specification is deliberately SDK-optional: documents are plain JSON,
and the schema is CC0, so any stack can adopt it without waiting.

## Roadmap

| Version | Focus |
|---|---|
| **v0.1** *(current)* | Published draft: terminology, conceptual model, data model, JSON Schema, JSON-LD context, seven validated examples |
| **v0.2** | Community review, profile mechanism refinement, validator CLI prototype, namespace dereferencing polish |
| **v0.5** | Conformance test suite, reference validator, first SDKs (Python, TypeScript), additional domain profiles |
| **v1.0** | Stable release: independent implementations across multiple domains, resolved security and privacy review, backward-compatibility guarantee from this point onward |

Details and open questions: [ROADMAP.md](ROADMAP.md)

## Design Principles

The specification is governed by
[eleven explicit principles](docs/core-principles.md). In short:

- **Neutral** — vendor, product, implementation, and technology neutral (P1).
- **Simple** — a Right either exists or does not; one Eligibility is one
  requirement; responses are Boolean (P3, P4).
- **Unambiguous** — extensibility everywhere, interpretive ambiguity
  nowhere (P0).
- **Human and machine readable** — plain-language requirements, structured
  answers.
- **Descriptive, not enforcing** — the layer records; institutions decide
  (P7).
- **Long-term stable** — append-only history, versioned changes through a
  public [RFC process](docs/rfc-process.md), semantic versioning, and a
  backward-compatibility commitment from v1.0 (P6, P9).

A change that violates a principle is rejected, or the principle itself must
first be amended in public.

## FAQ

Common questions — *Is this DRM? Does it replace my registry? Why Boolean
responses? Who can issue them?* — are answered in the [FAQ](FAQ.md).

## Contributing

Rights Layer is developed in the open and welcomes contributors of all
backgrounds — implementers, domain experts, translators, and reviewers.
Good first contributions include trying the Quick Start and reporting
friction, proposing a use-case profile for your industry, or reviewing the
draft against your domain's reality. See [CONTRIBUTING.md](CONTRIBUTING.md)
and the [Governance](GOVERNANCE.md) model.

## Specification

| Document | Purpose |
|---|---|
| [Introduction](docs/introduction.md) | Motivation, scope, how to read |
| [Terminology](docs/terminology.md) | Normative definitions |
| [Conceptual Model](docs/conceptual-model.md) | The model and diagrams |
| [Core Principles](docs/core-principles.md) | Rules that govern the spec itself |
| [Data Model](docs/data-model.md) | Entities, properties, conformance, NR-1..NR-15 |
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
| [License Guide](docs/license-guide.md) | How the licenses were chosen |

## Status and license

This is a **draft**. The project domain is `rights-layer.org`, and the
namespace URI `https://rights-layer.org/ns/v0` is final.

The specification text is licensed under **CC BY 4.0**; the JSON Schema,
JSON-LD context, and examples are dedicated to the public domain under
**CC0 1.0** — see [LICENSE.md](LICENSE.md).

## Citation

See [CITATION.cff](CITATION.cff).
