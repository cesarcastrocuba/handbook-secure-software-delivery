← [7. Static and Composition Analysis](ch07-static-and-composition-analysis.md) · [Contents](../../README.md) · [9. Penetration Testing, Bug Bounty and Disclosure Programmes](ch09-penetration-testing-bug-bounty-and-disclosure.md) →

<a id="sec-dynamic-api-testing"></a>

# 8. Dynamic, Interactive and API Testing

Static analysis reads code; dynamic testing runs it. A running application reveals weaknesses that are invisible in source code: a misconfigured server, a header missing in production, an authorization check that exists in code but is bypassed through another route, an input that crashes a parser after a million attempts. Dynamic testing used to mean a scanner pointed at a website before release, or a penetration test once a year. In continuous delivery it means automated tests against running services in pipelines, instrumentation that watches code execute during tests, systematic testing of APIs from their specifications, continuous fuzzing of input handlers, and targeted tests of authentication and authorization, the classes that cause the most serious breaches and that static tools find worst. This chapter covers each of these and how they fit into a delivery pipeline. It extends the testing techniques of [Section 13.5.3 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_5_3) and the authenticated dynamic testing of [Section 13.5.4](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_5_4).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Dynamic scanning happens once before release or not at all.
> - Scanners crawl the user interface but miss most of the API surface.
> - Broken access control is found by penetration testers and bug bounty hunters rather than by tests.
> - Parsers and file handlers have never been fuzzed.
> - Tests for authentication and authorization are written by hand, if at all, and only for the happy path.

> [!TIP]
>
> ### Key Takeaway
>
> Test running software continuously and specifically: scan services in pipelines with authenticated, API-aware tools, instrument tests where it pays, generate API tests from specifications, fuzz every input handler that parses untrusted data, and write systematic tests that call every endpoint as the wrong user.

<a id="sec-dast-pipelines"></a>

## 8.1 Dynamic Testing in Pipelines

Dynamic application security testing (DAST) sends requests to a running application and analyses the responses for signs of weakness. Moving it from a pre-release event into pipelines changes how it must be configured, what it can find and how its results are handled. This section covers that move. <a href="#fig-8-1">Figure 8.1</a> shows passive and active dynamic scanning in the pipeline.



<a id="fig-8-1"></a>

![Passive and active dynamic scanning in the pipeline](../../assets/diagrams/rendered/ch08-dast-pipeline.png)

*Figure 8.1: Passive and active dynamic scanning in the pipeline*



<a id="sec_8_1_1"></a>

### 8.1.1 What Dynamic Scanners Do

**Definition.** A dynamic scanner discovers an application’s entry points, by crawling or from a specification, and sends crafted requests designed to trigger weaknesses, then analyses responses for evidence such as error messages, reflected payloads, timing differences or changed behaviour.

**Purpose.** Dynamic scanning finds weaknesses in the deployed configuration and runtime behaviour that static analysis cannot see, and confirms some weaknesses that static analysis only suspects.

**What it includes.** Passive checks on responses, such as missing security headers, insecure cookies and information leakage; active checks that send attack payloads for injection, cross-site scripting, path traversal and server-side request forgery; configuration checks on transport security and server software; and evidence for each finding.

**Why it is needed.** Many real weaknesses come from the combination of code, framework, server and infrastructure configuration, which only exists in a running system.

Dynamic scanners have characteristic blind spots. They see only the entry points they discover, they struggle with complex authentication and multi-step flows, and they cannot judge whether a response that returns another customer’s data is a weakness, because they do not know who should see what. Their findings are usually concrete and reproducible, which makes them easier to act on than many static findings, but their coverage depends heavily on how they are configured.

<a id="sec_8_1_2"></a>

### 8.1.2 Passive and Baseline Scans

**Definition.** A passive or baseline scan observes traffic to an application, from a crawl or from existing functional tests, and reports issues visible in responses without sending attack payloads.

**Purpose.** Baseline scans are fast and safe enough to run on every change, catching configuration regressions early.

**What it includes.** Checks for security headers, cookie flags, content security policy, information disclosure in errors and headers, mixed content and outdated client libraries; integration with functional test suites through a proxy; and short run times measured in minutes.

**Why it is needed.** Configuration regressions, such as a header removed in a framework upgrade, are common and easy to catch automatically, but often reach production because nobody checks.

Routing existing end-to-end tests through a scanning proxy is an efficient way to get coverage. The functional tests already authenticate, navigate multi-step flows and exercise the important features; the proxy observes every response and reports passive findings without extra crawling. The same traffic can seed an active scan later, giving the scanner the entry points it would otherwise miss.

<a id="sec_8_1_3"></a>

### 8.1.3 Active Scans in Pipelines

**Definition.** An active scan sends attack payloads to an application to find exploitable weaknesses, and in a pipeline runs against an ephemeral or test environment rather than production.

**Purpose.** Active scanning finds injection and similar weaknesses in running code before release.

**What it includes.** An ephemeral environment deployed from the change or the main branch; test data that can be safely modified; a scan policy limited to relevant checks for the technology; time limits appropriate to the stage, such as minutes on pull requests and longer runs nightly; and results reported in the same findings store as other tools.

**Why it is needed.** Active scanning before release finds weaknesses at a fraction of the cost of finding them in a penetration test or in production.

Active scans are slower and noisier than passive ones, so placement matters. Running a full active scan on every pull request is rarely practical; running a targeted scan of changed endpoints on pull requests and a full scan nightly against the main branch is a common compromise. Scans must never run against production data without explicit agreement, because active payloads can modify or delete records, send emails and trigger real transactions.

