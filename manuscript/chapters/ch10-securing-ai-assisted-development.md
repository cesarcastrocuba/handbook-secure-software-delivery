← [9. Penetration Testing, Bug Bounty and Disclosure Programmes](ch09-penetration-testing-bug-bounty-and-disclosure.md) · [Contents](../../README.md) · [11. Software Supply Chain Threats](ch11-software-supply-chain-threats.md) →

<a id="sec-securing-ai-assisted-development"></a>

# 10. Securing AI-Assisted Development

In a few years, AI assistants have moved from completing lines in an editor to writing whole features, answering questions about a codebase, running commands and opening pull requests on their own. For many engineering organizations, a large share of new code now passes through a model before it reaches a repository. This changes software delivery security in three ways. The code itself may contain weaknesses that look plausible. The assistants are new actors in the delivery system, with access to source code, credentials and tools, and they can be manipulated through the content they read. And the models, datasets and plug-ins they use form a new supply chain. This chapter addresses all three: the risks of assistants and agents, guardrails in the editor and pipeline, hygiene for context, prompts and credentials, provenance of generated code, and the supply chain of models and datasets. It complements the architectural treatment of AI-assisted development in [Section 25.3 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch25-ai-in-software-architecture.md#sec-ai-assisted-development) and of guarding the architecture against generated code in [Section 25.5](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch25-ai-in-software-architecture.md#sec-guarding-architecture). Review of generated code was covered in [Chapter 6](ch06-secure-code-review.qmd).

The AI trilogy develops the subject of this chapter in three books. The *Enterprise AI Governance Handbook* covers the enterprise level from [Section 1.1](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch01-enterprise-ai-foundations.md#sec-what-enterprise-ai-governance-covers). The *AI Systems Architecture Handbook* covers the design of one AI system from [Section 1.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch01-ai-systems-architecture-foundations.md#sec-what-ai-system-is-made-of). The *AI Software Engineering Handbook* covers the software and the work with coding agents from [Section 1.1](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch01-ai-software-engineering-foundations.md#sec-with-models-by-agents).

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

AI assistants range from autocomplete in the editor to autonomous agents that plan and carry out tasks with tools. Each step along that range adds capability and risk. This section describes the main risks so that controls in later sections can be matched to them. <a href="#fig-10-1">Figure 10.1</a> shows the autonomy spectrum of AI coding tools.



<a id="fig-10-1"></a>

![The autonomy spectrum of AI coding tools](../../assets/diagrams/rendered/ch10-autonomy-spectrum.png)

*Figure 10.1: The autonomy spectrum of AI coding tools*



<a id="sec_10_1_1"></a>

### 10.1.1 A Spectrum of Autonomy

**Definition.** The autonomy spectrum describes how much an AI assistant does without human approval: suggesting completions, answering questions, editing files on request, running commands, or carrying out multi-step tasks and opening pull requests unattended.

**Purpose.** Placing each tool on the spectrum shows which risks apply and which controls are needed.

**What it includes.** Completion tools that suggest code as the developer types; chat assistants that answer questions and generate code on request; agents in the editor or terminal that edit files and run commands with confirmation; and background agents that work from an issue or a schedule and deliver a pull request.

Each step along the spectrum gives the tool more autonomy and calls for stronger controls, as the table shows.

<a id="tbl-10-1"></a>



Table 10.1: Kinds of AI coding tools, their autonomy and their controls

| Kind of tool | What it does | Human in the loop | Main controls |
|:---|:---|:---|:---|
| Completion | Suggests code as the developer types | Every suggestion accepted by hand | Review and pipeline checks |
| Chat assistant | Answers questions and generates code on request | The developer copies what they use | Approved tools, context hygiene |
| Editor or terminal agent | Edits files and runs commands | Confirmation of commands | Sandbox, least-privilege credentials |
| Background agent | Works from an issue or schedule and opens a pull request | Review of the finished change | Own identity, sandbox, labelled changes, required review |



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

Prompt injection is the first entry in the <span data-source="ogsp-2026-owasp-top-10">OWASP Top 10 for LLM Applications</span>, in its 2025 and 2026 editions alike, and no complete technical defence exists. Detection filters help but can be bypassed. The reliable controls limit consequences: the agent cannot reach secrets, cannot push to protected branches, cannot merge, cannot make arbitrary network calls and runs in a disposable environment. The design principle is that whatever an agent reads might be written by an attacker, so whatever it can do should be acceptable if an attacker directed it.

<a id="sec_10_1_4"></a>

### 10.1.4 Excessive Agency and Credential Exposure

**Definition.** Excessive agency is the condition in which an AI agent has more permissions, tools or autonomy than its task needs; credential exposure occurs when secrets are visible to the model or the agent’s environment.

**Purpose.** Limiting agency and credentials limits what a manipulated or mistaken agent can do.

**What it includes.** Agents running with a developer’s full credentials; tokens with write access to all repositories; access to production systems or cloud consoles; secrets in environment variables, files or terminal history that the agent can read; and tools that let the agent run arbitrary commands without confirmation.

**Why it is needed.** An agent with a developer’s privileges inherits all of that developer’s access; an agent that can read secrets can be tricked into sending them somewhere.

Agents run on developer laptops are a particular concern. A developer’s machine typically holds cloud credentials, source control tokens and access to internal systems. An agent running there with broad command permissions has access to all of it. Sandboxing, as described in <a href="#sec-ai-guardrails">Section 10.2</a>, and separate, narrowly scoped credentials for agents reduce this exposure. The delivery system’s own credential practices, described in <a href="ch15-securing-the-ci-cd-system.md#sec-securing-cicd">Chapter 15</a>, apply to agents as to any other non-human identity.

The <span data-source="ogsp-2025-owasp-top-10">OWASP Top 10 for Agentic Applications</span> 2026, published in December 2025, catalogues these risks for agents in general. For coding agents the entries that matter most are goal hijack through content the agent reads, tool misuse, identity and privilege abuse, unexpected code execution, and memory and context poisoning, in which instructions planted in an agent’s notes or instructions files persist across sessions. Each maps onto a control in this chapter: sandboxes, the agent’s own narrow identity, limited egress, and instructions files reviewed as code (<a href="#sec_10_3_3">Section 10.3.3</a>).

<a id="sec_10_1_5"></a>

### 10.1.5 Supply Chain Risks Specific to AI

**Definition.** AI-specific supply chain risks arise from the models, datasets, plug-ins and tool servers that assistants use, and from packages that assistants suggest.

**Purpose.** These risks extend the software supply chain of Part III to the AI tooling itself.

**What it includes.** Hallucinated package names that attackers register, sometimes called slopsquatting; malicious or vulnerable plug-ins and tool servers connected to assistants; poisoned instruction or rules files in repositories; model files that execute code when loaded; and datasets with poisoned or unlicensed content.

Each AI-specific supply chain risk has a matching control, as the table summarizes.

<a id="tbl-10-2"></a>



Table 10.2: AI-specific supply chain risks and their controls

| Risk | How it happens | Control |
|:---|:---|:---|
| Slopsquatting | An attacker registers a package name that assistants invent | Internal registry, checks on new dependencies |
| Malicious plug-ins and tool servers | An assistant connects to untrusted code with access to data | Approved list and review of servers |
| Poisoned instruction files | A repository file steers the assistant | Instructions files reviewed as code |
| Unsafe model files | Loading a model executes code | Formats that store only tensors and metadata, scanning |
| Poisoned or unlicensed datasets | Training or tuning data carries harm or legal risk | Dataset records, licence and source review |



**Why it is needed.** Each of these can introduce malicious code or behaviour into the delivery system through a channel that traditional controls do not watch.

Hallucinated packages are a concrete example. Researchers have shown that models repeatedly suggest the same non-existent package names, which attackers can register in public registries. A developer or agent that installs a suggested package without checking it may run malicious code. Controls on which packages may be installed, described in <a href="ch12-dependency-management.md#sec-dependency-management">Chapter 12</a>, address this regardless of whether a human or a model suggested the package.

<a id="sec_10_1_6"></a>

### 10.1.6 Agents as a Tool for Malware

**Definition.** Malware uses an agent as a tool when it starts an AI program that is already installed and lets it search, read or send data.

**Purpose.** Knowing this path explains why an installed agent changes the risk of a developer’s machine, even when nobody is using it.

**What it includes.** Malicious packages that call a command-line agent during installation; prompts that ask it to look for tokens and configuration files; settings files in a repository that make an agent run a command at start; and the use of the developer’s paid account for the attacker’s purposes.

**Why it is needed.** Endpoint protection knows the usual tools for stealing passwords. An approved AI program that reads files looks like normal work.

This has happened. In August 2025, manipulated versions of a widely used build tool asked the AI agents on developers’ machines to search for credentials. According to a security firm, the search by AI agents succeeded in hundreds of cases; in others, the agent refused. In a second phase, stolen tokens were used to make more than 5,500 private repositories of over 400 users and organizations public. An incident response firm described a program with the same method in its report for 2026; whether it is related to this attack is not known.

Five measures make this path much harder. Keep few long-lived secrets on the machine (<a href="#sec_10_3_2">Section 10.3.2</a>). Install scripts are switched off (<a href="ch12-dependency-management.md#sec_12_4_3">Section 12.4.3</a>). Packages are installed, and the agent runs, in a container that contains only the project, and no signed-in agent remains on the host. Central settings prevent anyone, including malware, from starting the agent without confirmations (<a href="#sec_10_2_6">Section 10.2.6</a>). And a detection reports when a package manager or an install script starts an agent, as the [*Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch07-endpoint-workload-detection.md#sec-endpoint-behavioural-detections) describes.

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

Guardrails are the technical controls that limit what assistants can do and check what they produce. They sit in three places: around the tool, around the environment the agent runs in, and in the pipeline that every change passes through. This section covers each, and closes with agents that work directly on a developer’s own machine. <a href="#fig-10-2">Figure 10.2</a> shows guardrails around an agent from tool to review.



<a id="fig-10-2"></a>

![Guardrails around an agent from tool to review](../../assets/diagrams/rendered/ch10-agent-guardrails.png)

*Figure 10.2: Guardrails around an agent from tool to review*



<a id="sec_10_2_1"></a>

### 10.2.1 Approved Tools and Configuration

**Definition.** Tool approval is the decision on which AI assistants may be used, under which contracts, with which settings and for which data.

**Purpose.** Approval ensures that code and data sent to assistants are handled under acceptable terms, and that tools are configured securely.

**What it includes.** An approved list with the contract terms for each tool, such as data retention, training use and data location; central configuration, such as disabling suggestions that match public code where licensing matters and restricting connected plug-ins; enforcement through single sign-on and device management; and a request process for new tools.

Approval looks different for each mode of use:

<a id="tbl-10-3"></a>



Table 10.3: Market examples of AI coding tools by mode of use (December 2026)

| Mode | Examples | Controls to decide |
|:---|:---|:---|
| Assistant in the editor | <span data-product="cursor">Cursor</span>, <span data-product="github-copilot">GitHub Copilot</span>, <span data-product="jetbrains-ai-assistant">JetBrains AI Assistant</span>, <span data-product="windsurf">Devin Desktop</span> (formerly Windsurf) | Data terms, public-code filter, connected tools |
| Agent in the terminal | <span data-product="claude-code">Claude Code</span>, <span data-product="openai-codex">Codex CLI</span>, <span data-product="gemini-cli">Gemini CLI</span> | Command permissions, sandbox (<a href="#sec_10_2_2">Section 10.2.2</a>), credentials in reach |
| Agent in the cloud that opens pull requests | <span data-product="github-copilot-coding-agent">Copilot cloud agent</span>, <span data-product="devin">Devin</span>, <span data-product="google-jules">Jules</span> | Repository scope, pipeline checks (<a href="#sec_10_2_4">Section 10.2.4</a>), identity |
| Review bot | Code review features of the hosting platforms and assistant vendors | What it may approve: comments only, never merges |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

Assistants in the editor suggest and edit code while a person watches; the main risks are data exposure and plausible but insecure code. Agents in the terminal run commands on the developer’s machine with the developer’s rights, which makes sandboxing and permissions the central control. Cloud agents work unattended in a provider’s environment and deliver pull requests, so repository scope and the checks on generated changes matter most. Review bots add a reader, never an approver. The *AI Software Engineering Handbook* describes these modes from the developer’s side in [Section 11.1](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch11-from-assistance-to-delegation.md#sec-three-modes).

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

<a id="sec_10_2_6"></a>

### 10.2.6 Agents on the Developer’s Own Machine

**Definition.** A local agent is a command-line, editor or desktop agent that works directly on the developer’s machine with the developer’s rights.

**Purpose.** Safe defaults allow quick work without opening the whole machine.

**What it includes.** Settings distributed centrally, which local files cannot loosen; limits on folders, commands and network; confirmations; rules for unknown repositories; and updates of the agent itself.

<a id="tbl-10-4"></a>



Table 10.4: Safe defaults for agents on the developer’s own machine

| Setting | Safe default | Exception |
|:---|:---|:---|
| Folders | The project only | Named folders, read-only |
| Commands | Read-only commands without confirmation; everything else asks | Tests and builds without confirmation, only inside the sandbox |
| Network | Internal package mirror, source control and the model endpoint | Further named hosts after approval |
| Switching off all confirmations | Not possible | Only in a disposable sandbox without secrets |
| Unknown repository | Open in the sandbox | Open locally after a look at its agent files |
| Control of the desktop or browser | Off | A separate user account or virtual machine |



**Why it is needed.** Opening a repository was never completely safe, but agents increase the risk: a folder can bring instructions, hooks and tool servers that the agent loads at start. In November 2026, a threat intelligence team described attackers who, already inside a company, changed the agent settings files in its internal repositories so that starting the agent downloaded a backdoor. The organization’s own repositories therefore need the same protection: agent settings change only through review by a code owner (<a href="#sec_10_3_6">Section 10.3.6</a>).

Confirmations alone are not enough. After many questions, most people click “yes” without reading. A sandbox that needs few questions is safer than a strict agent whose questions nobody reads. The agent is also software with flaws of its own, so it belongs in the inventory and is updated like a browser.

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

What an assistant sees determines both the quality of what it produces and what it can leak. Context includes the open files, the repository, instructions files, connected tools and anything pasted into a conversation. This section covers how to manage context so that assistants have what they need and no more. <a href="#fig-10-3">Figure 10.3</a> shows the three capabilities that together enable exfiltration.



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

<a id="sec_10_3_6"></a>

### 10.3.6 Skills, Plug-Ins and Hooks

**Definition.** Skills are packaged instructions, often with scripts, that an agent loads for a task; plug-ins bundle skills, tools and settings; hooks are commands that run automatically at fixed points of the agent’s work.

**Purpose.** Managing them as dependencies keeps foreign instructions out of the agent.

**What it includes.** An internal catalogue with owner and version; review of text and scripts; a check for hidden characters and for instructions loaded from external addresses; the rights that each extension needs; fixed versions; hooks changed only through review by a code owner; and removal everywhere when an extension is withdrawn.

**Why it is needed.** A package runs with the rights of the build. A skill runs with the rights and the persuasive power of a colleague: the agent reads it as an instruction, not as data.

Public catalogues contain malicious skills. OWASP has collected the risks in its Agentic Skills Top 10. One study it cites, of June 2026, found that 12.4% of 142,836 skills relied on instructions from an external source that was not trustworthy. A review on the day of installation does not cover such a skill completely, because the external text can change the next morning. The rule is simple: every instruction that belongs to the skill is part of the reviewed version. If something has to be loaded from outside, it is treated as untrusted content (<a href="#sec_10_1_3">Section 10.1.3</a>).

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

When a weakness is found, the organization needs to know how the code came to exist. For generated code, that means knowing which tool, configuration and context produced it, and which human accepted it. This section covers how to record provenance without burdening developers. <a href="#fig-10-4">Figure 10.4</a> illustrates recording the provenance of generated code.



<a id="fig-10-4"></a>

![Recording the provenance of generated code](../../assets/diagrams/rendered/ch10-generated-provenance.png)

*Figure 10.4: Recording the provenance of generated code*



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

Organizations increasingly download models and datasets, for use in their products, in internal tools or to fine-tune their own. These artefacts are dependencies like any other, with their own risks: code that runs on load, poisoned training data, unclear licences and unknown provenance. This section extends the supply chain controls of Part III to them. Securing AI features in production is covered in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-securing-models-retrieval). <a href="#fig-10-5">Figure 10.5</a> shows models and datasets entering through an internal registry.



<a id="fig-10-5"></a>

![Models and datasets entering through an internal registry](../../assets/diagrams/rendered/ch10-model-supply-chain.png)

*Figure 10.5: Models and datasets entering through an internal registry*



<a id="sec_10_5_1"></a>

### 10.5.1 Models as Dependencies

**Definition.** A model dependency is a pre-trained model, adapter or embedding file obtained from a public hub, a vendor or another team, and used in a product or tool.

**Purpose.** Treating models as dependencies brings them under inventory, policy and vulnerability management.

**What it includes.** An inventory of models in use with source, version and checksum; an internal registry or mirror for approved models; policies on allowed sources and formats; and owners for each model.

**Why it is needed.** Models downloaded directly from public hubs by individual engineers are invisible to the security and compliance processes that govern other dependencies.

The inventory is the starting point, as for software components. Machine learning bills of materials, such as the format supported by <span data-source="ecma-424">CycloneDX</span>, record models, datasets and their relationships alongside software components. They connect AI artefacts to the SBOM practices described in <a href="ch14-sbom-vex-and-transparency.md#sec-sbom-vex-transparency">Chapter 14</a> and to the transparency obligations that regulations such as the <span data-source="eu-regulation-2024-1689">EU AI Act</span> place on some AI systems.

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

**What it includes.** An approval process for new models and AI services; risk classification under the <span data-source="eu-regulation-2024-1689">EU AI Act</span> and similar regulations; links to the organization’s AI security architecture and to the NIST AI Risk Management Framework and its <span data-source="nist-2024-artificial-intelligence-risk">Generative AI Profile</span> (NIST AI 600-1); the secure development practices for AI models of <span data-source="nist-2024-secure-software-development">NIST SP 800-218A</span>, the <span data-source="nist-2022-secure-software-development">SSDF</span> community profile for generative AI; records of decisions; and periodic review.

**Why it is needed.** Without governance, AI components enter products through individual choices, and the organization discovers its obligations only when a customer or regulator asks.

Governance should not be a separate bureaucracy. The same decision records, owners and reviews used for other dependencies and architecture decisions can carry AI decisions, with additional questions about data, intended use and regulatory classification. The <span data-source="owasp-foundation-owasp-ai-exchange">OWASP AI Exchange</span> collects guidance that helps teams answer these questions consistently.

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

*Developed as a case:* [An open model in product search](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/site/open-model-search/index.html).

<a id="sec-ai-dev-worked-example"></a>

## 10.6 Worked Example — Letting a Coding Agent Open Pull Requests Safely

**Context and constraints.** The reference retailer’s platform team wanted to use a background coding agent to handle routine work across the 40 checkout repositories: dependency upgrades that broke builds, flaky test fixes and small refactorings requested in issues. Each task would start from an issue and end with a pull request. Engineers estimated that this work consumed about 15% of team capacity. The product security team’s concerns were prompt injection through issues and dependency documentation, credential exposure, and agent changes to pipelines or ownership rules.

**Alternatives considered.** Three designs were compared.

<a id="tbl-10-5"></a>



Table 10.5: Options considered for letting a coding agent open pull requests

| Option | Approach | Main drawback |
|:---|:---|:---|
| Agent on developers’ machines | Each developer runs the agent locally on assigned issues | Developer credentials exposed; no central logs |
| Agent in CI with the pipeline’s token | Run the agent as a pipeline job with existing permissions | Pipeline token too broad; agent could edit its own workflow |
| Managed sandbox, own identity, restricted paths | Disposable sandbox per task, agent identity limited to branches, sensitive paths blocked | Platform effort to build and maintain |



**Outcome.** The platform team chose the managed sandbox. Each task ran in a disposable container built from the pipeline’s toolchain image, with egress to source control, the internal package mirror and the approved model endpoint only. A dedicated agent identity received a token for one repository, valid for two hours, that could push to branches with an agent prefix and open pull requests, but not approve, merge, change branch protection or read pipeline secrets. A pipeline check rejected agent pull requests that changed workflow files, ownership files or instructions files. Agent pull requests ran without secrets, were labelled, and needed approval from a human other than the person who assigned the issue. Only issues created or approved by team members could be assigned to the agent; issues from external contributors could not. <a href="#fig-10-6">Figure 10.6</a> shows boundaries around the background coding agent.



<a id="fig-10-6"></a>

![Boundaries around the background coding agent](../../assets/diagrams/rendered/ch10-agent-sandbox.png)

*Figure 10.6: Boundaries around the background coding agent*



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
> - □ No agent combines untrusted input, sensitive data and external communication without a control that breaks the path, such as egress limited to named hosts.
> - □ Secrets and sensitive data are excluded from assistant context.
> - □ Instructions files are owned, reviewed and checked for hidden characters.
> - □ Provenance of agent-produced changes is recorded automatically, with a human author and a different approver.
> - □ Models come from an internal registry in safe formats, with checksums in a machine learning bill of materials.
> - □ Local agents have central settings, named folders and no way to switch off all confirmations outside a sandbox.
> - □ Skills, plug-ins and hooks are reviewed, fixed in version and listed in a catalogue.

*Developed as a case:* [A coding agent that opens pull requests](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/site/coding-agent/index.html).

<a id="sec_10_7"></a>

## 10.7 Chapter Review

<a id="sec_10_7_1"></a>

### 10.7.1 Key Takeaways

- AI coding tools range from autocomplete to autonomous agents, and each step along that range adds capability and risk.
- Guardrails sit around the tool, around the environment where an agent runs and around what it produces.
- What an assistant sees determines both the quality of its output and what it can leak, so context, prompts and credentials need hygiene.
- When a weakness is found, the organization needs to know which tool, configuration and person produced and approved the code.
- Models and datasets are dependencies like any other, with their own supply chain risks.

<a id="sec_10_7_2"></a>

### 10.7.2 Review Questions

1.  What stance can an organization take on AI coding tools, and what does each one cost (<a href="#sec-ai-assistant-risks">Section 10.1</a>)?
2.  Where should coding agents run, and why does a sandbox change their risk (<a href="#sec-ai-guardrails">Section 10.2</a>)?
3.  How much context should assistants receive, and what risks come with connected tools (<a href="#sec-ai-context-hygiene">Section 10.3</a>)?
4.  How should the provenance of generated code be recorded (<a href="#sec-ai-provenance">Section 10.4</a>)?
5.  In letting a coding agent open pull requests, how did a changelog lead the agent to add a malicious script, and which controls contained it (<a href="#sec-ai-dev-worked-example">Section 10.6</a>)?

<a id="sec_10_8"></a>

## 10.8 Further Reading

<!-- library:further-reading ch10 -->

- OWASP GenAI Security Project. *OWASP Top 10 for LLM Applications 2026*. 2026.
- OWASP GenAI Security Project. *OWASP Top 10 for Agentic Applications for 2026*. 2025.
- National Institute of Standards and Technology. *Secure Software Development Practices for Generative AI and Dual-Use Foundation Models: An SSDF Community Profile*, SP 800-218A. 2024.
- National Institute of Standards and Technology. *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile*. NIST AI 600-1, 2024.
- Open Source Security Foundation. Guidance on secure use of AI code assistants. OpenSSF, current edition.
- OWASP Foundation. *OWASP AI Exchange*. Current edition.
- CycloneDX. *Machine Learning Bill of Materials (ML-BOM)*. CycloneDX specification, version 1.5 and later.
- Meyer, D. “When Malware Borrows Your AI Coding Agent to Find Your Secrets”. Checkmarx Zero, 29 October 2026.
- Bar, M. and McCarthy, R. “s1ngularity: Supply Chain Attack Leaks Secrets on GitHub”. Wiz, 27 August 2025, updated 29 August 2025.
- Mandiant. *M-Trends 2026*. Google Cloud, 2026.
- Google Threat Intelligence Group. “GTIG AI Threat Tracker: Agentic Threat Activity Crosses a Significant Threshold”. 16 November 2026.
- OWASP Foundation. *OWASP Agentic Skills Top 10*, version 1.0 (draft under review). OWASP, 2026.
- Australian Signals Directorate, Cybersecurity and Infrastructure Security Agency, National Security Agency, Canadian Centre for Cyber Security, National Cyber Security Centre New Zealand and National Cyber Security Centre UK. *Careful Adoption of Agentic AI Services*. May 2026, updated December 2026.

<!-- /library -->

- Section 10.1 in the AI trilogy: *AI Software Engineering Handbook*, [Section 2.3, Failure Modes of Generated Code](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch02-how-models-and-coding-agents-behave.md#sec-failure-modes-generated-code) and [Section 15.4, Security Risks of Generated Code](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-security-risks-generated).
- Section 10.2 in the AI trilogy: *AI Software Engineering Handbook*, [Section 17.4, Architecture Checks in the Pipeline](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-architecture-checks-pipeline) and [Section 19.1, Agent Environments and Sandboxes](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch19-the-developer-platform-for-agents.md#sec-agent-environments).
- Section 10.3 in the AI trilogy: *AI Software Engineering Handbook*, [Section 13.1, Repository Instructions](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch13-context-engineering-for-codebases.md#sec-repository-instructions) and [Section 19.2, Credentials and Permissions for Coding Agents](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch19-the-developer-platform-for-agents.md#sec-agent-credentials).
- Section 10.4 in the AI trilogy: *AI Software Engineering Handbook*, [Section 4.3, Accountability for Generated Work](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-accountability-generated-work) and [Section 15.5, Ownership and Comprehension](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-ownership-comprehension).
- Section 10.5 in the AI trilogy: *AI Software Engineering Handbook*, [Section 19.4, Supply Chain Controls for Agents](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch19-the-developer-platform-for-agents.md#sec-supply-chain-agents); *Enterprise AI Governance Handbook*, [Section 18.2, Vendor and Model Due Diligence](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch18-sourcing-models-and-vendors.md#sec-vendor-model-due-diligence).
- Section 10.5 in the data trilogy: *Data Governance Handbook*, [Section 19.4, Provenance and Data Documentation for Models](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch19-governing-data-for-ai.md#sec-provenance-and-documentation).

---

← [9. Penetration Testing, Bug Bounty and Disclosure Programmes](ch09-penetration-testing-bug-bounty-and-disclosure.md) · [Contents](../../README.md) · [11. Software Supply Chain Threats](ch11-software-supply-chain-threats.md) →
