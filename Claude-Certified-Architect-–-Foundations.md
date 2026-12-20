# CCAR-F Study Notes – ShopAssist
## Concepts, Why They Matter, Where They Are Used, and End-to-End Workflows

# 1. Agentic Architecture – The Support Agent

## 1.1 Agentic Loop

### What is it?

An agentic loop allows an AI model to decide whether it can answer a request directly or needs to use a tool.

The application executes the tool request and returns the result to the model. The model can then decide whether to call another tool or produce a final response.

```mermaid
flowchart TD
    A[User Request] --> B[Claude / Agent]
    B --> C{Tool required?}
    C -->|Yes| D[Tool Request]
    D --> E[Application Executes Tool]
    E --> F[Tool Result]
    F --> B
    C -->|No| G[Final Response]
    G --> H[User]
```

### Why is it required?

A language model cannot automatically access business systems or perform real-world operations just because it understands a request.

The agentic loop connects model reasoning with application capabilities.

It enables the model to:
- Retrieve order details.
- Check customer information.
- Request a refund.
- Escalate a case.
- Use tool results to decide the next step.

### Where is it used?

In ShopAssist:

A customer says, "I received a damaged coffee machine. Please refund my order."

The agent may:
1. Retrieve the customer.
2. Verify the order.
3. Check the return policy.
4. Request a refund.
5. Communicate the result.

The same pattern is used in customer-support agents, banking assistants, travel agents, coding agents, and enterprise automation.

## 1.2 Manual Agentic Loop vs Agent SDK

| Manual implementation | Agent SDK |
|---|---|
| Application manages message history | SDK manages conversation flow |
| Application detects tool requests | SDK handles tool orchestration |
| Application executes tools | SDK provides an execution framework |
| Application sends results back | SDK manages the interaction |
| More implementation control | Less orchestration boilerplate |

### Why is this distinction required?

An architect must understand what the framework automates and what remains the application's responsibility.

Using an SDK does not remove the need for:
- Authorization.
- Input validation.
- Business-rule enforcement.
- Error handling.
- Audit logging.
- Human approval.

### Where is it used?

- Manual loops are useful when building custom orchestration or learning how tool calling works internally.
- An Agent SDK is useful when building production agent applications with managed conversation and tool-execution workflows.

## 1.3 Stop Reasons

| Stop reason | Meaning |
|---|---|
| `tool_use` | Model requested a tool |
| `end_turn` | Model completed its response |
| `max_tokens` | Output reached the token limit |
| `stop_sequence` | Configured stop sequence was reached |
| `pause_turn` | Model paused its turn |
| `refusal` | Model refused the request |

### Why is it required?

The application needs to understand why the model stopped generating.

For example, if the application treats every response as a final answer, it may fail to execute a requested tool.

### Where is it used?

In the agent orchestration loop, response handling, error handling, and retry logic.

**Important distinction:**
- `content[].type == "tool_use"` identifies a tool-use content block.
- `stop_reason == "tool_use"` indicates why the model stopped generating.

## 1.4 Tool Design

ShopAssist uses these tools:

| Tool | Responsibility |
|---|---|
| `get_customer` | Retrieve customer information |
| `lookup_order` | Retrieve order information |
| `process_refund` | Process a refund |
| `escalate_to_human` | Escalate a case |

### Why is tool design required?

The model needs controlled access to external capabilities.

Well-designed tools:
- Reduce ambiguity.
- Limit the operations an agent can perform.
- Make inputs and outputs predictable.
- Support validation and testing.
- Reduce the chance of unintended actions.

### Where is it used?

At the boundary between the AI agent and backend services.

For example:
- `lookup_order` can call an Order Service.
- `process_refund` can call a Refund Service.
- `get_customer` can call a Customer Service.

A tool should represent a clear business capability rather than expose an unrestricted backend operation.

## 1.5 Verification Gate

Before processing a refund, the application must verify the customer and order.

Rules:
1. Exactly one customer must match.
2. The requested customer ID must match the verified customer ID.
3. Multiple matches must result in a request for additional identification.
4. The application must never guess the customer's identity.

### Why is it required?

An AI model can misunderstand a request or select incorrect information.

A wrong customer or order could cause:
- An unauthorized refund.
- Exposure of another customer's information.
- Incorrect financial transactions.
- Compliance and audit problems.

A prompt instruction alone is not a sufficient security boundary.

### Where is it used?

Between the agent's tool request and the actual execution of sensitive operations.

The application should enforce verification before order access or refund processing.

## 1.6 Hooks

Hooks allow the application to run logic around tool execution.

| Hook | Execution point | Example |
|---|---|---|
| `PreToolUse` | Before a tool executes | Block a refund above $500 |
| `PostToolUse` | After a tool executes | Normalize timestamps and trim output |