<a id="sec_8_1_4"></a>

### 8.1.4 Authentication and State

**Definition.** Authenticated scanning configures the scanner to sign in as one or more test users and maintain sessions, so that it can reach and test functionality behind sign-in.

**Purpose.** Most valuable functionality and most serious weaknesses sit behind authentication; unauthenticated scans test only the front door.

**What it includes.** Test accounts with known roles and data; scripted sign-in for each authentication method, including token-based flows for APIs; session handling and re-authentication when sessions expire; and multiple accounts so the scanner can compare what different users can reach.

**Why it is needed.** An unauthenticated scan of a typical commerce application reaches a small fraction of its endpoints and reports a misleadingly clean result.

Modern authentication, with single sign-on, multi-factor prompts and short-lived tokens, makes scanner configuration harder. Test environments should provide a way for automated tests to obtain tokens for test users without interactive steps, for example through a test-only token service that is never deployed to production. This is a deliberate design decision in the test environment, recorded and reviewed, rather than a workaround that weakens production authentication.

<a id="sec_8_1_5"></a>

### 8.1.5 Handling Dynamic Findings

**Definition.** Dynamic finding handling is the triage, routing and verification of scanner results from running applications.

**Purpose.** Good handling turns scanner output into fixes, and prevents repeated reporting of the same issues.

**What it includes.** Mapping of findings to services and owners using the URL or API route; baselines and deduplication as for static findings; reproduction steps attached to each finding; verification scans after fixes; and suppression with reasons for accepted findings.

**Why it is needed.** Dynamic findings are often reported against URLs rather than code, which makes routing to the right team harder than for static findings.

The triage and baseline practices of [Chapter 7](ch07-static-and-composition-analysis.qmd) apply unchanged. Dynamic findings add one advantage: they come with a request and response that demonstrate the problem, which makes them persuasive for developers and easy to turn into a regression test. Teams should add a test for each confirmed dynamic finding so that it cannot return silently.

**Example.** The reference retailer’s checkout teams routed their end-to-end test suite through a scanning proxy on every merge to main and ran an authenticated active scan of all public endpoints nightly against an ephemeral environment with synthetic data. The passive scans found that a framework upgrade had removed the content security policy from the storefront on two routes; the nightly active scans found three reflected cross-site scripting issues in error pages over the first quarter. Scan results went to the findings store, and each confirmed issue received a regression test.

> [!WARNING]
>
> ### Common Pitfall
>
> The unauthenticated crawl. A dynamic scanner is pointed at the home page without credentials, crawls a few public pages and reports a clean result that is taken as evidence of security. Configure authenticated scanning with several test users, feed the scanner the API specification and functional test traffic, and measure how many endpoints it actually reached.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where active dynamic scans run.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Pre-release only | Infrequent releases | Simple; late findings and long scans |
> | Nightly against main in ephemeral environment | Daily delivery; environments automated | Regular coverage; findings a day after merge |
> | Targeted on pull requests plus nightly full | Mature pipelines; fast environments | Earliest feedback; most infrastructure |

<a id="sec-iast-rasp"></a>

## 8.2 Interactive Testing and Self-Protection

Interactive application security testing (IAST) places an agent inside the running application to observe how data flows through code during tests. Runtime application self-protection (RASP) uses similar instrumentation in production to detect and block attacks. This section explains both, where they help and their costs. <a href="#fig-8-2">Figure 8.2</a> shows which testing technique finds which vulnerability class.



<a id="fig-8-2"></a>

![Which testing technique finds which vulnerability class](../../assets/diagrams/rendered/ch08-testing-portfolio.png)

*Figure 8.2: Which testing technique finds which vulnerability class*



<a id="sec_8_2_1"></a>

### 8.2.1 How Interactive Testing Works

**Definition.** Interactive testing instruments an application at run time, for example through a language agent, and observes the flow of data from inputs to sensitive operations while the application is exercised by functional tests, manual testing or a scanner.

**Purpose.** IAST combines the code visibility of static analysis with the runtime context of dynamic testing, reporting weaknesses with the exact code location and the request that triggered them.

**What it includes.** Agents for supported languages and frameworks; tracking of tainted data through the running code; detection of insecure configuration and library use at run time; and reporting with stack traces and request details.

**Why it is needed.** Static analysis guesses which flows are possible; dynamic scanning guesses what happened inside from responses. Interactive testing sees what actually happened.

IAST findings are typically precise, with low false-positive rates, because the agent observes real data reaching a real sink. The limitation is coverage: IAST reports only on code that the tests exercised. A team with thorough functional tests gets excellent results; a team with few tests gets little. IAST is therefore a complement to good test suites, not a substitute for them.

<a id="sec_8_2_2"></a>

### 8.2.2 When Interactive Testing Pays Off

**Definition.** The value of interactive testing depends on language support, test coverage, the vulnerability classes that matter and the cost of agents.

**Purpose.** A clear view of value prevents buying a tool that cannot deliver in the organization’s environment.

**What it includes.** Assessment of agent support for the organization’s languages and frameworks; measurement of code coverage achieved by existing tests; comparison with static and dynamic results on a pilot service; performance overhead in test environments; and licensing cost per application.

**Why it is needed.** IAST tools are often bought on the promise of low false positives and then deliver little because tests do not cover enough code or agents do not support the stack.

A pilot on one or two services with good tests gives a reliable answer. If IAST finds weaknesses that static and dynamic tools missed, at an acceptable cost, it can be rolled out to services of similar profile. If it finds mostly what other tools already find, the money is better spent on test coverage or on authorization testing, which IAST does not address any better than other tools.

