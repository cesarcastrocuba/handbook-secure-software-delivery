← [6. Secure Code Review](ch06-secure-code-review.md) · [Contents](../../README.md) · [8. Dynamic, Interactive and API Testing](ch08-dynamic-interactive-and-api-testing.md) →

<a id="sec-static-composition-analysis"></a>

# 7. Static and Composition Analysis

Automated analysis of source code and its dependencies is the most widely deployed security testing in software delivery. Static application security testing looks for weaknesses in the code a team writes; software composition analysis looks for known vulnerabilities and licence problems in the code a team reuses; secrets detection looks for credentials that should never have been committed. All three run early, cheaply and on every change, which is why they appear in almost every secure development framework, including practices PW.7 and PW.8 of the NIST <span data-source="nist-2022-secure-software-development">Secure Software Development Framework</span>. All three also produce more findings than teams can handle, many of them irrelevant, which is why so many organizations own expensive tools whose results nobody reads. This chapter is about getting value from these tools: understanding what they can and cannot find, prioritizing composition findings by whether they matter, preventing and responding to leaked secrets, triaging against baselines, and gating delivery without stopping it. It complements the code-level view of input handling in [Section 18.3 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch18-secure-software-design.md#sec-input-handling).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Scanners run, but their dashboards show thousands of open findings that nobody triages.
> - Teams receive dependency alerts for vulnerabilities in code they never call.
> - Credentials have been found in repositories, build logs or container images.
> - Each team configures its own tools, so results cannot be compared across the estate.
> - Security gates either block delivery for weeks or are switched off.

> [!TIP]
>
> ### Key Takeaway
>
> Run few tools well: tune static rules to the organization’s real vulnerability classes, prioritize dependency findings by reachability and exploitation, block secrets before they are committed and rotate those that escape, baseline existing findings so teams own only what they introduce, and gate on a short list of high-confidence conditions.

<a id="sec-static-analysis-engines"></a>

## 7.1 Static Analysis Engines and Rules

Static analysis examines code without running it. Modern tools range from simple pattern matchers to engines that build a model of the whole program and track data from sources to sinks. This section explains how these engines work, what they find well and badly, and how to manage the rules that decide what they report. <a href="#fig-7-1">Figure 7.1</a> shows static analysis placed across the developer workflow.



<a id="fig-7-1"></a>

![Static analysis placed across the developer workflow](../../assets/diagrams/rendered/ch07-sast-placement.png)

*Figure 7.1: Static analysis placed across the developer workflow*



<a id="sec_7_1_1"></a>

### 7.1.1 How Static Analysers Work

**Definition.** A static application security testing (SAST) tool parses source code or compiled artefacts, builds an internal representation such as an abstract syntax tree, a control-flow graph or a data-flow graph, and applies rules to find patterns associated with weaknesses.

**Purpose.** Static analysis finds weaknesses early, before code runs, and covers every path in the code rather than only those exercised by tests.

**What it includes.** Pattern-based rules that match syntax, such as a call to a banned function; data-flow or taint rules that follow untrusted input from a source, such as a request parameter, to a dangerous sink, such as a query or a template; semantic rules that use type information; and configuration rules for frameworks.

**Why it is needed.** Many vulnerability classes, such as injection, path traversal and unsafe deserialization, follow recognizable patterns that a tool can find consistently in every change.

The depth of analysis is a trade-off. Pattern matchers are fast enough to run on every keystroke and easy for teams to extend with their own rules, but they miss flows that cross functions or files. Whole-program taint engines find those flows but take longer, need build information and produce findings that are harder to understand. Many organizations combine both: a fast pattern tool in the pull request for the organization’s own rules and a deeper engine on the main branch or nightly for complex flows. Product names are labelled examples only; the principles apply to any tool.

<a id="sec_7_1_2"></a>

### 7.1.2 What Static Analysis Finds and Misses

**Definition.** The detection profile of a static analyser is the set of weakness classes it reliably finds, those it finds with many false positives, and those it cannot find at all.

**Purpose.** Knowing the profile lets the organization rely on static analysis where it is strong and use other controls where it is weak.

**What it includes.** Strong detection for injection with clear sources and sinks, use of banned or weak cryptographic functions, hard-coded values, and insecure framework configuration; weaker detection for flows through reflection, dependency injection and frameworks the tool does not model; and almost no detection of missing authorization, business logic flaws and design weaknesses.

**Why it is needed.** Organizations that treat a clean static analysis report as evidence of secure code overlook the classes, such as broken access control, that dominate real findings.

The classification of findings described in [Chapter 5](ch05-secure-coding-practices.qmd) is the best guide to what static analysis should cover. If injection and cross-site scripting are significant classes in the organization’s history, static rules for them are worth tuning carefully. If broken access control is the largest class, static analysis will contribute little, and the investment should go to authorization libraries, review questions and negative tests. Static analysis is one layer of a portfolio, not the portfolio.

<a id="sec_7_1_3"></a>

### 7.1.3 Rule Sets and Custom Rules

**Definition.** A rule set is the collection of rules enabled in a static analysis tool for a codebase, including vendor rules, community rules and rules written by the organization.

**Purpose.** The rule set determines what the tool reports; managing it is the main way to make results relevant.

**What it includes.** A curated default rule set per language, smaller than the vendor’s full set; custom rules that encode the organization’s coding standard, such as banned functions and required libraries; rules generated from past incidents and escapes; and a version-controlled rule repository with owners and tests for each rule.

**Why it is needed.** Vendor defaults are designed to find as much as possible across all customers, which produces many findings irrelevant to a given codebase. Custom rules find what matters locally.

Custom rules are often the most valuable rules an organization has. A rule that flags direct use of the database driver’s raw query interface, or any HTTP client other than the safe URL fetcher, enforces a structural decision across every repository. Such rules are short to write in modern pattern-based tools and easy to explain to developers because they come with a clear alternative. They should be tested like code, with examples that must and must not match, so that changes to them do not silently break detection.

<a id="sec_7_1_4"></a>

### 7.1.4 Running Analysis in the Developer Workflow

**Definition.** Workflow integration is the placement of static analysis in the editor, pre-commit hooks, pull requests and main-branch builds.

**Purpose.** Integration puts findings in front of the developer at the moment they are cheapest to fix.

**What it includes.** Editor plugins that run fast rules as developers type; pre-commit hooks for a small set of high-confidence rules; pull request analysis that reports on changed code; full scans of the main branch for deeper analysis and for the baseline; and a standard results format, such as <span data-source="sarif-2-1-0">SARIF</span>, that lets different tools report into the same interfaces.

<a id="tbl-7-1"></a>



Table 7.1: Market examples of analysis tools by kind (December 2026)

| Kind | Open source | Commercial or hosted |
|:---|:---|:---|
| Static analysis (SAST) | <span data-product="codeql">CodeQL</span> (free for public code), <span data-product="semgrep-ce">Semgrep Community Edition</span>, <span data-product="sonarqube-community-build">SonarQube Community Build</span> | <span data-product="checkmarx-one">Checkmarx One</span>, <span data-product="github-advanced-security">GitHub Advanced Security</span>, <span data-product="snyk-code">Snyk Code</span>, <span data-product="veracode">Veracode</span> |
| Composition analysis (SCA) and updates | <span data-product="dependabot">Dependabot</span>, <span data-product="osv-scanner">OSV-Scanner</span>, <span data-product="owasp-dependency-check">OWASP Dependency-Check</span>, <span data-product="renovate">Renovate</span> | <span data-product="black-duck">Black Duck</span>, <span data-product="mend">Mend</span>, <span data-product="snyk-open-source">Snyk Open Source</span>, <span data-product="sonatype-lifecycle">Sonatype Lifecycle</span> |
| Secrets detection | <span data-product="gitleaks">Gitleaks</span>, <span data-product="trufflehog">TruffleHog</span> | <span data-product="gitguardian">GitGuardian</span>, <span data-product="github-secret-scanning">GitHub secret scanning</span> |
| Images and SBOM generation | <span data-product="cdxgen">cdxgen</span>, <span data-product="grype">Grype</span>, <span data-product="syft">Syft</span>, <span data-product="trivy">Trivy</span> | Scanners of the container registries and cloud platforms |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

Static analysers differ in the languages they understand, how easily custom rules are written and how many false positives they produce on the organization’s code; a trial on real repositories answers this better than a feature list. Composition analysis tools differ in their data sources (<a href="#sec_7_2_2">Section 7.2.2</a>) and in reachability analysis (<a href="#sec_7_2_3">Section 7.2.3</a>). Update bots such as Dependabot and Renovate open pull requests for new versions, which turns findings into fixes. Secrets scanners differ in their detectors and in whether they check validity with the issuer. Many platforms now bundle several kinds, which simplifies integration; SARIF output keeps results portable between them.

**Why it is needed.** A finding seen in the editor costs seconds to fix; the same finding seen in a quarterly report costs a context switch, a ticket and often a negotiation.

The standard format matters more than it seems. When every tool emits SARIF, the platform team can build one integration for pull request comments, one for the findings store and one for dashboards, and can replace a tool without rebuilding everything. It also allows deduplication: two tools that report the same weakness on the same line can be merged into one finding instead of two.

<a id="sec_7_1_5"></a>

### 7.1.5 Measuring Analyser Quality

**Definition.** Analyser quality is the combination of true-positive rate, false-positive rate, coverage of relevant classes and speed for a given codebase.

**Purpose.** Measuring quality guides tool selection, rule tuning and the decision about which rules can block a merge.

**What it includes.** Fix and dismissal rates per rule from developer feedback; a set of known vulnerable code samples, such as past escapes, used as a benchmark; analysis time in pull requests; and periodic comparison with findings from penetration tests and bug bounty.

**Why it is needed.** Tool selection based on vendor claims or generic benchmarks rarely predicts results on the organization’s own code.

The best benchmark is the organization’s own history. Taking 20 to 30 real vulnerabilities from past penetration tests and incidents, together with the code that contained them, and checking which tools and rules find them, gives a far more useful comparison than a generic test suite. The same benchmark can be rerun when rules change, to make sure that tuning for fewer false positives did not remove a rule that found something real.

**Example.** The reference retailer’s checkout repositories had used a commercial whole-program analyser with its full default rule set for three years. Developers dismissed about 70% of its findings. The platform team reduced the default set to the rules that matched the retailer’s top vulnerability classes, added a pattern-based tool for 24 custom rules, and benchmarked both against 26 vulnerabilities from past penetration tests. The combination found 15 of the 26, against 11 for the old configuration, while the dismissal rate fell to about 25%.

> [!WARNING]
>
> ### Common Pitfall
>
> All rules on. A static analyser is deployed with every vendor rule enabled, producing thousands of findings, most of them irrelevant. Developers learn to ignore the tool, including its real findings. Start with a curated rule set matched to the organization’s vulnerability classes, add custom rules, and tune using developer feedback and a benchmark of real vulnerabilities.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the static analysis approach.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Pattern-based tool with custom rules | Clear coding standard; fast feedback wanted | Fast and explainable; misses complex flows |
> | Whole-program taint engine | Complex code; injection classes significant | Deeper findings; slower and harder to explain |
> | Both, in different places | Many teams; mature platform | Best coverage; two tools to run and tune |

<a id="sec-composition-analysis"></a>

## 7.2 Software Composition Analysis and Reachability

Most of the code in a modern application comes from open source dependencies. Software composition analysis (SCA) identifies these components and matches them against databases of known vulnerabilities and licences. The challenge is not finding vulnerabilities but deciding which of the many reported ones matter. This section covers how composition analysis works and how reachability, exploitation data and context reduce the noise. The broader management of dependencies, including selection and updates, is the subject of <a href="ch12-dependency-management.md#sec-dependency-management">Chapter 12</a>. <a href="#fig-7-2">Figure 7.2</a> illustrates prioritizing dependency findings by reachability, exploitation and exposure.



<a id="fig-7-2"></a>

![Prioritizing dependency findings by reachability, exploitation and exposure](../../assets/diagrams/rendered/ch07-sca-funnel.png)

*Figure 7.2: Prioritizing dependency findings by reachability, exploitation and exposure*



<a id="sec_7_2_1"></a>

### 7.2.1 Identifying Components

**Definition.** Component identification is the process of determining which third-party packages, at which versions, are included in an application, directly or transitively.

**Purpose.** Accurate identification is the basis for every later step: vulnerability matching, licence checks, software bills of materials and incident response.

**What it includes.** Parsing of manifest and lock files for each ecosystem; analysis of built artefacts such as container images and archives to find components that manifests do not show; package identifiers in a standard form such as package URLs; and recording of direct and transitive relationships.

**Why it is needed.** A team that does not know which components it ships cannot tell whether a newly announced vulnerability affects it, which in a widely publicized incident becomes an urgent problem.

Lock files are the most reliable source because they record exact versions, which is one reason the dependency policy should require them. Analysing the final artefact catches components added outside the package manager, such as libraries copied into the repository, tools installed in a container image, or native libraries bundled in a package. The same inventory is the input to the software bill of materials described in <a href="ch14-sbom-vex-and-transparency.md#sec-sbom-vex-transparency">Chapter 14</a>.

<a id="sec_7_2_2"></a>

### 7.2.2 Vulnerability Matching and Its Limits

**Definition.** Vulnerability matching compares identified components and versions with vulnerability databases to find components with known weaknesses.

**Purpose.** Matching tells teams which components need an update or a mitigation.

**What it includes.** Public sources such as the CVE programme, the National Vulnerability Database, the OSV database and ecosystem advisories; commercial databases with additional analysis; version range data for each vulnerability; and severity ratings, usually based on the Common Vulnerability Scoring System.

The sources differ in who maintains them and what they add:

<a id="tbl-7-2"></a>



Table 7.2: Vulnerability data sources, their maintainers and what each adds

| Source | Maintained by | What it adds |
|:---|:---|:---|
| CVE records | CVE Program, with numbering authorities | The identifier and a first description |
| National Vulnerability Database (NVD) | NIST, United States | Scores and product names (CPE); enrichment has lagged since 2024 |
| European Vulnerability Database (EUVD) | ENISA, under NIS2, since May 2025 | European identifiers, links to national advisories, exploited vulnerabilities |
| OSV and ecosystem advisories | Open source, GitHub Advisory Database and package registries | Exact affected package versions per ecosystem |
| Known Exploited Vulnerabilities and <span data-source="first-epss">EPSS</span> | CISA; FIRST | Evidence and probability of exploitation (<a href="ch20-vulnerability-management-for-software.md#sec-vulnerability-management">Chapter 20</a>) |



No single source is complete or always current. NVD enrichment fell months behind from 2024, and in April 2025 the contract that funds the CVE Program came within a day of lapsing before it was extended. The episode showed how much of the ecosystem depends on one programme. OSV-style ecosystem data is the most precise for open-source packages, NVD and EUVD cover commercial products, and exploitation data decides priority. A composition analysis tool should draw on several sources and show which one produced each match, so that a gap in one source does not become a gap in the inventory.

**Why it is needed.** Known vulnerabilities in dependencies are one of the most common ways applications are attacked, because exploits are often public once a vulnerability is announced.

Matching has well-known limits. Version ranges in databases are sometimes wrong; a vulnerability may affect only one function of a large library; severity scores describe the worst case for the component, not the risk in a given application. Delays in public vulnerability enrichment during 2024 and 2025 also showed that a single database is a fragile dependency. Using several sources, such as ecosystem advisories together with OSV and the national database, makes matching more complete. The result is still a list of candidates, not a list of problems.

<a id="sec_7_2_3"></a>

### 7.2.3 Reachability Analysis

**Definition.** Reachability analysis determines whether the vulnerable code in a dependency can actually be called from the application, by analysing call graphs from the application’s code into its dependencies.

**Purpose.** Reachability separates vulnerabilities that could be exploited through the application from those in code that is never used.

**What it includes.** Function-level vulnerability data that names the affected functions; call-graph analysis of the application and its dependencies; classification of findings as reachable, not reachable or unknown; and, at run time, data on which packages and functions are loaded in production.

**Why it is needed.** Studies by tool vendors and researchers consistently report that most vulnerabilities in dependencies are in code that the application does not call. Treating all of them as urgent wastes effort and delays the ones that matter.

Reachability is a prioritization signal, not proof of safety. Call-graph analysis can miss calls made through reflection, configuration or dynamic loading, and function-level data is not available for every vulnerability. A sensible policy treats reachable findings as most urgent, unknown findings by their severity and exploitation data, and unreachable findings as candidates for normal updates rather than emergency work. Runtime data from production, showing which packages are actually loaded, adds a second, independent signal.

<a id="sec_7_2_4"></a>

### 7.2.4 Exploitation and Context

**Definition.** Exploitation data indicates whether a vulnerability is being exploited or is likely to be exploited, and context data describes the exposure of the affected application.

**Purpose.** Together with reachability, exploitation and context data rank findings by real risk instead of theoretical severity.

**What it includes.** Catalogues of known exploited vulnerabilities, such as the one published by CISA; probability scores such as the Exploit Prediction Scoring System (<span data-source="first-epss">EPSS</span>); the application’s tier and exposure, such as internet-facing or internal; the data it handles; and compensating controls such as a web application firewall rule.

Each signal answers a different question about a vulnerability, as the table summarizes.

<a id="tbl-7-3"></a>



Table 7.3: Signals for judging a vulnerability and the question each answers

| Signal | Question it answers | Example source |
|:---|:---|:---|
| Severity score | How bad could exploitation be? | <span data-source="cvss-4-0">CVSS</span> base score |
| Known exploitation | Is it being exploited now? | CISA Known Exploited Vulnerabilities catalogue |
| Exploitation probability | How likely is exploitation soon? | EPSS score |
| Reachability | Does our code call the vulnerable function? | Call-graph analysis |
| Exposure and data | What would an attacker reach? | Service tier, internet exposure, data handled |
| Compensating controls | Is exploitation already blocked? | Web application firewall rule |



**Why it is needed.** A critical-severity vulnerability in an internal batch job with no network input may matter less than a high-severity one being actively exploited in an internet-facing service.

Combining these signals into a simple priority scheme keeps decisions consistent. For example: known exploited and reachable in an internet-facing service means fix within days; reachable or high exploitation probability means fix within the normal sprint cadence; unreachable with low exploitation probability means update in the next routine dependency refresh. The vulnerability management process that sets and tracks these timeframes is described in <a href="ch20-vulnerability-management-for-software.md#sec-vulnerability-management">Chapter 20</a>; composition analysis supplies the signals.

<a id="sec_7_2_5"></a>

### 7.2.5 Licences and Other Component Risks

**Definition.** Component risk beyond vulnerabilities includes licence obligations, unmaintained projects, and signs of malicious or compromised packages.

**Purpose.** Composition analysis can flag these risks at the same moment as vulnerabilities, using the same inventory.

**What it includes.** Licence identification and a policy of allowed, conditional and forbidden licences; maintenance signals such as release frequency and maintainer count; project security practices, for example as measured by the OpenSSF Scorecard; and alerts on packages reported as malicious.

**Why it is needed.** A dependency with an incompatible licence or with no maintainer can become a legal or security problem that no vulnerability database shows.

Malicious packages are a different kind of risk from vulnerabilities: they are not mistakes but attacks, and they are often removed from registries within days. Composition analysis that relies only on vulnerability databases may never see them. Feeds of known malicious packages, together with controls on which packages can be installed, which are described in Chapters <a href="ch11-software-supply-chain-threats.md#sec-supply-chain-threats">11</a> and <a href="ch12-dependency-management.md#sec-dependency-management">12</a>, address this risk better than scanning after the fact.

Models and datasets are components too, and composition analysis is starting to cover them. Scanners can flag model files in serialization formats that run code when loaded, such as pickle-based formats, and some report known issues in widely used models. Because the retailer’s registry accepts only safetensors files with recorded checksums ([Chapter 10](ch10-securing-ai-assisted-development.qmd)), the scanner’s job in pipelines is to catch model files committed to repositories or fetched at build time from outside the registry. Licence terms matter as much for models as for libraries: several open-weight models carry use restrictions that their names do not reveal, and the licence review should read them before a model reaches a product.

**Example.** The reference retailer’s checkout repositories received about 2,300 open dependency alerts when composition analysis was first enabled across all 40 repositories. After adding function-level reachability, known exploitation and service tier to the prioritization, 96 findings were classed as reachable or known exploited in tier 1 and 2 services, and 11 needed action within days. The rest were grouped into routine update work. The median time to fix critical reachable findings fell from 31 days, the baseline measured in <a href="ch01-secure-software-delivery-foundations.md#sec-secure-delivery-foundations">Chapter 1</a>, to 9 days over two quarters.

> [!WARNING]
>
> ### Common Pitfall
>
> Severity-only prioritization. Every dependency alert rated critical by its <span data-source="cvss-4-0">CVSS</span> score becomes an urgent ticket, regardless of whether the code is reachable or the service exposed. Teams drown and the alerts that matter wait in the queue. Prioritize by reachability, exploitation and exposure, and handle the rest through routine updates.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to prioritize dependency findings.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Severity score only | Few findings; simple tooling | Simple; many urgent tickets that do not matter |
> | Severity plus exploitation and exposure | Exploitation data available | Better ranking; reachable and unreachable treated alike |
> | Reachability, exploitation and exposure | Function-level data; mature tooling | Focused effort; analysis gaps must be handled as unknown |

<a id="sec-secrets-detection"></a>

## 7.3 Secrets Detection

Credentials in code repositories, build logs and artefacts are among the most frequently exploited weaknesses in software delivery, because attackers scan public and leaked repositories for them continuously. This section covers how to prevent secrets from entering repositories, how to find those that already have, and how to respond when a secret leaks. <a href="#fig-7-3">Figure 7.3</a> shows how leaked secrets are stopped, found and responded to.



<a id="fig-7-3"></a>

![Stopping, finding and responding to leaked secrets](../../assets/diagrams/rendered/ch07-secret-lifecycle.png)

*Figure 7.3: Stopping, finding and responding to leaked secrets*



<a id="sec_7_3_1"></a>

### 7.3.1 Where Secrets Leak

**Definition.** A leaked secret is a credential, such as an API key, password, token, private key or connection string, that is stored or transmitted where unauthorized people can read it.

**Purpose.** Knowing where secrets leak tells the organization where to place detection.

**What it includes.** Source code and configuration files; the history of repositories, where a secret removed in a later commit remains readable; pull request comments and issue trackers; build logs that print environment variables; container images and other artefacts; developer workstations and chat messages.

**Why it is needed.** Many organizations scan only the current version of their source code and miss secrets in history, logs and images.

Repository history is the most underestimated location. Deleting a secret in a new commit does not remove it from earlier commits, forks or clones. Rewriting history is disruptive and does not reach copies already made. The only reliable response to a committed secret is to treat it as compromised and rotate it, which is why prevention before commit matters so much. Build logs and images are the next most common locations, and they are often readable by more people than the source code.

<a id="sec_7_3_2"></a>

### 7.3.2 Prevention Before Commit

**Definition.** Pre-commit prevention stops secrets from entering a repository by scanning changes on the developer’s machine or at push time, before they reach the shared history.

**Purpose.** Prevention avoids the cost of rotation and the risk of exposure altogether.

**What it includes.** Pre-commit hooks with a secrets scanner installed by default in developer environments; push protection in the source control platform that rejects pushes containing recognized credential formats; clear messages that explain how to remove the secret and use the secrets manager instead; and a bypass process for false positives that is logged.

**Why it is needed.** Detection after commit always leaves a window during which the secret is exposed and requires rotation; prevention leaves none.

Push protection at the platform is more reliable than hooks on developer machines, because it cannot be skipped by an unconfigured environment. It works best for credential formats with recognizable prefixes and checksums, which many cloud and software-as-a-service providers now issue precisely to make detection easier. Generic secrets, such as passwords in configuration files, are harder to detect reliably and need pattern and entropy rules with a higher false-positive rate.

<a id="sec_7_3_3"></a>

### 7.3.3 Detection Across History and Artefacts

**Definition.** Retrospective detection scans existing repositories, their full history, build logs and artefacts to find secrets already exposed.

**Purpose.** Retrospective detection finds the leaks that happened before prevention existed or that bypassed it.

**What it includes.** A one-time scan of all repositories including history; continuous scanning of new commits as a second line behind push protection; scanning of build logs and container images in the registry; validity checks that test whether a found credential still works; and partner programmes in which providers revoke their own tokens when found in public repositories.

**Why it is needed.** Every organization that runs its first full scan finds secrets. The question is whether the organization or an attacker finds them first.

Validity checking changes the response. A found credential that no longer works can be closed quickly; one that still works is an incident. Many scanners can verify credentials for common providers by making a harmless call, which turns a long list of candidates into a short list of urgent rotations. The first full scan should be planned as a project with an owner, because the results usually need coordination across many teams.

<a id="sec_7_3_4"></a>

### 7.3.4 Responding to a Leaked Secret

**Definition.** Secret leak response is the process for revoking, rotating and investigating a credential that has been exposed.

**Purpose.** Fast, rehearsed response limits the time an attacker can use a leaked credential.

**What it includes.** Immediate revocation or rotation of the credential; review of the credential’s access logs for misuse since the leak; identification of all systems that used it and their update; removal from the location where it leaked where possible; and a short record of cause and fix.

**Why it is needed.** Leaked credentials are used by automated attackers within minutes in public repositories; slow, ad hoc response turns a leak into a breach.

Response is much faster when credentials are managed centrally. A secret held in a secrets manager, with known consumers and automated rotation, can be replaced in minutes. A secret copied into several configuration files and a wiki page takes days to find and replace. The long-term remedy is to remove long-lived secrets from pipelines and applications altogether, using workload identity federation and short-lived tokens, as described in <a href="ch15-securing-the-ci-cd-system.md#sec-securing-cicd">Chapter 15</a> and in the identity architecture of the *Security Architecture Handbook*.

<a id="sec_7_3_5"></a>

### 7.3.5 Reducing the Number of Secrets

**Definition.** Secret reduction is the replacement of static, long-lived credentials with identities and short-lived tokens issued at run time.

**Purpose.** A credential that does not exist cannot leak; one that expires in an hour is worth little to an attacker.

**What it includes.** Workload identity federation between the CI/CD platform and cloud providers; managed identities for services; short-lived database credentials issued by a secrets manager; and an inventory of remaining long-lived secrets with owners and rotation dates.

**Why it is needed.** Detection and response treat the symptom; reduction removes the cause.

The inventory of remaining secrets is a useful measure of progress. The number of long-lived credentials in pipelines and the share of services using federated identity tell leadership more than the number of scanner findings. The failure scenario of [Chapter 1](ch01-secure-software-delivery-foundations.qmd) showed why the measure must count long-lived credentials wherever they are stored, not only those outside the secrets manager.

**Example.** The reference retailer’s first full secrets scan of the 40 checkout repositories, including history, found 212 candidate secrets. Validity checks reduced them to 19 credentials that still worked, including three cloud access keys and a payment provider test key with production rights; all 19 were rotated within 48 hours and their access logs reviewed, without evidence of misuse. The platform team then enabled push protection on all repositories and scanned build logs and the container registry weekly. In the following six months, push protection blocked 41 pushes containing secrets, and continuous scanning found two secrets that had bypassed it, both in build logs.

> [!WARNING]
>
> ### Common Pitfall
>
> Deleting instead of rotating. A developer removes a committed secret in a new commit and considers the matter closed. The secret remains in the history, in forks and in clones. Treat every committed secret as compromised: rotate it, check its use, and prevent recurrence with push protection and short-lived credentials.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where to stop secrets.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Scan after commit | Getting started; no platform support | Finds leaks; every finding needs rotation |
> | Push protection plus continuous scanning | Platform supports it; recognizable formats | Most leaks prevented; generic secrets still slip |
> | Remove long-lived secrets with federation | Cloud and CI/CD support identities | Fewest secrets to leak; migration effort |

<a id="sec-triage-baselines"></a>

## 7.4 Triage and Baselines

A scanner is only as useful as the decisions made about its findings. Triage decides which findings are real, how urgent they are and who owns them. Baselines separate existing findings from new ones so that teams can stop the inflow before they deal with the backlog. This section covers both.

<a id="sec_7_4_1"></a>

### 7.4.1 The Triage Decision

**Definition.** Triage is the assessment of each finding to decide whether it is a true positive, how severe it is in context, and what action follows: fix, mitigate, accept or dismiss as false positive.

**Purpose.** Triage turns raw tool output into a manageable list of work with owners and deadlines.

**What it includes.** A small set of outcomes with clear meanings; criteria for severity in context, such as exposure and data sensitivity; required evidence for dismissals and acceptances; owners for each outcome; and expiry dates for acceptances.

Each triage outcome has its own meaning, evidence and owner, as the table shows.

<a id="tbl-7-4"></a>



Table 7.4: Triage outcomes, their evidence and their owners

| Outcome | Meaning | Required evidence | Owner |
|:---|:---|:---|:---|
| Fix | The weakness is real and will be removed | Linked work item with a due date | Owning team |
| Mitigate | Another control reduces the risk until a fix | The control and how it was verified | Owning team |
| Accept | The risk is understood and tolerated for a time | Rationale, approver and expiry date | Risk owner |
| False positive | The finding is not a real weakness | Reason the code is safe | Reviewer who dismissed it |



**Why it is needed.** Untriaged findings accumulate until the dashboard is ignored; triage without criteria becomes inconsistent across teams.

Triage is best done by the team that owns the code, with help from champions and product security for difficult cases. Central triage of every finding by a security team does not scale and separates the decision from the knowledge of the code. What the central team should do is set criteria, review a sample of decisions, and handle findings that cross teams. The timeframes for each severity belong to the vulnerability management process of <a href="ch20-vulnerability-management-for-software.md#sec-vulnerability-management">Chapter 20</a>.

<a id="sec_7_4_2"></a>

### 7.4.2 Baselines

**Definition.** A baseline is a recorded set of existing findings in a codebase at a point in time, against which new findings are compared.

**Purpose.** Baselines let teams stop introducing new weaknesses immediately while the existing ones are handled through a separate plan.

**What it includes.** A snapshot of findings on the main branch when a tool or rule is introduced; fingerprints that recognize the same finding after code moves; pull request checks that report only findings not in the baseline; and a backlog plan for baseline findings with an owner and a target.

**Why it is needed.** Asking a team to fix hundreds of existing findings before it can merge anything stops delivery; ignoring them leaves real risk. Baselines separate the two problems.

The baseline must shrink, or it becomes a permanent excuse. A target such as removing baseline findings of high severity within two quarters, tracked per repository, keeps the backlog moving. Structural fixes, such as the injection removal in [Chapter 5](ch05-secure-coding-practices.qmd), often remove many baseline findings at once and are a better use of effort than fixing them one by one.

<a id="sec_7_4_3"></a>

### 7.4.3 False Positives and Suppressions

**Definition.** A false positive is a finding that does not represent a real weakness; a suppression is a recorded decision to stop reporting a specific finding.

**Purpose.** Suppressions remove noise while keeping a record of why a finding was judged harmless.

**What it includes.** Inline or central suppressions with a reason, the person who decided and, for acceptances, an expiry date; review of suppressions in code review; reports of suppressions per rule to find rules that need tuning; and periodic expiry of old suppressions.

**Why it is needed.** Without a structured suppression process, developers silence tools in ways that leave no trace, and real findings are suppressed along with false ones.

A high suppression rate for a rule is information. If most findings of a rule are suppressed as false positives, the rule needs tuning or removal; if a team suppresses far more than others, it may need help. Suppressions without reasons should fail the check, as described for the injection rule in [Chapter 5](ch05-secure-coding-practices.qmd), so that the record stays useful.

<a id="sec_7_4_4"></a>

### 7.4.4 A Single Findings Store

**Definition.** A findings store is a central system that collects results from all security tools, deduplicates them and tracks their status across repositories and services.

**Purpose.** A single store gives teams one place to see their findings and gives the organization one place to measure them.

**What it includes.** Ingestion of standard formats such as <span data-source="sarif-2-1-0">SARIF</span> and software bills of materials; deduplication across tools; mapping of findings to services and owners from the service catalogue; status, triage decisions and history; and an interface for teams and reports for leadership. An open source example is OWASP Dependency-Track for composition results.

**Why it is needed.** When each tool has its own dashboard, teams see fragments, duplicates are counted several times and leadership cannot get a consistent picture.

The findings store should not become another place developers must visit. Findings belong in the pull request and the team’s backlog; the store is the system of record behind them. Its main users are champions, product security and the people who produce measures. Integration with the service catalogue is what makes ownership work: a finding without an owner is a finding nobody fixes.

<a id="sec_7_4_5"></a>

### 7.4.5 Ownership and Routing

**Definition.** Routing is the assignment of each finding to the team responsible for fixing it, based on the repository, service or component where it was found.

**Purpose.** Correct routing ensures every finding reaches someone who can act on it.

**What it includes.** Repository and service ownership from the catalogue; routing rules for shared libraries and platform components; escalation for findings without an owner; and team-level views of open findings with ages and deadlines.

**Why it is needed.** Findings in shared code or orphaned repositories otherwise remain open forever because each team assumes another will handle them.

Orphaned repositories, those whose owning team has been reorganized or dissolved, are a common source of old findings. A regular check that every repository has an owner in the catalogue, with archived status for those no longer used, removes a whole category of untriaged work. Findings in base images and shared libraries should go to the platform team, which can fix them once for everyone.

**Example.** The reference retailer recorded baselines for static analysis, composition analysis and secrets in all 40 checkout repositories and routed findings through the service catalogue into team backlogs. Pull requests showed only new findings. Teams agreed to remove high-severity baseline findings within two quarters; product security reviewed a monthly sample of 20 triage decisions per team. Of the high-severity baseline findings, 78% were closed within two quarters, a third of them by two structural fixes. Five repositories without owners were archived.

> [!WARNING]
>
> ### Common Pitfall
>
> The eternal baseline. A baseline is recorded to let teams adopt a tool without stopping delivery, and then nobody looks at it again. Years later, the baseline holds most of the real risk. Give the baseline a target, track it per repository and prefer structural fixes that remove many findings at once.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who triages findings.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central security team | Few teams; tool newly introduced | Consistent; slow and far from the code |
> | Owning team with criteria | Teams have champions | Fast and informed; needs sampling for consistency |
> | Owning team, central for cross-team | Many teams; shared libraries | Scales; needs routing and escalation rules |

<a id="sec-gates-delivery"></a>

## 7.5 Gates That Do Not Stop Delivery

A security gate is a check that can stop a change from merging or deploying. Gates enforce standards, but badly designed gates stop delivery or are switched off. This section describes how to choose conditions, place gates, handle exceptions and measure their effect so that they protect without blocking the flow of work. <a href="#fig-7-4">Figure 7.4</a> illustrates introducing a security gate gradually.



<a id="fig-7-4"></a>

![Introducing a security gate gradually](../../assets/diagrams/rendered/ch07-gate-rollout.png)

*Figure 7.4: Introducing a security gate gradually*



<a id="sec_7_5_1"></a>

### 7.5.1 What Makes a Good Gate

**Definition.** A good security gate blocks only on conditions that are high-confidence, clearly actionable and important enough to justify stopping a change.

**Purpose.** Good gates prevent known serious problems from reaching production while keeping the trust of developers.

**What it includes.** Conditions with low false-positive rates; findings introduced by the change, not existing ones; a clear message explaining the problem and the fix; a published, short list of gate conditions; and a measured false-positive and override rate per condition.

**Why it is needed.** Every unjustified block costs delivery time and credibility; enough of them and teams demand the gate be removed.

Typical gate conditions are verified secrets, new findings from a small set of high-confidence static rules, new reachable or known exploited vulnerabilities with a fix available, forbidden licences, and failing security tests. Each has a clear fix. Conditions such as “any new medium-severity finding” do not meet the test and should be advisory. The OpenSSF Scorecard project and similar checks can inform gates on repository practices, such as branch protection, but should be introduced as reports before they block.

<a id="sec_7_5_2"></a>

### 7.5.2 Where Gates Sit

**Definition.** Gate placement is the choice of where in the delivery flow a gate runs: pull request, merge to main, build, artefact promotion or deployment.

**Purpose.** Placement determines how early problems are found and how much a gate disrupts.

**What it includes.** Pull request gates for code-level conditions; build gates for artefact conditions such as image vulnerabilities; promotion and deployment gates for provenance, signatures and policy, described in Chapters <a href="ch13-build-integrity-and-provenance.md#sec-build-integrity-provenance">13</a> and <a href="ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-runtime-feedback">19</a>; and the rule that each condition is checked once, at the earliest sensible point, with a final verification at deployment.

**Why it is needed.** A condition checked only at deployment is found late and disrupts releases; the same condition checked in several places produces confusing duplicate blocks.

Deployment gates have a special role. Even when all pull request gates pass, a vulnerability may be published between merge and deployment, or an artefact may be built outside the normal pipeline. A final policy check at deployment verifies that what is deployed was built by the trusted pipeline and has no known exploited vulnerabilities, without repeating every earlier check.

<a id="sec_7_5_3"></a>

### 7.5.3 Exceptions and Break-Glass

**Definition.** A gate exception allows a specific change to pass a failing gate with a recorded justification and approval; break-glass is an emergency path that bypasses gates under strict conditions.

**Purpose.** Exceptions keep urgent work moving without disabling the gate for everyone.

**What it includes.** An exception request with reason, scope, approver and expiry; automatic creation of a follow-up item; break-glass for production incidents with after-the-fact review; logging and reporting of all exceptions; and limits on who can approve them.

**Why it is needed.** Gates without an exception path are either bypassed informally or turned off during the first urgent incident.

Exceptions are also a measure of gate quality. A condition that generates many exceptions is either too strict, too noisy or applied to the wrong stage. Reviewing exceptions monthly with champions identifies conditions that need tuning and teams that need help. Break-glass should be rare enough that each use is reviewed individually.

<a id="sec_7_5_4"></a>

### 7.5.4 Introducing Gates Gradually

**Definition.** Gradual introduction is the staged rollout of a gate from reporting to warning to blocking, repository by repository or condition by condition.

**Purpose.** Gradual introduction lets teams fix existing problems and lets the platform team tune conditions before a gate blocks anyone.

**What it includes.** A report-only phase in which results are visible but nothing blocks; a warning phase with a published date for blocking; blocking first in repositories that are ready; and clear criteria for readiness, such as no baseline findings for the condition.

**Why it is needed.** A gate switched on everywhere at once blocks many teams on the same day, generating pressure to turn it off.

The published date matters. Teams plan work around dates they know; a gate that appears without warning feels like an attack on their delivery. A dashboard showing which repositories would be blocked if the gate were active today lets teams prepare and lets the platform team see whether the date is realistic.

<a id="sec_7_5_5"></a>

### 7.5.5 Measuring Gate Impact

**Definition.** Gate impact is the effect of gates on security outcomes and on delivery performance.

**Purpose.** Measuring impact shows whether gates prevent real problems and how much they cost.

**What it includes.** Number of blocks per condition and their true-positive rate; exceptions and break-glass uses; time added to pull requests and builds; change in the number of vulnerabilities reaching production; and delivery measures such as lead time and deployment frequency before and after.

**Why it is needed.** Without measurement, debates about gates become arguments between security and delivery teams, each with anecdotes.

The goal is gates that block rarely and correctly. If a gate blocks often, the problem is usually earlier in the flow: developers lack feedback in the editor, the rule is noisy, or the safe alternative is hard to use. Measures should lead to fixes there rather than to stricter or looser gates. Delivery measures help show that well-designed gates do not slow teams, which is the strongest argument for keeping them.

**Example.** The reference retailer’s checkout pipelines introduced four blocking conditions over a quarter: verified secrets, three high-confidence custom static rules, new reachable or known exploited dependency vulnerabilities with a fix, and forbidden licences. Each ran two weeks report-only, then two weeks with warnings, then blocked. In the following quarter, gates blocked 63 pull requests, of which 58 were judged true positives; seven exceptions were approved. The median pull request check time stayed at about four minutes, the figure reached in <a href="ch01-secure-software-delivery-foundations.md#sec-secure-delivery-foundations">Chapter 1</a>.

> [!WARNING]
>
> ### Common Pitfall
>
> The gate everyone hates. A security gate blocks on any new finding of medium severity or above from every tool. Builds fail for reasons developers cannot fix quickly, a production fix is blocked during an incident, and leadership orders the gate removed. Block only on high-confidence, actionable conditions, introduce gates in stages, and provide exceptions with expiry.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how strict a new gate is at launch.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Report only | New condition; unknown noise | No disruption; no enforcement |
> | Staged: report, warn, block by date | Condition is high-confidence | Teams prepare; enforcement after weeks |
> | Block immediately | Critical condition such as verified secrets | Immediate protection; may disrupt some teams |

<a id="sec-static-analysis-worked-example"></a>

## 7.6 Worked Example — Bringing 40 Repositories Under One Baseline

**Context and constraints.** At the start of the secure delivery programme, the reference retailer’s 40 checkout repositories used four different static analysers, two composition tools and no secrets scanning in most repositories. Some teams had switched tools off after a noisy rollout; others had thousands of open findings. Pull request checks for the storefront took 18 minutes, as described in [Chapter 1](ch01-secure-software-delivery-foundations.qmd), and fewer than one finding in ten was fixed or consciously accepted. The platform team of eight had about a quarter of its capacity for the work and could not disrupt delivery during two sale periods.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-7-5"></a>



Table 7.5: Options considered for bringing 40 repositories under one baseline

| Option | Approach | Main drawback |
|:---|:---|:---|
| Keep each team’s tools, aggregate results | Central dashboard over existing tools | Inconsistent rules; aggregation does not reduce noise |
| One tool per category, mandatory full rule sets | Replace all tools and enforce vendor defaults | Repeats the noisy rollout that made teams switch tools off |
| One baseline: shared configuration, baselines and staged gates | One configuration per category in a shared workflow, baselines, findings store | Migration effort; teams lose some tool choice |



**Outcome.** The platform team chose one baseline. It published a reusable pipeline workflow that ran one pattern-based static analyser with the curated rule set and the custom rules, one composition tool with reachability, and secrets scanning, all reporting in <span data-source="sarif-2-1-0">SARIF</span> to the pull request and to a findings store mapped to the service catalogue. Each repository adopted the workflow through a small pull request; on adoption, baselines were recorded and push protection enabled. Gates followed the staged introduction of <a href="#sec-gates-delivery">Section 7.5</a>, starting with secrets. Teams kept the option to run additional tools, but only the baseline results counted for gates and measures. Adoption took 14 weeks; the last repositories migrated after the second sale period. <a href="#fig-7-5">Figure 7.5</a> shows one baseline workflow across 40 repositories.



<a id="fig-7-5"></a>

![One baseline workflow across 40 repositories](../../assets/diagrams/rendered/ch07-one-baseline.png)

*Figure 7.5: One baseline workflow across 40 repositories*



**Costs and measures.** The work took about 70 person-days of platform team time and about two days per product team for adoption and baseline triage. Licence costs fell by about a third after two tools were retired. After two quarters, all 40 repositories ran the same workflow; the share of new findings fixed or accepted rose from about one in ten to about four in five; pull request checks stayed at about four minutes; and the share of high-severity baseline findings closed reached 78%.

**Failure scenario.** Two months after adoption, a team created a new repository for a promotions service from an old internal template that did not include the shared workflow. The repository ran no scans for seven weeks, and a test credential for the payment provider was committed to it. The weekly secrets scan of the organization, which covered all repositories, found the credential within a week, and it was rotated. The platform team added the shared workflow to the repository template, created a policy check that reported repositories without the baseline workflow, and added “baseline workflow present” to the repository registration checklist.

> [!NOTE]
>
> ### Review Checklist — Static and Composition Analysis
>
> - □ Static rule sets are curated to the organization’s vulnerability classes and include custom rules.
> - □ Analysers are benchmarked against real past vulnerabilities, and dismissal rates are tracked per rule.
> - □ Dependency findings are prioritized by reachability, exploitation and exposure, not severity alone.
> - □ Push protection blocks secrets, and every leaked secret is rotated and its use checked.
> - □ Long-lived secrets are inventoried and replaced by federated identity where possible.
> - □ Baselines separate existing findings, and the baseline has a target and a trend.
> - □ Findings are routed to owners through the service catalogue and stored in one place.
> - □ Gates block only on a short, published list of high-confidence conditions, with exceptions that expire.
> - □ Every repository runs the shared baseline workflow, and repositories without it are reported.

<a id="sec_7_7"></a>

## 7.7 Chapter Review

<a id="sec_7_7_1"></a>

### 7.7.1 Key Takeaways

- Static analysis ranges from pattern matchers with custom rules to whole-program taint engines, and each fits different places in delivery.
- Most code comes from open source, so composition analysis is essential, and reachability, exploitation and exposure sharpen its priorities.
- Credentials in repositories, logs and artefacts are among the most exploited weaknesses; push protection and federation stop them better than scanning after commit.
- A scanner is only as useful as the triage decisions made about its findings, with clear owners and criteria.
- Gates enforce standards, but badly designed gates stop delivery or are switched off; new gates should be introduced in stages.

<a id="sec_7_7_2"></a>

### 7.7.2 Review Questions

1.  When is a pattern-based tool with custom rules preferable to a whole-program taint engine (<a href="#sec-static-analysis-engines">Section 7.1</a>)?
2.  How should dependency findings be prioritized, and what does reachability add to severity (<a href="#sec-composition-analysis">Section 7.2</a>)?
3.  Where should secrets be stopped, and why is removing long-lived secrets the strongest option (<a href="#sec-secrets-detection">Section 7.3</a>)?
4.  Who should triage findings, and when should central security take part (<a href="#sec-triage-baselines">Section 7.4</a>)?
5.  In bringing 40 repositories under one baseline, how did a new repository run without scans for seven weeks, and which checks were added (<a href="#sec-static-analysis-worked-example">Section 7.6</a>)?

<a id="sec_7_8"></a>

## 7.8 Further Reading

<!-- library:further-reading ch07 -->

- National Institute of Standards and Technology. *Secure Software Development Framework (SSDF) Version 1.1*, SP 800-218. 2022.
- OWASP Foundation. *Source Code Analysis Tools*. OWASP, current edition.
- OWASP Foundation. *OWASP Dependency-Track*. OWASP, current version.
- Open Source Security Foundation. *OpenSSF Scorecard*. OpenSSF, current version.
- OASIS. *Static Analysis Results Interchange Format (SARIF) Version 2.1.0*. OASIS Standard, 2020.
- FIRST. *Exploit Prediction Scoring System (EPSS)*. FIRST, current version.
- Cybersecurity and Infrastructure Security Agency. *Known Exploited Vulnerabilities Catalog*. Continuously updated.

<!-- /library -->

---

← [6. Secure Code Review](ch06-secure-code-review.md) · [Contents](../../README.md) · [8. Dynamic, Interactive and API Testing](ch08-dynamic-interactive-and-api-testing.md) →