### Why are hooks required?

Prompts influence model behavior, but hooks allow deterministic checks around tool execution.

They are useful for:
- Policy enforcement.
- Input inspection.
- Output normalization.
- Security checks.
- Logging and observability.

### Where are they used?

At the agent-tool execution boundary.

**PreToolUse example:**

- Inspect the requested refund.
- Check the refund amount.
- Block an amount above $500.
- Return a reason so the agent can escalate to a human.

**PostToolUse example:**

- Normalize timestamps.
- Normalize status values.
- Remove unnecessary fields.
- Return a smaller tool result.

Hooks do not independently choose the next tool or generate the final response.

## 1.7 Human Escalation

Escalation should be based on business conditions, not simply the customer's emotional tone.

Examples:
- Customer explicitly requests a human.
- Policy exception requires approval.
- A case cannot be resolved safely.
- Customer identity cannot be established.
- An operation requires human authorization.

### Why is it required?

Not every business decision should be automated.

Human escalation provides a safe path when the agent reaches a policy, authorization, or operational boundary.

### Where is it used?

In customer support, financial transactions, refunds, insurance claims, and other workflows where exceptions require human judgment.

## 1.8 Long Conversations and Context Management

Conversation history is not a reliable database.

Progressive summarization can lose:
- Exact refund amounts.
- Order dates.
- Transaction status.
- Customer preferences.
- Verification results.

Maintain a separate structured case-facts block.

Example:

```json
{
  "customer_id": "CUST-1001",
  "order_id": "ORD-1001",
  "refund_amount": 89.00,
  "refund_status": "processed",
  "refund_id": "REF-1001",
  "customer_preference": "refund to original card"
}
```

### Why is it required?

Summaries preserve general meaning but may omit exact business facts.

For financial and operational decisions, losing one digit or date can lead to an incorrect action.

### Where is it used?

In long-running customer conversations, multi-turn agents, support case management, and workflows that may be interrupted and resumed.

Keep exact facts separate from conversational summaries and inject relevant case facts into subsequent requests.

## 1.9 Reducing Tool Output

For an order lookup, the agent may only need:
- Order status.
- Items.
- Amount.
- Delivery date.
- Return window.

### Why is it required?

Large tool responses consume context and introduce irrelevant information.

Smaller outputs improve:
- Context efficiency.
- Decision quality.
- Response clarity.
- Processing efficiency.

### Where is it used?

In `PostToolUse` hooks, API response mapping, tool adapters, and service integration layers.

---

# 2. Multi-Agent Architecture

## 2.1 Multi-Agent System

A multi-agent system uses multiple specialized agents to complete a larger task.

A coordinator delegates work to specialist agents, receives their results, and combines the findings.

```mermaid
flowchart TD
    U[User Request] --> C[Coordinator Agent]
    C --> W[Web Research Agent]
    C --> D[Document Analysis Agent]
    C --> S[Synthesis Agent]
    C --> R[Reporting Agent]
    W --> C
    D --> C
    C --> S
    S --> C
    C --> R
    R --> C
    C --> F[Final Response]
```

### Why is it required?

One agent handling a large task may have to perform too many different activities.

Specialized agents can focus on:
- Research.
- Document analysis.
- Data extraction.
- Validation.
- Synthesis.
- Reporting.

This improves separation of responsibilities and makes complex workflows easier to manage.

### Where is it used?

In enterprise research, document processing, software analysis, customer support, and multi-step business automation.

## 2.2 Prompt Chaining vs Dynamic Decomposition

| Prompt chaining | Dynamic decomposition |
|---|---|
| Predetermined sequence | Tasks selected based on the request |
| Suitable for predictable workflows | Suitable for adaptive workflows |
| Steps known in advance | Coordinator decides what work is needed |
| Easier to control | More flexible |

### Why is the distinction required?

The architect must select an orchestration pattern appropriate to the problem.

A fixed workflow does not need the complexity of dynamic delegation.

A complex research task may require the coordinator to decide which specialists are needed after understanding the request.

### Where is it used?

- Prompt chaining: document validation followed by classification and response generation.
- Dynamic decomposition: research involving multiple sources, unknown dependencies, or changing investigation requirements.

## 2.3 Coordinator Responsibilities

The coordinator should:

1. Understand the user request.
2. Break the request into smaller tasks.
3. Select appropriate specialist agents.
4. Delegate independent tasks.
5. Collect results.
6. Identify missing or conflicting information.
7. Request additional research when needed.
8. Produce the final response.

### Why is it required?

Without a coordinator, the system can become a collection of disconnected agents with no clear ownership of the final outcome.

### Where is it used?

At the orchestration layer of a multi-agent application.

