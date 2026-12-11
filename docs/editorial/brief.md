# Editorial brief — *Secure Software Delivery Handbook*

| Field | Value |
| --- | --- |
| Status | **Approved** — Gate 1, 2026-12-12 |
| Approval evidence | Owner's choice in the project thread on 2026-12-12 to have the implementer merge the brief and outline of both remaining security books; indexes approved on 2026-12-11 |
| Version | 0.1 |
| Date | 2026-12-12 |
| Repository | `handbook-secure-software-delivery` |
| Catalog slug | `secure-software-delivery-handbook` |
| Cross-book key | `SSD` |
| Decision owner | Project owner |
| Related documents | [Outline](outline.md) · [`AGENTS.md`](../../AGENTS.md) |

## 1. Approval status

The owner approved the scope, the chapter structure (23 chapters in five parts, appendices A–H) and
the writing order of the security trilogy in the project thread on 2026-12-11. On 2026-12-12 the
owner asked for this book to be prepared overnight and chose to let the implementer merge its brief
and outline (Gates 1 and 2) and its chapters on green CI, without stopping at a pilot. The owner
reviews the merged text on `main` and asks for changes.

## 2. Purpose

This is the second book of the security trilogy. The *Security Architecture Handbook* (key `SEC`)
designs the controls an organization needs; this book builds and ships the software that implements
them, and secures the system that builds and ships it. The *Detection and Incident Response
Handbook* (key `DIR`) operates the result under attack.

The architecture trilogy gives secure delivery a few sections (SA 13.5 and 13.6, SwA 18.6 and 21):
enough to place it, not to run it. This book runs it: how a secure development programme is set up
and measured, how code is written, reviewed and tested, how the software supply chain and the
delivery pipeline are protected, how infrastructure and policy become code, and how vulnerabilities
in the organization's own products are found, fixed and disclosed.

## 3. Reader and reader promise

**Primary readers:**

- product security and application security engineers and their leads;
- software engineers, technical leads and security champions in delivery teams;
- platform, DevOps and site reliability engineers who own build and deployment systems;
- software and solutions architects who own the security of what they design;
- security managers, auditors and compliance professionals who assess software delivery.

Readers can read code in at least one language and know the basics of version control, CI/CD and
cloud. No specific language, vendor or cloud provider is assumed.

**After reading, the reader can:**

1. set up, assess and improve a secure development programme against SSDF, OWASP SAMM and BSIMM;
2. turn risks and regulation into security requirements, abuse cases and threat models that delivery
   teams maintain as the system changes;
3. choose and run the right mix of secure coding standards, code review, static, composition,
   dynamic and API testing, fuzzing, penetration testing and bug bounty;
4. secure the software supply chain end to end: dependencies, builds, provenance, signing, SBOM and
   VEX, and the CI/CD system itself;
5. secure infrastructure as code, policy as code, container images and releases without stopping
   delivery;
6. manage vulnerabilities in the organization's software, run a PSIRT, disclose responsibly and meet
   the reporting obligations of the Cyber Resilience Act, with evidence produced by the pipeline.

**Reader promise.** *This book teaches how to make security a property of the delivery system, so
that every release is secure by default and proves it, rather than a gate added at the end.*

## 4. Scope

**In scope:**

- secure development programmes and maturity (NIST SSDF, OWASP SAMM, BSIMM), champions and
  enablement;
- security requirements, abuse cases, acceptance criteria and the essential requirements for products
  with digital elements;
- threat modelling in delivery teams, including as code and for APIs, events and AI features;
- secure coding, memory safety, framework defaults, code review including generated code;
- static analysis, software composition analysis, secrets detection, dynamic, interactive and API
  testing, fuzzing, authentication and authorization testing, penetration testing and bug bounty;
- securing AI-assisted development and the model and dataset supply chain;
- software supply chain threats and frameworks (SLSA, NIST SP 800-161, SP 800-204D), dependency
  management, build integrity, provenance, signing, SBOM, VEX and advisories;
- securing CI/CD systems and source control, pipeline identity and secrets;
- infrastructure as code, policy as code, admission control, container image and Kubernetes delivery
  security, secure release and progressive delivery, runtime feedback;
- vulnerability management for software, PSIRT, coordinated disclosure, CVE records and CSAF,
  Cyber Resilience Act reporting and conformity, delivery evidence and audit, programme metrics.

