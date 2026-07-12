# Contributing to the Rights Layer Specification

**Status:** Draft v0.1.0

Thank you for your interest in contributing. The Rights Layer Specification
is an open public standard — not a product, a library, or a service — and it
is developed in public. You do not need to be a standards expert to help:
domain knowledge, implementation experience, careful reading, and fresh eyes
are all valuable. Governance and decision-making are described in
[GOVERNANCE.md](GOVERNANCE.md).

## Good first contributions

- **Try the Quick Start** in the [README](README.md) and report anything
  confusing, broken, or slower than five minutes — friction reports from
  newcomers are among the most useful issues we receive.
- **Express a right from your own domain** as a JSON document, validate it
  against the schema, and tell us where the model fit well and where it
  strained. This is exactly the evidence the draft needs.
- **Review one document** ([Terminology](docs/terminology.md) is a good
  start) against your domain's reality and flag anything a practitioner
  would read differently.
- **Propose a use-case profile** for your industry — an Action vocabulary
  and typical Eligibilities. No RFC needed to start the conversation; open
  a discussion.
- **Improve translations.** The README exists in English and Japanese;
  corrections and further languages are welcome.

None of these require permission — open an issue or discussion and start.

## Ways to contribute

### Questions and ideas: Discussions and Issues

- Use **Discussions** for questions, use cases, and open-ended ideas
  ("how would I express X?", "does this fit domain Y?").
- Use **Issues** for concrete, actionable items: errors in the text,
  ambiguities, missing definitions, or proposals you intend to develop.

If you are unsure whether something needs an RFC, open a discussion or issue
first — a maintainer will help you route it.

### Normative changes: the RFC Process

Any change to normative content — terminology, the conceptual model, the
data model, the schema, the Core Principles, or normative governance rules —
requires an RFC. See the [RFC Process](docs/rfc-process.md) for stages,
template, and numbering. Do not open a pull request that changes normative
text without an accepted RFC behind it.

### Editorial fixes: pull requests

Typos, broken links, formatting, grammar, and clarifications that do not
change meaning can be submitted directly as pull requests. If a reviewer
finds that an "editorial" change actually alters meaning, it will be
redirected to the RFC Process.

## Style rules

All contributions to specification text must follow these rules. Reviewers
will check them.

1. **RFC 2119 keywords only in normative sections.** The key words "MUST",
   "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT",
   "RECOMMENDED", "MAY", and "OPTIONAL" (per RFC 2119 / RFC 8174) are
   reserved for sections marked as normative. Informative text must not use
   them in their uppercase keyword form.
2. **Terminology must match [docs/terminology.md](docs/terminology.md).**
   Use the defined terms (Subject, Object, Right, Source, Action,
   Eligibility, Eligibility Response, Evidence, Evidence Source, Authority,
   Decision, Exercise, Event, Proof Reference, Agreement Reference) with their defined
   capitalization and meaning. If you need a new term, the terminology
   document must be extended first — which is a normative change requiring
   an RFC.
3. **No emoji** anywhere in the specification, documentation, or repository
   metadata.
4. **English** is the working language of the specification text.
5. **Vendor neutrality.** See the reviewer checklist below; it applies to
   authors too.

## Vendor neutrality checklist (for reviewers and authors)

Before approving any change to normative text, confirm that it does **not**:

- [ ] name, depend on, or assume any specific company or vendor;
- [ ] name, depend on, or assume any specific product or service;
- [ ] assume any specific cloud platform;
- [ ] assume any specific database or storage technology;
- [ ] assume any specific authentication or identity technology
      (including any particular identifier or credential scheme);
- [ ] assume any specific blockchain or distributed-ledger technology;
- [ ] assume any specific cryptographic or security technology;
- [ ] privilege one open standard where the specification is meant to stay
      neutral among several.

Per the standing rule in [GOVERNANCE.md](GOVERNANCE.md), a contribution that
fails this checklist for normative text must be rejected, regardless of its
other merits. Informative examples may mention specific technologies if
clearly marked as informative and non-privileging.

## Sign-off (DCO-style)

We suggest that contributors sign off their commits in the style of the
[Developer Certificate of Origin](https://developercertificate.org/):

```
Signed-off-by: Your Name <your@email.example>
```

(`git commit -s` adds this automatically.) The sign-off asserts that you
have the right to submit the contribution and that you submit it under the
project's contribution terms. Sign-off is currently a suggestion, not an
enforced requirement; this may be revisited as governance matures.

## Licensing of contributions

The project is licensed as described in [LICENSE.md](LICENSE.md):
specification text under **CC BY 4.0**, machine-readable artifacts and
examples under **CC0 1.0**. By contributing, you agree that your
contributions are licensed under the license applying to the artifact class
you contribute to. If you cannot agree to this, please do not submit
content; you can still participate in discussions.

## Code of conduct

Be respectful, assume good faith, and argue from the
[Core Principles](docs/core-principles.md) and technical merit rather than
from affiliation. A fuller code of conduct is an open governance item.