The coordinator owns the overall workflow. Subagents perform focused tasks.

## 2.4 Agent Definitions

An agent definition generally includes:

| Field | Purpose |
|---|---|
| `description` | Helps the coordinator select the agent |
| `prompt` | Defines the agent's role and instructions |
| `tools` | Defines available tools |
| `model` | Optional model selection |

### Why is it required?

The system needs a clear way to understand each agent's responsibilities and capabilities.

A description helps selection. The prompt establishes behavior. The tool list defines available capabilities.

### Where is it used?

When defining specialist agents in an Agent SDK or another multi-agent orchestration framework.

## 2.5 Least Privilege for Agents

Example:

| Agent | Appropriate capabilities |
|---|---|
| Web research agent | Search and retrieve web information |
| Document analysis agent | Read and analyze documents |
| Synthesis agent | Compare and combine findings |
| Reporting agent | Generate the final report |

### Why is it required?

Giving every agent every tool increases the potential impact of mistakes and makes responsibilities unclear.

Least privilege reduces unnecessary access and improves control.

### Where is it used?

In agent definitions, tool permissions, MCP server access, API authorization, and enterprise security design.

A tool list limits available capabilities; it does not necessarily define execution order.

## 2.6 Isolated Context

A subagent starts with its own context. It does not automatically know the coordinator's entire conversation history.

Every task prompt must include:
- Objective.
- Relevant facts.
- Required output.
- Constraints.
- Quality criteria.

### Why is it required?

A specialist cannot reliably perform a task if important information exists only in another agent's conversation.

### Where is it used?

Whenever the coordinator delegates work to an isolated subagent.

## 2.7 Structured Handoffs

Example:

```json
{
  "status": "completed",
  "findings": [
    {
      "claim": "Refund eligibility is checked in RefundPolicy",
      "source": "src/refund/RefundPolicy.java",
      "evidence": "isEligible method",
      "confidence": "high"
    }
  ],
  "open_questions": []
}
```

### Why is it required?

Unstructured responses make it difficult to:
- Validate findings.
- Compare results.
- Track missing evidence.
- Handle failures.
- Pass information between agents.

### Where is it used?

At the boundary between subagents and the coordinator, especially in research, analysis, and reporting workflows.

## 2.8 Parallel and Sequential Execution

Independent tasks can run in parallel.

Example:
- Web research.
- Internal document analysis.

Synthesis waits until the required findings are available. Reporting generally follows synthesis.

```mermaid
flowchart TD
    A[Coordinator] --> B[Web Research]
    A --> C[Document Analysis]
    B --> D[Collect Findings]
    C --> D
    D --> E[Synthesis]
    E --> F[Reporting]
    F --> G[Final Response]
```

### Why is it required?

Parallel execution reduces unnecessary waiting when tasks do not depend on each other.

Sequential execution preserves dependencies when one task requires another task's result.

### Where is it used?

In research workflows, independent API calls, document analysis, and multi-stage report generation.

## 2.9 Failure Handling

For transient failures:
- Retry once or twice when appropriate.
- Use an alternative query or source if necessary.

For unrecoverable failures, return:
- Failure type.
- Query attempted.
- Partial findings.
- Alternative approach.

### Why is it required?

One failed subagent should not automatically destroy the entire workflow.

The coordinator needs to distinguish between:
- A successful task with no findings.
- A failed task.
- A partially completed task.

### Where is it used?

In distributed agent workflows, external API integrations, web research, and document-processing pipelines.

## 2.10 Evidence and Source Mapping

Important claims should have supporting evidence.

Maintain:
- Claim.
- Source URL or document.
- Page or relevant excerpt.
- Publication date.
- Research method.

### Why is it required?

A coordinator must not turn an unsupported statement into a verified conclusion.

Source mapping enables traceability, validation, and correction.

### Where is it used?

In enterprise research, compliance reports, technical analysis, financial research, and decision-support systems.

When sources disagree, preserve the conflicting values and their sources. Do not silently average or select one.

## 2.11 ShopAssist Multi-Agent Example

Scenario:

A customer reports that a lamp was delivered 45 days ago for $60, but the customer was charged twice.

Possible decomposition:

- Order agent: retrieve order and delivery information.
- Billing agent: inspect the two charges.
- Coordinator: combine findings and decide the response.

### Why is this design required?

Order information and billing information belong to different business capabilities.

Specialized agents can retrieve relevant facts without giving the coordinator unrestricted access to all backend tools.

### Where is it used?

In systems where business responsibilities are distributed across multiple services or data sources.

**Important:** The educational mock implementation does not perform a real refund.

---

# 3. Claude Code Configuration and Workflow

## 3.1 Built-in Tools

