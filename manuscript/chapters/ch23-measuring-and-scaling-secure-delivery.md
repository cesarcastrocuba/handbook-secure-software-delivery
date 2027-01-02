← [22. Compliance and Assurance for Delivery](ch22-compliance-and-assurance-for-delivery.md) · [Contents](../../README.md) · [Conclusions](../back-matter/conclusions.md) →

<a id="sec-measuring-scaling"></a>

# 23. Measuring and Scaling Secure Delivery

The previous chapters described practices one at a time. This last chapter looks at the programme as a whole: how to know whether secure delivery is working, how to keep it from slowing delivery down, how to scale it beyond the first teams through paved roads and a platform team, how to argue for its funding, and how to plan the next years as practices and threats change. Its worked example looks back at two years of the reference retailer’s programme in numbers, drawing together the figures from every chapter. It connects to evolving architecture and technical debt in [Section 23.2 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch23-evolving-architecture.md#sec-technical-debt) and to guardrails and paved roads at enterprise level in [Section 6.4.2 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch06-enterprise-principles-policies-and-standards.md#sec_6_4_2) and [Section 6.4.4](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch06-enterprise-principles-policies-and-standards.md#sec_6_4_4).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Leadership asks whether the secure delivery investment is paying off.
> - Security metrics and delivery metrics are reported separately and seem to conflict.
> - Engineers complain that security tools slow them down, and some work around them.
> - Practices that worked for a few teams do not spread to the rest of the organization.
> - The programme needs a plan and budget for the next two years.

> [!TIP]
>
> ### Key Takeaway
>
> Measure security and delivery together so that neither is improved at the other’s expense; treat developer friction as a security risk; scale through paved roads owned by a platform team rather than through mandates; justify investment with the organization’s own data on exposure, incidents and effort; and review the roadmap yearly against new threats, regulations and practices.

<a id="sec-metrics-together"></a>

## 23.1 Security and Delivery Metrics Together

Security programmes often measure activity: scans run, trainings completed, findings closed. Delivery teams measure flow: deployment frequency, lead time, change failure rate. Reported separately, the two sets of numbers invite trade-offs that hurt both. This section describes a combined view. <a href="#fig-23-1">Figure 23.1</a> shows security and delivery metrics read together.



<a id="fig-23-1"></a>

![Security and delivery metrics read together](../../assets/diagrams/rendered/ch23-metrics.png)

*Figure 23.1: Security and delivery metrics read together*



<a id="sec_23_1_1"></a>

### 23.1.1 Delivery Performance Measures

**Definition.** Delivery performance measures are the metrics popularized by the DORA research programme and the book *Accelerate*: deployment frequency, lead time for changes, change failure rate and time to restore service.

**Purpose.** These measures show whether security practices preserve or improve the organization’s ability to deliver.

**What it includes.** Deployment frequency per service; lead time from commit or merge to production; the share of deployments that cause failures needing remediation; and time to restore after failures, with later research adding reliability and rework measures.

The delivery measures pair speed with stability, as the table summarizes.

<a id="tbl-23-1"></a>



Table 23.1: Delivery performance measures

| Measure | Kind | What it shows |
|:---|:---|:---|
| Deployment frequency | Throughput | How often a service reaches production |
| Lead time for changes | Throughput | Time from commit or merge to production |
| Change failure rate | Stability | Share of deployments that need remediation |
| Time to restore | Stability | Time to recover from a failed deployment |



**Why it is needed.** A security programme that halves deployment frequency may reduce some risks but increases others, such as slower fixes, larger releases and frustrated teams.

The research behind these measures found that high performers achieve both speed and stability, and that the two are not in conflict. Security belongs in the same picture: practices such as small changes, automated testing and fast rollback, which drive delivery performance, also shorten exposure to vulnerabilities. Reporting delivery measures next to security measures makes this visible and guards against security changes that silently slow delivery.

Measuring these at service level, rather than as an organization-wide average, makes them useful for security. A service whose lead time is weeks will take weeks to ship a security fix, whatever the remediation target says. Listing the services with the longest lead times and the lowest deployment frequency next to their open Act findings shows where delivery capability, not security tooling, is the bottleneck for risk reduction, and points investment at tests, pipelines or architecture for those services.

<a id="sec_23_1_2"></a>

### 23.1.2 Security Outcome Measures

**Definition.** Security outcome measures are metrics that reflect actual exposure and harm, rather than security activity.

**Purpose.** Outcome measures show whether the programme reduces risk.

**What it includes.** Time to remediate by decision class from <a href="ch20-vulnerability-management-for-software.md#sec-vulnerability-management">Chapter 20</a>; vulnerabilities escaping to production, as counted in <a href="ch06-secure-code-review.md#sec-secure-code-review">Chapter 6</a>; security incidents and near misses with delivery causes; share of production artefacts with verified provenance; and exposure measures such as long-lived credentials and unprotected repositories.

**Why it is needed.** Activity measures can rise while risk stays the same; outcome measures tie effort to results.

Outcome measures are harder to collect than activity counts, which is why programmes default to activity. The evidence store and findings store described in Chapters <a href="ch20-vulnerability-management-for-software.md#sec-vulnerability-management">20</a> and <a href="ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">22</a> change that: once records are complete and linked, most outcome measures are queries. A short set, reviewed monthly, is more useful than a long dashboard reviewed by nobody.

The choice of outcome measures should follow the threat model of the delivery system itself. If the main concern is compromise of the build path, the share of production artefacts with verified provenance and the number of long-lived credentials are outcome measures; if the main concern is application vulnerabilities, escapes and remediation times matter more. The retailer’s baseline in <a href="ch01-secure-software-delivery-foundations.md#sec-secure-delivery-foundations">Chapter 1</a> listed its weaknesses explicitly, and each became an outcome measure tracked to the end of the second year.

<a id="sec_23_1_3"></a>

### 23.1.3 Coverage Measures

**Definition.** Coverage measures show how much of the estate is protected by each key control.

**Purpose.** Coverage measures reveal where the programme has not yet reached.

**What it includes.** Share of repositories with branch protection and required checks; share of services on the trusted build template; share of production images with SBOMs, signatures and provenance; share of workloads under enforced admission policies; and share of infrastructure built from approved modules.

**Why it is needed.** Excellent controls on half the estate leave the other half as the attacker’s path; coverage measures show which half.

Coverage should be measured against an inventory that is itself checked. The failure scenarios of this book repeatedly involved systems outside the measured scope: a repository imported from an acquired team, a batch job on a separate path, virtual machines without SBOMs. Reconciling inventories with what actually runs, as described in <a href="ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">Chapter 22</a>, keeps coverage numbers honest.

<a id="sec_23_1_4"></a>

### 23.1.4 Avoiding Metric Distortion

**Definition.** Metric distortion is the change in behaviour that occurs when a metric becomes a target, so that the metric improves without the underlying goal improving.

**Purpose.** Recognizing distortion keeps metrics useful.

**What it includes.** Watching for suppression of findings to improve counts; risk acceptances to meet targets; reclassification of changes to avoid review; and pairing each metric with a counter-metric, such as remediation time with acceptance rate.

Each common distortion has a sign to watch and a counter-metric, as the table shows.

<a id="tbl-23-2"></a>



Table 23.2: Metric distortions, their signs and counter-metrics

| Distortion | Sign | Counter-metric |
|:---|:---|:---|
| Suppressing findings | Counts fall while scanners change little | Suppressions per team, with review |
| Accepting risks to meet targets | Remediation times improve as acceptances grow | Acceptance rate beside remediation time |
| Reclassifying changes to avoid review | Fewer high-risk changes with no change in content | Sampled classification checks |



**Why it is needed.** Every metric used for targets will be optimized; without counter-metrics, optimization may work against security.

The retailer’s experience in <a href="ch02-secure-development-programmes-and-maturity.md#sec-secure-development-programmes">Chapter 2</a>, where accepted findings rose from 6 to 31 percent when acceptance became easier, is a classic case. Pairing time to remediate with the share of accepted findings would have revealed the shift earlier. Each headline metric should come with its pair, and reviews should look at both.

<a id="sec_23_1_5"></a>

### 23.1.5 A Balanced Scorecard

**Definition.** A balanced secure delivery scorecard is a short set of delivery, security outcome, coverage and experience measures reported together.

**Purpose.** The scorecard gives leadership and teams one view of progress and trade-offs.

**What it includes.** Four or five delivery measures; four or five security outcome measures; coverage of key controls; developer experience measures; trends over quarters; and short commentary on causes.

**Why it is needed.** Leaders need a summary they can act on; separate security and engineering reports encourage each side to optimize its own numbers.

The scorecard should be the same for all teams, with team-level views for those who want them, but it should not become a league table. Teams differ in services, tiers and legacy; comparing their raw numbers punishes the ones with the hardest problems. Trends within each team are more meaningful than comparisons between them.

**Example.** The reference retailer’s checkout scorecard showed deployment frequency, lead time, change failure rate and time to restore alongside median and 90th percentile time to remediate Act findings, escapes, share of accepted findings, provenance and admission coverage, and two developer experience measures. It was reviewed quarterly by the head of engineering, the CISO and the platform team lead. Over two years, deployment frequency stayed at about 120 a week while change failure rate fell from about 6 to about 4 percent.

> [!WARNING]
>
> ### Common Pitfall
>
> Security metrics in isolation. The security team reports a falling number of open findings while delivery slows and teams quietly disable scanners. Report security and delivery measures together, pair each metric with a counter-metric, and ask why when one improves suspiciously fast.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the scope of the secure delivery scorecard.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Security activity metrics | Programme just starting | Easy to collect; little link to risk |
> | Security outcomes and coverage | Stores and inventories in place | Shows risk reduction; may ignore delivery impact |
> | Balanced delivery, security and experience | Programme scaling across teams | Shows trade-offs; more data and discussion |

<a id="sec-developer-experience"></a>

## 23.2 Developer Experience and Friction

Secure delivery depends on engineers. If security tools are slow, noisy or confusing, engineers find ways around them, and the controls exist only on paper. Developer experience is therefore a security concern, not a matter of comfort. <a href="#fig-23-2">Figure 23.2</a> shows friction, workarounds and the feedback that removes them.



<a id="fig-23-2"></a>

![Friction, workarounds and the feedback that removes them](../../assets/diagrams/rendered/ch23-friction.png)

*Figure 23.2: Friction, workarounds and the feedback that removes them*



<a id="sec_23_2_1"></a>

### 23.2.1 Friction as a Security Risk

**Definition.** Security friction is the time, effort and frustration that security controls add to engineers’ work.

**Purpose.** Treating friction as a risk focuses effort on controls that engineers will actually use.

**What it includes.** Slow pipeline checks; false positives; unclear failure messages; manual approvals; tools outside the normal workflow; and requirements without explanation.

**Why it is needed.** High friction leads to workarounds, such as disabled checks, shadow pipelines and suppressed findings, which undermine controls more than having no control would, because they hide the gap.

The storefront team’s experience in <a href="ch01-secure-software-delivery-foundations.md#sec-secure-delivery-foundations">Chapter 1</a> illustrates the point. With pull request checks taking 18 minutes and only about one finding in ten fixed or accepted, engineers had learned to ignore the results. Cutting checks to 4 minutes and tuning rules raised the share to about four in five. The control became effective only when it became tolerable.

Friction is not evenly distributed. Teams with legacy services, unusual stacks or heavy regulatory scope usually feel it most, because the paved road fits them least. Looking at friction measures per team, not only on average, reveals where the platform needs to extend its support, and prevents the teams with the hardest problems from also carrying the highest security overhead.

<a id="sec_23_2_2"></a>

### 23.2.2 Measuring Developer Experience

**Definition.** Developer experience measurement is the collection of data on how engineers perceive and are affected by their tools and processes, including security.

**Purpose.** Measurement makes friction visible and shows whether changes reduce it.

**What it includes.** Short regular surveys with questions on security tools; system data such as pipeline durations, false positive rates and time spent waiting for reviews; and frameworks such as SPACE, which covers satisfaction, performance, activity, communication and efficiency.

**Why it is needed.** Friction that is not measured is easy for security teams to underestimate.

The SPACE framework warns against measuring developer productivity with a single number and recommends combining perception and system data across several dimensions. For security, two or three survey questions, such as whether security checks help find real problems and whether failures are easy to understand, combined with pipeline duration and false positive rates, give a useful picture without survey fatigue.

<a id="sec_23_2_3"></a>

### 23.2.3 Fast and Clear Feedback

**Definition.** Fast and clear feedback means that security checks return results quickly, in the engineer’s workflow, with explanations and fixes.

**Purpose.** Good feedback lets engineers fix issues while the context is fresh.

**What it includes.** Checks in the editor and pull request rather than in separate portals; results within minutes; messages that explain the risk and show a fix; links to the standard and examples; and suggested patches where possible.

**Why it is needed.** Feedback that arrives days later, in another tool, or with only a rule identifier is likely to be ignored or misunderstood.

Every blocking check should pass a simple test: could an engineer who has never seen this message understand what is wrong and how to fix it within five minutes? Checks that fail this test generate support tickets and resentment, and should be improved before they are made blocking.

Speed matters as much as clarity. Checks that take longer than the rest of the pull request pipeline become the bottleneck that engineers notice, and slow checks are often moved to nightly runs where their findings arrive too late. Incremental analysis of only the changed code, caching of dependency resolution and parallel execution keep most checks within a few minutes. Heavier analyses can run after merge, with findings routed to the owning team, provided they do not block the next change.

<a id="sec_23_2_4"></a>

### 23.2.4 Reducing False Positives

**Definition.** False positive reduction is the tuning of tools and rules so that findings reported to engineers are predominantly real and relevant.

**Purpose.** Lower false positive rates preserve engineers’ trust in security tools.

**What it includes.** Measuring false positive rates per rule; disabling or fixing noisy rules; reachability and VEX filtering; baseline management for existing findings; and feedback buttons that let engineers flag false positives.

**Why it is needed.** Each false positive teaches engineers that the tool can be ignored, and the lesson applies to true positives too.

A practical rule is to treat any rule with a false positive rate above a threshold, such as 20 percent, as a defect in the security tooling, owned by the security team. Engineers’ feedback on false positives is valuable data, and acting on it visibly builds trust that makes engineers more willing to act on true findings.

<a id="sec_23_2_5"></a>

### 23.2.5 Security Champions and Support

**Definition.** Security support for engineers is the help available when they meet security questions, through champions, office hours, documentation and responsive security specialists.

**Purpose.** Accessible support turns blocked engineers into informed ones.

**What it includes.** Champions in each team with time allocated; office hours; a searchable knowledge base; a channel with response time expectations; and pairing on difficult changes.

**Why it is needed.** Engineers who cannot get help quickly make guesses or work around the control.

The champion model from <a href="ch02-secure-development-programmes-and-maturity.md#sec-secure-development-programmes">Chapter 2</a>, with 11 champions at 10 percent of their time, was the backbone of support for the retailer. Champions handle most questions locally and escalate only the hard ones, which keeps the product security specialists available for design reviews and incidents.

**Example.** The reference retailer added three security questions to its quarterly engineering survey and tracked pipeline duration and false positive rates per rule. Over two years, agreement that security checks find real problems rose from 38 to 71 percent, and the median pull request check duration across checkout stayed under five minutes. Eleven static analysis rules with false positive rates above 20 percent were rewritten or removed.

> [!WARNING]
>
> ### Common Pitfall
>
> Blocking first, tuning later. A new scanner is made blocking on day one, before its rules are tuned. Teams are blocked by false positives and learn to suppress findings wholesale. Run new checks in warn mode, tune them against real repositories, and make them blocking only when precision is high.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to handle a noisy but important check.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Keep blocking | Risk is severe; fix is near | Strong control; friction and workarounds |
> | Warn only while tuning | Precision can be improved quickly | Lower friction; temporary gap |
> | Move to a later stage with triage | Check is slow or needs expertise | Engineers unblocked; findings arrive later |

<a id="sec-paved-roads"></a>

## 23.3 Paved Roads and the Platform Team

Practices spread when the secure way is also the easy way. Paved roads, sometimes called golden paths, are supported, pre-built ways of doing common tasks with security built in. A platform team builds and maintains them, and product teams choose them because they save time. <a href="#fig-23-3">Figure 23.3</a> shows paved road components maintained by the platform team.



<a id="fig-23-3"></a>

![Paved road components maintained by the platform team](../../assets/diagrams/rendered/ch23-paved-road.png)

*Figure 23.3: Paved road components maintained by the platform team*



<a id="sec_23_3_1"></a>

### 23.3.1 What a Paved Road Is

**Definition.** A paved road is a supported, opinionated path for a common engineering task, such as creating a service, building it, deploying it or provisioning infrastructure, that includes the organization’s security controls by default.

**Purpose.** Paved roads make secure practice the default and reduce the number of decisions each team must make.

**What it includes.** Service templates; the trusted reusable build template; workload charts with secure defaults; infrastructure modules; preferred libraries; documentation; and support from the platform team.

**Why it is needed.** Asking every team to implement every control on its own leads to inconsistent implementations, duplicated effort and gaps.

[Section 6.4.2 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch06-enterprise-principles-policies-and-standards.md#sec_6_4_2) describes paved roads at enterprise level. In delivery, the paved road is concrete: a new service created from the template already has branch protection, required checks, the build template with provenance, the workload chart with restricted defaults, network policies and dashboards. A team that follows the road gets the controls of Parts II to IV without having to know them in detail.

A paved road is not a single product but a set of compatible pieces that teams can adopt step by step. A team with an existing service may first move to the build template, then to the workload chart, then to the infrastructure modules. Each step brings some controls with it and reduces the work of the next. Documenting these steps as a migration guide, with the effort typically involved, helps teams plan adoption alongside feature work rather than as a separate project.

<a id="sec_23_3_2"></a>

### 23.3.2 The Platform Team as a Product Team

**Definition.** A platform team treats the internal developer platform, including its paved roads, as a product with internal customers.

**Purpose.** A product approach makes the platform useful enough that teams choose it.

**What it includes.** A product owner for the platform; user research with product teams; a roadmap; service levels; documentation and onboarding; feedback channels; and adoption metrics.

**Why it is needed.** Platforms built without regard to users become mandates that teams resist, or shelfware that teams ignore.

The retailer’s platform team of eight engineers served five stream-aligned teams in checkout. Its most important skill was not security engineering but understanding what product teams needed, so that the paved road solved their problems first and carried security with it.

<a id="sec_23_3_3"></a>

### 23.3.3 Adoption Without Mandates

**Definition.** Voluntary adoption is the spread of paved roads because teams find them better than the alternatives, rather than because they are required.

**Purpose.** Voluntary adoption produces lasting change and useful feedback.

**What it includes.** Making the paved road faster than the alternative; migration support; showcasing successes; keeping off-road options possible but with their full cost visible; and mandates only for a small set of non-negotiable controls.

**Why it is needed.** Mandated platforms that do not meet needs lead to workarounds and exceptions; voluntary adoption shows whether the platform is good enough.

Some controls must be mandatory, such as signature verification at admission for tier 1. These are enforced by policy, as in <a href="ch17-policy-as-code-and-guardrails.md#sec-policy-as-code">Chapter 17</a>, regardless of the path. Everything else is easier on the paved road: a team that builds its own pipeline must also satisfy every policy on its own. That asymmetry, rather than a mandate, is what drives most adoption.

Adoption can be measured directly and should be. The share of services created from the current template, the share of pipelines using the trusted build template and the share of workloads deployed with the current chart version show whether the road is attractive. Falling adoption, or teams pinning old versions, is an early warning that the road has become harder than the alternatives and needs attention from the platform team.

<a id="sec_23_3_4"></a>

### 23.3.4 Maintaining the Road

**Definition.** Paved road maintenance is the ongoing work of keeping templates, modules and charts current, secure and compatible.

**Purpose.** Maintenance keeps the road attractive and secure as technology changes.

**What it includes.** Versioned releases of templates and modules; automated updates in consuming repositories; deprecation policies; compatibility testing; and security fixes delivered through the same update mechanism.

**Why it is needed.** A paved road that falls behind becomes a source of vulnerabilities in every service that uses it.

The failure scenario in <a href="ch16-infrastructure-as-code-security.md#sec-iac-security">Chapter 16</a>, where a wildcard in the storage module’s replication role spread to every consumer, is the other side of the paved road: a mistake in a shared component spreads as widely as its benefits. Tests, reviews and policy checks for platform components must be at least as strong as for the services that consume them.

<a id="sec_23_3_5"></a>

### 23.3.5 Platform and Security Partnership

**Definition.** The platform and security partnership is the working relationship in which product security defines requirements and the platform team implements them in paved roads.

**Purpose.** The partnership puts security expertise into the platform without making security a bottleneck.

**What it includes.** Joint roadmaps; security requirements expressed as policies and tests; product security reviews of platform changes; shared metrics; and rotation of engineers between the teams.

**Why it is needed.** Security teams alone cannot build platforms at scale; platform teams alone may lack security depth.

The most effective pattern seen in this book is that product security writes the requirement as a policy with tests in the policy repository, and the platform team makes the paved road pass it by default. Both teams then share the measure of success: coverage of the control across services.

**Example.** The reference retailer’s paved road for checkout comprised the service template, the trusted reusable build template, the workload chart, infrastructure modules for five resource types and the list of 15 preferred packages from <a href="ch12-dependency-management.md#sec-dependency-management">Chapter 12</a>. Two years into the programme, all checkout services used the build template and workload chart, 78 percent of infrastructure was module-based, and creating a new service with all controls in place took about two hours instead of about a week.

> [!WARNING]
>
> ### Common Pitfall
>
> The mandated platform nobody wanted. A platform is built without talking to product teams and then made mandatory. Teams comply minimally and work around it wherever possible. Build the paved road with product teams as customers, make it faster than the alternative, and mandate only the non-negotiable controls through policy.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how secure practices spread across teams.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Mandates and audits | Strong central authority; few teams | Fast on paper; resistance and workarounds |
> | Paved roads, voluntary | Platform team in place; diverse teams | Durable adoption; slower start |
> | Paved roads plus policy for essentials | Most organizations | Adoption driven by convenience; essentials guaranteed |

<a id="sec-security-economics"></a>

## 23.4 Economics of Application Security

Secure delivery costs money: platform engineers, tools, testing, bounties and engineers’ time. Leaders reasonably ask what they get for it. This section describes how to make the case with the organization’s own data rather than with generic industry claims.

<a id="sec_23_4_1"></a>

### 23.4.1 Costs of the Programme

**Definition.** Programme costs are the direct and indirect expenses of secure delivery, including people, tools, external services and the time product engineers spend on security work.

**Purpose.** A complete view of costs allows honest comparison with benefits.

**What it includes.** Platform and product security staff; tool licences and infrastructure; penetration testing and bug bounty; training; and product engineers’ time on security fixes, reviews and migrations.

**Why it is needed.** Counting only tool licences understates costs; counting all engineering time on security as overhead overstates them, since much of it would be spent on fixing incidents otherwise.

The retailer’s plans in Chapters <a href="ch01-secure-software-delivery-foundations.md#sec-secure-delivery-foundations">1</a> and <a href="ch11-software-supply-chain-threats.md#sec-supply-chain-threats">11</a> estimated about 0.6 million euros and 0.8 million euros for successive 12-month periods for checkout, mostly platform engineering time. External testing and the bug bounty, described in <a href="ch09-penetration-testing-bug-bounty-and-disclosure.md#sec-pentest-bounty-disclosure">Chapter 9</a>, added about 210,000 and 85,000 euros a year respectively. Making these figures explicit allows the programme to be managed like any other investment.

<a id="sec_23_4_2"></a>

### 23.4.2 Benefits and Avoided Losses

**Definition.** Programme benefits are reductions in expected losses from incidents, in remediation effort, in compliance effort and in delivery delays attributable to security work.

**Purpose.** Quantified benefits make the case for continued investment.

**What it includes.** Reduced exposure time to vulnerabilities; fewer escapes and incidents; effort saved in audits and remediation, such as the response to a critical library flaw; faster delivery of regulated changes; and avoided regulatory penalties.

**Why it is needed.** Without a view of benefits, security spending is judged only as cost and is cut when budgets tighten.

The organization’s own data is more persuasive than generic statistics. Comparing the 9 days and an estimated 60 person-days of the Log4Shell response with the 6 days and 12 person-days for the JSON library flaw in <a href="ch20-vulnerability-management-for-software.md#sec-vulnerability-management">Chapter 20</a>, or the 30 and 8 person-days of <span data-source="pci-dss-4-0-1">PCI DSS</span> preparation in <a href="ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">Chapter 22</a>, shows concrete savings that leaders recognize.

Benefits also include speed that would not otherwise be possible. The payment change in <a href="ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-runtime-feedback">Chapter 19</a> reached customers in five weeks instead of about three months, because evidence was produced by the pipeline rather than by a change board. Faster delivery of regulated changes has business value that leaders understand immediately, and it reframes security investment as an enabler of delivery rather than a tax on it.

<a id="sec_23_4_3"></a>

### 23.4.3 Risk Quantification

**Definition.** Risk quantification estimates the likelihood and financial impact of security events, often as ranges, to support decisions.

**Purpose.** Quantification lets security investments be compared with each other and with other uses of money.

**What it includes.** Scenarios such as compromise of the build system or a card-skimming attack; likelihood estimates informed by industry data and internal history; impact ranges including fines, fraud, recovery and lost sales; and the effect of controls on likelihood and impact.

**Why it is needed.** Qualitative ratings such as high, medium and low are hard to compare with financial investments.

Quantification does not need false precision. Ranges and calibrated estimates are enough to show, for example, that a control reducing the likelihood of a payment page skimming attack is worth more than one reducing a low-impact risk. The [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch04-security-risk-engineering.md#sec-quantifying-cyber-risk) covers risk quantification methods in more depth.

<a id="sec_23_4_4"></a>

### 23.4.4 Choosing Where to Invest

**Definition.** Investment prioritization selects the security improvements with the greatest risk reduction per unit of cost.

**Purpose.** Prioritization makes the best use of limited budgets.

**What it includes.** Candidate improvements with estimated cost, risk reduction and effect on delivery; sequencing by dependencies, such as SBOMs before VEX; quick wins that build credibility; and periodic re-evaluation.

**Why it is needed.** Security programmes face more good ideas than they can fund; choosing poorly wastes money and credibility.

Investments that improve both delivery and security, such as faster pipelines with better checks, ephemeral runners or automated rebuilds, deserve priority because they have two sets of beneficiaries. They are also the easiest to fund, since engineering leaders see direct value.

Sequencing matters because many controls depend on others. VEX statements need SBOMs; admission verification needs signing; signing needs a trusted build path; population testing needs an evidence store. A roadmap that ignores these dependencies buys tools that cannot yet be used effectively. Drawing the dependencies explicitly, as the retailer did in its first plan, shows which foundations to fund first and which visible features must wait.

<a id="sec_23_4_5"></a>

### 23.4.5 Communicating Value

**Definition.** Value communication is the presentation of programme results to leadership, engineers and other stakeholders in terms they care about.

**Purpose.** Good communication sustains support for the programme.

**What it includes.** Stories from real events, such as incidents prevented or contained; trends in the scorecard; cost and effort savings; regulatory readiness; and the effect on delivery.

**Why it is needed.** Programmes that cannot explain their value lose budget and attention.

The worked examples in this book are themselves a communication tool: each tells a story with context, a decision, costs, measures and a failure. Telling leadership the failure as well as the success builds credibility, because it shows that the programme learns and is honest about its limits.

**Example.** The reference retailer’s annual programme review presented costs, the scorecard and six short stories drawn from real events, including the JSON library response, the CRA tabletop and the <span data-source="pci-dss-4-0-1">PCI DSS</span> assessment. It compared effort and exposure before and after for each. Leadership approved continued funding at a slightly lower level for the third year, reflecting the shift from building controls to maintaining them.

> [!WARNING]
>
> ### Common Pitfall
>
> Fear as the business case. The programme is justified with headlines about breaches at other companies and generic cost figures. Leadership becomes sceptical when nothing happens. Use the organization’s own data on exposure, effort and incidents, and show trends.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to justify security investment.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Compliance requirement | Regulation demands the control | Clear; may fund minimum only |
> | Qualitative risk ratings | Little data available | Quick; hard to compare with other investments |
> | Own data plus quantified scenarios | Stores and metrics in place | Persuasive and comparable; requires analysis effort |

<a id="sec-roadmap-emerging"></a>

## 23.5 Roadmap and Emerging Practices

Secure delivery is not a project with an end date. Threats evolve, regulations arrive, tools and practices change. This section describes how to keep the roadmap current and which developments are likely to shape the next years. <a href="#fig-23-4">Figure 23.4</a> shows the yearly roadmap review cycle.



<a id="fig-23-4"></a>

![Yearly roadmap review cycle](../../assets/diagrams/rendered/ch23-roadmap.png)

*Figure 23.4: Yearly roadmap review cycle*



<a id="sec_23_5_1"></a>

### 23.5.1 Maturity Models as a Guide

**Definition.** Maturity models such as <span data-source="owasp-samm-2">OWASP SAMM</span> and <span data-source="bsimm16">BSIMM</span> describe software security practices and levels of maturity, allowing an organization to assess itself and plan improvements.

**Purpose.** Maturity models give structure to the roadmap and allow comparison over time.

**What it includes.** OWASP SAMM’s business functions and practices with maturity levels and measures; BSIMM’s observed activities across many organizations; periodic self-assessment; and target profiles.

**Why it is needed.** Without a model, roadmaps follow the latest incident or vendor pitch rather than a coherent plan.

The two models serve different purposes. SAMM is prescriptive, suggesting what to do next; BSIMM is descriptive, showing what other organizations do. Using SAMM for targets and BSIMM as a reality check works well. The retailer’s SAMM score rose from 1.1 to 1.8 in the first year, as reported in <a href="ch02-secure-development-programmes-and-maturity.md#sec-secure-development-programmes">Chapter 2</a>; the second-year assessment set targets per practice rather than chasing an overall number.

Maturity assessments are most useful when they involve the teams being assessed. A short workshop per practice, with product engineers, champions and platform engineers, produces a more accurate picture than a questionnaire filled in by the security team, and it creates shared ownership of the targets. The retailer ran its second-year SAMM assessment this way, which also surfaced practical blockers, such as missing test environments for the order service, that no questionnaire would have revealed.

<a id="sec_23_5_2"></a>

### 23.5.2 Regulatory Horizon

**Definition.** The regulatory horizon is the set of upcoming laws, standards and procurement rules that will affect secure delivery.

**Purpose.** Tracking the horizon allows preparation before obligations apply.

**What it includes.** The <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>’s main obligations from December 2027 and harmonized standards; sector regulations such as those for financial services; updates to <span data-source="pci-dss-4-0-1">PCI DSS</span> and other standards; public procurement attestation requirements; and AI regulation affecting AI-assisted development and AI products.

**Why it is needed.** Regulations often require capabilities, such as SBOMs or vulnerability reporting, that take a year or more to build.

Building capabilities ahead of regulation has a double benefit: the organization is ready when obligations apply, and it can shape its implementation around its own delivery system rather than rushing to buy tools. Most of the practices in this book anticipate requirements that regulators are now formalizing.

<a id="sec_23_5_3"></a>

### 23.5.3 AI in Delivery

**Definition.** AI in delivery covers the use of AI assistants and agents to write, review and fix code, and the security of AI components in products.

**Purpose.** Planning for AI keeps the delivery system secure as AI use grows.

**What it includes.** Governance of approved assistants and agents, as described in <a href="ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development">Chapter 10</a>; AI-assisted review and triage; automated remediation agents; model and dataset supply chain security; and measurement of AI-related defects.

**Why it is needed.** AI is changing how code is produced faster than most security practices are adapting.

The retailer’s background agent, described in <a href="ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development">Chapter 10</a>, produced hundreds of pull requests a quarter, most of them routine updates and fixes. The same capability can accelerate vulnerability remediation significantly, but only if the agents run with their own identities, in sandboxes, under the same reviews and policies as human changes. AI does not remove the need for the controls in this book; it increases the volume of changes they must handle.

<a id="sec_23_5_4"></a>

### 23.5.4 Emerging Practices

**Definition.** Emerging practices are approaches in secure delivery that are gaining adoption but not yet standard, such as memory-safe language migration, reproducible builds at scale and artefact-level transparency.

**Purpose.** Watching emerging practices helps the organization adopt them at the right time.

**What it includes.** Memory-safe languages for new components; reproducible builds and independent rebuilds; transparency logs for releases; higher <span data-source="slsa-spec">SLSA</span> levels and source track requirements; policy-driven supply chain verification by customers; and automated remediation.

**Why it is needed.** Some emerging practices will become baseline expectations within a few years; adopting them early for the highest-risk components spreads the effort.

Not every emerging practice fits every organization. The retailer chose Rust for new firmware components because memory safety bugs dominate firmware vulnerabilities, but did not rewrite its JVM services. Selecting practices by threat model and component risk, rather than by fashion, keeps the roadmap focused.

The source track of SLSA, which addresses the integrity of source code and its history, is one example of a practice that is maturing quickly. Another is verification by customers: as more buyers apply their own admission policies to suppliers’ artefacts, signed provenance and SBOMs become a condition of sale rather than an internal control. Organizations that already produce these artefacts for internal use, as the retailer does, are well placed to offer them to customers when asked.

<a id="sec_23_5_5"></a>

### 23.5.5 Reviewing the Roadmap

**Definition.** Roadmap review is the periodic reassessment of the secure delivery roadmap against outcomes, threats, regulations and organizational change.

**Purpose.** Regular review keeps the roadmap relevant and the programme accountable.

**What it includes.** A yearly review of scorecard trends, incidents and failure scenarios; updates from threat intelligence and the regulatory horizon; maturity reassessment; changes in the organization, such as acquisitions; and a revised roadmap with budget.

**Why it is needed.** A roadmap set once and never revisited drifts away from real risks.

Acquisitions deserve special attention. Several failure scenarios in this book involved systems from the acquired chain that fell outside controls. Each acquisition should trigger an assessment of its delivery systems against the baseline and a plan to bring them onto the paved road.

**Example.** The reference retailer’s second-year roadmap review used the <span data-source="owasp-samm-2">SAMM</span> reassessment, the scorecard, the failure scenarios of the year and the regulatory horizon. It set three priorities for year three: bringing the systems of the acquired chain onto the paved road, preparing CRA technical documentation for December 2027, and extending AI-assisted remediation to Track findings under the same review and policy controls as human changes.

> [!WARNING]
>
> ### Common Pitfall
>
> The maturity score as the goal. The programme sets a target to reach a certain average maturity level and adds activities to tick boxes, regardless of risk. Use maturity models to structure the roadmap, but choose targets per practice by risk and measure outcomes, not scores.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose when to adopt an emerging practice.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Early, broadly | Practice addresses a top risk; strong platform | Leadership position; cost of immature tools |
> | Early, for highest-risk components | Practice is promising but costly | Focused benefit; limited spread |
> | When it becomes standard | Practice addresses lower risks | Mature tools; late for regulatory demands |

<a id="sec-programme-worked-example"></a>

## 23.6 Worked Example — Two Years of the Programme in Numbers

**Context and constraints.** Two years after the baseline assessment described in <a href="ch01-secure-software-delivery-foundations.md#sec-secure-delivery-foundations">Chapter 1</a>, the reference retailer’s leadership asked for a review of the secure delivery programme for checkout and its products. The baseline had found 14 long-lived cloud credentials in pipelines, three shared stateful self-hosted runners, workflow files editable by all, branch protection on 27 of 40 repositories, no SBOMs or provenance, a dependency policy only on a wiki and a median of 31 days to fix critical dependency vulnerabilities. The review had to show results, costs and remaining gaps, and propose the third year.

**Alternatives considered.** Three ways of presenting the review were considered.

<a id="tbl-23-3"></a>



Table 23.3: Options considered for presenting the two-year review

| Option | Approach | Main drawback |
|:---|:---|:---|
| Activity report | List of tools deployed and practices introduced | Shows effort, not results |
| Maturity score | <span data-source="owasp-samm-2">SAMM</span> before and after | Abstract; little link to business outcomes |
| Scorecard with stories | Baseline and current values for delivery, security, coverage and experience, plus real events | Requires reliable data for every measure |



**Outcome.** The programme team chose the scorecard with stories. Every baseline weakness from <a href="ch01-secure-software-delivery-foundations.md#sec-secure-delivery-foundations">Chapter 1</a> had a current value: long-lived pipeline credentials from 14 to none, with the last three retired with the legacy registry; shared runners replaced by ephemeral and hosted runners; branch protection and workflow file ownership on all 40 repositories; SBOMs for all checkout production images; provenance at <span data-source="slsa-spec">SLSA</span> Build Level 3 for order, payments and checkout; and a three-page open source policy with an internal registry. Median time to fix critical dependency vulnerabilities fell from 31 to 9 days. Delivery held at about 120 deployments a week, while lead time from merge to production fell from three days to under four hours. <a href="#fig-23-5">Figure 23.5</a> shows two years from baseline to current state.



<a id="fig-23-5"></a>

![Two years from baseline to current state](../../assets/diagrams/rendered/ch23-two-years.png)

*Figure 23.5: Two years from baseline to current state*



**Costs and measures.** Over the two years, the programme cost about 1.4 million euros for checkout: the 0.6 million of the first 12-month plan (<a href="ch01-secure-software-delivery-foundations.md#sec-foundations-worked-example">Section 1.6</a>), about 0.4 million for a second year of platform and product security time, and about 0.4 million for external testing and the bug bounty, which that plan did not contain. The second year stayed below the 0.8 million that the supply chain plan of <a href="ch11-software-supply-chain-threats.md#sec-supply-chain-threats">Chapter 11</a> had estimated for it. Measured savings included the response to a critical library flaw in 12 person-days instead of an estimated 60, <span data-source="pci-dss-4-0-1">PCI DSS</span> preparation in 8 person-days instead of 30, and audit evidence produced continuously. Vulnerability escapes to production fell from 23 to 13 a year, 37 malicious package versions were blocked in the first year of the internal registry, and the share of engineers who agreed that security checks find real problems rose from 38 to 71 percent.

**Failure scenario.** Preparing the review exposed a gap that the scorecard had hidden. All coverage measures were computed over the 40 checkout repositories in the service catalogue, but the acquired chain’s remaining systems had never been added: about 15 repositories with their own pipelines, for its supplier portal and the integrations of two SaaS tools. Their coverage was close to the original baseline. The review reported this openly, added the acquired systems to the scorecard with their own baseline, and made bringing them onto the paved road the first priority for the third year.

> [!NOTE]
>
> ### Review Checklist — Measuring and Scaling Secure Delivery
>
> - □ Security outcome, coverage, delivery and experience measures are reported together.
> - □ Each headline metric has a counter-metric to detect distortion.
> - □ Coverage is measured against a reconciled inventory, including acquired systems.
> - □ Developer experience with security tools is measured regularly with surveys and system data.
> - □ Blocking checks are fast, clear and precise; noisy rules are treated as tooling defects.
> - □ Paved roads include security controls by default and are maintained as products.
> - □ Only essential controls are mandated through policy; the rest spread through convenience.
> - □ Programme costs and benefits are quantified with the organization’s own data.
> - □ The roadmap is reviewed yearly against outcomes, threats, regulation and organizational change.
> - □ Reviews report failures and gaps as openly as successes.

<a id="sec_23_7"></a>

## 23.7 Chapter Review

<a id="sec_23_7_1"></a>

### 23.7.1 Key Takeaways

- Security programmes often measure activity and delivery teams measure flow; a balanced scorecard looks at both.
- If security tools are slow, noisy or confusing, engineers find ways around them and controls exist only on paper.
- Practices spread when the secure way is also the easy way, through paved roads supported by the platform team.
- Leaders reasonably ask what secure delivery buys, and own data with quantified scenarios is more persuasive and comparable, at the cost of analysis effort.
- Secure delivery is not a project with an end date; the roadmap adopts emerging practices at a deliberate pace.

<a id="sec_23_7_2"></a>

### 23.7.2 Review Questions

1.  What should a secure delivery scorecard cover, and why balance delivery, security and experience (<a href="#sec-metrics-together">Section 23.1</a>)?
2.  How should a noisy but important check be handled (<a href="#sec-developer-experience">Section 23.2</a>)?
3.  How do paved roads, mandates and policy for essentials combine to spread secure practices (<a href="#sec-paved-roads">Section 23.3</a>)?
4.  How can security investment be justified (<a href="#sec-security-economics">Section 23.4</a>)?
5.  In two years of the programme, which gap did the scorecard hide, and how was it reported and fixed (<a href="#sec-programme-worked-example">Section 23.6</a>)?

<a id="sec_23_8"></a>

## 23.8 Further Reading

<!-- library:further-reading ch23 -->

- Forsgren, N., Humble, J. and Kim, G. *Accelerate: The Science of Lean Software and DevOps*. IT Revolution, 2018.
- DORA. *Accelerate State of DevOps Report*. Google Cloud, 2024.
- Forsgren, N., Storey, M.-A., Maddila, C., Zimmermann, T., Houck, B. and Butler, J. “The SPACE of Developer Productivity”. *ACM Queue*, 19(1), 2021.
- Black Duck. *Building Security In Maturity Model (BSIMM16)*. February 2026.
- OWASP Foundation. *Software Assurance Maturity Model (SAMM) version 2*. OWASP, 2020 and later updates.
- Fournier, C. and Nowland, I. *Platform Engineering: A Guide for Technical, Product, and People Leaders*. O’Reilly Media, 2024.
- Forsgren, N. and Noda, A. *Frictionless: 7 Steps to Remove Barriers, Unlock Value, and Outpace Your Competition in the AI Era*. Shift Key Press, 2025.

<!-- /library -->

---

← [22. Compliance and Assurance for Delivery](ch22-compliance-and-assurance-for-delivery.md) · [Contents](../../README.md) · [Conclusions](../back-matter/conclusions.md) →
