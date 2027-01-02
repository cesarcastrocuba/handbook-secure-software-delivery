← [18. Container and Kubernetes Delivery Security](ch18-container-and-kubernetes-delivery-security.md) · [Contents](../../README.md) · [20. Vulnerability Management for Software](ch20-vulnerability-management-for-software.md) →

<a id="sec-release-runtime-feedback"></a>

# 19. Secure Release, Deployment and Runtime Feedback

The last step of delivery is the one where risk becomes real. Until a change reaches production, a mistake costs time; after it, a mistake can expose data, take money or stop sales. Traditional release management answered this risk with approval boards, freeze periods and long release cycles. High-performing delivery organizations answer it differently: with small changes, automated evidence, progressive exposure and fast rollback. Security can either fight this shift or use it. This chapter shows how to use it: risk-based release gates, progressive delivery with security signals and rollback, runtime protection and feedback, security chaos engineering, and secure configuration, environments and test data. It builds on the configuration and environment practices in [Section 21.2 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch21-designing-for-deployment.md#sec-configuration) and the progressive delivery patterns in [Section 21.5](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch21-designing-for-deployment.md#sec-feature-flags) and [Section 15.1.2 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch15-deployment-and-operations.md#sec_15_1_2), and hands runtime telemetry to the [*Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A change advisory board approves every production change, and security reviews add days to each release.
> - Regulated changes, such as payment flows, are released far less often than other changes.
> - Releases cannot be rolled back quickly, so security fixes and features wait for big-bang deployments.
> - Production data is copied into test environments.
> - Nobody knows whether security alerts and controls work until an incident tests them.

> [!TIP]
>
> ### Key Takeaway
>
> Replace manual release approval with risk-based gates that read evidence the pipeline already produces; expose changes progressively and watch security signals as well as errors; roll back automatically; feed runtime findings back into delivery; test security controls with deliberate experiments; and keep production data and secrets out of non-production environments.

<a id="sec-release-gates"></a>

## 19.1 Release Gates and Risk-Based Approval

A release gate is a decision point before a change reaches production. The question is not whether to have gates, but what they check and who decides. This section describes gates that scale with the risk of a change and rely on evidence rather than meetings. <a href="#fig-19-1">Figure 19.1</a> shows the risk-based release path from evidence to approval.



<a id="fig-19-1"></a>

![Risk-based release path from evidence to approval](../../assets/diagrams/rendered/ch19-release-gate.png)

*Figure 19.1: Risk-based release path from evidence to approval*



<a id="sec_19_1_1"></a>

### 19.1.1 Why Change Boards Fail Security

**Definition.** A change advisory board (CAB) is a group that reviews and approves planned production changes, usually in a regular meeting.

**Purpose.** Understanding the limits of change boards shows what risk-based gates must do better.

**What it includes.** Weekly or fortnightly meetings; change requests with descriptions, risk ratings and rollback plans; approval by managers and representatives of operations and security; and freeze periods before peak seasons.

**Why it is needed.** Research on delivery performance, summarized in *Accelerate*, found that external approval of changes was not associated with lower change failure rates but was associated with slower delivery.

Change boards approve descriptions of changes, not changes. Board members rarely see the code, the test results or the scan findings, and they approve dozens of requests in one meeting. The delay they introduce pushes teams to batch changes, which makes each release larger and riskier. Security fixes wait in the same queue as features. The alternative is not to remove control but to move it into the delivery system, where it can see the actual change.

<a id="sec_19_1_2"></a>

### 19.1.2 Risk Classification of Changes

**Definition.** Risk classification assigns each change to a category based on what it touches and how, so that the level of review and approval matches its risk.

**Purpose.** Classification lets most changes flow with automated checks and focuses human attention on the few that need it.

**What it includes.** Signals from the change itself, such as files and services touched, the change types defined in [Chapter 6](ch06-secure-code-review.qmd), and whether the threat model trigger questions of [Chapter 4](ch04-threat-modelling-in-delivery-teams.qmd) were answered yes; the service tier; and the data classification of affected systems.

**Why it is needed.** Treating every change the same either slows routine changes or lets risky ones through with too little scrutiny.

Most organizations end up with three classes. Standard changes follow a pre-approved path with automated evidence only. Normal changes need a peer review that includes the security-relevant change types. High-risk changes, such as new payment flows or changes to authentication, need a named approver from the service’s owners and, for tier 1, a product security specialist. The classification should be computed by the pipeline from the change, not chosen by the author, so that nobody downgrades a change to avoid review.

<a id="sec_19_1_3"></a>

### 19.1.3 Evidence-Based Gates

**Definition.** An evidence-based gate is a release check that passes or fails on artefacts produced by the delivery system, such as test results, scan findings, signatures and attestations.

**Purpose.** Evidence-based gates make release decisions consistent, fast and auditable.

**What it includes.** Required checks passed on the exact commit; no unresolved critical findings without accepted risk; signed image with provenance from the trusted template; SBOM present; threat model updated for triggered changes; and review approvals recorded on the pull request.

**Why it is needed.** Human gates that re-check what automation already knows add delay without adding assurance; human gates without evidence approve on trust.

Evidence-based gates are mostly the policies of [Chapter 17](ch17-policy-as-code-and-guardrails.qmd) applied at promotion. Their output is a release record: a short, generated document that lists the change, its class, the evidence and the approvals. That record is what auditors and incident responders need later, and it costs nothing to produce once the pipeline gathers the evidence.

Gates should fail with a clear reason and a path forward. A release blocked because the SBOM is missing should name the build step that failed to produce it; one blocked by an unresolved critical finding should link to the finding and to the risk acceptance process of <a href="ch20-vulnerability-management-for-software.md#sec-vulnerability-management">Chapter 20</a>. Teams accept strict gates when the gate tells them exactly what to fix, and they work around gates that only say no. Measuring how long blocked releases take to pass, and why they were blocked, shows the platform team where the delivery system itself needs improvement.

<a id="sec_19_1_4"></a>

### 19.1.4 Human Approval Where It Adds Value

**Definition.** Targeted human approval is a release decision taken by a named person who can judge business and security risk that automation cannot, for the subset of changes that warrant it.

**Purpose.** Targeted approval keeps human judgment where it matters without making it a bottleneck.

**What it includes.** Named approvers per service and change class; approval on the pull request or release record with the evidence visible; separation between author and approver; time limits after which approval expires; and escalation paths.

**Why it is needed.** Some risks, such as the timing of a pricing change during a sale or the customer impact of a new authentication step, need judgment that no policy encodes.

The approver must see the change and its evidence in one place. An approval given in a chat message or a meeting, without the release record, is no better than a change board. Separation of duties, often required by regulation, is satisfied by the pull request review and the release approval being by different people from the author, enforced by the source control platform rather than by procedure.

<a id="sec_19_1_5"></a>

### 19.1.5 Freezes and Release Windows

**Definition.** A change freeze is a period when production changes are restricted, usually before or during peak business events; a release window is a fixed time when changes may be deployed.

**Purpose.** Freezes and windows reduce the chance of disruption at critical times.

**What it includes.** Defined freeze periods; exceptions for security fixes and incident remediation; criteria for what may still be deployed; and the evidence required for exceptions.

**Why it is needed.** Peak events concentrate business risk; at the same time, a blanket freeze can stop a critical security fix from being deployed when it is most needed.

Every freeze policy should name security fixes explicitly as allowed, with a lighter path than normal changes, not a heavier one. Organizations with strong progressive delivery and rollback often shrink freezes to a few days around the peak, because the risk of a small, observed change is lower than the risk of a backlog released all at once after the freeze.

**Example.** The reference retailer’s checkout previously sent every production change through a weekly change board. It replaced the board with pipeline-computed classes: about 82 percent of changes were standard, 15 percent normal and 3 percent high risk. High-risk changes needed an approval on the release record from a service owner and, for tier 1, a product security specialist. Each release produced a generated release record. The change board kept only the planning of the peak sale calendar. Deployment frequency stayed at about 120 a week while median lead time from merge to production fell from three days to under four hours.

> [!WARNING]
>
> ### Common Pitfall
>
> Author-chosen risk. The change template asks the author to pick a risk class, and nearly every change is marked “standard”. Compute the class from what the change touches, tier and change type, and let authors raise it but not lower it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose a release approval model.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Change board for all changes | Infrequent releases; weak automation | Familiar; slow; approves descriptions, not changes |
> | Peer review only | Small team; low-risk services | Fast; may miss business and security risk |
> | Risk-based classes with evidence gates | Frequent delivery; mixed-risk changes | Fast for most; focused approval for few; needs classification logic |

<a id="sec-progressive-delivery"></a>

## 19.2 Progressive Delivery and Security Rollback

Progressive delivery exposes a change to a small part of production first, observes it and widens exposure only if it behaves well. It was developed for reliability, but it is equally valuable for security: a change that weakens a control or leaks data can be caught while it affects a few users, and rolled back before it affects everyone. <a href="#fig-19-2">Figure 19.2</a> shows a canary rollout watched by security and reliability signals.



<a id="fig-19-2"></a>

![Canary rollout watched by security and reliability signals](../../assets/diagrams/rendered/ch19-canary-signals.png)

*Figure 19.2: Canary rollout watched by security and reliability signals*



<a id="sec_19_2_1"></a>

### 19.2.1 Progressive Delivery Techniques

**Definition.** Progressive delivery is a set of techniques that release a change gradually to increasing shares of traffic or users, such as canary releases, blue-green deployments and feature flags.

**Purpose.** Progressive delivery limits the blast radius of a faulty change and gives time to observe it in real conditions.

**What it includes.** Canary releases to a small percentage of traffic; blue-green switches between two complete environments; feature flags that turn functionality on per user group; and automated analysis that decides whether to proceed.

**Why it is needed.** Tests cannot reproduce all real conditions; some defects, including security defects, appear only with real users, data and traffic.

Each technique has security implications. Canaries mix old and new versions, so both must be compatible with the same data and sessions. Blue-green environments double the infrastructure that must be patched and monitored. Feature flags move part of the release decision from deployment to configuration, so the flag system becomes a security control, as <a href="#sec_19_2_4">Section 19.2.4</a> discusses.

<a id="sec_19_2_2"></a>

### 19.2.2 Security Signals in Canary Analysis

**Definition.** Security signals are runtime measurements that indicate whether a change has weakened security, used alongside reliability signals in automated canary analysis.

**Purpose.** Security signals let the rollout stop on security regressions, not only on errors and latency.

**What it includes.** Rates of authentication and authorization failures; denied requests at the web application firewall or API gateway; unexpected outbound connections; new error types that may leak information; runtime sensor alerts for the canary pods; and business signals such as unusual refund or discount rates.

**Why it is needed.** A change that disables an authorization check or exposes data often causes no errors at all; only security-specific signals reveal it.

The business signals are often the most sensitive. The “buy three pay two” failure described in <a href="ch06-secure-code-review.md#sec-secure-code-review">Chapter 6</a> would have shown as an unusual discount rate in the canary population within minutes. Choosing two or three such signals per service, with the help of the service’s threat model, gives canary analysis a security view without a large investment.

<a id="sec_19_2_3"></a>

### 19.2.3 Automated and Security Rollback

**Definition.** Automated rollback returns production to the previous known good version when canary analysis or monitoring detects a regression; security rollback is a rollback triggered by a security signal or decision.

**Purpose.** Fast rollback limits exposure when a change turns out to be harmful.

**What it includes.** Rollback to a previous image digest through the GitOps repository; database changes designed to be backward compatible; criteria for automatic rollback; and the authority for security staff to request a rollback without a change process.

**Why it is needed.** If rollback is slow or risky, teams hesitate to use it, and a harmful change stays in production while people debate.

Rollback is not always the right security response. If a change fixed one vulnerability and introduced another, rolling back reopens the first. If a change has already leaked data, rollback stops further leakage but does not undo it. Runbooks should therefore distinguish between rolling back, rolling forward with a fix and disabling a feature flag, and say who decides.

Database changes deserve particular care, because they are the most common reason a rollback is impossible. The expand-and-contract pattern, in which a schema change first adds new structures alongside the old ones and removes the old ones only after every version in production has stopped using them, keeps rollback available throughout a release. Security-relevant schema changes, such as adding encryption to a column or tightening a constraint, should follow the same pattern so that a security rollback does not become a data recovery exercise.

<a id="sec_19_2_4"></a>

### 19.2.4 Feature Flags as a Security Control

**Definition.** A feature flag is a configuration switch that enables or disables functionality at run time for all users or for selected groups.

**Purpose.** Flags separate deployment from release and allow fast disabling of a faulty feature.

**What it includes.** Flag definitions in code or a flag service; targeting rules; audit logs of flag changes; access control on who may change which flags; removal of old flags; and protection of flag evaluation from client-side manipulation.

**Why it is needed.** A flag change can expose an untested feature to all customers with no deployment, review or pipeline evidence; flags evaluated in the client can be flipped by users.

Flags that protect security-relevant functionality need the same rigour as code. Changes to them should be reviewed, logged and limited to named roles; their evaluation should happen on the server; and they should not be used to hide incomplete security controls in production. A flag that gates a new payment method, for example, should be changed through a pull request to the configuration repository, not by clicking in a vendor console.

<a id="sec_19_2_5"></a>

### 19.2.5 Deployment Strategies for Security Fixes

**Definition.** A security fix deployment strategy is the agreed way to roll out fixes for vulnerabilities, balancing speed of protection against risk of disruption.

**Purpose.** A clear strategy avoids both reckless deployments and dangerous delays.

**What it includes.** Faster canary stages for critical fixes; pre-approved standard change status for security fixes that pass tests; temporary mitigations such as gateway rules while fixes roll out; and communication with responders about rollout status.

**Why it is needed.** Under pressure, teams either skip progressive delivery entirely or follow the normal slow path, neither of which fits a critical vulnerability.

For a vulnerability under active exploitation, a compressed canary of minutes rather than hours, combined with a temporary rule at the gateway, often gives the best balance. The decision should be made by the service owner with the product security specialist, using the same signals as any other rollout, and recorded in the release record.

**Example.** The reference retailer’s checkout services used canary releases through the service mesh, starting at 5 percent of traffic for 20 minutes. Canary analysis included, for each service, error rates, latency and two or three security signals chosen from its threat model, such as authorization failure rates for the order API and discount rates for the pricing service. In the first year, 14 rollouts were rolled back automatically, 3 of them on security signals, including one change that returned other customers’ saved addresses under a caching bug.

> [!WARNING]
>
> ### Common Pitfall
>
> Flags as a back door. A team uses a feature flag service to enable a new feature for all customers on a Friday evening, bypassing the release process. Treat flags for security- or money-relevant features as code: change them through reviewed configuration, log every change and limit who may change them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose a progressive delivery technique for tier 1 services.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Blue-green | Stateful services; simple traffic switch | Fast rollback; all users switched at once |
> | Canary with automated analysis | High traffic; good telemetry | Small blast radius; needs signals and compatible versions |
> | Feature flags per user group | Functional changes; business-led release | Fine control; flag system becomes a security control |

<a id="sec-runtime-protection"></a>

## 19.3 Runtime Protection and Feedback Loops

Some protection must operate at run time, in front of or inside the application. And everything the delivery system learns from production, from attacks blocked to vulnerabilities exploited, should flow back into design, code and pipelines. This section covers both. <a href="#fig-19-3">Figure 19.3</a> shows runtime protection feeding changes back to delivery.



<a id="fig-19-3"></a>

![Runtime protection feeding changes back to delivery](../../assets/diagrams/rendered/ch19-runtime-feedback.png)

*Figure 19.3: Runtime protection feeding changes back to delivery*



<a id="sec_19_3_1"></a>

### 19.3.1 Runtime Protection Layers

**Definition.** Runtime protection is the set of controls that detect or block attacks against running applications, such as web application firewalls, API gateways, bot management and runtime application self-protection.

**Purpose.** Runtime protection buys time when vulnerabilities are found in production and blocks common automated attacks.

**What it includes.** Web application firewall rules managed as code; API gateway schemas and rate limits; bot detection for login and checkout; runtime application self-protection agents where justified; and protection of payment page scripts.

Each runtime protection layer stops a different kind of attack, as the table summarizes.

<a id="tbl-19-1"></a>



Table 19.1: Runtime protection layers and what each stops

| Layer | Stops | Managed as |
|:---|:---|:---|
| Web application firewall | Known attack patterns in requests | Rules as code |
| API gateway | Requests outside the schema; excessive request rates | Schemas and rate limits |
| Bot detection | Automated abuse of login and checkout | Detection settings per flow |
| Runtime self-protection | Attacks inside the application, where justified | Agent configuration |
| Payment page protection | Changed or unexpected scripts on payment pages | Script inventory, content security policy, integrity checks |



**Why it is needed.** Even well-built applications have unknown vulnerabilities, and some attacks, such as credential stuffing, abuse correct functionality rather than defects.

Runtime protection is a complement to secure delivery, not a substitute. Rules that block an attack against a known vulnerability should be temporary, with the fix tracked to completion. Permanent rules belong in the application or the API schema, where they can be tested with the code. Managing rules as code in the same repositories and pipelines keeps them reviewable and avoids silent console changes.

<a id="sec_19_3_2"></a>

### 19.3.2 Payment Page and Client-Side Protection

**Definition.** Client-side protection controls the scripts and content that run in customers’ browsers on sensitive pages, such as checkout and payment pages.

**Purpose.** Client-side protection prevents the injection of malicious scripts that capture payment or personal data.

**What it includes.** An inventory of scripts on payment pages with justification; content security policy and subresource integrity; monitoring for unauthorized changes to scripts and security headers; and alerts to the owning team.

**Why it is needed.** Attacks that inject skimming scripts into checkout pages through compromised third-party scripts have caused large card data breaches; <span data-source="pci-dss-4-0-1">PCI DSS</span> 4.0 added specific requirements for payment page scripts.

PCI DSS v4.0 requirement 6.4.3 asks for an inventory and authorization of scripts on payment pages, and requirement 11.6.1 for a mechanism that detects unauthorized changes to those pages. Both fit naturally in the delivery system: the script inventory lives in the storefront repository, content security policy is generated from it, and a monitoring job compares what browsers load against the inventory. <a href="ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">Chapter 22</a> returns to how such evidence supports compliance.

<a id="sec_19_3_3"></a>

### 19.3.3 Runtime Feedback to Delivery

**Definition.** Runtime feedback is information from production, such as blocked attacks, runtime alerts, errors and incidents, delivered to the teams and controls that can prevent recurrence.

**Purpose.** Feedback ensures that production experience improves design, code, tests and policies.

**What it includes.** Regular reviews of blocked attacks per service; runtime alerts linked to the deployment that introduced the behaviour; incident follow-ups that create delivery changes; and dashboards per team.

**Why it is needed.** Without feedback, teams do not learn which of their services attackers target and how, and the same classes of weakness recur.

The most useful feedback is specific and close in time. A team that sees each week which endpoints of its service were probed, with which payloads, and whether any request got past the gateway, learns more than from any training course. Linking runtime events to the image digest and release record, as described in [Chapter 18](ch18-container-and-kubernetes-delivery-security.qmd), lets the team see whether a new release changed the pattern.

<a id="sec_19_3_4"></a>

### 19.3.4 From Incident to Control

**Definition.** Incident-to-control is the practice of turning each security incident or near miss into at least one lasting change in the delivery system.

**Purpose.** The practice ensures that incidents improve controls rather than only being closed.

**What it includes.** Post-incident reviews that ask which delivery control could have prevented or detected the problem earlier; actions such as new tests, policies, template defaults or threat model updates; owners and dates; and tracking to completion.

**Why it is needed.** Post-incident actions that stop at “be more careful” do not change outcomes.

Each failure scenario in this book follows that pattern: the copied policy in <a href="ch13-build-integrity-and-provenance.md#sec-build-integrity-provenance">Chapter 13</a> led to a policy generator, the vendored library in <a href="ch18-container-and-kubernetes-delivery-security.md#sec-container-kubernetes-security">Chapter 18</a> led to SBOM-content matching. Making this explicit in the post-incident template, with a field for “delivery control changed”, helps reviewers avoid stopping at blame or at training.

<a id="sec_19_3_5"></a>

### 19.3.5 Runtime Telemetry for Detection

**Definition.** Runtime telemetry is the logs, metrics, traces and events that applications and platforms emit for operational and security monitoring.

**Purpose.** Good telemetry lets detection teams see attacks and investigate them.

**What it includes.** Security-relevant application events, such as authentication, authorization decisions, administrative actions and payment events; structured formats with correlation identifiers; protection of logs from tampering; and exclusion of secrets and unnecessary personal data.

**Why it is needed.** Detection is only as good as the events available; applications that log nothing about authorization decisions cannot be monitored for abuse.

Delivery teams decide what their services log. A shared logging library that emits security events in a common schema, with fields for user, action, resource and decision, saves each team from designing its own and gives the detection team consistent data. The [*Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch05-security-telemetry-architecture.md#sec-telemetry-normalization) describes how that data is collected, analysed and turned into detections.

**Example.** The reference retailer’s storefront team kept an inventory of 26 scripts on checkout and payment pages, each with an owner and justification, from which the content security policy was generated. A monitoring job compared the scripts and headers loaded by synthetic browsers every 15 minutes against the inventory. Weekly runtime reports per team showed blocked attacks by endpoint. Over a year, nine runtime findings led to delivery changes, such as a schema rule for an order API field that attackers repeatedly probed with oversized values.

> [!WARNING]
>
> ### Common Pitfall
>
> Permanent virtual patches. A web application firewall rule is added to block exploitation of a vulnerability, and the fix is never made because “the firewall handles it”. Months later, a route change bypasses the rule. Track every virtual patch to a code fix with a deadline, and remove the rule when the fix is deployed.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where runtime rules are managed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Security team console | Small rule set; central team | Fast changes; invisible to delivery teams; drift |
> | Rules as code in a central repository | Many services; shared gateway | Reviewed and versioned; central bottleneck |
> | Rules as code in service repositories | Mature teams; per-service gateways | Owned by teams; needs shared baseline rules |

<a id="sec-security-chaos"></a>

## 19.4 Security Chaos Engineering

Security controls are usually tested only when an attacker tests them. Security chaos engineering tests them deliberately: it injects controlled failures and attack-like conditions into systems to verify that controls, detections and responses work as expected. <a href="#fig-19-4">Figure 19.4</a> shows how a security chaos experiment becomes an automated control test.



<a id="fig-19-4"></a>

![A security chaos experiment becomes an automated control test](../../assets/diagrams/rendered/ch19-chaos-loop.png)

*Figure 19.4: A security chaos experiment becomes an automated control test*



<a id="sec_19_4_1"></a>

### 19.4.1 Principles of Security Chaos Engineering

**Definition.** Security chaos engineering is the practice of running controlled experiments that introduce security failures or adversarial conditions into a system to learn how it behaves and to verify that controls and responses work.

**Purpose.** The practice replaces assumptions about controls with evidence.

**What it includes.** A hypothesis about how the system should respond; a controlled experiment with a limited blast radius; observation of controls, alerts and people; and learning recorded as improvements.

**Why it is needed.** Controls fail silently: a disabled log, a misrouted alert or a policy in audit mode instead of enforce looks the same as a working control until something goes wrong.

Shortridge and Rinehart describe security chaos engineering as a way to build resilience rather than to find individual vulnerabilities. The focus is on how the whole system, including people and processes, responds to failure. That makes it different from penetration testing, which looks for weaknesses an attacker can exploit, and the two complement each other.

<a id="sec_19_4_2"></a>

### 19.4.2 Experiments for the Delivery System

**Definition.** Delivery system experiments are security chaos experiments targeted at pipelines, registries, admission controls and deployment paths.

**Purpose.** These experiments verify that the controls of Parts III and IV block or detect what they are meant to.

**What it includes.** Attempting to deploy an unsigned image; pushing a workflow change that requests broader permissions; using a revoked credential; deploying a workload with a privileged security context; disabling audit logging in a test account; and introducing a dependency from an unapproved source.

Each experiment tests one delivery control, as the table shows.

<a id="tbl-19-2"></a>



Table 19.2: Chaos experiments for the delivery system

| Experiment | Control tested | Expected result |
|:---|:---|:---|
| Deploy an unsigned image | Signature verification at admission | Rejected and logged |
| Push a workflow change asking for broader permissions | Ownership rules on workflow files | Review by the platform team required |
| Use a revoked credential | Revocation | Access denied and alert raised |
| Deploy a privileged workload | Admission policy | Rejected |
| Disable audit logging in a test account | Configuration monitoring | Alert raised and change reverted |
| Add a dependency from an unapproved source | Internal registry policy | Install fails |



**Why it is needed.** Delivery controls are configured once and rarely tested; a policy left in warn mode or an alert routed to an old mailbox can go unnoticed for months.

Experiments should run in production where it is safe to do so, because that is where controls must work. Attempting to deploy an unsigned image to a production namespace, for example, has no effect if the control works and a contained, known effect if it does not, provided the image is harmless and the experiment is announced to the operations team.

<a id="sec_19_4_3"></a>

### 19.4.3 Experiments for Applications and Runtime

**Definition.** Application and runtime experiments test security behaviour of running services and their detection, such as authorization, rate limiting, secret rotation and runtime sensors.

**Purpose.** These experiments verify that runtime defences and detections work under realistic conditions.

**What it includes.** Starting a shell in a container to test runtime sensor alerts; rotating a secret and checking that services recover; exceeding rate limits; calling an API with another tenant’s identifier; and expiring certificates in a test environment.

**Why it is needed.** Runtime detections and recovery procedures that are never exercised tend to fail when they are first needed.

Secret rotation is a particularly valuable experiment. Many organizations discover during an incident that rotating a credential breaks services that cached it, which makes them reluctant to rotate. Regular rotation experiments, ideally automated, turn rotation into a routine operation and shorten the response to a leaked secret. The revocation drill in [Chapter 15](ch15-securing-the-ci-cd-system.qmd) is an example.

<a id="sec_19_4_4"></a>

### 19.4.4 Safety and Governance of Experiments

**Definition.** Experiment governance is the set of rules that keep chaos experiments safe, approved and informative.

**Purpose.** Governance prevents experiments from causing real incidents or being mistaken for real attacks.

**What it includes.** An experiment catalogue with hypotheses, blast radius and abort conditions; approval by service owners; announcement to security operations, or deliberate unannounced runs with a known contact; stop mechanisms; and records of results.

**Why it is needed.** An unannounced experiment can trigger a real incident response, and a poorly designed one can cause an outage or data exposure.

Unannounced experiments test the people as well as the tools, which is valuable, but they need a trusted agent in security operations who can stop the response once it has been tested. All experiments should avoid real customer data, use dedicated test identities and be reversible.

<a id="sec_19_4_5"></a>

### 19.4.5 Learning From Experiments

**Definition.** Experiment learning is the process of turning experiment results into improvements and tracking whether controls stay effective over time.

**Purpose.** Learning ensures that experiments improve the system rather than only producing reports.

**What it includes.** Results recorded against hypotheses; actions with owners; repeated experiments to verify fixes; automated experiments in pipelines or schedules for critical controls; and a trend of experiments passed.

**Why it is needed.** A one-off experiment shows that a control worked on one day; controls degrade as systems change.

The most valuable experiments become automated regression tests for controls. Once the platform team has verified manually that an unsigned image is denied, a scheduled job can attempt it daily and alert if it ever succeeds. Over time, the experiment catalogue becomes a living test suite for the security of the delivery system.

**Example.** The reference retailer’s platform and security teams ran 12 security chaos experiments a quarter in checkout. Of the first 24, 19 confirmed expected behaviour. Five found gaps: an alert for disabled audit logging fired after six hours instead of minutes, a policy for privileged containers was still in audit mode in one cluster, a revoked token remained valid in a cache for 40 minutes, a rate limit applied per instance rather than per user, and the runtime sensor missed shells in one node pool with an older agent. Seven experiments were then automated to run daily.

> [!WARNING]
>
> ### Common Pitfall
>
> Chaos without a hypothesis. Teams run attack tools against production “to see what happens”, without stating the expected result or abort conditions. Results are hard to interpret and risky. Write a hypothesis, limit the blast radius, inform the right people and record what was learned.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where security experiments run.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Test environments only | Early stage; low confidence in controls | Safe; may not reflect production controls |
> | Production, announced | Controls in place; operations engaged | Realistic; does not test detection by people |
> | Production, partly unannounced | Mature operations; trusted agent available | Tests full response; needs strong governance |

<a id="sec-config-environments"></a>

## 19.5 Secure Configuration, Environments and Test Data

Applications are code plus configuration, deployed into environments, tested with data. Each of these can undermine security: configuration that differs from what was reviewed, test environments with production access, or customer data copied into places with weaker controls. This section covers how to keep them safe.

<a id="sec_19_5_1"></a>

### 19.5.1 Configuration as Reviewed Code

**Definition.** Configuration as code keeps application configuration, such as endpoints, limits, feature flags and security settings, in version-controlled files that are reviewed and deployed through pipelines.

**Purpose.** Configuration as code ensures that security-relevant settings are reviewed and traceable like code.

**What it includes.** Configuration repositories or directories per environment; schemas and validation; reviews for security-relevant settings; separation of secrets into a secrets manager; and deployment through the same GitOps path as images.

**Why it is needed.** Configuration changed directly in consoles or on servers bypasses review and leaves no record, and many incidents come from configuration rather than code.

[Section 21.2 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch21-designing-for-deployment.md#sec-configuration) describes the separation of configuration from code and environment parity from the architecture side. For security, the key addition is that security-relevant configuration, such as authentication settings, allowed origins, rate limits and logging levels, is identified, validated against a schema and protected by policy, so that a configuration change cannot silently disable a control.

<a id="sec_19_5_2"></a>

### 19.5.2 Environment Separation

**Definition.** Environment separation keeps development, test, staging and production in distinct accounts, networks and identities, with controlled promotion between them.

**Purpose.** Separation prevents a compromise or mistake in a lower environment from affecting production.

**What it includes.** Separate cloud accounts per environment; no network paths from lower environments to production; separate identities and credentials; no production secrets in lower environments; and promotion of signed artefacts rather than rebuilding per environment.

**Why it is needed.** Lower environments usually have weaker controls and broader access; if they can reach production systems or hold production credentials, they become the easiest path to production.

<span data-source="pci-dss-4-0-1">PCI DSS</span> v4.0 requirement 6.5.3 asks that pre-production environments are separated from production, and 6.5.4 that roles and functions are separated between them. The account-per-environment structure from [Chapter 16](ch16-infrastructure-as-code-security.qmd), with pipelines scoped per environment and artefacts promoted by digest, meets these requirements as a side effect of good design.

<a id="sec_19_5_3"></a>

### 19.5.3 Test Data Without Production Data

**Definition.** Safe test data is data used in non-production environments that does not expose real customer, payment or employee information.

**Purpose.** Safe test data allows realistic testing without spreading sensitive data into weaker environments.

**What it includes.** Synthetic data generators for core entities; masking or tokenization where production-derived data is necessary; test card numbers provided by payment providers; rules against copying production databases; and detection of real personal data in lower environments.

**Why it is needed.** Production data copied to test environments is one of the most common causes of data breaches and regulatory findings, because test environments are rarely protected to production standards.

<span data-source="pci-dss-4-0-1">PCI DSS</span> v4.0 requirement 6.5.5 states that live primary account numbers are not used in pre-production environments, except where those environments meet all applicable requirements. Data protection law imposes similar constraints on personal data. Synthetic data that respects the schema and business rules, generated as part of the test pipeline, is usually cheaper in the long run than maintaining masking for every production copy.

<a id="sec_19_5_4"></a>

### 19.5.4 Test Accounts and Production Hygiene

**Definition.** Production hygiene for test artefacts means that test accounts, data, code paths and configurations are removed or disabled before and after release.

**Purpose.** Hygiene prevents test shortcuts from becoming production vulnerabilities.

**What it includes.** Automatic expiry of test accounts; policies that block known test identities in production; removal of debug endpoints; checks that test configuration does not reach production; and scheduled scans for leftovers.

**Why it is needed.** Test accounts with weak passwords, debug endpoints and bypass flags left in production are a recurring source of breaches.

<span data-source="pci-dss-4-0-1">PCI DSS</span> v4.0 requirement 6.5.6 asks for test data and test accounts to be removed from system components before the system goes into production. Automated checks are more reliable than procedures here: a policy that rejects deployments containing known debug flags, and a scheduled job that searches production for accounts with test naming patterns or creation by test tools, catch what people forget.

<a id="sec_19_5_5"></a>

### 19.5.5 Ephemeral Environments

**Definition.** Ephemeral environments are short-lived, fully automated environments created for a branch, pull request or test run and destroyed afterwards.

**Purpose.** Ephemeral environments allow realistic testing without long-lived, drifting test environments.

**What it includes.** Infrastructure and application deployed from code per pull request; synthetic data seeded at creation; short-lived credentials; automatic destruction after a time limit; and the same policies as production where feasible.

**Why it is needed.** Long-lived shared test environments accumulate stale data, credentials and configuration changes, and are often less protected than production.

Ephemeral environments also give security testing a place to run. The dynamic and API tests of [Chapter 8](ch08-dynamic-interactive-and-api-testing.qmd) can run against an environment that matches the change exactly, with synthetic data, without disturbing other teams. Their cost is controlled by time limits and by sharing expensive dependencies, such as a payment provider sandbox, across environments.

**Example.** The reference retailer found four checkout staging databases that had been refreshed from production copies, one of them containing customer addresses and order histories for two million customers. The platform team replaced all four with synthetic data generated by a shared library, built with the order and customer accounts teams, and blocked production snapshots from being restored outside production accounts with an organization policy. A scheduled scan for personal data patterns in non-production accounts found no further copies in the following year.

> [!WARNING]
>
> ### Common Pitfall
>
> Masked but linkable. Production data is “masked” by replacing names, but order histories, postcodes and timestamps remain and can identify customers. Prefer synthetic data; if production-derived data is unavoidable, assess the re-identification risk and protect the environment accordingly.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose a test data approach.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Production copies | Never for regulated data | Realistic; high breach and compliance risk |
> | Masked production data | Complex data that is hard to synthesize | Realistic; residual re-identification risk; masking upkeep |
> | Synthetic data | Most services; known schemas and rules | Safe and repeatable; may miss real-world edge cases |

<a id="sec-release-worked-example"></a>

## 19.6 Worked Example — Releasing a Payment Change Under PCI DSS

**Context and constraints.** The payments team at the reference retailer planned a change to let returning customers pay with a stored card token held by the payment provider, with step-up authentication for higher amounts. The change touched the payment service, the checkout BFF and the payment page. Under the previous process, payment changes went to the weekly change board, a manual security review and a release every two weeks, with a freeze of six weeks before the peak sale. The <span data-source="pci-dss-4-0-1">PCI DSS</span> assessment was due in four months, and the qualified security assessor would review requirement 6 evidence for this change. The team wanted to release within the quarter without a big-bang deployment.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-19-3"></a>



Table 19.3: Options considered for releasing the payment change

| Option | Approach | Main drawback |
|:---|:---|:---|
| Traditional release | Change board, manual review, release in a fortnightly window | Slow; evidence scattered in tickets and meetings |
| Release behind a flag, no extra controls | Deploy dark, enable by flag | Fast; flag change bypasses review; weak evidence |
| Risk-based release with evidence | High-risk class, threat model, evidence gates, canary with security signals, flag through reviewed configuration | Needs classification, signals and release record tooling |



**Outcome.** The team chose the risk-based release. The pipeline classified the change as high risk because it touched the payment service and the payment page. The threat model was updated, adding abuse cases for token replay and step-up bypass, with negative tests for each. The release record collected test results, scan findings, signed image and provenance, the updated payment page script inventory and approvals from the payments service owner and a product security specialist. The code was deployed dark in 11 small releases; the feature flag was changed through a reviewed pull request to the configuration repository, first for staff accounts, then 1 percent, 10 percent and 100 percent of eligible customers, with canary analysis on authorization failures, step-up challenge rates and payment declines. <a href="#fig-19-5">Figure 19.5</a> shows the payment change from dark deployment to full exposure with evidence at each step.



<a id="fig-19-5"></a>

![Payment change from dark deployment to full exposure with evidence at each step](../../assets/diagrams/rendered/ch19-payment-release.png)

*Figure 19.5: Payment change from dark deployment to full exposure with evidence at each step*



**Costs and measures.** The release tooling, release record generator and security signals for payments took about 35 person-days of platform and payments team time, reused afterwards for all tier 1 services. The feature reached all eligible customers in five weeks after the first deployment, compared with about three months for similar previous changes. Payments deployments rose from one every two weeks to about eight a week. The qualified security assessor reviewed the release records for requirement 6.5 and reported no findings on change management for checkout.

**Failure scenario.** Two weeks after full release, a scheduled scan for test leftovers found three staff test accounts in production with stored test card tokens and a weak shared password, created for the staff-only stage of the rollout. They had not been used maliciously. The accounts were removed the same day. The team added automatic expiry to all test accounts created for staged rollouts, a gate that blocks the final rollout stage while test accounts for the feature exist, and a release record field listing test accounts and their removal.

> [!NOTE]
>
> ### Review Checklist — Secure Release, Deployment and Runtime Feedback
>
> - □ Changes are classified by the pipeline from what they touch, tier and change type.
> - □ Release gates read evidence from the delivery system and produce a release record.
> - □ Human approval is targeted to high-risk changes, with separation of duties enforced by the platform.
> - □ Freeze policies allow security fixes on a lighter path.
> - □ Canary analysis includes security and business signals chosen from threat models.
> - □ Rollback is automated and security staff can request it; flags for sensitive features are changed through review.
> - □ Runtime rules are managed as code, and virtual patches are tracked to code fixes.
> - □ Payment page scripts are inventoried and monitored for unauthorized changes.
> - □ Security chaos experiments test delivery and runtime controls, and critical ones run automatically.
> - □ Non-production environments are separated, use synthetic data and are checked for test leftovers in production.

<a id="sec_19_7"></a>

## 19.7 Chapter Review

<a id="sec_19_7_1"></a>

### 19.7.1 Key Takeaways

- A release gate decides before production; the question is what it checks and who decides, not whether to have gates.
- Progressive delivery exposes a change to a small part of production first, and it also limits the impact of security defects.
- Some protection must run in production, and what production learns must flow back into delivery.
- Security chaos engineering tests controls deliberately instead of waiting for attackers to test them.
- Configuration, environments and test data can each undermine security if they differ from what was reviewed.

<a id="sec_19_7_2"></a>

### 19.7.2 Review Questions

1.  What are the trade-offs of a change board, peer review only and risk-based classes with evidence gates (<a href="#sec-release-gates">Section 19.1</a>)?
2.  Which progressive delivery technique suits tier 1 services, and why (<a href="#sec-progressive-delivery">Section 19.2</a>)?
3.  Where should runtime protection rules be managed (<a href="#sec-runtime-protection">Section 19.3</a>)?
4.  Where should security experiments run (<a href="#sec-security-chaos">Section 19.4</a>)?
5.  In releasing a payment change under <span data-source="pci-dss-4-0-1">PCI DSS</span>, why were test accounts left in production, and which gate was added (<a href="#sec-release-worked-example">Section 19.6</a>)?

<a id="sec_19_8"></a>

## 19.8 Further Reading

<!-- library:further-reading ch19 -->

- PCI Security Standards Council. *Payment Card Industry Data Security Standard: Requirements and Testing Procedures, Version 4.0.1*. PCI SSC, 2024. Requirement 6.
- Shortridge, K. with Rinehart, A. *Security Chaos Engineering: Sustaining Resilience in Software and Systems*. O’Reilly, 2023.
- Forsgren, N., Humble, J. and Kim, G. *Accelerate: The Science of Lean Software and DevOps*. IT Revolution, 2018.
- National Institute of Standards and Technology. *Secure Software Development Framework (SSDF) Version 1.1*, SP 800-218. 2022.
- Humble, J. and Farley, D. *Continuous Delivery*. Addison-Wesley, 2010.

<!-- /library -->

- Section 19.5 in the data trilogy: *Data Engineering Handbook*, [Section 16.5, Test Data without Personal Data](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch16-privacy-engineering-in-pipelines.md#sec-test-data) and [Section 19.2, Environments and Test Data](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch19-dataops-delivery-observability-and-cost.md#sec-environments-and-test-data).

---

← [18. Container and Kubernetes Delivery Security](ch18-container-and-kubernetes-delivery-security.md) · [Contents](../../README.md) · [20. Vulnerability Management for Software](ch20-vulnerability-management-for-software.md) →