| Tool | Purpose |
|---|---|
| Grep | Search text inside files |
| Glob | Find files by name or path pattern |
| Read | Read file contents |
| Edit | Make targeted changes |
| Write | Create or replace complete files |
| Bash | Execute shell commands |

### Why are they required?

An AI coding assistant needs controlled capabilities to understand and modify a repository.

Each tool has a distinct responsibility. Selecting the correct tool avoids unnecessary repository exploration or accidental file replacement.

### Where are they used?

During code exploration, debugging, implementation, test execution, and repository maintenance.

## 3.2 Explore a Large Codebase

Use a systematic exploration process:

1. Start from the entry point.
2. Search for the relevant handler.
3. Read the identified file.
4. Follow imports and method calls.
5. Locate shared helpers.
6. Find all callers.
7. Inspect relevant tests.

```mermaid
flowchart TD
    A[Requirement] --> B[Grep Entry Point]
    B --> C[Read Handler]
    C --> D[Follow Imports]
    D --> E[Find Shared Helper]
    E --> F[Search All Callers]
    F --> G[Inspect Tests]
    G --> H[Report Findings]
```

### Why is it required?

Large repositories may contain thousands of files. Reading everything is inefficient and consumes context.

A targeted exploration strategy identifies the relevant execution path with less unnecessary information.

### Where is it used?

When joining an unfamiliar codebase, investigating defects, tracing business logic, or planning a refactoring.

## 3.3 Wrapper Modules

A wrapper may hide the underlying payment provider.

For example, a module may export:
- Full refund.
- Partial refund.
- Void charge.

Read the wrapper first, identify all exported functions, and search for every caller.

### Why is it required?

Searching only one implementation may miss other execution paths that affect the same business operation.

### Where is it used?

When investigating shared libraries, service adapters, payment integrations, and code that exposes multiple operations through a common interface.

## 3.4 Explore Subagent

Use Explore for broad, noisy codebase discovery.

Benefits:
- Searches in a separate context.
- Reads many files without flooding the main conversation.
- Returns concise findings.
- Preserves the main context for decisions and implementation.

### Why is it required?

Large exploration results can bury important earlier findings in the main conversation.

A separate exploration context reduces that problem.

### Where is it used?

For broad module mapping, dependency discovery, and tracing unfamiliar processes. It is unnecessary for a small change in a known file.

## 3.5 Concrete Examples Before Implementation

When requirements are ambiguous, provide exact input/output examples.

Example migration requirements:

| Input | Expected output |
|---|---|
| `$12` | `1200` cents |
| Status code `7` | `refunded` |
| Ambiguous date | Correctly disambiguated date |

### Why is it required?

Natural-language descriptions can be interpreted differently.

Concrete examples turn an abstract requirement into observable expected behavior.

### Where is it used?

In data migration, API transformations, validation rules, formatting, business calculations, and unfamiliar domains.

## 3.6 Tests First

Before implementation:

1. Define expected behavior.
2. Write normal-case tests.
3. Add edge-case tests.
4. Add performance expectations where necessary.
5. Implement the solution.
6. Run tests.
7. Fix exact failures.
8. Rerun tests.

Example edge cases:
- Zero refund amount.
- Unknown status code.
- Null delivery date.
- Invalid date.
- Large input dataset.

A null delivery date must remain null if that is the expected business behavior. Never replace it with today's date merely to complete the migration.

### Why is it required?

Tests make requirements executable and provide a repeatable way to detect regressions.

### Where is it used?

In feature development, refactoring, migration, bug fixing, and CI pipelines.

## 3.7 Report Exact Test Failures

Report:
- Exact input.
- Expected output.
- Actual output.
- Failing test name.

### Why is it required?

Precise failure information helps identify the actual defect rather than encouraging random changes.

### Where is it used?

During debugging, test-driven development, code review, and AI-assisted implementation.

## 3.8 Interview Before Implementation

When the domain is unfamiliar, ask Claude Code to interview the developer before coding.

Example cache questions:
- When should cached order data become stale?
- Should a refund invalidate the cache immediately?
- What happens if the cache is unavailable?
- Should the application bypass the cache and query the order service?

### Why is it required?

Missing requirements often cause more defects than incorrect syntax.

The interview helps expose assumptions and failure scenarios before implementation begins.

### Where is it used?

In unfamiliar domains, architectural changes, cache design, migration planning, and systems with important business constraints.

## 3.9 Group Related Changes

Group interdependent issues into one change.

Example:

A cache key currently uses only an order ID, but the lookup also checks customer ID. The cache key and refund invalidation logic must be corrected together.

Independent issues, such as a log typo or missing test import, can be handled separately.

### Why is it required?

Related changes must remain consistent. Independent changes are easier to review and verify separately.