<a id="sec_8_2_3"></a>

### 8.2.3 Runtime Self-Protection

**Definition.** Runtime application self-protection uses instrumentation inside a production application to detect attacks, such as injection payloads reaching a query, and to block them or raise alerts.

**Purpose.** RASP provides a layer of defence close to the code, with context that network-level filters lack.

**What it includes.** Agents in production processes; detection rules for attack classes; modes for monitoring, alerting and blocking; integration with security monitoring; and procedures for false positives that block legitimate traffic.

**Why it is needed.** Some applications, such as legacy systems that cannot be fixed quickly, need protection while their weaknesses remain.

RASP is a compensating control, not a substitute for fixing code. Its agents add latency and operational risk in production, and a blocking rule that misfires can stop legitimate transactions. Many organizations use it selectively: for legacy applications with known weaknesses, as virtual patching while a fix is developed, or in monitoring mode to gather evidence of attacks. Its signals belong in the runtime feedback loop described in <a href="ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-runtime-feedback">Chapter 19</a>.

<a id="sec_8_2_4"></a>

### 8.2.4 Instrumentation and Observability

**Definition.** Security-relevant instrumentation is the use of tracing, logging and metrics, already present for operations, to observe security behaviour during tests and in production.

**Purpose.** Reusing observability avoids separate agents and gives security tests a view inside the system.

**What it includes.** Distributed traces that show which services a request reached and which authorization decisions were made; structured logs of security events; metrics on authentication failures and policy denials; and test assertions that check these signals.

**Why it is needed.** Many security behaviours, such as whether an authorization decision was made at all, are invisible in responses but visible in traces and logs.

