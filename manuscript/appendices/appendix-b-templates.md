← [Appendix A — Worked Cases on the Reference Scenario](appendix-a-worked-cases.md) · [Contents](../../README.md) · [Appendix C — Control Crosswalk](appendix-c-control-crosswalk.md) →

<a id="sec_app_b"></a>

# Appendix B — Templates

This appendix gives five templates that recur in the chapters: a threat model for a change, a security requirements record for a feature, a vulnerability disclosure policy, a security advisory and a policy or risk exception. Each template lists the fields, what goes in them and the section that explains why. They are written to live as Markdown or structured files in a repository, next to the code or policies they describe, so that they are reviewed, versioned and searchable like any other change (Sections <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-threat-modelling-as-code">4.3</a> and <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec-exceptions-as-code">17.4</a>). Adapt the fields to the organization; keep the ones marked as required.

<a id="sec_b_1"></a>

## B.1 Threat Model for a Change

A threat model for a change records what the change adds or alters, what could go wrong and what the team will do about it (<a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-threat-modelling-delivery">Chapter 4</a>). It updates the living model of the system rather than starting from nothing.

<a id="tbl-b-1"></a>



Table B.1: Threat model for a change

| Field | Content | Required | Section |
|:---|:---|:---|:---|
| Change | Link to the issue or pull request; one-sentence summary | Yes | <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-lightweight-threat-modelling">4.1</a> |
| Trigger | Which trigger questions were answered yes | Yes | <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-lightweight-threat-modelling">4.1</a> |
| Participants | Champion, engineers, product security specialist, domain expert such as fraud | Yes | <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-lightweight-threat-modelling">4.1</a> |
| Model update | New or changed flows, trust boundaries, data stores and external parties, as a diagram or model file | Yes | <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-threat-modelling-as-code">4.3</a> |
| Threats | Threats found with the technique used, such as STRIDE per flow or abuse cases | Yes | <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-threat-modelling-techniques">4.2</a> |
| Mitigations | For each threat: mitigation, owner, backlog item, and the test that verifies it | Yes | <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-scaling-threat-modelling">4.5</a> |
| Accepted risks | Threats not mitigated, with the approver and review date | If any | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-remediation-targets">20.3</a> |
| Open questions | Items needing a decision from architecture, legal or the business | If any | <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-lightweight-threat-modelling">4.1</a> |
| Review date | When the model is revisited, or the next trigger | Yes | <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-scaling-threat-modelling">4.5</a> |



**Example entry.** “Threat: a sign-in code is replayed from another session. Mitigation: bind the code to the requesting session and expire it after five minutes. Test: negative test `code_from_other_session_rejected`. Owner: customer accounts team” (<a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-threat-modelling-worked-example">Section 4.6</a>).

<a id="sec_b_2"></a>

## B.2 Security Requirements Record for a Feature

A security requirements record lists the requirements that apply to a feature, where each comes from and how it is verified (<a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-security-requirements-abuse-cases">Chapter 3</a>).

<a id="tbl-b-2"></a>



Table B.2: Security requirements record for a feature

| Field | Content | Required | Section |
|:---|:---|:---|:---|
| Feature | Name, link to the epic, service tier and data classification | Yes | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-requirement-sources">3.1</a> |
| Baseline requirements | Requirements generated from the catalogue, marked as met by the platform or to be implemented | Yes | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-requirement-sources">3.1</a> |
| Feature-specific requirements | Requirements from abuse cases, regulation or contracts | Yes | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-abuse-misuse-cases">3.3</a> |
| Abuse cases | Each misuse scenario with the limit or invariant that prevents it | Yes | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-abuse-misuse-cases">3.3</a> |
| Acceptance criteria | Testable criteria per requirement, in the Definition of Done | Yes | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-security-acceptance-criteria">3.4</a> |
| Verification | Test, scan or review that verifies each criterion | Yes | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-security-acceptance-criteria">3.4</a> |
| CRA mapping | For products with digital elements, the Annex I requirement served | If applicable | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-cra-essential-requirements">3.5</a> |
| Exceptions | Requirements not met, with the exception record | If any | <a href="#sec_b_5">B.5</a> |



<a id="sec_b_3"></a>

## B.3 Vulnerability Disclosure Policy

A disclosure policy tells researchers how to report vulnerabilities and what to expect (Sections <a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec-bug-bounty-vdp">9.3</a> and <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-coordinated-disclosure">21.2</a>). It is published on the website and referenced from <span data-source="rfc-9116">security.txt</span>.

<a id="tbl-b-3"></a>



Table B.3: Sections of a vulnerability disclosure policy

| Section of the policy | Content | Section |
|:---|:---|:---|
| Introduction | Commitment to security and to working with researchers | <a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec-bug-bounty-vdp">9.3</a> |
| Scope | Products, services and domains in scope; what is out of scope, such as denial of service and social engineering | <a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec-bug-bounty-vdp">9.3</a>, <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-psirt-services">21.1</a> |
| How to report | Reporting channel, encryption key, information to include | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-psirt-services">21.1</a> |
| Our commitments | Acknowledgement within a stated time; triage outcome; status updates; credit with consent | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-coordinated-disclosure">21.2</a> |
| Disclosure | Default disclosure deadline, extension by agreement, coordination with partners and CSIRTs | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-coordinated-disclosure">21.2</a> |
| Safe harbour | Good-faith research authorized within the rules; no legal action for compliant research | <a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec-bug-bounty-vdp">9.3</a> |
| Rules for researchers | No access to others’ data beyond what is needed to demonstrate; no service disruption; delete retained data | <a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec-bug-bounty-vdp">9.3</a> |
| Rewards | Link to the bug bounty programme, if any | <a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec-bug-bounty-vdp">9.3</a> |
| Legal and regulatory | Information may be shared with authorities as required by law, including under the CRA | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-cra-reporting">21.4</a> |



<a id="sec_b_4"></a>

## B.4 Security Advisory

A security advisory tells users and partners about a vulnerability and what to do (<a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-advisories">Section 21.3</a>). Publish it as a web page and as a <span data-source="csaf-2-0">CSAF</span> document generated from the same record.

<a id="tbl-b-4"></a>



Table B.4: Fields of a security advisory

| Field | Content | Required | Section |
|:---|:---|:---|:---|
| Identifier and title | Advisory identifier; product and short description of the weakness | Yes | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-advisories">21.3</a> |
| Summary | Am I affected, what is the risk, what must I do — in three sentences | Yes | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-advisories">21.3</a> |
| Affected products and versions | Verified against build records and SBOMs | Yes | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-advisories">21.3</a> |
| Fixed versions | Versions containing the fix and how to obtain them | Yes | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-advisories">21.3</a> |
| Description and impact | Weakness class, such as a CWE, and impact without exploit detail | Yes | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-advisories">21.3</a> |
| Severity | Score with method, such as <span data-source="cvss-4-0">CVSS 4.0</span>, and exploitation status | Yes | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-vuln-prioritization">20.2</a> |
| Workarounds | Mitigations for users who cannot update yet | If any | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-advisories">21.3</a> |
| Credits | Reporter, with consent | If agreed | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-coordinated-disclosure">21.2</a> |
| References | CVE identifier, CSAF document, related advisories | Yes | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-advisories">21.3</a> |
| Revision history | Date and summary of each change to the advisory | Yes | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-advisories">21.3</a> |



<a id="sec_b_5"></a>

## B.5 Exception Record

An exception record documents a decision not to meet a requirement, policy or remediation target for a defined period (Sections <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec-exceptions-as-code">17.4</a> and <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-remediation-targets">20.3</a>). Stored as a structured file in the policy repository, it can be read by policy engines, which then allow the specific resource until the exception expires.

<a id="tbl-b-5"></a>



Table B.5: Fields of an exception record

| Field | Content | Required | Section |
|:---|:---|:---|:---|
| Identifier | Unique identifier, referenced from policy decisions and findings | Yes | <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec-exceptions-as-code">17.4</a> |
| Scope | Policy or finding; precise resource selector such as repository, workload or image digest | Yes | <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec-exceptions-as-code">17.4</a> |
| Reason | Why the requirement cannot be met now | Yes | <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec-exceptions-as-code">17.4</a> |
| Compensating controls | What reduces the risk in the meantime | Yes | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-remediation-targets">20.3</a> |
| Residual risk | Description and rating, using the organization’s risk scale | Yes | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-remediation-targets">20.3</a> |
| Owner and approver | Owner of the resource; approver at the level matching the risk | Yes | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-remediation-targets">20.3</a> |
| Expiry | Date, at most 90 days ahead by default; renewal requires a new justification | Yes | <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec-exceptions-as-code">17.4</a> |
| Plan | Steps and date to remove the exception | Yes | <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec-exceptions-as-code">17.4</a> |



**Example in a repository.** An exception file for a workload that needs one Linux capability names the policy, the namespace and workload, the capability, the reason, a compensating runtime rule, the owner, the product security approver and an expiry date 60 days ahead. A scheduled job opens a renewal pull request two weeks before expiry (<a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec-exceptions-as-code">Section 17.4</a>).

---

← [Appendix A — Worked Cases on the Reference Scenario](appendix-a-worked-cases.md) · [Contents](../../README.md) · [Appendix C — Control Crosswalk](appendix-c-control-crosswalk.md) →