### Where is it used?

During code review, defect correction, refactoring, and AI-assisted implementation.

---

# 4. Claude Code Sessions and Context Management

## 4.1 Resume vs New Session

| Resume existing session | Start a new session |
|---|---|
| Previous context remains useful | Previous context is mostly stale |
| Few files changed | Major refactoring occurred |
| Re-read changed files | Re-explore current code |
| Continue existing work | Start from a verified summary |

### Why is it required?

Development work often continues across multiple days.

The architect must decide whether previous conversation context remains reliable or whether the codebase needs fresh exploration.

### Where is it used?

When continuing long-running implementation, debugging, migration, and architecture tasks.

## 4.2 Session Forking

A session fork creates an independent conversation branch from an existing point.

Example:

- Option 1: keep calculation in the existing module.
- Option 2: move calculation to a shared module.

Important:
- Each branch has independent conversation history.
- The original session remains unchanged.
- A session fork does not clone the filesystem.
- Both branches can refer to the same working directory.

### Why is it required?

It allows architectural alternatives to be explored from the same starting context without mixing their discussion.

### Where is it used?

When comparing designs, implementation strategies, migration approaches, or alternative solutions.

For a fair comparison, ask both branches to prepare plans without editing the same files simultaneously.

## 4.3 Session Fork vs Skill Fork

| Session fork | Skill fork |
|---|---|
| Copies existing conversation context | Runs in isolated context |
| Creates an independent conversation branch | Starts without main session history |
| Useful for comparing approaches | Useful for isolating a focused workflow |

### Why is the distinction required?

Both concepts provide isolation, but they solve different problems.

### Where is it used?

Use session forks for independent design alternatives. Use skill forks when a reusable workflow should execute without flooding the main context.

## 4.4 Context Degradation

Symptoms:
- Generic answers instead of actual class names.
- Contradictions with earlier findings.
- Incorrect file paths.
- Repeated exploration.
- Loss of exact numbers and decisions.

### Why is it required to understand this?

Long conversations accumulate search results, file contents, and tool outputs.

Important findings can become difficult to retrieve accurately.

### Where is it encountered?

In large codebase exploration, multi-day implementation, long debugging sessions, and multi-step agent workflows.

## 4.5 Scratchpad

Create a project scratchpad to preserve important findings.

Example:

```markdown
# ShopAssist Exploration Notes

## Refund eligibility
- Class: RefundPolicy
- Responsibility: Determines refund eligibility
- Source: src/refund/RefundPolicy.java

## Tests
- Damaged-item tests exist.
- Missing-photo scenario requires additional validation.

## Open questions
- Is eligibility checked in more than one place?
```

### Why is it required?

Conversation context can change or be compacted. A file on disk provides a durable record of important findings.

### Where is it used?

During long investigations, multi-day tasks, complex refactoring, and development that may be interrupted.

## 4.6 Compact

Recommended sequence:

1. Update the scratchpad.
2. Compact the conversation.
3. Re-read the scratchpad.
4. Continue implementation.

### Why is it required?

Compaction reduces conversation context, but it may omit exact details.

The scratchpad preserves important facts before the conversation is compressed.

### Where is it used?

When a long Claude Code or agent session needs more context capacity to continue working.

## 4.7 Multi-Day Tasks and Durable Agent State

For a large migration, divide the work into:

1. Discovery.
2. Design.
3. Migration.

Each agent should persist its state in a file containing:
- Task.
- Status.
- Findings.
- Changed files.
- Next step.

The coordinator should maintain a manifest.

Example:

| Agent | State file | Status |
|---|---|---|
| Test discovery | `test-agent-state.md` | completed |
| Dependency mapping | `dependency-agent-state.md` | in progress |
| Migration planning | `migration-agent-state.md` | not started |

### Why is it required?

Conversation history is not a reliable recovery mechanism for long-running work.

Persisted state allows the workflow to continue after interruption without repeating every completed task.

### Where is it used?

In multi-day refactoring, service migration, large codebase analysis, and long-running multi-agent workflows.

---

# 5. Team Configuration

## 5.1 Configuration Scope

| Configuration | Scope |
|---|---|
| User-level `~/.claude/CLAUDE.md` | Personal preferences |
| Project `CLAUDE.md` | Shared project instructions |
| `.claude/rules/` | Reusable, optionally path-scoped rules |
| `.claude/commands/` | Shared slash commands |
| Skills | Reusable task workflows |
| `.mcp.json` | Project MCP server configuration |

### Why is it required?

Without clear configuration boundaries, team members may get different behavior from the same repository.

Configuration scope establishes which instructions are personal and which are shared.

### Where is it used?

In individual developer environments, shared repositories, team workflows, and CI environments.