**Out of scope** (covered by sibling books and cross-referenced after this book's own treatment):

- the design of enterprise security controls, identity, network, cloud, data and cryptographic
  architecture — *Security Architecture Handbook*;
- security operations, detection engineering, incident response, forensics and crisis management —
  *Detection and Incident Response Handbook*;
- general software design and delivery practice — *Software Architecture Handbook*; solution design
  documents — *Solutions Architecture Handbook*; enterprise portfolio and governance —
  *Enterprise Architecture Handbook*;
- language tutorials, tool configuration manuals and certification syllabi.

## 5. Editorial stance

- **Vendor-neutral.** Products, tools and services appear only as labelled examples.
- **Language-neutral.** Examples use pseudocode or short snippets from common language families;
  no language is assumed to be the reader's.
- **Decision-oriented.** Every section closes with an example, a common pitfall and a decision
  trade-off.
- **Deeper, not repeated.** A topic the architecture trilogy or the *Security Architecture Handbook*
  already covers is treated here in more depth from the delivery perspective first; a linked note
  then points to the section of the other book. A cross-reference never stands alone.
- **Evidence over assertion.** No invented sources, measurements or validation claims. Standards
  and regulations are cited with the edition checked at writing time.

## 6. Structure and length

Five parts and 23 chapters, plus front matter, appendices A–H and references. The full outline is
in [`outline.md`](outline.md).

| Part | Chapters | Question |
| --- | --- | --- |
| I — Foundations and programme | 1–4 | What is secure delivery, how is a programme run, and how do risks become requirements and threat models? |
| II — Writing and verifying secure code | 5–10 | How is code written, reviewed and tested so that classes of flaws do not ship? |
| III — The software supply chain | 11–15 | How are dependencies, builds, artifacts and pipelines protected? |
| IV — Secure infrastructure and release | 16–19 | How do infrastructure, policy, containers and releases stay secure at delivery speed? |
| V — Vulnerabilities, compliance and performance | 20–23 | How are flaws managed and disclosed, compliance proven and the programme measured? |

The target, the same as for the *Security Architecture Handbook*, is 6,500–7,500 words per chapter
(never under 6,200), 7 H2 sections per chapter (five content sections, a worked example and further
reading), 4–5 units per section of 250–330 words each, 6–8 tables of at most five columns and about
15 callouts. Every unit follows *Definition · Purpose · Why it is needed · What it includes*, with
an *Example* on the reference scenario; every section closes with a *Common Pitfall* and a
*Decision & Trade-off*; every worked example has *Context and constraints · Alternatives considered
· Outcome · Costs and measures · Failure scenario* and a *Review Checklist*.

Figures are written as structure-only Graphviz sources in `assets/diagrams/src/` and rendered by
the shared renderer that HandbookForge provides once it is released; no book keeps its own copy of
a renderer.

## 7. Reference scenario

The fictitious **mid-size omnichannel retailer** of the architecture trilogy and of the *Security
Architecture Handbook*, unnamed in the books. This book zooms in on the online checkout and the
internal developer platform: the order service, the storefront, the payment service extracted from
the monolith, the event platform and the shared build platform. It inherits the published facts: five
stream-aligned teams around checkout (SwA Appendix A), a peak of 500 orders per second and 1,500 in
the annual sale, daily deployments in commerce (EA 20), PCI DSS scope reduced by tokenization at the
payment provider, ASVS 5.0 Level 2 for all applications and Level 3 for payment, refund and
privileged administration, and the service templates, API gateway and payment-page controls of the
*Security Architecture Handbook* (SEC 17).

New delivery facts are fixed in a canonical table in Appendix A before each chapter uses them.

## 8. Sources

Sources come from the owner's reference library, which is strong on application and API security,
secure coding and supply chain security, and from public standards and guidance (NIST, ISO/IEC,
OWASP, OpenSSF, CISA, ENISA, FIRST, PCI SSC, MITRE) and regulations; they are recorded per chapter
in [`outline.md`](outline.md). Only current editions are cited, each edition is checked before
citation, and every source requires a rights check before any quotation or figure is reused.

## 9. Owner decisions

| Date | Decision | Evidence |
| --- | --- | --- |
| 2026-12-11 | Scope, indexes and writing order of the three security books approved. | Owner's message in the project thread, 2026-12-11 |
| 2026-12-12 | The implementer merges the brief and outline (Gates 1 and 2) and each chapter, front-matter, back-matter and appendix pull request once its CI is green, without a pilot gate or a separate approval per pull request. The owner reviews the book on `main` and asks for changes. Releases and catalog changes still need the owner's explicit approval. | Owner's choice on a decision card in the project thread, 2026-12-12 ("Sí, fusiona y sigue") |