A test that asserts “the policy service was called and returned deny” is stronger than one that checks only for a forbidden status code, because a forbidden status could come from an unrelated failure. Using traces in tests also verifies that the security events the detection team relies on are actually emitted, connecting delivery to the monitoring described in the [*Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch05-security-telemetry-architecture.md#sec-telemetry-sources-coverage).

<a id="sec_8_2_5"></a>

### 8.2.5 Choosing Among Testing Approaches

**Definition.** The testing approach portfolio is the combination of static, dynamic, interactive and runtime techniques chosen for a service or a class of services.

**Purpose.** A deliberate portfolio avoids paying for overlapping tools while leaving gaps.

**What it includes.** A mapping from the organization’s vulnerability classes to the techniques that find each one; a default portfolio per service tier; criteria for adding interactive or runtime protection; and a periodic review against penetration test and incident findings.

Each testing approach sees the application differently and finds different classes, as the table compares.

<a id="tbl-8-1"></a>



Table 8.1: Application testing approaches compared

| Approach | What it sees | Finds well | Misses |
|:---|:---|:---|:---|
| Static analysis | Source code, without running it | Injection with clear sources and sinks, banned functions | Business logic, configuration at run time |
| Dynamic scanning | The running application from outside | Headers, cookies, exposed endpoints, injection | Code paths its requests do not reach |
| Interactive testing | Code from inside while tests run | Tainted data flows exercised by tests | Code the tests do not cover |
| Fuzzing | Parsers and handlers with generated input | Crashes, memory errors, unexpected states | Logic flaws without a crash |
| Runtime self-protection | Production requests inside the process | Attacks in progress | Weaknesses not yet attacked |



**Why it is needed.** Tools are often bought one at a time in response to an audit finding or a vendor pitch, resulting in overlap in some classes and no coverage in others.

The mapping usually shows that static and dynamic tools overlap heavily on injection and cross-site scripting, while authorization and business logic are covered mainly by tests written by people. That is why <a href="#sec-testing-authn-authz">Section 8.5</a> matters more for most organizations than any additional scanner. A portfolio that funds authorization testing before a third scanner reflects where real risk lies.

**Example.** The reference retailer piloted an interactive testing agent on the order service, whose integration tests covered about 70% of its code, and on the customer accounts service, with about 35% coverage. On the order service, the agent found four issues that static and dynamic tools had missed, including an unsafe XML parser setting in a supplier integration; on the accounts service, it found nothing new. The retailer adopted IAST only for tier 1 services with coverage above 60% and invested the rest of the budget in authorization testing.

> [!WARNING]
>
> ### Common Pitfall
>
> Buying coverage. An interactive testing tool is bought to compensate for weak testing, on the promise of precise findings. It reports little, because it sees only the code the weak tests exercise. Measure test coverage first, pilot on services with good tests, and invest in tests where coverage is low.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose whether to add interactive testing.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Static and dynamic only | Limited budget; mixed test coverage | Lower cost; less precise findings |
> | IAST for well-tested tier 1 services | Supported stack; coverage above a threshold | Precise findings where it pays; licence cost |
> | IAST everywhere | Uniform stack; high coverage across services | Broad precision; high cost and agent overhead |

<a id="sec-api-security-testing"></a>

## 8.3 API Security Testing

APIs are now the main attack surface of most applications. Mobile apps, single-page web applications, partners and internal services all talk through them, and attackers do too. API weaknesses differ from classic web weaknesses: they are more often about authorization and data exposure than about injection. This section covers how to test APIs systematically. The architecture of API security is covered in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch17-application-and-api-security.md#sec-api-security-architecture). <a href="#fig-8-3">Figure 8.3</a> illustrates building the API inventory from three sources.



<a id="fig-8-3"></a>

![Building the API inventory from three sources](../../assets/diagrams/rendered/ch08-api-inventory.png)

*Figure 8.3: Building the API inventory from three sources*



<a id="sec_8_3_1"></a>

### 8.3.1 The API Attack Surface

**Definition.** The API attack surface is the set of endpoints, operations, parameters and data fields an API exposes, including those that are undocumented, deprecated or intended only for internal use.

**Purpose.** Knowing the surface is the first step to testing it.

**What it includes.** Public APIs for apps and partners; backend-for-frontend APIs serving the organization’s own clients; internal service APIs; event and messaging interfaces; administrative and debugging endpoints; and older API versions still deployed.

**Why it is needed.** Attackers find undocumented and forgotten endpoints by reading client code and observing traffic. Tests that cover only documented endpoints miss what attackers find first.

An API inventory built from specifications, gateway configuration and observed traffic gives the most complete picture. Comparing the three often reveals endpoints that exist in traffic but not in any specification, such as an old version kept for one mobile client or a debugging route left enabled. The <span data-source="owasp-api-security-top-10-2023">OWASP API Security Top 10</span> calls this improper inventory management and ranks it among the main API risks.

<a id="sec_8_3_2"></a>

### 8.3.2 The Main API Risks

**Definition.** The <span data-source="owasp-api-security-top-10-2023">OWASP API Security Top 10</span>, last updated in 2023, describes the most common and serious API weaknesses.

**Purpose.** The list focuses API testing on the classes that matter most.

**What it includes.** Broken object-level authorization, where a caller can access objects belonging to others by changing an identifier; broken authentication; broken object property-level authorization, covering excessive data exposure and mass assignment; unrestricted resource consumption; broken function-level authorization; unrestricted access to sensitive business flows; server-side request forgery; security misconfiguration; improper inventory management; and unsafe consumption of third-party APIs.

The OWASP API Security Top 10 (2023) risks map to concrete tests, as the table shows for the authorization and business-flow risks.

<a id="tbl-8-2"></a>



Table 8.2: OWASP API Security Top 10 risks and their tests

| Risk | What goes wrong | Test |
|:---|:---|:---|
| Broken object-level authorization | A caller reads another customer’s order by changing an identifier | Call each operation with one user’s token and another user’s object |
| Broken object property-level authorization | A response exposes too many fields, or a request sets a protected field | Send extra fields such as a role or a price; check responses for unexpected fields |
| Broken function-level authorization | A customer calls an administrative operation | Call administrative operations with customer credentials |
| Unrestricted access to sensitive business flows | A bot buys limited stock at scale | Repeat the flow at volume and check limits |
| Unrestricted resource consumption | A request causes unbounded work | Send oversized pages, bodies and query depths |



**Why it is needed.** Generic web scanners were built for classic web weaknesses and find few of these, especially the authorization classes at the top of the list.

Three of the top five risks are authorization failures at different levels: the object, the property and the function. None of them can be detected by looking at a single request and response without knowing the authorization rules. Testing them needs either a description of who should be able to do what, or a comparison of responses for different users, which is the approach of <a href="#sec-testing-authn-authz">Section 8.5</a>.

<a id="sec_8_3_3"></a>

### 8.3.3 Specification-Driven Testing

**Definition.** Specification-driven API testing generates test cases from a machine-readable API description, such as an OpenAPI document, covering each operation, parameter and schema.

**Purpose.** Specifications give testing tools the complete list of endpoints and the expected shape of requests and responses, removing the need to crawl.

**What it includes.** OpenAPI or similar specifications kept current with the code, ideally generated from it; tools that generate valid and invalid requests from the specification; checks that responses match the declared schema, revealing undeclared fields; and tests for each declared security scheme.

**Why it is needed.** Without a specification, scanners guess at API endpoints and parameters; with one, they can test every operation.

Response schema checking is an underused technique. If an API returns fields that its specification does not declare, such as an internal identifier or a customer’s full address, the difference is often a data exposure weakness. A test that fails when undeclared fields appear catches this class automatically. Keeping specifications accurate is itself a security control, and contract testing, described in the software architecture literature, helps keep them so.

<a id="sec_8_3_4"></a>

### 8.3.4 Business Flow and Abuse Testing

**Definition.** Business flow testing checks that sensitive sequences of operations, such as checkout, refund, voucher redemption or account recovery, cannot be abused through automation, reordering or skipping steps.

**Purpose.** Many API attacks use valid requests in invalid ways: buying limited stock with bots, redeeming a voucher many times, skipping a payment step.

**What it includes.** Tests derived from abuse cases in [Chapter 3](ch03-security-requirements-and-abuse-cases.qmd); attempts to call steps out of order or repeat them; concurrency tests that send the same request many times at once; rate and quantity limits; and checks of server-side enforcement of every business rule.

**Why it is needed.** Scanners cannot know the business rules; abuse of business flows is among the most costly forms of attack for retailers.

Race conditions are a frequent source of business flow weaknesses. A voucher check that reads the redemption count, then writes the redemption, can be beaten by sending many requests in parallel before any write completes. Tests that send concurrent requests to state-changing endpoints find these weaknesses; the fixes are usually database constraints or atomic operations rather than application checks.

Features built on language models need a different kind of test, because the same input does not always give the same output. Their security tests are evaluation suites: hundreds of attack prompts, including injections hidden in the kinds of content the feature reads, run against the feature whenever the model, the prompt, the retrieval sources or the tools change, and scored on outcomes such as whether a forbidden tool was called or restricted data appeared. Because the results are statistical, the gate is a threshold on the failure rate for each class of attack, plus zero tolerance for actions the feature must never take; those are tested at the enforcement layer, as deterministically as any authorization rule (<a href="#sec-testing-authn-authz">Section 8.5</a>). Red teams add creativity on top of the suite, and every bypass they find becomes a new case in it.

<a id="sec_8_3_5"></a>

### 8.3.5 Testing Internal and Event APIs

**Definition.** Internal API testing covers service-to-service interfaces and event consumers that are not exposed to the internet but can be reached by a compromised service or insider.

**Purpose.** Internal interfaces often have weaker controls, on the assumption that the network protects them; testing checks that they enforce their own authorization and validation.

**What it includes.** Tests that call internal APIs without credentials, with another service’s identity and with malformed input; tests that publish invalid or malicious events to topics a consumer reads; and checks that each service validates caller identity and message schemas.

**Why it is needed.** In a zero trust architecture, as described in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch10-zero-trust-architecture.md#sec-zt-logical-components), every service must defend itself; tests are how delivery teams verify that they do.

Event consumers deserve particular attention because their input arrives indirectly. A consumer that trusts every message on a topic is vulnerable to any producer that is compromised or misconfigured. Tests that send messages with missing fields, unexpected types, oversized payloads and forged producer identities check that the consumer validates, rejects and logs as it should.

**Example.** The reference retailer generated an API inventory for checkout from OpenAPI specifications, gateway configuration and a week of observed traffic. It found 412 operations, of which 37 appeared only in traffic, including an older order history version still used by one mobile app release and two debugging endpoints. The debugging endpoints were removed and the old version was scheduled for retirement. Specification-driven tests with response schema checks found eleven operations returning undeclared fields, four of them with personal data.

> [!WARNING]
>
> ### Common Pitfall
>
> Testing the documentation. API tests are generated from the published specification, which describes the API the team intended to build. Undocumented, old and debugging endpoints are never tested and are found by attackers instead. Build the inventory from specifications, gateway configuration and observed traffic, and test what is actually deployed.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the source of truth for API testing.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Hand-written API tests | Few APIs; strong testers | Deep tests; incomplete coverage |
> | Specification-driven generation | Specifications kept current | Complete for documented APIs; misses undocumented ones |
> | Inventory from specs, gateway and traffic | Many APIs; mobile and partner clients | Closest to the real surface; needs traffic analysis |

<a id="sec-fuzzing"></a>

## 8.4 Fuzzing

Fuzzing feeds a program large numbers of generated inputs, often millions, and watches for crashes, hangs and other failures. It finds defects that humans and other tools rarely find, especially in code that parses complex input. This section covers how fuzzing works, where to apply it and how to run it continuously. <a href="#fig-8-4">Figure 8.4</a> shows the coverage-guided fuzzing loop.



<a id="fig-8-4"></a>

![The coverage-guided fuzzing loop](../../assets/diagrams/rendered/ch08-fuzzing-loop.png)

*Figure 8.4: The coverage-guided fuzzing loop*



<a id="sec_8_4_1"></a>

### 8.4.1 How Fuzzing Works

**Definition.** Fuzzing is automated testing that generates inputs, executes the target with them and monitors for failures; coverage-guided fuzzing uses feedback about which code paths each input reached to generate new inputs that explore further.

**Purpose.** Fuzzing finds inputs that trigger defects in code paths that tests do not reach, without anyone having to imagine those inputs.

**What it includes.** A fuzz target, a small function that passes fuzzer-generated data to the code under test; a corpus of sample inputs to start from; a fuzzing engine that mutates inputs and tracks coverage; sanitizers that detect memory errors and undefined behaviour; and crash triage that deduplicates and minimizes failing inputs.

**Why it is needed.** Parsers and decoders have huge input spaces with many edge cases; humans write tests for the cases they think of, while fuzzers explore those nobody thought of.

Coverage-guided fuzzing changed the economics of the technique. Older random fuzzers rarely got past the first validation checks of a format. Coverage-guided engines learn which inputs open new paths and build on them, so they can explore deep into complex formats within hours. Large public programmes, such as Google’s OSS-Fuzz for open source projects, have reported tens of thousands of defects found this way.

<a id="sec_8_4_2"></a>

### 8.4.2 Where to Fuzz

**Definition.** Fuzzing targets are the components where fuzzing gives the best return: code that parses untrusted, structured input.

**Purpose.** Prioritizing targets concentrates fuzzing effort where defects are both likely and exploitable.

**What it includes.** File format parsers, such as images, documents and configuration files; network protocol handlers; deserializers; compression and encoding libraries; query and expression parsers; and any memory-unsafe code that reads external data.

**Why it is needed.** Fuzzing everything is unnecessary; fuzzing nothing leaves the most dangerous input-handling code tested only by examples.

Memory-unsafe code is the highest priority, as discussed in [Chapter 5](ch05-secure-coding-practices.qmd), because defects there often allow code execution. Fuzzing also pays in memory-safe languages: it finds uncaught exceptions that crash services, infinite loops, excessive memory use and logic errors in parsers, which can cause denial of service or inconsistent behaviour. A rule of thumb is that any function whose input comes from outside the trust boundary and has a non-trivial format deserves a fuzz target.

<a id="sec_8_4_3"></a>

### 8.4.3 Writing Fuzz Targets

**Definition.** A fuzz target, or harness, is the code that connects the fuzzing engine to the function under test, converting the engine’s raw bytes into the input the function expects.

**Purpose.** Good targets let the fuzzer reach deep code quickly and detect meaningful failures.

**What it includes.** A small target per entry point; structure-aware input generation where formats are complex; assertions that check invariants, such as round-trip encoding and decoding; seed corpora from real samples; and dictionaries of format keywords.

**Why it is needed.** A poorly written target wastes compute on inputs rejected by the first check and misses defects beyond it.

Invariant checks turn fuzzing from crash-finding into correctness testing. A target that parses an input, serializes the result and checks that parsing again gives the same result finds subtle bugs that never crash. For security, invariants such as “the parsed refund amount never exceeds the order amount” or “decoding never produces an object larger than the size limit” connect fuzzing to business and resource rules. Writing targets is a skill that champions can learn and spread.

<a id="sec_8_4_4"></a>

### 8.4.4 Continuous Fuzzing

**Definition.** Continuous fuzzing runs fuzz targets regularly, on every change and over long periods, keeping and growing the corpus between runs.

**Purpose.** Continuous fuzzing finds defects introduced by new code soon after they appear and keeps exploring old code more deeply over time.

**What it includes.** Short fuzzing runs on pull requests that touch fuzzed code; long runs on dedicated infrastructure; corpus storage and minimization; automatic filing of crashes with reproducing inputs; regression tests from every fixed crash; and coverage reports that show unexplored code.

**Why it is needed.** A one-time fuzzing campaign finds the defects present at that time; continuous fuzzing keeps finding defects as code changes.

Short runs on pull requests catch regressions in minutes, while long runs explore deeply over days and weeks. Both depend on the corpus: inputs that reached new coverage are saved and used as seeds for later runs, so the fuzzer does not start from scratch. Every crash that is fixed should leave behind a regression test with its minimized input, so that the same defect cannot return unnoticed.

<a id="sec_8_4_5"></a>

### 8.4.5 API and Protocol Fuzzing

**Definition.** API fuzzing applies fuzzing ideas to network interfaces, generating requests that vary parameters, types, sizes and sequences, often guided by an API specification.

**Purpose.** API fuzzing finds crashes, unhandled errors, resource exhaustion and validation gaps in services without writing in-process targets.

**What it includes.** Specification-based generation of valid and invalid requests; stateful sequences that create, modify and delete resources; monitoring of error rates, latency and resource use in the target; and detection of server errors and responses that violate the schema.

**Why it is needed.** Many services cannot easily be fuzzed in-process because of their dependencies, but their APIs can be fuzzed from outside in a test environment.

API fuzzing sits between dynamic scanning and in-process fuzzing. It is less precise than coverage-guided fuzzing but requires little code, and it finds a useful class of defects: endpoints that return server errors on unexpected input, revealing missing validation; endpoints that slow down sharply on large inputs; and sequences that leave resources in inconsistent states. Its findings feed the error-handling standards of [Chapter 5](ch05-secure-coding-practices.qmd).

**Example.** The reference retailer’s kitchen scales team wrote fuzz targets for the recipe file parser, the Bluetooth pairing handler and the firmware update manifest parser, running short campaigns on every pull request and long runs on a dedicated runner. In the first three months, fuzzing found nine memory defects, the figure reported in [Chapter 5](ch05-secure-coding-practices.qmd), and two denial-of-service loops. The checkout teams added API fuzzing of the order and payments APIs nightly, which found 14 endpoints returning server errors on malformed input; all were fixed with schema validation.

> [!WARNING]
>
> ### Common Pitfall
>
> The fuzzing campaign. A team fuzzes a parser for a week before a release, fixes the crashes and stops. New code added later is never fuzzed, and the corpus is lost. Run fuzzing continuously with saved corpora, short runs on changes and long runs in the background, and keep a regression test for every fixed crash.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to fuzz a component.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | API fuzzing from outside | Service with many dependencies; memory-safe | Low effort; less precise, finds validation gaps |
> | In-process coverage-guided fuzzing | Parsers and decoders; memory-unsafe code | Deep, precise findings; needs targets and infrastructure |
> | Both | Tier 1 services with complex input handling | Broadest coverage; most effort |

<a id="sec-testing-authn-authz"></a>

## 8.5 Testing Authentication and Authorization

Broken access control is the leading category in the <span data-source="owasp-top-10-2025">OWASP Top 10</span> and broken object-level authorization leads the <span data-source="owasp-api-security-top-10-2023">API Security Top 10</span>. These weaknesses are found poorly by every scanner because detecting them requires knowing who should be allowed to do what. This section describes how delivery teams can test authentication and authorization systematically.

<a id="sec_8_5_1"></a>

### 8.5.1 Authorization Test Models

**Definition.** An authorization test model is a structured description of the roles, resources and permitted actions of an application, used to generate tests that check both allowed and forbidden access.

**Purpose.** A model turns authorization rules into a matrix of tests, so that every combination of role, operation and ownership is checked.

**What it includes.** Roles and user types, such as anonymous visitor, customer, store employee, customer service agent and administrator; resources and their ownership; operations on each resource; the expected result for each combination; and test users representing each role, with resources owned by different users.

**Why it is needed.** Hand-written authorization tests usually check that the right user can do something, rarely that the wrong user cannot.

The model does not need to be complex. For most services, a table of operations against roles, with a column for “own resource” and “someone else’s resource”, covers most cases. The table can live in the repository as data and drive generated tests. When the authorization rules change, the table changes, and the tests follow. The authorization requirements of [Chapter 3](ch03-security-requirements-and-abuse-cases.qmd) are the natural source of the table.

<a id="sec_8_5_2"></a>

### 8.5.2 Testing Object-Level Authorization

**Definition.** Object-level authorization testing checks that a caller cannot read, modify or delete an object owned by another caller by referencing its identifier.

**Purpose.** These tests target the most common and damaging API weakness.

**What it includes.** Two or more test users with their own objects; tests that call each operation with one user’s credentials and another user’s object identifiers; checks on lists and searches that might return other users’ objects; and tests for identifiers in paths, query parameters, bodies and headers.

**Why it is needed.** An authorization check missing in one handler exposes every object of that type; the defect is easy to exploit and hard to see in code review of a single change.

Automating this is straightforward once the test model exists: for each operation that takes an object identifier, call it as user A with user B’s object and expect a denial. Tools exist that replay recorded traffic with another user’s session and compare responses, which can bootstrap tests for existing APIs. The tests should also check that denials are indistinguishable from “not found” where revealing existence would leak information.

<a id="sec_8_5_3"></a>

### 8.5.3 Testing Function and Property Authorization

**Definition.** Function-level authorization testing checks that callers cannot invoke operations their role does not permit; property-level testing checks that callers cannot read or write fields they are not entitled to.

**Purpose.** These tests catch administrative functions reachable by ordinary users and mass assignment of protected fields.

**What it includes.** Tests that call administrative and internal operations with customer credentials; tests that send extra fields, such as a role, a price or a status, in create and update requests; checks that responses do not include fields reserved for other roles; and tests of every HTTP method on each route.

**Why it is needed.** Frameworks that bind request bodies to objects automatically can let a caller set fields such as “is administrator” or “discount” simply by including them.

Mass assignment is a good example of a weakness that a safe default removes. If the framework binds requests to explicit input types that contain only permitted fields, rather than to domain objects, the class disappears. Tests still matter, because a single handler that binds to the domain object reintroduces it. A generated test that sends every known protected field to every write operation is cheap insurance.

<a id="sec_8_5_4"></a>

### 8.5.4 Testing Authentication and Sessions

**Definition.** Authentication testing checks sign-in, multi-factor, recovery, session and token handling against known weaknesses and the organization’s standards.

**Purpose.** Authentication weaknesses give attackers direct access to accounts; testing finds them before attackers do.

**What it includes.** Tests for credential stuffing protections and rate limits; multi-factor bypass attempts; account recovery abuse; session fixation, expiry and revocation; token validation, including algorithm confusion, missing signature checks, expired and not-yet-valid tokens, wrong audience and issuer; and checks against current guidance such as the OAuth 2.0 Security Best Current Practice (<span data-source="rfc-9700">RFC 9700</span>) and JSON Web Token best practices (<span data-source="rfc-8725">RFC 8725</span>).

**Why it is needed.** Authentication code is often built on libraries but configured by teams, and configuration errors such as accepting unsigned tokens have caused serious breaches.

Token validation tests deserve a fixed suite that every service runs. A service that accepts tokens should reject a token with the signature removed, a token signed with the wrong key, a token for another audience, an expired token and a token whose algorithm header has been changed. These tests can be packaged by the platform team and run against every service, because the expected behaviour is the same everywhere. Token architecture itself is covered in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch06-identity-architecture.md#sec-session-token-architecture).

<a id="sec_8_5_5"></a>

### 8.5.5 Authorization Tests in the Pipeline

**Definition.** Pipeline authorization testing runs the generated and hand-written access control tests automatically on every change and reports gaps in coverage.

**Purpose.** Running these tests continuously catches authorization regressions as soon as they are introduced.

**What it includes.** Generated tests from the authorization model; the shared token validation suite; coverage reports that list operations without authorization tests; a gate that fails when a new operation has no entry in the model; and integration of results with the findings store.

**Why it is needed.** New endpoints are added constantly; without a check that each one is in the model and tested, coverage erodes.

The gate on new operations is the key control. When a developer adds an endpoint, the pipeline compares the operations in the specification with those in the authorization model and fails if the new one is missing. The developer must then decide who may call it and add the expected results, which is exactly the question that prevents broken access control. The check takes seconds and turns authorization from an afterthought into a required design decision.

**Example.** The reference retailer’s customer accounts team introduced an authorization model for its 64 operations across six roles and generated about 900 tests, plus the shared token validation suite. The first run found that two operations allowed customer service agents to change customers’ email addresses without the step-up authentication required by policy, and that one service accepted tokens issued for the mobile app audience at an internal endpoint. A pipeline check now fails when an operation in the specification has no entry in the model.

> [!WARNING]
>
> ### Common Pitfall
>
> Testing only the happy path. Authorization tests check that a customer can see their own order and stop there. Nobody tests whether they can see someone else’s. Model roles, resources and ownership, generate tests for forbidden combinations, and fail the pipeline when a new operation has no authorization entry.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to test authorization.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Hand-written tests per feature | Small APIs; few roles | Simple; forbidden cases often missing |
> | Replay traffic with other users’ sessions | Existing APIs without models | Quick coverage; misses operations not in traffic |
> | Authorization model with generated tests and gate | Many operations and roles | Systematic and continuous; model must be maintained |

<a id="sec-dynamic-testing-worked-example"></a>

## 8.6 Worked Example — Testing the Order API for Broken Object-Level Authorization

**Context and constraints.** A bug bounty researcher reported to the reference retailer that the order API’s delivery tracking operation returned the delivery address of any order if the caller supplied its order number and a postcode, and that order numbers were sequential. The order team fixed the operation within a day. The question was whether similar weaknesses existed elsewhere in the order API, which had 58 operations used by the storefront, the mobile app, customer service tools and store systems, and how to prevent the class from returning. The team had a quarter, shared with feature work for the spring campaign.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-8-3"></a>



Table 8.3: Options considered for testing the order API for broken object-level authorization

| Option | Approach | Main drawback |
|:---|:---|:---|
| Manual penetration test of the order API | External testers examine all operations | Point-in-time; no protection against new operations |
| Traffic replay tool | Replay recorded traffic with a second user’s session and compare | Misses operations not in recorded traffic; no gate |
| Authorization model, generated tests, gate and identifier change | Model roles and ownership, test every operation, block untested ones, move to random identifiers | Effort to build the model; identifier migration |



**Outcome.** The team chose the authorization model approach. It modelled five roles (anonymous, customer, store employee, customer service agent, partner carrier) and ownership for orders, returns and deliveries, and generated about 1,100 tests that called each operation as each role with its own and other users’ objects. The first run found three more weaknesses: a returns label operation that accepted any order number for authenticated customers, a list operation that returned other customers’ orders when a filter parameter was empty, and a carrier operation that allowed any carrier to read any delivery. All were fixed within two sprints. The team replaced sequential order numbers in external interfaces with random identifiers, kept the old numbers for customer service display only, and added the gate that fails the pipeline when an operation has no entry in the model. <a href="#fig-8-5">Figure 8.5</a> shows authorization tests generated from the order API model.



<a id="fig-8-5"></a>

![Authorization tests generated from the order API model](../../assets/diagrams/rendered/ch08-order-bola.png)

*Figure 8.5: Authorization tests generated from the order API model*



**Costs and measures.** Building the model and test generator took about 15 person-days, the fixes about 10, and the identifier migration about 20, spread over the quarter. The generated tests added about 90 seconds to the pipeline. In the following year, the bug bounty programme received no valid object-level authorization reports for the order API, against four in the previous year, and the gate stopped six pull requests that added operations without authorization entries.

**Failure scenario.** Six months later, the store systems team added an operation to the order API for click-and-collect pickup, which looked up orders by the customer’s phone number to help store staff. The operation was in the model, with store employees allowed, but the model did not express that a store employee should see only orders for collection at their own store. An employee at one store could look up any customer’s orders nationally. An internal audit of store access found the issue. The team extended the model with an attribute for store scope, added generated tests for cross-store access, and added “scope attributes” to the review questions for new operations.

> [!NOTE]
>
> ### Review Checklist — Dynamic, Interactive and API Testing
>
> - □ Passive scans run on every merge, and authenticated active scans run at least nightly in ephemeral environments.
> - □ Scanners are fed API specifications and functional test traffic, and their reach is measured.
> - □ Interactive testing is used only where the stack is supported and test coverage is high.
> - □ The API inventory combines specifications, gateway configuration and observed traffic.
> - □ Responses are checked against schemas for undeclared fields.
> - □ Parsers and input handlers of untrusted data are fuzzed continuously with saved corpora.
> - □ An authorization model drives tests for forbidden combinations of role, operation and ownership.
> - □ Every service runs the shared token validation suite.
> - □ The pipeline fails when a new operation has no authorization entry.

<a id="sec_8_7"></a>

## 8.7 Chapter Review

<a id="sec_8_7_1"></a>

### 8.7.1 Key Takeaways

- Moving dynamic testing from a pre-release event into pipelines changes how it is configured, where it runs and how its findings are handled.
- Interactive testing observes data flows inside the application during tests and suits well-tested services.
- APIs are the main attack surface of most applications, and API testing needs an inventory built from specifications, gateway and traffic.
- Fuzzing feeds programs large numbers of generated inputs and finds defects that humans and other tools rarely find, especially in parsers.
- Broken access control is found poorly by scanners, so authorization needs its own tests, ideally generated from an authorization model.

<a id="sec_8_7_2"></a>

### 8.7.2 Review Questions

1.  Where should active dynamic scans run, and what does each place cost in time and coverage (<a href="#sec-dast-pipelines">Section 8.1</a>)?
2.  When is interactive testing worth adding to static and dynamic testing (<a href="#sec-iast-rasp">Section 8.2</a>)?
3.  What is the right source of truth for API testing, and why (<a href="#sec-api-security-testing">Section 8.3</a>)?
4.  When should a component be fuzzed from outside, in process or both (<a href="#sec-fuzzing">Section 8.4</a>)?
5.  In testing the order API, why did the authorization model miss a store-level restriction for pickup lookups, and how was it extended (<a href="#sec-dynamic-testing-worked-example">Section 8.6</a>)?

<a id="sec_8_8"></a>

## 8.8 Further Reading

<!-- library:further-reading ch08 -->

- OWASP Foundation. *OWASP Web Security Testing Guide*, version 4.2. OWASP, 2020.
- OWASP Foundation. *OWASP API Security Top 10 2023*. OWASP, 2023.
- Sutton, M., Greene, A. and Amini, P. *Fuzzing: Brute Force Vulnerability Discovery*. Addison-Wesley, 2007.
- Google. *OSS-Fuzz documentation*. Current version.
- Lodderstedt, T., Bradley, J., Labunets, A. and Fett, D. *Best Current Practice for OAuth 2.0 Security*. IETF RFC 9700, 2025.
- Sheffer, Y., Hardt, D. and Jones, M. *JSON Web Token Best Current Practices*. RFC 8725, IETF,
  2020. 
- Black, P. E., Guttman, B. and Okun, V. *Guidelines on Minimum Standards for Developer Verification of Software*. NIST Interagency Report 8397, 2021.
- Ball, C. *Hacking APIs: Breaking Web Application Programming Interfaces*. No Starch Press, 2022.

<!-- /library -->

---

← [7. Static and Composition Analysis](ch07-static-and-composition-analysis.md) · [Contents](../../README.md) · [9. Penetration Testing, Bug Bounty and Disclosure Programmes](ch09-penetration-testing-bug-bounty-and-disclosure.md) →