## 5.2 User-Level vs Project-Level CLAUDE.md

Personal preferences belong in user-level configuration.

Shared team conventions belong in project-level `CLAUDE.md`.

### Why is it required?

Instructions that exist only in one developer's home directory may not be available to other developers or CI.

### Where is it used?

When standardizing coding conventions, test practices, architecture rules, and repository-specific workflows.

## 5.3 Path-Scoped Rules

Example:

```markdown
---
paths:
  - "**/*Test.java"
  - "**/*Tests.java"
---

# Test conventions

- Follow project test naming conventions.
- Use the approved mocking framework.
- Include edge-case tests.
```

### Why is it required?

A rule may apply only to a particular file type or part of the repository.

Path-scoped rules avoid duplicating the same instructions in many directories.

### Where is it used?

For test conventions, frontend-specific instructions, database migration rules, and module-specific coding standards.

## 5.4 Import Shared Instructions

Example:

```markdown
@../shared/money-handling.md
```

### Why is it required?

Duplicating the same standard in multiple files causes drift.

A shared instruction file creates one source of truth.

### Where is it used?

When several modules share the same money-handling, security, testing, or architecture conventions.

## 5.5 Shared Slash Commands

Commands stored in a developer's home directory are personal.

Commands stored in the repository's `.claude/commands` directory can be shared through version control.

### Why is it required?

A shared command gives team members a consistent, repeatable workflow.

### Where is it used?

For release notes, code review, test generation, documentation, and repository-specific automation.

## 5.6 Skills

Skills provide reusable task workflows.

Important concepts:
- `context: fork` runs a skill in an isolated context.
- `argument-hint` communicates expected input.
- `allowed-tools` controls tool availability according to the course's configuration example.

### Why is it required?

Skills package repeatable procedures so developers do not need to recreate detailed instructions every time.

### Where is it used?

In log analysis, release preparation, code review, migration checks, and other repeatable engineering tasks.

## 5.7 CI Configuration

CI environments may not have a developer's home directory or personal configuration.

Shared instructions, commands, skills, and MCP configuration should be available in the repository.

Example:

```json
{
  "env": {
    "GITHUB_TOKEN": "${GITHUB_TOKEN}"
  }
}
```

### Why is it required?

A workflow that works only on one developer's machine is not reproducible.

Repository-level configuration helps standardize behavior across developers and automation environments.

### Where is it used?

In CI pipelines, shared development environments, team repositories, and automated code workflows.

Never hardcode API keys or commit secrets.

---

# 6. Complete End-to-End Workflow – Connecting All Concepts

This section connects the concepts from the entire course into one ShopAssist engineering lifecycle.

## 6.1 Workflow A: Customer Request to Final Response

```mermaid
flowchart TD
    U[Customer Request] --> A[ShopAssist Application]
    A --> C[Claude Agent]
    C --> D{Tool required?}
    D -->|No| F[Generate Final Response]
    D -->|Yes| T[Tool Request]
    T --> V[Verification Gate]
    V --> X{Verification passed?}
    X -->|No| Q[Ask for More Information or Reject]
    X -->|Yes| P[PreToolUse Hook]
    P --> B{Business Policy Passed?}
    B -->|No| H[Human Escalation]
    B -->|Yes| E[Execute Tool]
    E --> O[Order or Customer Service]
    E --> R[Refund Service]
    O --> N[Tool Result]
    R --> N
    N --> PO[PostToolUse Hook]
    PO --> CF[Update Structured Case Facts]
    CF --> C
    H --> F
    Q --> F
    C --> F
    F --> U
```

**Why this workflow is required:**

It shows that an agentic application is not simply an LLM connected to tools.

It includes application-level verification, policy checks, service execution, result processing, context management, and escalation.

**Where it is used:**

The complete ShopAssist customer-support flow, especially operations involving customer data and financial transactions.

## 6.2 Workflow B: Multi-Agent Research and Decision-Making

```mermaid
flowchart TD
    U[Complex User Request] --> C[Coordinator]
    C --> P[Decompose Task]
    P --> W[Web Research Agent]
    P --> D[Document Analysis Agent]
    W --> WR[Structured Web Findings]
    D --> DR[Structured Document Findings]
    WR --> V[Coordinator Validates Results]
    DR --> V
    V --> F{Findings Complete?}
    F -->|No| G[Identify Research Gap]
    G --> P
    F -->|Yes| S[Synthesis Agent]
    S --> E[Evidence and Conflict Checks]
    E --> R[Reporting Agent]
    R --> O[Final Report]
```

**Why this workflow is required:**

It separates independent research from synthesis and reporting.

The coordinator can identify gaps, preserve partial results, and ensure that final claims are supported by evidence.

