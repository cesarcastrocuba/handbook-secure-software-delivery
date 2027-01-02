← [4. Threat Modelling in Delivery Teams](ch04-threat-modelling-in-delivery-teams.md) · [Contents](../../README.md) · [6. Secure Code Review](ch06-secure-code-review.md) →

<a id="sec-secure-coding-practices"></a>

# 5. Secure Coding Practices

Most exploited vulnerabilities in application code belong to a small number of classes that have been known for decades: injection, broken access control, unsafe handling of memory, unsafe deserialization, path traversal and their relatives. They persist not because developers are careless but because the languages, frameworks and libraries in daily use make the unsafe way easy and the safe way an extra effort. Secure coding training that asks every developer to remember every rule does not scale. What scales is changing the defaults: choosing languages that remove whole classes, using frameworks whose normal use is safe, handling errors in a way that fails closed, and writing short, enforceable standards per language family. This chapter treats secure coding as an engineering system rather than a matter of individual vigilance, building on the code-level design principles of [Section 18.2 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch18-secure-software-design.md#sec-secure-design-principles) and the input handling defences of [Section 18.3](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch18-secure-software-design.md#sec-input-handling).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The same kinds of vulnerabilities appear in scanner results and penetration test reports every year.
> - Secure coding guidance is a long document that developers read once during onboarding.
> - New components are written in memory-unsafe languages without a recorded decision.
> - Frameworks are configured or bypassed in ways that switch off their built-in protections.
> - Error handling leaks internal details or leaves the system in an insecure state after a failure.

> [!TIP]
>
> ### Key Takeaway
>
> Eliminate vulnerability classes instead of fixing instances: understand the root cause of each class, prefer memory-safe languages and safe-by-default frameworks, make the unsafe path hard and visible, fail closed on errors, and keep a short coding standard per language family that tools can enforce.

<a id="sec-vulnerability-classes"></a>

## 5.1 Vulnerability Classes and Their Root Causes

A vulnerability class is a family of weaknesses with a common cause, such as mixing code and data or trusting a value the attacker controls. Working at the level of classes rather than individual bugs lets an organization invest once and prevent many future defects. This section explains how to use the public catalogues of weaknesses and how to trace each class to the design decision that allows it. <a href="#fig-5-1">Figure 5.1</a> shows vulnerability classes traced to root causes and structural remedies.



<a id="fig-5-1"></a>

![Vulnerability classes traced to root causes and structural remedies](../../assets/diagrams/rendered/ch05-root-causes.png)

*Figure 5.1: Vulnerability classes traced to root causes and structural remedies*



<a id="sec_5_1_1"></a>

### 5.1.1 Weakness Catalogues

**Definition.** A weakness catalogue is a curated list of software weakness types with identifiers, descriptions and examples. The Common Weakness Enumeration (CWE), maintained by MITRE, is the reference catalogue; the <span data-source="cwe-top-25-2026">CWE Top 25</span> Most Dangerous Software Weaknesses and the <span data-source="owasp-top-10-2025">OWASP Top 10</span> summarize the most important entries for general software and web applications.

**Purpose.** A shared catalogue gives findings from different tools, tests and reports a common vocabulary, so the organization can count, compare and prioritize them by class.

**What it includes.** CWE identifiers attached to each finding from static analysis, dynamic testing, penetration tests, bug bounty reports and incidents; a mapping from the identifiers to a small number of classes the organization tracks; and the current Top 25 and Top 10 lists as references for training and standards.

**Why it is needed.** Without a common vocabulary, each tool reports in its own terms, duplicates are counted twice and trends are invisible. A team cannot decide to eliminate a class it cannot measure.

The public lists change slowly but they do change. The 2026 edition of the CWE Top 25, the first to weigh exploitation as well as frequency and severity, ranks cross-site scripting, operating system command injection and SQL injection first to third, with missing authentication for critical functions fourth, and the OWASP Top 10:2025 keeps broken access control first while adding software supply chain failures and mishandling of exceptional conditions. An organization should not copy these lists as its priorities, because its own findings may differ: an estate of JVM services will see few memory safety defects and many access control defects. The lists are a starting point for the organization’s own classification, and a check that nothing important is missing from it.

<a id="sec_5_1_2"></a>

### 5.1.2 Root Causes Rather Than Symptoms

**Definition.** A root cause is the design or implementation decision that makes a vulnerability class possible, as opposed to the individual line of code where an instance appears.

**Purpose.** Fixing root causes prevents future instances; fixing symptoms only removes the instance that was found.

**What it includes.** For each tracked class, a short statement of its root cause: injection comes from building code or queries by joining strings with untrusted data; cross-site scripting from writing untrusted data into a page without context-aware encoding; broken access control from authorization checks that each handler must remember to perform; memory corruption from manual memory management; server-side request forgery from services that fetch any URL a caller supplies.

Each class has a root cause and a structural fix that removes it, as the table summarizes.

<a id="tbl-5-1"></a>



Table 5.1: Vulnerability classes, root causes and structural fixes

| Class | Root cause | Structural fix |
|:---|:---|:---|
| Injection | Code or queries built by joining strings with untrusted data | Parameterized queries and safe query builders |
| Cross-site scripting | Untrusted data written into a page without context-aware encoding | Templates that encode automatically |
| Broken access control | Checks that each handler must remember to perform | Authorization enforced centrally by the framework |
| Memory corruption | Manual memory management | Memory-safe languages for new code |
| Server-side request forgery | Services that fetch any URL a caller supplies | Allow-listed destinations behind a fetch service |



**Why it is needed.** A team that fixes a reported SQL injection by escaping one parameter has removed one instance and left the pattern that produced it. The same pattern will appear again in the next query written under time pressure.

Root-cause statements point directly at the remedies that work. If the root cause of injection is string concatenation, the remedy is an interface that does not accept strings, such as parameterized queries or a query builder. If the root cause of broken access control is handler-level checks, the remedy is a central policy enforcement point that denies by default. Writing the root cause down for each class also changes the conversation with product owners: instead of a growing list of bugs, the team presents a small number of structural changes, each with a cost and the number of future defects it is expected to prevent.

<a id="sec_5_1_3"></a>

### 5.1.3 Classes That Matter Most for Web and API Services

**Definition.** For typical web and API back ends, a small group of classes accounts for most serious findings: broken access control, injection of all kinds, cross-site scripting, server-side request forgery, insecure deserialization, path traversal and authentication weaknesses.

**Purpose.** Focusing first on these classes concentrates effort where most real risk lies.

**What it includes.** For each class, the typical places it appears (handlers, data access layers, templates, file and URL handling, message consumers), the tests that find it, the framework or library features that prevent it, and the coding standard rules that require those features.

**Why it is needed.** Training and tooling that treat all weaknesses equally spread effort thin; most teams can realistically remove three or four classes a year.

Broken access control deserves special attention because tools find it poorly. A scanner can recognize a string concatenated into a query, but it cannot know that an order should be visible only to the customer who placed it. Defences for access control are therefore mostly structural: object-level authorization in a shared component, identifiers that are hard to guess, deny-by-default policies, and tests that call each endpoint as the wrong user. The abuse cases of [Chapter 3](ch03-security-requirements-and-abuse-cases.qmd) and the threat models of [Chapter 4](ch04-threat-modelling-in-delivery-teams.qmd) are the main source of these tests.

Integrating a language model adds a class that looks new but follows old rules: model output is untrusted input. Text returned by a model can contain markup, links, query fragments or shell commands, because an attacker steered it through prompt injection or because the model simply produced them. Code that renders model output in a page must encode it like any user content; code that passes it to a query, a template, a file path or a command must first validate it against a strict schema; and no code should execute it. The <span data-source="ogsp-2026-owasp-top-10">OWASP Top 10 for LLM Applications</span> 2026 calls this improper output handling. Structured output modes, in which the model is asked to return data matching a schema, help, but the schema check belongs in the calling code, not in the prompt.

<a id="sec_5_1_4"></a>

### 5.1.4 Classes That Matter Most for Clients and Devices

**Definition.** Browser applications, mobile apps and embedded devices have their own dominant classes: cross-site scripting and unsafe use of browser APIs on the web; insecure local storage, weak transport settings and exposed components on mobile; and memory corruption, insecure update mechanisms and hard-coded credentials on devices.

**Purpose.** Client and device code runs in places the organization does not control, so its weaknesses are directly reachable by attackers who own or borrow the device.

**What it includes.** Content security policies and trusted types for browser code; platform secure storage and certificate validation on mobile; memory-safe implementation, signed updates and unique per-device credentials for embedded products; and coding standards and tests for each.

**Why it is needed.** Many organizations apply secure coding attention only to server code, while their clients hold tokens, personal data and, for devices, a regulatory duty of care.

For products with digital elements under the EU <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>, device and app weaknesses are not only a security issue but a compliance one: the manufacturer must deliver products without known exploitable vulnerabilities and handle vulnerabilities for the support period. The reference retailer’s own-brand smart kitchen scales and loyalty mobile app fall under this regime, which made their coding standards and testing a board-level topic rather than a team preference.

<a id="sec_5_1_5"></a>

### 5.1.5 Tracking Classes Over Time

**Definition.** Class tracking is the regular counting of findings by vulnerability class and by where they were found (design, review, automated test, penetration test, production).

**Purpose.** Tracking shows which classes are declining after an investment and which are not, and whether defects are found earlier over time.

**What it includes.** A quarterly view of findings per class and per stage; the share of each class found before release; the classes eliminated by structural change; and a short commentary agreed with the product security team.

**Why it is needed.** Without tracking, investments in safer frameworks or languages cannot show their value, and the organization continues to fund instance fixing.

The most useful measure is not the total number of findings, which rises when testing improves, but the number of findings per class that reach production or a penetration test. A class that has been structurally removed should drop to near zero there, even if scanners still report attempts in old code. A class that keeps appearing late is a candidate for the next structural fix.

**Example.** The reference retailer classified two years of findings from its checkout teams: static analysis, penetration tests, the bug bounty programme and three security incidents. Of about 410 findings rated medium or above, 31% were broken access control, 18% injection of various kinds, 12% cross-site scripting in the storefront, 9% server-side request forgery in integrations, and 30% spread across other classes. Memory safety defects appeared only in the kitchen scales firmware. The product security team proposed structural fixes for the first three classes and set a target of halving their share in penetration test findings within a year.

> [!WARNING]
>
> ### Common Pitfall
>
> Fixing instances forever. Each finding is fixed where it was found, by the developer who receives the ticket, with the smallest possible change. The class survives, and next year’s penetration test reports the same weaknesses in new code. Classify findings by root cause and fund structural fixes for the classes that recur.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to respond to a recurring vulnerability class.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Fix instances as found | Rare class; old code being retired | Cheap per finding; class persists |
> | Detect with a custom rule | Pattern is recognizable; safe alternative exists | Stops new instances; old ones remain until migrated |
> | Remove structurally (safe API, language, framework) | Class recurs across teams | Highest initial cost; class largely disappears |

<a id="sec-memory-safety"></a>

## 5.2 Memory Safety and Language Choice

About two thirds of serious vulnerabilities in large codebases written in C and C++ have been memory safety defects, according to analyses published by several major software producers. Memory-safe languages remove most of these by design. This section covers how to decide where memory safety matters, how to choose languages for new code, and how to reduce risk in code that will stay unsafe. <a href="#fig-5-2">Figure 5.2</a> shows the three moves of a memory safety roadmap.



<a id="fig-5-2"></a>

![The three moves of a memory safety roadmap](../../assets/diagrams/rendered/ch05-memory-roadmap.png)

*Figure 5.2: The three moves of a memory safety roadmap*



<a id="sec_5_2_1"></a>

### 5.2.1 What Memory Safety Means

**Definition.** A memory-safe language prevents, by design or by checks at compile time or run time, access to memory outside the bounds of an object, use of memory after it has been freed, and reading uninitialized memory.

**Purpose.** Memory safety removes vulnerability classes, such as buffer overflows and use-after-free, that often lead to remote code execution.

**What it includes.** Garbage-collected languages such as Java, Kotlin, C#, Go, Python and JavaScript or TypeScript; Rust, which achieves memory safety through ownership rules checked by the compiler; and the explicit unsafe escape hatches each of these languages provides for interoperability and performance.

Languages reach memory safety in different ways, and each keeps an unsafe escape hatch, as the table compares.

<a id="tbl-5-2"></a>



Table 5.2: How language families reach memory safety

| Language family | How memory safety is achieved | Escape hatch |
|:---|:---|:---|
| Java, Kotlin, C# | Garbage collection and bounds checks at run time | Native interfaces and unsafe blocks |
| Go | Garbage collection and bounds checks at run time | The unsafe package and calls into C |
| Python, JavaScript, TypeScript | Managed runtime | Native extensions and modules |
| Rust | Ownership rules checked by the compiler | Unsafe blocks |
| C and C++ | Not memory safe | Not applicable: hardening and sanitizers reduce risk |



**Why it is needed.** Memory corruption bugs are hard to find by review and testing, and when found by attackers they often give full control of the process.

Memory safety is a property of code, not only of languages. A Java service that calls a native image library, or a Rust program with large unsafe blocks, still contains memory-unsafe code. The useful question is how much unsafe code runs in a component and where it sits relative to untrusted input. A small, heavily reviewed and fuzzed unsafe core behind a safe interface is a very different risk from a large unsafe parser that reads data from the internet.

<a id="sec_5_2_2"></a>

### 5.2.2 Public Guidance and Roadmaps

**Definition.** Government and industry guidance now encourages software producers to publish memory safety roadmaps: plans to write new code in memory-safe languages and to reduce memory-unsafe code in existing products.

**Purpose.** Roadmaps make memory safety a deliberate, measured programme rather than an aspiration.

**What it includes.** Guidance from CISA, the NSA and international partners on the case for memory-safe roadmaps and on memory-safe languages; the secure-by-design pledge commitments of some producers; an inventory of memory-unsafe code by product and component; and dates for new-code rules and for migration of the most exposed components.

**Why it is needed.** Customers and regulators increasingly ask producers how they manage memory safety, especially for products that parse untrusted data or run on devices.

A roadmap does not mean rewriting everything. Rewriting a large, working C codebase introduces new bugs and consumes the people who understand it best. Most roadmaps instead combine three moves: new components in a memory-safe language, rewriting the most exposed parsers and protocol handlers, and hardening what remains. The roadmap is also a communication tool: it tells customers and auditors what the producer will do, when and how progress will be measured.

<a id="sec_5_2_3"></a>

### 5.2.3 Choosing a Language for New Code

**Definition.** A language decision for new code selects the implementation language for a component, weighing memory safety together with team skills, ecosystem, performance and operational constraints.

**Purpose.** Making the decision explicit prevents memory-unsafe languages from being chosen by habit.

**What it includes.** A default list of approved languages per kind of component (back end services, web front ends, mobile, embedded, data processing); a rule that choosing a memory-unsafe language for new code needs a recorded decision; and support for teams adopting a new language, such as training, build templates and reviewers.

**Why it is needed.** Language choices last for the life of a component, often a decade or more. A choice made in a sprint without thought becomes a long-term risk.

For most business services, the decision is easy because the organization already uses a garbage- collected language. The hard cases are embedded firmware, high-performance components and code that must link with existing native libraries. There, a memory-safe systems language such as Rust (a labelled example) can be a good choice, but adoption needs investment: toolchains for the target hardware, build pipelines, a few experienced engineers and patience with a learning curve. The decision record should say what support the team will receive, not only which language was chosen.

<a id="sec_5_2_4"></a>

### 5.2.4 Hardening Memory-Unsafe Code

**Definition.** Hardening is the set of practices and tools that reduce the likelihood and impact of memory corruption in code that remains memory-unsafe.

**Purpose.** Hardening buys time and lowers risk while migration proceeds, and protects code that will never be migrated.

**What it includes.** Compiler warnings treated as errors; compiler and linker hardening options such as stack protection, control-flow integrity and position-independent executables; safer library functions and bounds-checked containers; sanitizers in test builds; continuous fuzzing of parsers and protocol handlers; and coding standards such as the SEI CERT C and C++ standards with automated checks.

**Why it is needed.** Many organizations will carry memory-unsafe code for years. Without hardening, each defect in it remains easy to exploit.

Fuzzing deserves particular investment because it finds exactly the defects that reviews miss. A fuzz target for each parser, run continuously in the pipeline with sanitizers enabled, finds out-of-bounds reads and writes long before an attacker does. Fuzzing is covered further in <a href="ch08-dynamic-interactive-and-api-testing.md#sec-dynamic-api-testing">Chapter 8</a>; here it matters as a hardening step that should be mandatory for any memory-unsafe code that parses external input.

<a id="sec_5_2_5"></a>

### 5.2.5 Unsafe Code in Memory-Safe Languages

**Definition.** Unsafe code in a memory-safe language is code that uses explicit escape hatches, such as unsafe blocks, native interfaces or unchecked casts, to bypass the language’s guarantees.

**Purpose.** Escape hatches are necessary for interoperability and performance, but they concentrate risk and must be controlled.

**What it includes.** A rule that unsafe code is isolated in small modules behind safe interfaces; mandatory review by an experienced engineer for any change to unsafe code; tests, sanitizers and fuzzing for those modules; and an inventory of native dependencies such as image, compression and cryptographic libraries.

**Why it is needed.** Teams that adopt a memory-safe language sometimes assume they no longer need to think about memory safety, while their most exposed code paths run through native libraries.

The same reasoning applies to deserialization and reflection in managed languages. They are not memory safety issues in the strict sense, but they bypass the type system in ways that attackers exploit. Treating them as escape hatches, with the same controls as unsafe code, keeps them visible and limited.

**Example.** The reference retailer’s back end and storefront code was already memory-safe, written in a JVM language and TypeScript. The kitchen scales firmware, about 180,000 lines of C, was the exception. The product team published a memory safety roadmap with the product’s CRA documentation: new firmware components in Rust from the next hardware generation, the Bluetooth pairing and recipe file parsers rewritten first because they read untrusted input, continuous fuzzing of all remaining parsers, and compiler hardening across the codebase. Fuzzing found nine memory defects in the first three months, two of them reachable from a malicious recipe file.

> [!WARNING]
>
> ### Common Pitfall
>
> The big rewrite. A team announces that a large C codebase will be rewritten in a memory-safe language and stops investing in the existing code. The rewrite takes longer than planned, the old code receives no hardening, and two products run in parallel. Prioritize rewrites by exposure, harden what remains and write only new components in the new language.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to handle a memory-unsafe component.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Harden and fuzz | Code is stable; low exposure; no new features | Lower risk at low cost; class remains |
> | Rewrite exposed parts | Parsers or protocol handlers read untrusted input | Removes most exploitable surface; needs skills in new language |
> | Rewrite whole component | Component is small or due for redesign | Removes class; large effort and new bugs during migration |

<a id="sec-secure-framework-defaults"></a>

## 5.3 Secure Framework Defaults

Modern web frameworks prevent many vulnerability classes when they are used as intended: templates encode output, object-relational mappers parameterize queries, and session libraries set secure cookie flags. Vulnerabilities appear where developers bypass these defaults or where defaults are weak. This section covers how to choose frameworks, keep their protections on and make bypasses visible. <a href="#fig-5-3">Figure 5.3</a> shows safe defaults with a visible, reviewed exception path.



<a id="fig-5-3"></a>

![Safe defaults with a visible, reviewed exception path](../../assets/diagrams/rendered/ch05-safe-defaults.png)

*Figure 5.3: Safe defaults with a visible, reviewed exception path*



<a id="sec_5_3_1"></a>

### 5.3.1 Safe by Default, Unsafe by Exception

**Definition.** A safe-by-default framework is one whose ordinary, documented use avoids common vulnerability classes, and whose unsafe features require explicit, recognizable code.

**Purpose.** When the easy path is safe, most code is secure without developers having to remember rules.

**What it includes.** Automatic context-aware output encoding in templates; parameterized query interfaces as the normal data access method; automatic protection against cross-site request forgery for state-changing requests; secure session and cookie defaults; and clearly named functions for raw output, raw queries and other bypasses.

**Why it is needed.** Developers make thousands of small choices a week. A framework that requires the right choice each time will eventually get the wrong one; a framework that requires an explicit choice to be unsafe makes the wrong one rare and visible.

The naming of bypass functions matters more than it seems. A function called something like “raw HTML” or “dangerously set” announces itself in code review and is easy to search for. A boolean parameter that silently disables escaping is not. When an organization evaluates or builds frameworks and internal libraries, it should look for this property explicitly.

<a id="sec_5_3_2"></a>

### 5.3.2 Choosing and Configuring Frameworks

**Definition.** Framework selection and configuration is the decision about which frameworks teams use and how their security settings are fixed across services.

**Purpose.** A small set of well-configured frameworks gives consistent protection and lets the organization respond once when a framework vulnerability is announced.

**What it includes.** An approved list of frameworks per language; service templates with security settings already applied (headers, cookie flags, cross-site request forgery protection, error pages); configuration checks in the pipeline; and an owner for each template who follows framework security advisories.

**Why it is needed.** If every team configures its own framework, protections vary, and a single misconfiguration, such as a disabled cross-site request forgery filter, can expose a service.

The platform team is the natural owner of service templates, which are covered with guardrails in <a href="ch17-policy-as-code-and-guardrails.md#sec-policy-as-code">Chapter 17</a>. For secure coding, the important point is that security settings should live in the template and in shared libraries, not in each service’s configuration. A team that needs to change a security setting should have to do so explicitly, with a reason, in a place reviewers and scanners can see.

<a id="sec_5_3_3"></a>

### 5.3.3 Making Unsafe Paths Hard and Visible

**Definition.** Guardrails for unsafe paths are technical measures that prevent or flag the use of dangerous functions and configurations.

**Purpose.** Guardrails turn coding standard rules into checks that run on every change.

**What it includes.** Banned or restricted function lists enforced by static analysis rules; wrapper libraries that expose only safe operations; build-time checks for dangerous configuration; required review by a designated reviewer when restricted functions are used; and suppression mechanisms that record who accepted an exception and why.

**Why it is needed.** Standards that are not enforced decay. A guardrail that fails a build or requires a second reviewer keeps an unsafe path an exception rather than a habit.

Guardrails need an exit, or teams will find their own. A rule that bans raw queries without offering a way to express complex reporting queries safely will be suppressed or worked around. The best guardrails come with a safe alternative and a documented exception process: a suppression comment with a reason, an expiry date and a named approver, reported in a dashboard. Suppressions without these attributes should themselves fail the check.

<a id="sec_5_3_4"></a>

### 5.3.4 Libraries for Common Security Tasks

**Definition.** Shared security libraries provide vetted implementations of tasks that teams often get wrong, such as input validation, output encoding, authorization checks, cryptography, token handling and safe file and URL access.

**Purpose.** Shared libraries replace many slightly different, often flawed implementations with one that is reviewed, tested and maintained.

**What it includes.** Mature open source libraries where they exist (for example, the cryptographic library recommended for each language, labelled examples only); thin internal wrappers that fix secure parameters; an internal library for authorization decisions that calls the organization’s policy service; and a URL fetcher that blocks requests to internal addresses to prevent server-side request forgery.

**Why it is needed.** Cryptography, token validation and authorization are areas where small mistakes create serious vulnerabilities, and where reviewing every team’s own implementation is impossible.

Internal libraries carry a maintenance cost and must be treated as products, with owners, versioning and security advisories. A library that is written once and abandoned becomes a source of vulnerabilities in every service that uses it. Where a mature open source library exists, a thin wrapper that fixes parameters is usually better than an internal reimplementation.

<a id="sec_5_3_5"></a>

### 5.3.5 Configuration as a Coding Concern

**Definition.** Security-relevant configuration, such as cross-origin resource sharing rules, security headers, deserialization settings and logging levels, is part of the code and is subject to the same standards, reviews and tests.

**Purpose.** Many vulnerabilities come not from code but from configuration that disables or weakens a protection.

**What it includes.** Configuration stored in the repository; tests that assert security headers and cookie flags in responses; checks that block permissive cross-origin rules, debug modes and verbose error pages in production configuration; and defaults that are secure when a setting is missing.

**Why it is needed.** A single wildcard in a cross-origin rule or a debug flag left on can expose a service as badly as a coding error, and configuration changes are often reviewed less carefully.

Secure-when-missing defaults are a useful test of any configuration design. If a service starts in production without a cross-origin setting, does it allow all origins or none? If a feature flag service is unreachable, does a security-relevant flag default to on or off? Answering these questions during design avoids incidents in which a missing value silently weakened a control.

**Example.** The reference retailer’s platform team audited the 60 deployable services and libraries in checkout. Eleven services had disabled cross-site request forgery protection for convenience during development and never re-enabled it; six had permissive cross-origin rules; four used raw template output in error pages. The team moved security settings into the service template and a shared configuration library, added response tests for headers and cookie flags, and added static analysis rules for raw output and raw queries with a reviewed suppression process. Within two quarters, no service deviated from the template settings without a recorded exception, and there were five such exceptions.

> [!WARNING]
>
> ### Common Pitfall
>
> Turning off the framework. A protection gets in the way during development, for example cross-site request forgery tokens in an API test, and a developer disables it globally. The change ships unnoticed. Keep security settings in templates and shared libraries, test them in responses, and require an explicit, reviewed exception to change them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where security settings live.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Each service configures its own | Few services; strong teams | Flexible; inconsistent and hard to audit |
> | Service template sets defaults | Many similar services | Consistent start; drift after creation |
> | Shared library plus template plus checks | Many teams; regulated estate | Consistent over time; needs platform ownership |

<a id="sec-error-handling"></a>

## 5.4 Exceptional Conditions and Error Handling

Errors are where assumptions break. A service that handles the expected path correctly may, under an unexpected condition, skip an authorization check, leak a stack trace, leave a transaction half-done or fall back to an insecure mode. The <span data-source="owasp-top-10-2025">OWASP Top 10:2025</span> lists mishandling of exceptional conditions as its own category. This section covers how to design error handling that fails closed and reveals nothing useful to attackers. <a href="#fig-5-4">Figure 5.4</a> illustrates failing closed when the authorization decision does not arrive.



<a id="fig-5-4"></a>

![Failing closed when the authorization decision does not arrive](../../assets/diagrams/rendered/ch05-fail-closed.png)

*Figure 5.4: Failing closed when the authorization decision does not arrive*



<a id="sec_5_4_1"></a>

### 5.4.1 Failing Closed

**Definition.** A system fails closed when, on an error or an unexpected condition, it denies the operation rather than allowing it.

**Purpose.** Failing closed ensures that faults and attacks that cause errors do not bypass security controls.

**What it includes.** Authorization checks that deny when the policy service cannot be reached or returns an error; validation that rejects input it cannot parse; signature and token checks that treat any exception as failure; and explicit, reviewed decisions where availability requires failing open.

**Why it is needed.** Code paths for errors are tested less than the normal path, and attackers deliberately trigger them to find behaviour the developers did not consider.

Failing closed has a cost in availability, and some business processes cannot accept it. A store till that cannot reach the loyalty service should still sell; a payment authorization that cannot reach the fraud service may need to proceed for small amounts. These are legitimate decisions, but they should be made explicitly, with limits and monitoring, and recorded in the threat model. The default in code should be to deny.

<a id="sec_5_4_2"></a>

### 5.4.2 Exceptions and Control Flow

**Definition.** Exception handling is the way code detects, propagates and responds to errors, through exceptions, error return values or result types depending on the language.

**Purpose.** Consistent exception handling ensures that errors are neither swallowed nor allowed to skip the steps that follow them.

**What it includes.** Rules against empty catch blocks and catch-all handlers that continue as if nothing happened; resource cleanup that runs on every path; transactions that roll back on error; result types or checked errors in languages that support them; and static analysis rules for common mistakes.

**Why it is needed.** A swallowed exception can leave a security-relevant step undone, such as an audit log entry, a revocation or a limit update, while the operation appears to succeed.

Business logic flaws often hide here. Consider a refund flow that first credits the customer and then records the refund against the order: if the second step fails and the exception is caught and logged, the customer can request the same refund again. Reviewing error paths of state-changing operations, and designing them so that partial completion is impossible or detectable, prevents a class of fraud that no scanner finds.

<a id="sec_5_4_3"></a>

### 5.4.3 Error Messages and Information Leakage

**Definition.** Information leakage through errors occurs when responses or logs reveal internal details, such as stack traces, query text, file paths, software versions or whether an account exists.

**Purpose.** Generic external errors deny attackers information they could use to plan further attacks, while detailed internal logs support diagnosis.

**What it includes.** A standard error format for external responses with a correlation identifier and no internal detail; detailed errors only in internal logs; identical responses for existing and non-existing accounts in sign-in, registration and recovery; and checks that production configuration does not enable detailed error pages.

**Why it is needed.** Verbose errors turn a blind injection into an easy one and let attackers enumerate accounts, versions and internal structure.

Logs are also an outlet for leakage. Errors that include full request bodies may write passwords, tokens or card data into logs that many people can read. Logging libraries should mask known sensitive fields, and error handlers should log identifiers and error types rather than raw payloads. The detection team needs enough detail to investigate, which is covered in <a href="ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-runtime-feedback">Chapter 19</a> and in the [*Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch05-security-telemetry-architecture.md#sec-telemetry-sources-coverage); the art is to give them context without copying secrets.

<a id="sec_5_4_4"></a>

### 5.4.4 Resource Limits and Denial of Service

**Definition.** Resource limits bound the time, memory, connections and other resources a single request or caller can consume.

**Purpose.** Limits prevent attackers, and ordinary bugs, from exhausting resources and making a service unavailable.

**What it includes.** Timeouts on all outgoing calls; maximum sizes for request bodies, uploaded files, collections and nested structures; limits on regular expression complexity; pagination with maximum page sizes; rate limits per caller; and circuit breakers that degrade gracefully.

**Why it is needed.** Many denial-of-service vulnerabilities, such as uncontrolled recursion, decompression bombs and catastrophic regular expression backtracking, come from code that assumes inputs are reasonable.

Limits belong in shared libraries and templates as much as in individual code. A JSON parser configured centrally with depth and size limits protects every service; a rule that each developer must remember to check sizes protects some of them. The availability objectives of the business, such as how long checkout can be degraded during a sale, determine how strict limits and fallbacks must be.

<a id="sec_5_4_5"></a>

### 5.4.5 Testing Error Paths

**Definition.** Error path testing deliberately triggers failures, such as unavailable dependencies, malformed input, timeouts and partial failures, and checks that the system behaves securely.

**Purpose.** Testing error paths finds fail-open behaviour, leakage and inconsistent state before attackers do.

**What it includes.** Unit tests for exception branches of security-relevant code; integration tests with dependencies that fail or time out; negative tests that send malformed and oversized input; fault injection in test environments; and checks that each failure results in denial, a generic error and a consistent state.

**Why it is needed.** Error paths are the least tested parts of most codebases, yet they are the paths attackers aim for.

A practical rule is that every security control should have at least one test that makes its dependency fail. An authorization filter should be tested with the policy service down; a token validator with a key set that cannot be fetched; a rate limiter with its store unavailable. These tests are short to write and catch some of the most dangerous defects in the codebase.

**Example.** The reference retailer’s order service had a fallback that, when the authorization policy service timed out during peak load, allowed customers to view orders matched only by order number. A penetration test found that an attacker could slow the policy service and enumerate order numbers. The team replaced the fallback with a local cache of recent policy decisions that denied on a cache miss, added a test with the policy service unavailable for every protected endpoint, and added “fallbacks in authorization paths” to the code review checklist. Peak-load error rates rose by less than 0.1% after the change.

> [!WARNING]
>
> ### Common Pitfall
>
> The friendly fallback. To protect availability, a developer adds a fallback that skips a security check when a dependency fails. It is never tested and nobody remembers it until an attacker finds it. Make security controls deny on failure by default, and record any fail-open decision with limits, monitoring and a test.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how a security control behaves when its dependency fails.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Fail closed | Default for authorization, authentication, payment | Secure; availability depends on the dependency |
> | Fail closed with local cache | High-volume reads; policy changes slowly | Mostly available; stale decisions for a short time |
> | Fail open with limits and alerts | Business must continue; low value per operation | Available; accepted, monitored risk |

<a id="sec-coding-standards"></a>

## 5.5 Secure Coding Standards by Language Family

A secure coding standard turns the organization’s choices about vulnerability classes, languages, frameworks and error handling into rules developers follow and tools check. Long standards that try to cover everything are rarely read. This section describes short standards per language family, kept close to the tools that enforce them.

<a id="sec_5_5_1"></a>

### 5.5.1 What a Good Standard Looks Like

**Definition.** A secure coding standard is a short set of rules, each with a rationale, a compliant and a non-compliant example, and the tool rule or review step that checks it.

**Purpose.** The standard tells developers what is expected and lets the organization check it consistently.

**What it includes.** A common part that applies to all languages (input handling, output encoding, authorization, secrets, logging, error handling); a part per language family; references to public standards such as the OWASP Cheat Sheet Series and the <span data-source="sei-cert-coding-standards">SEI CERT coding standards</span>; and a version history with an owner.

**Why it is needed.** Without a standard, reviewers apply their personal preferences, scanners use vendor defaults and developers do not know what will be asked of them.

A good test for a standard is whether a new developer can read the part for their language in under an hour and whether at least half of its rules are checked by a tool. Rules that no tool or review checks should be questioned: either find a way to check them or accept that they are guidance rather than rules. The organization’s standard should refer to public guidance for detail instead of copying it, which keeps the standard short and avoids drift from the source.

<a id="sec_5_5_2"></a>

### 5.5.2 Managed Languages

**Definition.** Managed languages are garbage-collected languages with runtime type safety, such as JVM languages, C# and Go, commonly used for back end services.

**Purpose.** A standard for managed languages focuses on the classes that remain after memory safety: injection, deserialization, access control, cryptography and resource handling.

**What it includes.** Parameterized queries and safe query builders only; a ban on native deserialization of untrusted data and allow-lists for polymorphic JSON types; XML parsers configured without external entities; the approved cryptographic library and parameters; the shared authorization library for object-level checks; and rules on reflection, process execution and file paths.

**Why it is needed.** Managed languages remove memory corruption but not the logic and injection classes that dominate findings in business services.

Deserialization is a recurring source of critical vulnerabilities in managed languages, because many libraries can create arbitrary objects from data. The safest rule is to accept only simple data formats, such as JSON mapped to explicit types, from untrusted sources, and to treat any library feature that selects classes from the input as a restricted function. Static analysis can find most uses of native serialization; the standard should say what to use instead.

<a id="sec_5_5_3"></a>

### 5.5.3 Scripting and Web Languages

**Definition.** Scripting and web languages include JavaScript and TypeScript in browsers and on servers, Python and similar dynamically typed languages.

**Purpose.** A standard for these languages addresses cross-site scripting, prototype pollution, unsafe evaluation, dependency risks and type confusion.

**What it includes.** Framework templating and safe DOM APIs only, with raw HTML insertion restricted; trusted types and a content security policy in browser applications; bans on dynamic code evaluation; safe object merging to avoid prototype pollution; strict type checking in TypeScript; and safe use of subprocess and template functions in Python.

**Why it is needed.** Dynamic languages offer many ways to turn data into code, and their package ecosystems bring large dependency trees, so both coding rules and dependency controls matter.

TypeScript’s type system helps but does not validate data at run time. Data arriving from an API or a form is typed only as far as the code checks it. The standard should require schema validation at boundaries, for example in the backend-for-frontend layer, so that types in the code reflect what was actually checked. Dependency management for these ecosystems is covered in <a href="ch12-dependency-management.md#sec-dependency-management">Chapter 12</a>.

<a id="sec_5_5_4"></a>

### 5.5.4 Systems Languages

**Definition.** Systems languages are languages used for firmware, operating system components and performance-critical code, such as C, C++ and Rust.

**Purpose.** A standard for systems languages addresses memory safety first, then integer handling, concurrency and the specific risks of embedded environments.

**What it includes.** For C and C++, a subset of the SEI CERT rules with automated checks, compiler hardening options, bounds-checked containers and sanitizers in tests; for Rust, rules on unsafe blocks, dependency review and panics in production code; and for all, rules on secrets in firmware, signed updates and fuzzing of input handlers.

**Why it is needed.** Defects in systems code are often more severe and harder to patch, particularly on devices in customers’ homes.

Embedded products bring their own constraints: limited memory, long support periods and updates that customers may not install promptly. The standard should require unique credentials per device, no debug interfaces enabled in production builds, verified boot where the hardware supports it, and an update mechanism that checks signatures before installing. These rules connect secure coding to the manufacturer’s obligations under product regulation.

<a id="sec_5_5_5"></a>

### 5.5.5 Keeping Standards Alive

**Definition.** Standard maintenance is the regular review of a coding standard against findings, incidents, language and framework changes and public guidance.

**Purpose.** Maintenance keeps the standard relevant, short and aligned with the tools that enforce it.

**What it includes.** An owner per language family, usually a senior engineer with a product security specialist; a review at least twice a year; changes triggered by recurring findings or incidents; release notes for developers; and removal of rules that no longer matter.

**Why it is needed.** Standards that are never revised drift away from the codebase and the tools, and developers learn to ignore them.

The strongest signal for a change is a finding that recurs. When a class appears in penetration tests two quarters in a row, the owner should ask whether the standard covers it, whether a tool checks it and whether a safe alternative exists. Each answer leads to a different change: a new rule, a new tool rule or a new library. Removing obsolete rules is as important as adding new ones, because every rule costs attention.

**Example.** The reference retailer replaced a 70-page secure coding guideline with a common part of four pages and three language parts: JVM back end (5 pages), TypeScript storefront and backend-for-frontend (4 pages) and C and Rust firmware (6 pages). Of the 58 rules, 41 had an automated check in the pipeline and the rest a review checklist item. Each part had an owner and was reviewed in spring and autumn. In a developer survey a year later, 78% of checkout engineers said they had read their language part, against an estimated 20% for the old guideline.

> [!WARNING]
>
> ### Common Pitfall
>
> The encyclopaedia standard. A secure coding standard tries to cover every weakness in every language, copies large parts of public guidance and grows to dozens of pages. Nobody reads it and tools do not match it. Keep a short common part, short language parts, rules with checks, and references to public guidance for detail.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the form of the secure coding standard.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Adopt a public standard as is | Small organization; one language | No authoring effort; much not relevant |
> | Short internal standard referencing public guidance | Several languages; own tooling | Relevant and readable; needs owners |
> | Rules only as tool configuration | Highly automated teams | Always enforced; rationale invisible to developers |

<a id="sec-secure-coding-worked-example"></a>

## 5.6 Worked Example — Removing a Class of Injection Bugs

**Context and constraints.** The reference retailer’s order service, a tier 1 JVM service owned by the order team, contained a reporting and search module written several years earlier. It built SQL statements by joining strings for order history filters, customer service searches and finance exports. Static analysis reported injection findings in the module every quarter, an average of 14, and a penetration test found one exploitable SQL injection in a customer service search endpoint, reachable only by authenticated staff. Each finding had been fixed by escaping or validating the specific parameter. The team had about one sprint of capacity per quarter for security work and could not stop feature delivery in the peak season.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-5-3"></a>



Table 5.3: Options considered for removing the class of injection bugs

| Option | Approach | Main drawback |
|:---|:---|:---|
| Continue fixing instances | Fix each finding as reported, with better validation | Class persists; findings keep arriving |
| Detection only | Add a custom static analysis rule that fails builds on string-built SQL | Blocks new code but leaves 37 existing call sites |
| Structural removal | Introduce a typed query builder, migrate all call sites, then ban string-built SQL | Most effort up front; needs a safe way to express dynamic filters |



**Outcome.** The team chose structural removal. An inventory found 37 call sites that built SQL from strings, 22 of them with dynamic filters and sort orders. The team introduced a typed query builder library (a labelled open source example) already used by another team, with allow-listed sort columns and parameter binding for every value. A custom static analysis rule flagged any string passed to the database driver’s raw query interface; at first it reported only, so that migration could proceed without blocking delivery. The team migrated the call sites over two quarters, starting with the endpoints reachable from outside the staff network, and switched the rule to blocking once the count reached zero. Suppressions required a reason, an expiry date and approval from the champion, recorded in the repository. <a href="#fig-5-5">Figure 5.5</a> illustrates removing string-built SQL from the order service.



<a id="fig-5-5"></a>

![Removing string-built SQL from the order service](../../assets/diagrams/rendered/ch05-injection-removal.png)

*Figure 5.5: Removing string-built SQL from the order service*



**Costs and measures.** Migration took about 25 person-days spread over two quarters, plus three days for the platform team to package the rule for other repositories. Injection findings from static analysis in the order service fell from 14 a quarter to zero in the two quarters after the rule became blocking, and the next penetration test found no injection. The query builder also removed a class of bugs in sort parameters that had caused two customer service outages. The rule was adopted in 31 of the 40 checkout repositories within six months.

**Failure scenario.** Four months later, a developer under deadline pressure for a finance report added a native query with string concatenation and a suppression comment that gave “temporary” as the reason and no expiry date. The suppression check was configured only in the order service, not in the shared rule package, and the finance service had copied the rule without it. A champion noticed the suppression during a review of another change. The platform team moved the suppression policy into the shared package, made suppressions without an expiry and an approver fail the check, and added a monthly report of active suppressions to the champions’ meeting.

> [!NOTE]
>
> ### Review Checklist — Secure Coding Practices
>
> - □ Findings from all sources are classified by CWE and by root cause.
> - □ The classes that recur have a funded structural fix, not only instance fixes.
> - □ New code uses approved memory-safe languages unless a recorded decision says otherwise.
> - □ Memory-unsafe code that parses external input is hardened and continuously fuzzed.
> - □ Framework security settings live in templates and shared libraries and are tested in responses.
> - □ Unsafe functions are restricted by tool rules, and suppressions carry a reason, expiry and approver.
> - □ Security controls fail closed, and every fail-open decision is recorded, limited and tested.
> - □ Each language family has a short standard with owners, and most rules have automated checks.

<a id="sec_5_7"></a>

## 5.7 Chapter Review

<a id="sec_5_7_1"></a>

### 5.7.1 Key Takeaways

- Working at the level of vulnerability classes, families of weaknesses with a common cause, lets teams remove whole classes rather than chase individual bugs.
- Memory-safe languages remove a large share of serious vulnerabilities in C and C++ codebases, and memory-unsafe components can be hardened, fuzzed or rewritten in part.
- Modern frameworks prevent many vulnerability classes when used as intended; vulnerabilities appear where teams step outside their defaults.
- Errors are where assumptions break, so each control must have a defined behaviour when its dependency fails.
- A secure coding standard turns choices about classes, languages, frameworks and errors into short rules that developers follow and tools check.

<a id="sec_5_7_2"></a>

### 5.7.2 Review Questions

1.  What are the options for responding to a recurring vulnerability class, and why does structural removal last longest (<a href="#sec-vulnerability-classes">Section 5.1</a>)?
2.  When should a memory-unsafe component be hardened and fuzzed rather than rewritten (<a href="#sec-memory-safety">Section 5.2</a>)?
3.  Where should security settings live so that framework defaults hold across services (<a href="#sec-secure-framework-defaults">Section 5.3</a>)?
4.  When should a security control fail closed, fail closed with a local cache or fail open with limits (<a href="#sec-error-handling">Section 5.4</a>)?
5.  In removing a class of injection bugs, how did a concatenated query return, and why did moving the suppression policy into the shared package fix it (<a href="#sec-secure-coding-worked-example">Section 5.6</a>)?

<a id="sec_5_8"></a>

## 5.8 Further Reading

<!-- library:further-reading ch05 -->

- MITRE. *2026 CWE Top 25 Most Dangerous Software Weaknesses*. MITRE, December 2026.
- OWASP Foundation. *OWASP Top 10:2025*. OWASP, 2025.
- OWASP Foundation. *OWASP Cheat Sheet Series*. OWASP, current edition.
- Software Engineering Institute. *SEI CERT C Coding Standard* and *SEI CERT Oracle Coding Standard for Java*. Carnegie Mellon University, current editions.
- CISA, NSA and international partners. *The Case for Memory Safe Roadmaps*. 2023.
- CISA and NSA. *Memory Safe Languages: Reducing Vulnerabilities in Modern Software Development*.
  2025. 
- Janca, T. *Alice and Bob Learn Secure Coding*. Wiley, 2025.

<!-- /library -->

---

← [4. Threat Modelling in Delivery Teams](ch04-threat-modelling-in-delivery-teams.md) · [Contents](../../README.md) · [6. Secure Code Review](ch06-secure-code-review.md) →
