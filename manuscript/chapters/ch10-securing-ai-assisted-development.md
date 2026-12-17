← [9. Penetration Testing, Bug Bounty and Disclosure Programmes](ch09-penetration-testing-bug-bounty-and-disclosure.md) · [Contents](../../README.md) · [11. Software Supply Chain Threats](ch11-software-supply-chain-threats.md) →

<a id="sec-securing-ai-assisted-development"></a>

# 10. Securing AI-Assisted Development

In a few years, AI assistants have moved from completing lines in an editor to writing whole features, answering questions about a codebase, running commands and opening pull requests on their own. For many engineering organizations, a large share of new code now passes through a model before it reaches a repository. This changes software delivery security in three ways. The code itself may contain weaknesses that look plausible. The assistants are new actors in the delivery system, with access to source code, credentials and tools, and they can be manipulated through the content they read. And the models, datasets and plug-ins they use form a new supply chain. This chapter addresses all three: the risks of assistants and agents, guardrails in the editor and pipeline, hygiene for context, prompts and credentials, provenance of generated code, and the supply chain of models and datasets. It complements the architectural treatment of AI-assisted development in [Section 25.3](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch25-ai-in-software-architecture.md#sec-ai-assisted-development) and of guarding the architecture against generated code in [Section 25.5](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch25-ai-in-software-architecture.md#sec-guarding-architecture). Review of generated code was covered in [Chapter 6](ch06-secure-code-review.qmd).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Developers use AI assistants, but nobody has decided which ones, with what data and under what rules.
> - Coding agents are being given access to repositories, terminals or pipelines.
> - Assistants can read issues, documents or web pages written by people outside the team.
> - Nobody can tell which changes were generated or by which tool.
> - Teams download models or datasets from public hubs for use in products or tooling.

> [!TIP]
>
> ### Key Takeaway
>
> Treat assistants as powerful but untrusted contributors: approve the tools and their data handling, give agents the least privilege and a sandbox, assume anything they read may contain instructions, keep secrets out of their context, record provenance, keep humans accountable for every merge, and apply supply chain controls to models and datasets as to any other dependency.

<a id="sec-ai-assistant-risks"></a>

## 10.1 Risks of Code Assistants and Agents

AI assistants range from autocomplete in the editor to autonomous agents that plan and carry out tasks with tools. Each step along that range adds capability and risk. This section describes the main risks so that controls in later sections can be matched to them.



<a id="fig-10-1"></a>

![The autonomy spectrum of AI coding tools](../../assets/diagrams/rendered/ch10-autonomy-spectrum.png)

*Figure 10.1: The autonomy spectrum of AI coding tools*



<a id="sec_10_1_1"></a>

### 10.1.1 A Spectrum of Autonomy

**Definition.** The autonomy spectrum describes how much an AI assistant does without human approval: suggesting completions, answering questions, editing files on request, running commands, or carrying out multi-step tasks and opening pull requests unattended.

**Purpose.** Placing each tool on the spectrum shows which risks apply and which controls are needed.

**What it includes.** Completion tools that suggest code as the developer types; chat assistants that answer questions and generate code on request; agents in the editor or terminal that edit files and run commands with confirmation; and background agents that work from an issue or a schedule and deliver a pull request.

**Why it is needed.** Rules designed for autocomplete are inadequate for agents, and rules designed for agents are excessive for autocomplete.

At the low end of the spectrum, the main risk is the quality of the suggested code, which the developer reviews as they accept it. At the high end, the agent takes actions: it installs packages, runs scripts, calls APIs and pushes branches. The risk shifts from code quality to the agent’s privileges and to what can influence its decisions. An organization usually has tools at several points of the spectrum at once, and its policy should distinguish them explicitly.

<a id="sec_10_1_2"></a>

### 10.1.2 Insecure and Plausible Code

**Definition.** Insecure generated code is code produced by a model that contains weaknesses, often reproducing patterns common in training data or omitting checks that local conventions require.

**Purpose.** Recognizing this risk sets realistic expectations for review and automated testing.

**What it includes.** Injection-prone patterns from older examples; outdated or weak cryptographic choices; missing authorization checks that local code performs through conventions the model did not see; overly broad error handling; insecure defaults in configuration snippets; and tests that do not test the behaviour they claim to.

**Why it is needed.** Generated code is fluent and confident, which makes weaknesses harder to notice, and its volume can exceed what reviewers can read carefully.

Research summarized in [Chapter 6](ch06-secure-code-review.qmd) found substantial rates of weaknesses in generated code and overconfidence among developers who used assistants. Models and tools have improved, especially when given repository context and instructions, but the risk has not disappeared. The practical answer is not to ban assistants but to make sure their output passes through the same, or stronger, automated checks and review as human code, and to give them the context that leads to safer output.

<a id="sec_10_1_3"></a>

### 10.1.3 Prompt Injection and Untrusted Content

**Definition.** Prompt injection is the manipulation of a model through instructions embedded in content it processes, such as a code comment, an issue description, a document, a web page or a tool result, causing it to act against the user’s intent.

**Purpose.** Understanding prompt injection explains why agents that read untrusted content need strict limits on what they can do.

**What it includes.** Direct injection by the user; indirect injection through repository files, dependencies’ documentation, issue trackers, pull request comments, web search results and responses from connected tools; and outcomes such as leaking secrets, modifying code maliciously, installing packages or calling external services.

**Why it is needed.** Models do not reliably distinguish instructions from data. An agent that reads an issue written by an outsider and has permission to push code can be steered by that outsider.

Prompt injection is the first entry in the OWASP Top 10 for LLM Applications 2025, and no complete technical defence exists. Detection filters help but can be bypassed. The reliable controls limit consequences: the agent cannot reach secrets, cannot push to protected branches, cannot merge, cannot make arbitrary network calls and runs in a disposable environment. The design principle is that whatever an agent reads might be written by an attacker, so whatever it can do should be acceptable if an attacker directed it.

<a id="sec_10_1_4"></a>

### 10.1.4 Excessive Agency and Credential Exposure

**Definition.** Excessive agency is the condition in which an AI agent has more permissions, tools or autonomy than its task needs; credential exposure occurs when secrets are visible to the model or the agent’s environment.

**Purpose.** Limiting agency and credentials limits what a manipulated or mistaken agent can do.

**What it includes.** Agents running with a developer’s full credentials; tokens with write access to all repositories; access to production systems or cloud consoles; secrets in environment variables, files or terminal history that the agent can read; and tools that let the agent run arbitrary commands without confirmation.

**Why it is needed.** An agent with a developer’s privileges inherits all of that developer’s access; an agent that can read secrets can be tricked into sending them somewhere.

Agents run on developer laptops are a particular concern. A developer’s machine typically holds cloud credentials, source control tokens and access to internal systems. An agent running there with broad command permissions has access to all of it. Sandboxing, as described in section 10.2, and separate, narrowly scoped credentials for agents reduce this exposure. The delivery system’s own credential practices, described in <a href="ch15-securing-the-ci-cd-system.md#sec-securing-cicd">Chapter 15</a>, apply to agents as to any other non-human identity.

<a id="sec_10_1_5"></a>

### 10.1.5 Supply Chain Risks Specific to AI

**Definition.** AI-specific supply chain risks arise from the models, datasets, plug-ins and tool servers that assistants use, and from packages that assistants suggest.

**Purpose.** These risks extend the software supply chain of Part III to the AI tooling itself.

**What it includes.** Hallucinated package names that attackers register, sometimes called slopsquatting; malicious or vulnerable plug-ins and tool servers connected to assistants; poisoned instruction or rules files in repositories; model files that execute code when loaded; and datasets with poisoned or unlicensed content.

**Why it is needed.** Each of these can introduce malicious code or behaviour into the delivery system through a channel that traditional controls do not watch.

Hallucinated packages are a concrete example. Researchers have shown that models repeatedly suggest the same non-existent package names, which attackers can register in public registries. A developer or agent that installs a suggested package without checking it may run malicious code. Controls on which packages may be installed, described in <a href="ch12-dependency-management.md#sec-dependency-management">Chapter 12</a>, address this regardless of whether a human or a model suggested the package.

**Example.** The reference retailer surveyed its checkout engineers and found five different assistants in use, two of them on personal accounts that sent code to services without a contract. Three engineers were experimenting with terminal agents on their laptops with full cloud credentials available. The product security team mapped each tool on the autonomy spectrum, identified prompt injection and credential exposure as the main risks for agents and insecure code for completion tools, and proposed a policy that approved two assistants under enterprise contracts and defined rules for agents.

> [!WARNING]
>
> ### Common Pitfall
>
> One rule for all AI tools. The organization either bans assistants entirely, driving use onto personal accounts, or approves them with a single policy written for autocomplete, while agents with broad permissions appear. Place each tool on the autonomy spectrum and apply controls that match its capabilities.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the organization’s stance on AI coding tools.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Ban | Strict data constraints; no approved tools available | Low visible risk; shadow use on personal accounts |
> | Approve assistants, restrict agents | Contracts in place; agents immature in the organization | Productivity gains; limited automation |
> | Approve assistants and sandboxed agents | Platform can provide sandboxes and scoped identities | Largest gains; needs guardrails and monitoring |

<a id="sec-ai-guardrails"></a>

## 10.2 Guardrails in the Editor and Pipeline

Guardrails are the technical controls that limit what assistants can do and check what they produce. They sit in three places: around the tool, around the environment the agent runs in, and in the pipeline that every change passes through. This section covers each.



<a id="fig-10-2"></a>

![Guardrails around an agent from tool to review](../../assets/diagrams/rendered/ch10-agent-guardrails.png)

*Figure 10.2: Guardrails around an agent from tool to review*



<a id="sec_10_2_1"></a>

### 10.2.1 Approved Tools and Configuration

**Definition.** Tool approval is the decision on which AI assistants may be used, under which contracts, with which settings and for which data.

**Purpose.** Approval ensures that code and data sent to assistants are handled under acceptable terms, and that tools are configured securely.

**What it includes.** An approved list with the contract terms for each tool, such as data retention, training use and data location; central configuration, such as disabling suggestions that match public code where licensing matters and restricting connected plug-ins; enforcement through single sign-on and device management; and a request process for new tools.

**Why it is needed.** Unapproved tools may retain or train on source code and customer data; approved tools with default settings may connect to services the organization has not assessed.

Approval works only if approved tools are good enough that developers prefer them. A slow or restricted approved tool drives developers back to personal accounts. The approval process should be quick and the approved tools competitive, with the security team focusing on the contract terms and configuration that matter rather than on blocking new tools by default.

<a id="sec_10_2_2"></a>

### 10.2.2 Sandboxes for Agents

**Definition.** An agent sandbox is an isolated environment, such as a container or a disposable virtual machine, in which an agent runs commands and edits code, with limited access to the network, the file system and credentials.

**Purpose.** Sandboxes contain the consequences of an agent that is mistaken or manipulated.

**What it includes.** Disposable environments created per task; network egress limited to allowed hosts, such as source control and the internal package mirror; no access to the developer’s personal files or credentials; a scoped, short-lived token for the repository the task needs; and logs of commands and network calls.

**Why it is needed.** Without a sandbox, an agent’s actions run with the full access of the machine and user that hosts it.

Background agents that work from issues are the clearest case for sandboxes, because no human watches them work. But sandboxes help for agents in the editor too: running the agent’s commands in a container rather than directly on the laptop protects the developer’s credentials and files. The platform team can provide sandbox images with the same toolchains as the delivery pipeline, so agents build and test code exactly as the pipeline will.

<a id="sec_10_2_3"></a>

### 10.2.3 Least Privilege for Agent Identities

**Definition.** Agent identities are the accounts and tokens through which agents access source control, pipelines, registries and other systems, designed with the minimum permissions their tasks need.

**Purpose.** Separate, narrowly scoped identities limit the damage an agent can cause and make its actions attributable.

**What it includes.** A distinct identity per agent or agent type, not a developer’s personal token; access to specific repositories only; permission to push to branches but not to protected branches; no permission to approve or merge; no access to secrets in pipelines; short token lifetimes; and audit logs.

**Why it is needed.** An agent using a developer’s token can do anything the developer can, and its actions are indistinguishable from the developer’s in logs.

Branch protection and code ownership rules, described in [Chapter 6](ch06-secure-code-review.qmd), become critical when agents can push code. A rule that the author of a pull request cannot approve it must treat the agent and the person who started it as linked: a developer should not approve a pull request their own agent created without another reviewer, at least for sensitive paths. Source control platforms increasingly support distinct identities for agents, which makes these rules enforceable.

<a id="sec_10_2_4"></a>

### 10.2.4 Pipeline Checks on Generated Changes

**Definition.** Pipeline checks on generated changes are the automated controls that every change passes, applied with particular care to changes produced by assistants.

**Purpose.** The pipeline is the one place every change passes, whoever or whatever wrote it.

**What it includes.** The static, composition and secrets checks of [Chapter 7](ch07-static-and-composition-analysis.qmd); checks that new dependencies exist in the internal mirror and meet the dependency policy; detection of changes to sensitive files, such as pipeline definitions, ownership rules and instruction files; required human review for those changes; and labels that mark agent-produced pull requests.

**Why it is needed.** An agent that edits a pipeline definition or an ownership file can weaken the controls that check its own work.

Changes to pipeline definitions by agents deserve a specific rule. An agent that can modify the workflow that runs on its pull request can, in principle, change what checks run or exfiltrate secrets available to the workflow. Pipelines should not expose secrets to workflows triggered by pull requests from agent identities, and changes to workflow files should require review by a code owner. These rules are part of the CI/CD hardening in <a href="ch15-securing-the-ci-cd-system.md#sec-securing-cicd">Chapter 15</a>.

<a id="sec_10_2_5"></a>

### 10.2.5 Monitoring Assistant Use

**Definition.** Assistant monitoring is the collection and review of logs about how assistants and agents are used, what they access and what actions they take.

**Purpose.** Monitoring detects misuse, manipulation and policy violations, and provides evidence for investigations.

**What it includes.** Usage logs from approved tools; command and network logs from agent sandboxes; source control audit logs for agent identities; alerts for unusual actions, such as access to many repositories or attempts to reach disallowed hosts; and retention aligned with other security logs.

**Why it is needed.** Prompt injection and misuse leave traces in what the agent did; without logs, nobody can see them.

Agent logs are also valuable for improving the tools. Patterns such as repeated failed attempts to install packages from the public registry, or frequent requests for access outside the sandbox, show where agents need better instructions or where the sandbox is too strict. Detection of malicious use belongs with the detection team, and the [*Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch21-detection-response-ai.md#sec-ai-incidents) covers AI-related incidents.

**Example.** The reference retailer’s platform team provided a sandbox image for agents with the checkout toolchains, egress limited to source control, the internal package mirror and the approved model endpoints, and a short-lived token for one repository per task. Agent identities could push branches and open pull requests but not approve, merge or read pipeline secrets. In the first quarter, the sandbox logs showed 46 blocked attempts to reach public package registries directly and three attempts to reach unknown hosts, one traced to instructions in a third-party library’s documentation that the agent had read.

> [!WARNING]
>
> ### Common Pitfall
>
> The agent with the developer’s keys. A coding agent runs on a developer’s laptop with access to their cloud credentials, source control token and terminal, and can run any command. A malicious instruction in a dependency’s documentation is enough to send those credentials away. Run agents in sandboxes with their own narrowly scoped, short-lived identities and limited network egress.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where coding agents run.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Developer machine, confirmation per command | Early experiments; few users | Easy start; developer credentials exposed |
> | Local container sandbox | Agents used interactively by many developers | Credentials protected; some setup per developer |
> | Managed sandbox per task | Background agents; organization-wide use | Strongest isolation and logging; platform effort |

<a id="sec-ai-context-hygiene"></a>

## 10.3 Context, Prompt and Credential Hygiene

What an assistant sees determines both the quality of what it produces and what it can leak. Context includes the open files, the repository, instructions files, connected tools and anything pasted into a conversation. This section covers how to manage context so that assistants have what they need and no more.



<a id="fig-10-3"></a>

![The three capabilities that together enable exfiltration](../../assets/diagrams/rendered/ch10-lethal-combination.png)

*Figure 10.3: The three capabilities that together enable exfiltration*



<a id="sec_10_3_1"></a>

### 10.3.1 What Assistants See

**Definition.** The context of an assistant is all the information sent to the model with a request: the prompt, open files, retrieved repository content, instructions files, tool results and conversation history.

**Purpose.** Knowing what is sent lets the organization judge data exposure and manipulation risk.

**What it includes.** Files the tool indexes or retrieves automatically; configuration files and environment files in the workspace; terminal output; content from connected tools such as issue trackers, documentation and web search; and data the developer pastes, such as logs or customer records.

**Why it is needed.** Developers often do not realize how much of their workspace an assistant sends to the model, or that a pasted log contains customer data.

Most approved tools allow exclusions: files and paths that are never indexed or sent. Environment files, credential files, test data with real personal information and key material should be excluded centrally. Developer guidance should be explicit about what not to paste, such as production logs with personal data or card numbers, in the same way that guidance exists for posting in chat channels.

<a id="sec_10_3_2"></a>

### 10.3.2 Keeping Secrets Out of Context

**Definition.** Secret hygiene for assistants is the set of practices that keep credentials out of the files, outputs and environments that assistants can read.

**Purpose.** Secrets that never enter context cannot be leaked by the model or exfiltrated by a manipulated agent.

**What it includes.** No secrets in repository files, as required anyway by the practices of [Chapter 7](ch07-static-and-composition-analysis.qmd); environment files excluded from indexing; secrets retrieved at run time from a secrets manager rather than stored locally; masking of secrets in terminal output; and short-lived credentials so that a leaked one expires quickly.

**Why it is needed.** An agent that runs a command which prints an environment variable has put that secret into its context, from where it can be repeated, logged or sent elsewhere.

The broader move away from long-lived secrets helps here as everywhere. If developers use short-lived tokens obtained through single sign-on, and services use workload identity, there are few long-lived secrets on a developer machine for an agent to find. Where secrets must exist locally, tools that inject them into a process at run time without writing them to files or the environment reduce exposure.

<a id="sec_10_3_3"></a>

### 10.3.3 Instructions Files as Code

**Definition.** Instructions files are repository files that tell assistants how to work in a codebase: coding standards, approved libraries, forbidden patterns, test commands and security rules.

**Purpose.** Good instructions improve the security of generated code by giving models local knowledge they otherwise lack.

**What it includes.** Organization-wide and repository-level instructions; references to the secure coding standard of [Chapter 5](ch05-secure-coding-practices.qmd); names of the shared authorization, query and cryptography libraries; rules such as never disabling security checks or adding dependencies without approval; and ownership and review rules for the files.

**Why it is needed.** An assistant that does not know about the shared authorization library will write its own checks or none; one that has been told will use the library.

Because instructions files influence every generated change, they are also an attack target. A malicious contribution that changes an instructions file to say, for example, that a certain insecure function is preferred, or that tests may be skipped, could affect many later changes. Researchers have also shown that instructions can be hidden in such files using invisible characters. Instructions files should therefore have code owners, be reviewed like code and be checked for unusual characters in the pipeline.

<a id="sec_10_3_4"></a>

### 10.3.4 Connected Tools and Servers

**Definition.** Connected tools are external capabilities that assistants can call, such as issue trackers, documentation search, databases, cloud consoles and web browsers, often through a standard protocol for tool servers.

**Purpose.** Tools make assistants more useful but extend their reach and the sources of untrusted content.

**What it includes.** An approved list of tool servers and plug-ins; review of each server’s code or vendor; least-privilege credentials for each tool; separation between tools that read untrusted content and tools that take sensitive actions; and logging of tool calls.

**Why it is needed.** A tool server is code that runs with access to systems and returns content to the model; a malicious or compromised server can both steal data and inject instructions.

The combination of capabilities matters more than each one alone. An agent that can read untrusted content, access private data and communicate externally has everything an attacker needs to exfiltrate data through prompt injection. Removing any one of the three breaks the chain. For example, an agent that reads public issues may be allowed to edit code in a sandbox but not to call arbitrary web services or read production data. Designing tool combinations with this in mind is more reliable than trying to filter every injection.

<a id="sec_10_3_5"></a>

### 10.3.5 Data Protection and Confidentiality

**Definition.** Data protection for assistants covers the handling of personal data, customer data and confidential business information that may be sent to model providers.

**Purpose.** Protection keeps the organization within its legal obligations and contractual commitments.

**What it includes.** Contract terms on retention, training, sub-processors and data location; a data protection impact assessment where personal data may be processed; rules on which data classes may be sent to which tools; technical controls, such as exclusions and data loss prevention; and training for developers.

**Why it is needed.** Sending customer data to a model provider is a transfer of personal data with legal consequences under regulations such as the GDPR.

Most of the time, source code is the main data sent to assistants, and the question is commercial confidentiality rather than personal data. But debugging often involves logs, database extracts and screenshots that do contain personal data. Synthetic test data, discussed in <a href="ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">Chapter 22</a> for compliance reasons, also reduces this exposure: if developers work with synthetic data, there is less real data to paste.

**Example.** The reference retailer configured its approved assistants to exclude environment files, key files, the test data folders that still held masked production extracts, and infrastructure state files. Each checkout repository received an instructions file owned by its champion. The pipeline rejected instructions files containing invisible or bidirectional control characters. Agents could use two tool servers: the internal documentation search and the issue tracker in read-only mode; neither allowed external network calls.

> [!WARNING]
>
> ### Common Pitfall
>
> The lethal combination. An agent can read public issues and web pages, has access to private repositories and secrets, and can make outbound requests. A single injected instruction in an issue is enough to exfiltrate data. Design tool combinations so that no agent has untrusted input, sensitive data and external communication at the same time.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how much context assistants receive.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Open files only | Highly confidential code; early adoption | Low exposure; weaker suggestions |
> | Repository with central exclusions | Approved tool under contract | Better suggestions; exclusions must be maintained |
> | Repository plus connected tools | Agents for complex tasks | Most capable; widest exposure and injection surface |

<a id="sec-ai-provenance"></a>

## 10.4 Provenance of Generated Code

When a weakness is found, the organization needs to know how the code came to exist. For generated code, that means knowing which tool, configuration and context produced it, and which human accepted it. This section covers how to record provenance without burdening developers.

<a id="sec_10_4_1"></a>

### 10.4.1 Why Provenance Matters

**Definition.** Provenance of generated code is the record of which AI tool, model and configuration contributed to a change, under which human’s direction and review.

**Purpose.** Provenance supports investigation, improvement of tools and instructions, licensing checks and accountability.

**What it includes.** The tool and, where available, the model version; the human who directed and accepted the change; the agent session or task identifier for agent-produced changes; and the reviewers who approved the change.

**Why it is needed.** If a pattern of weakness is traced to generated code, the organization needs to know which tool and configuration produced it to fix the cause rather than only the instances.

Provenance is not blame. Its purpose is to make the delivery system observable. Just as the build provenance of <a href="ch13-build-integrity-and-provenance.md#sec-build-integrity-provenance">Chapter 13</a> records how an artefact was built, change provenance records how a change was written. Both support the same questions: what produced this, and can we trust it?

<a id="sec_10_4_2"></a>

### 10.4.2 Recording Provenance

**Definition.** Provenance recording is the mechanism by which tool and session information is attached to commits and pull requests.

**Purpose.** Consistent recording makes provenance queryable across repositories.

**What it includes.** Commit trailers that name the contributing tool, such as a co-author trailer; pull request labels for agent-produced changes; links to agent session logs; automatic recording by tools where supported; and a convention documented in the contribution guidelines.

**Why it is needed.** Provenance recorded inconsistently, or only in developers’ memories, cannot be used when it is needed.

Automatic recording by tools is the most reliable approach. Many agents add trailers to their commits by default; organizations can require it through configuration and check it in the pipeline for agent identities. For completion tools, where generated and human code mix line by line, recording at the change level is impractical, and most organizations record provenance only for changes in which an agent produced most of the code.

<a id="sec_10_4_3"></a>

### 10.4.3 Accountability for Generated Code

**Definition.** Accountability is the principle that a named human is responsible for every change merged, whatever tool produced it.

**Purpose.** Accountability prevents a gap in which nobody owns the consequences of generated code.

**What it includes.** A policy that the person who directs an assistant or agent is the author of record; reviewers who are distinct from that person for sensitive changes; a requirement that the author can explain the change; and agents that never approve or merge.

**Why it is needed.** Without explicit accountability, generated code can be merged with each person assuming another checked it.

Accountability is also a matter of regulation and contracts. Product regulations such as the Cyber Resilience Act hold manufacturers responsible for their products whatever tools built them. Customers and auditors ask who approved changes to systems that process their data. A clear rule that a human is the author and a different human the approver, with agents as tools, keeps answers simple.

<a id="sec_10_4_4"></a>

### 10.4.4 Licensing and Intellectual Property

**Definition.** Licensing risk in generated code arises when a model reproduces code from its training data under licences incompatible with the organization’s use.

**Purpose.** Managing this risk protects the organization’s rights in its software and its compliance with open source licences.

**What it includes.** Tool settings that block suggestions matching public code; contract terms with indemnities from tool providers; composition analysis that detects copied code snippets; and policy for products distributed to customers, where licence obligations are stricter.

**Why it is needed.** Distributed products, such as mobile apps and device firmware, carry licence obligations that internal services may not.

The legal questions around generated code are still developing in many jurisdictions, and this book offers no legal advice. Practical controls, such as blocking verbatim matches with public code and scanning for copied snippets, reduce the risk in the meantime. Decisions about distributed products should involve legal counsel.

<a id="sec_10_4_5"></a>

### 10.4.5 Measuring Generated Code

**Definition.** Measurement of generated code tracks how much code assistants produce and how it behaves in review, testing and production.

**Purpose.** Measurement shows whether assistants change the security quality of the codebase and where controls need adjusting.

**What it includes.** Share of changes labelled as agent-produced; security review comments and automated findings per labelled and unlabelled change; escapes traced to generated code; and trends over time and by tool.

**Why it is needed.** Claims about assistants making code more or less secure are common; the organization’s own data is the only reliable guide for its decisions.

Comparisons need care, because agent-produced changes may differ in kind from human changes: more tests, more dependency updates, more boilerplate. Comparing like with like, such as security findings per thousand changed lines in the same repositories and change types, gives a fairer picture. The figures from [Chapter 6](ch06-secure-code-review.qmd), where labelled changes drew more security comments, are an example of a signal that led the reference retailer to adjust its instructions files.

**Example.** The reference retailer required agent identities to add a trailer naming the tool and a link to the session log, checked in the pipeline, and labelled their pull requests automatically. Developers added a trailer when an assistant produced most of a change. After six months, about 18% of merged changes in checkout carried a label or trailer. Automated findings per thousand changed lines were similar for labelled and unlabelled changes, but object-level authorization comments were twice as frequent in labelled changes, which led to a stronger rule in the instructions files.

> [!WARNING]
>
> ### Common Pitfall
>
> Anonymous generated code. Nobody records which changes were produced by assistants, so when a recurring weakness appears, nobody can tell whether a tool or configuration caused it. Record provenance automatically for agent-produced changes, keep a human author and a different approver, and compare findings by origin.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to record provenance of generated code.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | No recording | Completion tools only | No overhead; no investigation possible |
> | Trailers and labels for agent changes | Agents produce whole changes | Low overhead; most useful cases covered |
> | Full session logs linked to every change | Regulated products; high agent use | Complete record; storage and privacy considerations |

<a id="sec-model-dataset-supply-chain"></a>

## 10.5 The Model and Dataset Supply Chain

Organizations increasingly download models and datasets, for use in their products, in internal tools or to fine-tune their own. These artefacts are dependencies like any other, with their own risks: code that runs on load, poisoned training data, unclear licences and unknown provenance. This section extends the supply chain controls of Part III to them. Securing AI features in production is covered in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-securing-models-retrieval).

<a id="sec_10_5_1"></a>

### 10.5.1 Models as Dependencies

**Definition.** A model dependency is a pre-trained model, adapter or embedding file obtained from a public hub, a vendor or another team, and used in a product or tool.

**Purpose.** Treating models as dependencies brings them under inventory, policy and vulnerability management.

**What it includes.** An inventory of models in use with source, version and checksum; an internal registry or mirror for approved models; policies on allowed sources and formats; and owners for each model.

**Why it is needed.** Models downloaded directly from public hubs by individual engineers are invisible to the security and compliance processes that govern other dependencies.

The inventory is the starting point, as for software components. Machine learning bills of materials, such as the format supported by CycloneDX, record models, datasets and their relationships alongside software components. They connect AI artefacts to the SBOM practices described in <a href="ch14-sbom-vex-and-transparency.md#sec-sbom-vex-transparency">Chapter 14</a> and to the transparency obligations that regulations such as the EU AI Act place on some AI systems.

<a id="sec_10_5_2"></a>

### 10.5.2 Unsafe Model Formats

**Definition.** Unsafe model formats are serialization formats that can execute arbitrary code when a model is loaded, such as some formats based on general-purpose object serialization.

**Purpose.** Recognizing unsafe formats lets the organization prevent code execution through model files.

**What it includes.** A policy that prefers formats that store only tensors and metadata, such as safetensors (a labelled example); scanning of model files for embedded code; loading of unsafe formats only in isolated environments; and conversion of approved models to safe formats in the internal registry.

**Why it is needed.** Researchers have found malicious models on public hubs that run code when loaded, giving attackers access to the machines of engineers who try them.

This is the AI equivalent of the deserialization weaknesses described in [Chapter 5](ch05-secure-coding-practices.qmd). The remedy is the same: avoid formats that construct arbitrary objects from data. Where an unsafe format cannot be avoided, the model should be loaded only in a sandbox without credentials or network access, and converted to a safe format before use elsewhere.

<a id="sec_10_5_3"></a>

### 10.5.3 Datasets and Poisoning

**Definition.** Dataset risks include poisoned data designed to change a model’s behaviour, data with unclear licences or personal data, and data whose provenance cannot be established.

**Purpose.** Controls on datasets protect the behaviour of models trained or fine-tuned on them and the organization’s legal position.

**What it includes.** Records of dataset sources, licences and versions; checks for personal data; review of datasets from untrusted sources; integrity checks such as checksums; and evaluation of trained models for unexpected behaviour.

**Why it is needed.** A small amount of poisoned data can introduce backdoors or biases that are hard to detect after training.

Most delivery teams do not train large models, but many fine-tune smaller ones or build retrieval systems that index documents. Retrieval indexes are a form of dataset: content added to them is read by models at run time and can carry prompt injections. Controls on what enters an index, and from whom, belong in the same category as dataset controls.

<a id="sec_10_5_4"></a>

### 10.5.4 Model Provenance and Integrity

**Definition.** Model provenance records where a model came from, how it was trained or modified, and whether it has been altered since; integrity controls verify this.

**Purpose.** Provenance and integrity let the organization trust that the model it runs is the one it approved.

**What it includes.** Model cards describing training data, intended use and limitations; checksums and, where available, signatures for model files; build provenance for fine-tuned models, recording base model, data and training code; and verification at deployment.

**Why it is needed.** A model replaced in a registry, or a fine-tuned model built from an unapproved base, can change product behaviour without any code change.

Signing and provenance for models are less mature than for software artefacts, but the same principles apply. The build integrity practices of <a href="ch13-build-integrity-and-provenance.md#sec-build-integrity-provenance">Chapter 13</a>, such as recording inputs and verifying signatures at deployment, can be extended to fine-tuning pipelines. Even simple checksums, recorded in the inventory and checked at load time, prevent silent replacement.

<a id="sec_10_5_5"></a>

### 10.5.5 Governance of AI Components

**Definition.** Governance of AI components is the set of policies and decisions that decide which models, datasets and AI services may be used for which purposes.

**Purpose.** Governance aligns technical controls with legal obligations, risk appetite and product requirements.

**What it includes.** An approval process for new models and AI services; risk classification under the EU AI Act and similar regulations; links to the organization’s AI security architecture and to the NIST AI Risk Management Framework and its Generative AI Profile (NIST AI 600-1); records of decisions; and periodic review.

**Why it is needed.** Without governance, AI components enter products through individual choices, and the organization discovers its obligations only when a customer or regulator asks.

Governance should not be a separate bureaucracy. The same decision records, owners and reviews used for other dependencies and architecture decisions can carry AI decisions, with additional questions about data, intended use and regulatory classification. The OWASP AI Exchange collects guidance that helps teams answer these questions consistently.

**Example.** The reference retailer’s data science team used three open models in internal tools: one for product description generation, one for search embeddings and one for classifying customer messages. The platform team set up an internal model registry that accepted only safetensors files with checksums recorded in a machine learning bill of materials, and converted one model that had been downloaded in an unsafe format. The customer message classifier was assessed under the AI Act and the data protection rules, because it processed personal data.

> [!WARNING]
>
> ### Common Pitfall
>
> Trying a model on a laptop. An engineer downloads an interesting model from a public hub and loads it on their workstation to try it. The file runs embedded code with the engineer’s credentials. Allow models only in safe formats from an internal registry, and load anything else only in an isolated sandbox.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where models come from.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Direct from public hubs | Research and experiments in isolation | Fast; no inventory, unsafe formats possible |
> | Internal registry with safe formats | Models used in tools or products | Inventory and integrity; curation effort |
> | Vendor-hosted models only | No in-house model operations | Little artefact risk; dependence on vendor terms |

<a id="sec-ai-dev-worked-example"></a>

## 10.6 Worked Example — Letting a Coding Agent Open Pull Requests Safely

**Context and constraints.** The reference retailer’s platform team wanted to use a background coding agent to handle routine work across the 40 checkout repositories: dependency upgrades that broke builds, flaky test fixes and small refactorings requested in issues. Each task would start from an issue and end with a pull request. Engineers estimated that this work consumed about 15% of team capacity. The product security team’s concerns were prompt injection through issues and dependency documentation, credential exposure, and agent changes to pipelines or ownership rules.

**Alternatives considered.** Three designs were compared.

| Option | Approach | Main drawback |
|:---|:---|:---|
| Agent on developers’ machines | Each developer runs the agent locally on assigned issues | Developer credentials exposed; no central logs |
| Agent in CI with the pipeline’s token | Run the agent as a pipeline job with existing permissions | Pipeline token too broad; agent could edit its own workflow |
| Managed sandbox, own identity, restricted paths | Disposable sandbox per task, agent identity limited to branches, sensitive paths blocked | Platform effort to build and maintain |

**Outcome.** The platform team chose the managed sandbox. Each task ran in a disposable container built from the pipeline’s toolchain image, with egress to source control, the internal package mirror and the approved model endpoint only. A dedicated agent identity received a token for one repository, valid for two hours, that could push to branches with an agent prefix and open pull requests, but not approve, merge, change branch protection or read pipeline secrets. A pipeline check rejected agent pull requests that changed workflow files, ownership files or instructions files. Agent pull requests ran without secrets, were labelled, and needed approval from a human other than the person who assigned the issue. Only issues created or approved by team members could be assigned to the agent; issues from external contributors could not.



<a id="fig-10-4"></a>

![Boundaries around the background coding agent](../../assets/diagrams/rendered/ch10-agent-sandbox.png)

*Figure 10.4: Boundaries around the background coding agent*



**Costs and measures.** Building the sandbox, identity and checks took about 35 person-days; model and compute costs were about 4,000 euros a month. In the first quarter, the agent opened 520 pull requests, of which 71% were merged after review, 18% closed without merging and 11% revised by engineers. Teams estimated that routine work fell from about 15% to about 6% of capacity. The pipeline check blocked 9 attempts to change workflow files, all in tasks about failing builds where the agent tried to adjust the pipeline.

**Failure scenario.** In the second month, an agent working on a dependency upgrade read a changelog in the upgraded library that contained a hidden instruction to add a post-install script that sent environment variables to an external address. The agent added the script to the build configuration. The sandbox’s egress rules blocked the call during the agent’s own test run, which was logged and alerted; the pull request would in any case have run without secrets. The platform team added a check that flagged new install scripts and network calls in build configuration, reported the library version to its maintainers and the registry, and added the case to agent instructions and to reviewer training.

> [!NOTE]
>
> ### Review Checklist — Securing AI-Assisted Development
>
> - □ Each AI tool is placed on the autonomy spectrum, and controls match its capabilities.
> - □ Approved tools have contracts covering retention, training and data location, and central configuration.
> - □ Agents run in sandboxes with limited egress and their own short-lived, narrowly scoped identities.
> - □ Agents cannot approve, merge, read pipeline secrets or change workflow, ownership or instructions files.
> - □ No agent combines untrusted input, sensitive data and external communication.
> - □ Secrets and sensitive data are excluded from assistant context.
> - □ Instructions files are owned, reviewed and checked for hidden characters.
> - □ Provenance of agent-produced changes is recorded automatically, with a human author and a different approver.
> - □ Models come from an internal registry in safe formats, with checksums in a machine learning bill of materials.

*Developed as a case:* [A coding agent that opens pull requests](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/site/coding-agent/index.html).

<a id="sec_10_7"></a>

## 10.7 Further Reading

- OWASP Foundation. *OWASP Top 10 for LLM Applications 2025*. OWASP, 2024.
- National Institute of Standards and Technology. *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile*. NIST AI 600-1, 2024.
- Open Source Security Foundation. Guidance on secure use of AI code assistants. OpenSSF, current edition.
- OWASP Foundation. *OWASP AI Exchange*. OWASP, current edition.
- CycloneDX. *Machine Learning Bill of Materials (ML-BOM)* capability. CycloneDX specification, version 1.5 and later.

---

← [9. Penetration Testing, Bug Bounty and Disclosure Programmes](ch09-penetration-testing-bug-bounty-and-disclosure.md) · [Contents](../../README.md) · [11. Software Supply Chain Threats](ch11-software-supply-chain-threats.md) →