**Where it is used:**

Enterprise research, technical due diligence, multi-document analysis, and complex customer-support investigations.

## 6.3 Workflow C: Claude Code – From Requirement to Tested Implementation

```mermaid
flowchart TD
    R[Requirement] --> I[Interview Developer]
    I --> S[Clarify Requirements]
    S --> E[Explore Repository]
    E --> X[Use Grep Glob Read]
    X --> P[Create Scratchpad]
    P --> D[Design Solution]
    D --> T[Write Tests First]
    T --> C[Implement with Edit or Write]
    C --> B[Run Tests with Bash]
    B --> V{All Tests Pass?}
    V -->|No| F[Inspect Exact Failure]
    F --> C
    V -->|Yes| Q[Review Changes]
    Q --> M[Update Durable Notes]
    M --> Z[Complete Feature]
```

**Why this workflow is required:**

It reduces the risk of implementing misunderstood requirements and encourages evidence-driven development.

It also makes the implementation repeatable and testable.

**Where it is used:**

Feature development, bug fixing, migration, refactoring, and AI-assisted software engineering.

## 6.4 Workflow D: Context Management and Recovery

```mermaid
flowchart TD
    A[Start Development Session] --> B[Explore Codebase]
    B --> C[Record Findings in Scratchpad]
    C --> D{Context Becoming Too Large?}
    D -->|No| E[Continue Work]
    D -->|Yes| F[Update Scratchpad]
    F --> G[Compact Context]
    G --> H[Re-read Scratchpad]
    H --> E
    E --> I{Work Interrupted?}
    I -->|No| J[Complete Task]
    I -->|Yes| K[Read Agent Manifest]
    K --> L[Read State Files]
    L --> M{Existing Context Still Valid?}
    M -->|Yes| N[Resume Session]
    M -->|No| O[Start New Session with Verified Summary]
    N --> E
    O --> E
```

**Why this workflow is required:**

Long-running tasks can exceed the useful capacity of one conversation.

Persistent notes and agent state prevent important findings from being lost.

**Where it is used:**

Multi-day development, large migrations, multi-agent tasks, and interrupted coding sessions.

## 6.5 Workflow E: Team Configuration and Shared Execution

```mermaid
flowchart TD
    A[Developer or CI Environment] --> B[Load Applicable Configuration]
    B --> C[User-Level CLAUDE.md]
    B --> D[Project CLAUDE.md]
    D --> E[Path-Scoped Rules]
    D --> F[Shared Commands]
    D --> G[Skills]
    D --> H[Project MCP Configuration]
    C --> I[Effective Working Context]
    E --> I
    F --> I
    G --> I
    H --> I
    I --> J[Explore and Implement]
    J --> K[Run Tests]
    K --> L[Review and Commit Through Team Workflow]
```

**Why this workflow is required:**

It separates personal preferences from shared project standards and makes the workflow more consistent across developers and CI.

**Where it is used:**

Team development, shared repositories, automated workflows, and enterprise engineering environments.

## 6.6 Workflow F: Complete Course Concept Map

The following diagram connects all major concepts covered in these study notes.

```mermaid
flowchart TD
    A[User or Business Requirement] --> B[Agentic Architecture]
    B --> C[Agentic Loop]
    C --> D[Tool Design]
    D --> E[Verification and Authorization]
    E --> F[Hooks and Policy Checks]
    F --> G[Tool Execution]
    G --> H[Structured Results]
    H --> I[Context Management]
    I --> J{One Agent Enough?}
    J -->|Yes| K[Final Agent Response]
    J -->|No| L[Multi-Agent Orchestration]
    L --> M[Coordinator]
    M --> N[Specialist Agents]
    N --> O[Structured Handoffs]
    O --> P[Evidence and Synthesis]
    P --> K
    K --> Q[Claude Code Engineering Workflow]
    Q --> R[Explore Repository]
    R --> S[Design and Tests]
    S --> T[Implementation]
    T --> U[Validation]
    U --> V[Team Configuration]
    V --> W[Shared Rules Commands Skills MCP]
    W --> X[CI and Continuous Improvement]
```

**How to read this diagram:**

- Agentic architecture explains how an AI application reasons and uses tools.
- Tool design and verification provide controlled access to business operations.
- Context management preserves important facts during long conversations.
- Multi-agent orchestration distributes complex work.
- Claude Code supports the engineering workflow used to build and maintain the application.
- Team configuration makes development practices reusable and consistent.
- Testing and CI validate the resulting implementation.

---

# 7. Why and Where – Quick Revision Matrix

| Concept | Why required? | Where used? |
|---|---|---|
| Agentic loop | Connect model reasoning to external capabilities | AI application orchestration |
| Agent SDK | Reduce orchestration boilerplate | Agent application development |
| Stop reasons | Handle model responses correctly | Agent execution loop |
| Tool design | Expose controlled business operations | Backend integration |
| Verification gate | Prevent unauthorized or incorrect actions | Sensitive tool execution |
| Hooks | Enforce deterministic checks around tools | Tool execution boundary |
| Human escalation | Handle exceptions safely | Customer support and approvals |
| Structured case facts | Preserve exact business information | Long conversations |
| Tool output trimming | Reduce unnecessary context | Tool adapters and hooks |
| Multi-agent system | Divide complex work | Enterprise automation |
| Prompt chaining | Execute predictable steps | Fixed workflows |
| Dynamic decomposition | Adapt work to the request | Complex research |
| Coordinator | Own overall orchestration | Multi-agent system |
| Agent definitions | Establish agent roles and capabilities | Agent configuration |
| Least privilege | Limit unnecessary tool access | Security and tool permissions |
| Isolated context | Give agents focused task context | Subagent execution |
| Structured handoff | Transfer reliable findings | Agent-to-agent communication |
| Parallel execution | Reduce waiting time | Independent tasks |
| Failure handling | Preserve partial results | Distributed workflows |
| Evidence mapping | Support trustworthy conclusions | Research and reporting |
| Grep | Search file contents | Code exploration |
| Glob | Find file paths | Repository exploration |
| Read | Inspect source files | Code analysis |
| Edit | Change a targeted section | Implementation |
| Write | Create or replace a file | Implementation |
| Bash | Execute commands and tests | Development workflow |
| Explore subagent | Isolate broad discovery | Large repositories |
| Concrete examples | Remove ambiguity | Requirement clarification |
| Tests first | Define and verify expected behavior | TDD and migration |
| Developer interview | Discover missing requirements | Unfamiliar domains |
| Resume session | Continue useful context | Ongoing development |
| New session | Avoid stale context | Major refactoring |
| Session fork | Compare alternatives | Architecture decisions |
| Scratchpad | Preserve exact findings | Long-running tasks |
| Compact | Reduce context size | Long conversations |
| Agent state files | Recover interrupted work | Multi-day tasks |
| Project CLAUDE.md | Share repository instructions | Team development |
| User CLAUDE.md | Store personal preferences | Individual development |
| Path-scoped rules | Apply rules selectively | Large repositories |
| Shared commands | Standardize repeatable tasks | Team workflows |
| Skills | Package reusable workflows | Engineering automation |
| `.mcp.json` | Configure project MCP servers | Repository integration |
| CI configuration | Make workflows reproducible | Automated validation |

---

# 8. Knowledge Check

Answer these questions before looking at the revision matrix.

1. Why should a refund verification gate be implemented in application code rather than relying only on a system prompt?
2. What is the difference between `PreToolUse` and `PostToolUse`?
3. Why should exact refund amounts and transaction facts be stored separately from a conversation summary?
4. When would you choose prompt chaining over dynamic decomposition?
5. Why must a coordinator provide complete task context to a subagent?
6. Why is least privilege important when assigning tools to agents?
7. What is the difference between Grep and Glob?
8. When should you use Explore instead of searching manually?
9. Why are concrete input/output examples useful before implementation?
10. What should happen before running `compact`?
11. When should you resume a session instead of creating a new one?
12. Does a session fork create a separate filesystem?
13. Why should shared team instructions be stored in the repository?
14. How can a coordinator recover after an interrupted multi-agent task?
15. Why should conflicting source values be preserved rather than silently averaged?
16. Why is a structured handoff better than a long unstructured response?
17. Where should a policy check that blocks a high-value refund be enforced?
18. Why should a coordinator validate evidence before producing a report?
19. Why should a coding agent explore all callers of a shared wrapper?
20. How do scratchpads and agent state files solve different context-management problems?

**Practice rule:** Attempt the answers first. Do not reveal the complete solution before attempting each question.

---

# 9. Final Architecture Principles

1. Use agents for reasoning and orchestration, but enforce business rules deterministically.
2. Keep tools focused and narrowly scoped.
3. Give subagents complete task context.
4. Preserve evidence and source attribution.
5. Keep exact business facts outside conversational summaries.
6. Use tests and concrete examples to remove ambiguity.
7. Explore systematically instead of reading the entire repository.
8. Preserve important findings in durable project files.
9. Separate personal configuration from shared team configuration.
10. Treat security, verification, and human escalation as architectural responsibilities.
11. Use parallel execution only for independent tasks.
12. Treat failures and incomplete results explicitly.
13. Validate the complete workflow, not only individual agent responses.
14. Design for interruption, recovery, and reproducibility.
15. Keep humans involved where policy, risk, or authorization requires them.