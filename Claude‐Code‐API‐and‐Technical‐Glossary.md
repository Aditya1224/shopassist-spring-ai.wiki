# Claude Code, Claude API & Technical Glossary
## Beginner Reference Guide – Concepts, Commands, Usage and Examples

**Purpose:** A practical reference for understanding Claude Code, Claude API, agent development, MCP, and common technical terminology.

**Example project:** ShopAssist (Java / Spring Boot)

---

# Table of Contents

1. Claude Code – Introduction
2. Claude Code – CLI Commands
3. Claude Code – Slash Commands
4. Claude Code – Built-in Tools and Usage
5. Claude Code – Configuration
6. Claude API – Basic Concepts
7. Claude Messages API – Request and Response
8. Claude API – Tool Use
9. Agent and AI Architecture Terms
10. API and Software Engineering Terms
11. MCP – Model Context Protocol
12. Complete Practical Workflows
13. Quick Comparison Reference
14. Beginner Practice Examples
15. Official Documentation

---

# 1. Claude Code – Introduction

## 1.1 What is Claude Code?

Claude Code is an AI coding assistant that helps developers understand, explore, modify, and test software projects.

**Where is it used?**
- Understanding an unfamiliar codebase.
- Finding bugs.
- Writing code.
- Creating tests.
- Refactoring.
- Running development commands.
- Working with GitHub and external tools.

**Example:**

```bash
cd shopassist
claude
```

This starts Claude Code in the ShopAssist project directory.

## 1.2 How Claude Code Works

```mermaid
flowchart TD
    A[Developer Request] --> B[Claude Code]
    B --> C[Understand Task]
    C --> D{Need a Tool?}
    D -->|Yes| E[Select Tool]
    E --> F[Execute Tool]
    F --> G[Inspect Result]
    G --> B
    D -->|No| H[Final Response]
```

Claude Code can use tools to inspect files, search code, edit files, and execute commands.

---

# 2. Claude Code – CLI Commands

CLI means Command Line Interface.

These commands are executed in Windows Terminal, PowerShell, CMD, or another terminal.

## 2.1 Basic CLI Commands

| Command | Purpose | Example |
|---|---|---|
| `claude` | Start Claude Code | `claude` |
| `claude --help` | Show help | `claude --help` |
| `claude --version` | Show installed version | `claude --version` |
| `claude update` | Update Claude Code | `claude update` |
| `claude install stable` | Install stable version | `claude install stable` |
| `claude doctor` | Diagnose installation | `claude doctor` |
| `claude auth login` | Sign in | `claude auth login` |
| `claude mcp` | Manage MCP servers | `claude mcp list` |
| `claude plugin` | Manage plugins | `claude plugin` |
| `claude remote-control` | Start Remote Control | `claude remote-control` |

## 2.2 Common CLI Subcommands

A subcommand is an operation under a main CLI command.

| Main command | Subcommand | Purpose |
|---|---|---|
| `claude auth` | `login` | Sign in |
| `claude mcp` | `list` | List MCP servers |
| `claude mcp` | `get` | Inspect an MCP server |
| `claude mcp` | `add` | Add an MCP server |
| `claude mcp` | `remove` | Remove an MCP server |
| `claude mcp` | `login` | Authenticate an MCP server |
| `claude mcp` | `logout` | Clear MCP authentication |
| `claude plugin` | `install` | Install a plugin |

**Example:**

```bash
claude mcp list
claude mcp get github
claude mcp remove github
```

## 2.3 CLI Flags

Flags modify the behavior of a command.

| Flag | Purpose | Example |
|---|---|---|
| `-p` | Run a prompt without interactive mode | `claude -p "Explain this project"` |
| `-c` | Continue latest conversation | `claude -c` |
| `-r` | Resume a session | `claude -r "refund-analysis"` |
| `--help` | Display help | `claude --help` |
| `--version` | Display version | `claude --version` |
| `--model` | Select a model | `claude --model sonnet` |
| `--add-dir` | Add another working directory | `claude --add-dir ../shared` |
| `--tools` | Restrict available built-in tools | `claude --tools "Read,Grep,Glob"` |
| `--allowedTools` | Allow specific tools without repeated prompts | `claude --allowedTools "Read"` |
| `--disallowedTools` | Deny specific tools | `claude --disallowedTools "Bash"` |
| `--verbose` | Show detailed output | `claude --verbose` |
| `--name` | Name a session | `claude --name "refund-analysis"` |
| `--worktree` | Start in an isolated Git worktree | `claude --worktree feature-refund` |
| `--fork-session` | Create a conversation branch | `claude --resume --fork-session` |
| `--mcp-config` | Load MCP configuration | `claude --mcp-config ./mcp.json` |

### Important differences

- `--tools`: Controls which built-in tools are available.
- `--allowedTools`: Controls which tools can run without a permission prompt.
- `--disallowedTools`: Denies specified tools.

These flags have different purposes.

**Example – Read-only exploration:**

```bash
claude --tools "Read,Grep,Glob"
```

This restricts the available built-in tools to the specified tools.

*Note: CLI options can change between versions. Use `claude --help` and the official CLI reference for your installed version.*

---

# 3. Claude Code – Slash Commands

Slash commands are entered inside the Claude Code interactive session.

## 3.1 Common Slash Commands

| Command | Purpose | Example |
|---|---|---|
| `/help` | Display help | `/help` |
| `/clear` | Clear conversation | `/clear` |
| `/compact` | Compact context | `/compact` |
| `/resume` | Resume a session | `/resume` |
| `/memory` | Inspect memory instructions | `/memory` |
| `/config` | Configure settings | `/config` |
| `/agents` | Manage agents | `/agents` |
| `/model` | Select model | `/model` |
| `/permissions` | Inspect permissions | `/permissions` |
| `/status` | Show session status | `/status` |
| `/usage` | Show usage information | `/usage` |
| `/doctor` | Diagnose configuration | `/doctor` |
| `/exit` | Exit Claude Code | `/exit` |

Command availability can depend on the installed version and environment. Use `/` or `/help` to discover available commands.

## 3.2 CLI Command vs Slash Command

| CLI command | Slash command |
|---|---|
| Executed in terminal | Executed inside Claude Code |
| `claude --version` | `/status` |
| `claude -c` | `/resume` |
| `claude doctor` | `/doctor` |
| `claude mcp list` | `/mcp` |

**Remember:** A CLI command starts or controls the application. A slash command operates within the interactive session.

---

# 4. Claude Code – Built-in Tools and Usage

Tools are capabilities Claude Code uses to perform development tasks.

## 4.1 Built-in Tools

| Tool | Purpose | Example |
|---|---|---|
| `Grep` | Search text inside files | Find `processRefund` |
| `Glob` | Find files by path pattern | Find `**/*Test.java` |
| `Read` | Read file contents | Read `RefundService.java` |
| `Edit` | Modify a specific section | Change refund validation |
| `Write` | Create or replace a file | Create `RefundPolicy.java` |
| `Bash` | Execute shell commands | Run `mvn test` |

## 4.2 Grep – Search File Contents

**Purpose:** Find text or patterns inside files.

Example request:

```text
Find all occurrences of processRefund
inside Java files.

Show file paths and matching lines.
```

**Where used:** Finding method calls, class names, constants, and business rules.

## 4.3 Glob – Search File Paths

**Purpose:** Find files using names or path patterns.

Example:

```text
Find all Java test files under src/test.
```

Example pattern:

```text
**/*Test.java
```

**Where used:** Finding test files, configuration files, controllers, and modules.

## 4.4 Read – Inspect Files

**Purpose:** Read the contents of a file.

Example:

```text
Read RefundService.java.
Explain its methods and dependencies.
Do not modify the file.
```

**Where used:** Understanding existing implementation before making changes.

## 4.5 Edit – Modify Existing Files

**Purpose:** Make a targeted modification to existing content.

Example:

```text
In RefundService.java, reject zero or
negative refund amounts.

Preserve the existing structure.
```

**Where used:** Fixing bugs and modifying existing methods.

## 4.6 Write – Create or Replace Files

**Purpose:** Create a new file or replace the contents of an existing file.

Example:

```text
Create RefundPolicy.java with a method
that checks refund eligibility.
```

**Where used:** Creating new classes, configuration files, and documentation.

## 4.7 Bash – Execute Commands

**Purpose:** Execute shell commands.

Examples:

```bash
mvn test
mvn clean install
git status
```

**Where used:** Running tests, builds, development commands, and scripts.

## 4.8 Complete Tool Workflow

```mermaid
flowchart TD
    A[Developer Request] --> B[Claude Understands Task]
    B --> C[Grep or Glob]
    C --> D[Read Relevant Files]
    D --> E[Analyze Dependencies]
    E --> F{Need Code Change?}
    F -->|No| G[Explain Findings]
    F -->|Yes| H[Edit or Write]
    H --> I[Bash: Run Tests]
    I --> J{Tests Pass?}
    J -->|No| K[Inspect Failure and Fix]
    K --> I
    J -->|Yes| L[Summarize Changes]
```

---

# 5. Claude Code – Configuration

Configuration controls how Claude Code behaves in a project.

## 5.1 Configuration Overview

| Configuration | Location | Purpose |
|---|---|---|
| User-level instructions | `~/.claude/CLAUDE.md` | Personal instructions |
| Project instructions | `CLAUDE.md` | Shared project instructions |
| Rules | `.claude/rules/` | Reusable rules |
| Commands | `.claude/commands/` | Custom slash commands |
| Skills | `.claude/skills/` | Reusable workflows |
| MCP configuration | `.mcp.json` | MCP server configuration |
| Settings | `.claude/settings.json` | Project settings |

## 5.2 CLAUDE.md

**Meaning:** A Markdown file containing instructions for Claude Code.

Example:

```markdown
# Project Instructions

- Use Java 21.
- Use Spring Boot.
- Follow existing package structure.
- Write JUnit tests.
- Explain architectural decisions.
```

**Why used:** To provide project context and development conventions.

## 5.3 User-Level CLAUDE.md

**Location:** `~/.claude/CLAUDE.md`

Contains personal instructions across projects.

Example:

```markdown
- Prefer simple explanations.
- Use Java examples where applicable.
- Explain architectural trade-offs.
```

## 5.4 Project-Level CLAUDE.md

**Location:** `./CLAUDE.md`

Contains instructions shared by developers.

Example:

```markdown
- Follow project coding standards.
- Use JUnit 5 and Mockito.
- Run tests before completing changes.
```

## 5.5 Rules

**Location:** `.claude/rules/`

Rules can apply to selected files or paths.

Example:

```markdown
---
paths:
  - "**/*Test.java"
  - "**/*Tests.java"
---

# Test Rules

- Use JUnit 5.
- Include edge-case tests.
```

## 5.6 Commands

**Location:** `.claude/commands/`

Contains reusable custom command workflows.

Example use cases:
- Code review.
- Release notes.
- Test generation.
- Documentation generation.

## 5.7 Skills

**Location:** `.claude/skills/`

Skills package reusable knowledge and workflows.

Example: A `log-analysis` skill can explain how to inspect logs, identify exceptions, and produce a diagnosis.

Important terms:

| Term | Meaning |
|---|---|
| `context: fork` | Run the skill in an isolated context |
| `argument-hint` | Show expected input |
| `allowed-tools` | Configure tool permissions for the skill |

## 5.8 MCP Configuration

**File:** `.mcp.json`

Example:

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "example-github-mcp-server"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

This is an illustrative configuration. Use the actual server's documented package and settings.

Never commit secrets or API keys.

---

# 6. Claude API – Basic Concepts

## 6.1 What is an API?

API means Application Programming Interface.

It allows one application to communicate with another.

**ShopAssist example:**

ShopAssist sends a customer question to Claude and receives an answer through the Claude API.

## 6.2 API Key

A credential used to authenticate an application with an API provider.

Example:

```text
ANTHROPIC_API_KEY=your_api_key
```

Keep API keys in environment variables or a secret manager.

**Important:** Claude Pro subscription and Anthropic API usage are separate billing arrangements.

## 6.3 Endpoint

The URL where an API request is sent.

Example:

```text
POST https://api.anthropic.com/v1/messages
```

This is the Claude Messages API endpoint.

## 6.4 HTTP Methods

| Method | Purpose | Example |
|---|---|---|
| `GET` | Retrieve information | Get customer |
| `POST` | Submit or perform an operation | Send API request |
| `PUT` | Replace a resource | Replace customer details |
| `PATCH` | Partially update a resource | Update order status |
| `DELETE` | Remove a resource | Delete a record |

## 6.5 Request and Response

**Request:** Information sent to an API.

**Response:** Information returned by an API.

Example:

```text
ShopAssist → Claude API → Claude Response → ShopAssist
```

## 6.6 JSON

JSON means JavaScript Object Notation.

It is commonly used to exchange structured data.

Example:

```json
{
  "customer_id": "CUST-1001",
  "order_id": "ORD-1001",
  "amount": 89.00
}
```

---

# 7. Claude Messages API – Request and Response

## 7.1 Messages API

The Messages API sends messages to Claude and receives model responses.

Example request:

```json
{
  "model": "MODEL_NAME",
  "max_tokens": 1024,
  "messages": [
    {
      "role": "user",
      "content": "Where is my order?"
    }
  ]
}
```

Use a currently supported model identifier.

## 7.2 Important Request Fields

| Field | Meaning | Example |
|---|---|---|
| `model` | Selected Claude model | `MODEL_NAME` |
| `max_tokens` | Maximum output tokens | `1024` |
| `messages` | Conversation messages | User question |
| `role` | Message speaker | `user` |
| `content` | Message content | `"Where is my order?"` |
| `system` | System-level instructions | Support assistant rules |
| `tools` | Available tool definitions | `lookup_order` |

## 7.3 Model

The model selected to process the request.

Different models may have different capabilities, speed, and pricing.

## 7.4 max_tokens

The maximum number of output tokens requested.

It does not mean the response will always contain exactly that number of tokens.

## 7.5 System Prompt

Instructions that establish the assistant's role and behavior.

Example:

```text
You are ShopAssist, a customer-support assistant.

Follow refund policies.
Never guess customer identity.
Verify customer and order before refund processing.
```

## 7.6 Messages and Roles

| Role | Meaning |
|---|---|
| `user` | User or application input |
| `assistant` | Claude response |

Example:

```json
[
  {
    "role": "user",
    "content": "Where is my order?"
  },
  {
    "role": "assistant",
    "content": "I can check your order."
  }
]
```

## 7.7 Content Blocks

A message can contain multiple content blocks.

Examples:
- Text.
- Tool-use requests.
- Tool results.
- Refusal indicators.

## 7.8 Token

A token is a unit of text processed by the model.

A token may be a complete word, part of a word, or punctuation.

Tokens affect context consumption and API usage costs.

---

# 8. Claude API – Tool Use

## 8.1 What is Tool Use?

Tool use allows Claude to request that the application execute a function.

Example:

```text
lookup_order(order_id)
```

The application executes the function and returns the result to Claude.

## 8.2 Tool Schema

A tool schema defines:
- Tool name.
- Description.
- Input parameters.
- Required fields.

Example:

```json
{
  "name": "lookup_order",
  "description": "Retrieve order information",
  "input_schema": {
    "type": "object",
    "properties": {
      "order_id": {
        "type": "string"
      }
    },
    "required": ["order_id"]
  }
}
```

## 8.3 tool_use

A content block indicating Claude wants the application to execute a tool.

Example:

```json
{
  "type": "tool_use",
  "id": "toolu_123",
  "name": "lookup_order",
  "input": {
    "order_id": "ORD-1001"
  }
}
```

Claude is requesting the operation. The application must execute it.

## 8.4 tool_result

The application returns the result of executing the requested tool.

Example:

```json
{
  "type": "tool_result",
  "tool_use_id": "toolu_123",
  "content": "Order delivered successfully."
}
```

`tool_use_id` connects the result to the original tool request.

## 8.5 stop_reason

Indicates why Claude stopped generating.

| Value | Meaning |
|---|---|
| `tool_use` | Tool execution requested |
| `end_turn` | Assistant turn completed |
| `max_tokens` | Output limit reached |
| `stop_sequence` | Stop sequence encountered |
| `pause_turn` | Turn paused |
| `refusal` | Refusal response |

**Important difference:**

- `content[].type == "tool_use"` identifies a content block.
- `stop_reason == "tool_use"` identifies the reason generation stopped.

## 8.6 Tool Calling Sequence

```mermaid
sequenceDiagram
    actor User
    participant App as ShopAssist
    participant Claude
    participant Order as Order Service

    User->>App: Where is my order?
    App->>Claude: Send message and tool definitions
    Claude-->>App: lookup_order tool_use
    App->>Order: Lookup order
    Order-->>App: Order details
    App->>Claude: Send tool_result
    Claude-->>App: Final response
    App-->>User: Your order was delivered
```

**Key principle:** Claude requests the tool. The application executes it and returns the result.

---

# 9. Agent and AI Architecture Terms

| Term | Basic meaning | ShopAssist example |
|---|---|---|
| Agent | Model-driven system that can use tools | Support agent |
| Agentic Loop | Repeated model and tool interaction | Lookup order, process refund |
| Coordinator | Manages specialist agents | Main coordinator |
| Subagent | Performs a focused task | Billing agent |
| Orchestration | Coordinates multiple steps or agents | Delegate research |
| Prompt Chaining | Executes predefined steps | Verify then lookup |
| Dynamic Decomposition | Selects tasks based on request | Investigate billing dispute |
| Context | Information available to the model | Conversation and case facts |
| Context Window | Amount of context model can process | Messages and tool results |
| Scratchpad | Persistent working notes | Refund investigation findings |
| Handoff | Transfers work or control | Escalate to human |
| Hook | Runs logic at a defined event | Block a high-value refund |
| Guardrail | Restricts unsafe behavior | Verify customer |
| Fallback | Alternative when an operation fails | Bypass unavailable cache |
| Human-in-the-Loop | Human participates in workflow | Approve an exception |
| MCP | Model Context Protocol | Connect Claude to GitHub |

## 9.1 Agent

A model-driven application that can reason, use tools, and work toward a goal.

## 9.2 Coordinator

The main agent responsible for understanding the request, delegating tasks, collecting findings, and producing the final result.

## 9.3 Subagent

A specialist agent that performs a focused delegated task.

## 9.4 Orchestration

The coordination of agents, tools, and workflow steps.

## 9.5 Prompt Chaining vs Dynamic Decomposition

| Prompt chaining | Dynamic decomposition |
|---|---|
| Fixed sequence | Adaptive task selection |
| Predictable | Flexible |
| Steps known in advance | Coordinator decides tasks |

## 9.6 Context and Context Window

**Context:** Information available to the model.

**Context window:** The model's capacity for processing that information.

Example: A long conversation, large source files, and tool results all consume context.

## 9.7 Scratchpad

A durable file used to record important findings.

Example:

```markdown
# Refund Investigation

- Eligibility: RefundPolicy.java
- Main method: isEligible()
- Tests: RefundPolicyTest.java
- Open issue: Missing-photo validation
```

## 9.8 Hooks

Logic executed at a defined event.

Examples:
- `PreToolUse`: before a tool executes.
- `PostToolUse`: after a tool executes.

## 9.9 Guardrail

A control that prevents invalid or unsafe operations.

Example: Do not execute a refund before verifying the customer and order.

## 9.10 Human-in-the-Loop

A human participates in an operation or decision.

Example: A refund above the configured approval threshold requires human review.

---

# 10. API and Software Engineering Terms

| Term | Basic meaning | Example |
|---|---|---|
| SDK | Software Development Kit | Anthropic SDK |
| API Client | Code that sends API requests | Java API client |
| HTTP Header | Request metadata | Authentication header |
| Authentication | Verifies identity | API key |
| Authorization | Checks permissions | Customer can view own order |
| Schema | Defines data structure | JSON Schema |
| Validation | Checks data correctness | Order ID is not empty |
| Serialization | Converts object to transferable format | Java object to JSON |
| Deserialization | Converts data into objects | JSON to Java object |
| Retry | Attempts an operation again | Retry temporary timeout |
| Timeout | Maximum waiting period | API request timeout |
| Rate Limit | Restricts request frequency | Requests per minute |
| Streaming | Delivers response in pieces | Progressive text output |
| Error Handling | Manages failures | Handle API errors |
| Logging | Records application events | Record refund request ID |
| Idempotency | Prevents duplicate effects | Avoid duplicate refund |
| Observability | Helps understand system behavior | Logs, metrics, traces |

## 10.1 SDK vs API

| API | SDK |
|---|---|
| Defines communication interface | Provides libraries to simplify communication |
| Can be called using HTTP | Usually wraps API operations |
| More manual request handling | Less boilerplate |

## 10.2 Authentication vs Authorization

- Authentication: Who are you?
- Authorization: What are you allowed to do?

## 10.3 Validation vs Authorization

- Validation: Is the input correct?
- Authorization: Is the operation permitted?

## 10.4 Idempotency

Repeating an operation should not create unintended duplicate effects.

Example: A customer clicks the refund button twice. An idempotency key helps prevent two refunds for the same logical request.

## 10.5 Retry vs Fallback

- Retry: Try the same operation again.
- Fallback: Use an alternative operation.

Example: Retry a temporary service timeout. If cache remains unavailable, retrieve the order directly from the Order Service.

---

# 11. MCP – Model Context Protocol

## 11.1 What is MCP?

MCP stands for Model Context Protocol.

It is a standard for connecting AI applications to external tools and data sources.

Examples:
- GitHub.
- Databases.
- Slack.
- File systems.
- Internal enterprise services.

## 11.2 MCP Architecture

```mermaid
flowchart TD
    A[Claude Code] --> B[MCP Client]
    B --> C[MCP Server]
    C --> D[External Service]
    D --> C
    C --> B
    B --> E[Tool Result]
    E --> A
```

## 11.3 Important MCP Terms

| Term | Meaning | Example |
|---|---|---|
| MCP Host | Application using MCP | Claude Code |
| MCP Client | Communicates with server | Claude Code MCP connection |
| MCP Server | Exposes capabilities | GitHub MCP server |
| Tool | Performs an operation | `get_issue` |
| Resource | Exposes information | Repository documentation |
| Prompt | Reusable prompt template | Issue analysis prompt |
| Transport | Communication method | stdio or HTTP |

## 11.4 MCP Example

Claude Code requests a GitHub issue.

1. Claude selects the GitHub tool.
2. MCP client sends the request.
3. GitHub MCP server receives it.
4. Server communicates with GitHub.
5. Result returns to Claude Code.

## 11.5 MCP vs Skill

| MCP | Skill |
|---|---|
| Connects to external tools and data | Provides knowledge and workflows |
| Provides access to capabilities | Explains how to perform a task |
| Example: GitHub issue lookup | Example: Issue review workflow |

They can work together.

---

# 12. Complete Practical Workflows

## 12.1 Claude Code Development Workflow

```mermaid
flowchart TD
    A[Developer Requirement] --> B[Start Claude Code]
    B --> C[Explore with Grep and Glob]
    C --> D[Read Relevant Files]
    D --> E[Analyze Dependencies]
    E --> F[Clarify Requirements]
    F --> G[Create Tests]
    G --> H[Edit or Write Code]
    H --> I[Run Tests with Bash]
    I --> J{Tests Pass?}
    J -->|No| K[Inspect Failure]
    K --> H
    J -->|Yes| L[Review Changes]
    L --> M[Complete Feature]
```

## 12.2 Claude API Tool Workflow

```mermaid
flowchart TD
    A[User Message] --> B[Application]
    B --> C[Claude Messages API]
    C --> D{Tool Request?}
    D -->|Yes| E[tool_use]
    E --> F[Application Executes Function]
    F --> G[tool_result]
    G --> C
    D -->|No| H[Final Assistant Response]
    H --> I[Application Returns Answer]
```

## 12.3 Multi-Agent Workflow

```mermaid
flowchart TD
    A[Complex Request] --> B[Coordinator]
    B --> C[Web Research Agent]
    B --> D[Document Analysis Agent]
    C --> E[Collect Findings]
    D --> E
    E --> F[Synthesis Agent]
    F --> G[Reporting Agent]
    G --> H[Final Report]
```

## 12.4 Configuration Workflow

```mermaid
flowchart TD
    A[Developer Starts Claude Code] --> B[Load Applicable Configuration]
    B --> C[User Instructions]
    B --> D[Project CLAUDE.md]
    D --> E[Path-Scoped Rules]
    D --> F[Commands and Skills]
    D --> G[MCP Configuration]
    C --> H[Effective Working Context]
    E --> H
    F --> H
    G --> H
    H --> I[Explore and Implement]
    I --> J[Run Tests]
```

---

# 13. Quick Comparison Reference

| Compare | Difference |
|---|---|
| CLI vs Slash command | Terminal command vs in-session command |
| CLI command vs Flag | Command operation vs command option |
| Grep vs Glob | Search content vs search file paths |
| Read vs Edit | Inspect vs modify |
| Edit vs Write | Targeted change vs create or replace file |
| API vs SDK | Communication interface vs supporting library |
| Authentication vs Authorization | Verify identity vs check permission |
| Validation vs Authorization | Check correctness vs check access |
| Tool Use vs Tool Result | Requested operation vs execution result |
| Agent vs Subagent | Main task handler vs delegated specialist |
| Prompt Chaining vs Dynamic Decomposition | Fixed steps vs adaptive selection |
| Resume vs Fork | Continue conversation vs create branch |
| Session Fork vs Worktree | Conversation branch vs separate Git working directory |
| Scratchpad vs Conversation History | Durable notes vs conversational context |
| System Prompt vs User Message | Behavior instructions vs request content |
| Context vs Context Window | Available information vs processing capacity |
| Retry vs Fallback | Repeat operation vs alternative operation |
| MCP vs Skill | External capabilities vs reusable knowledge/workflow |
| Hook vs Tool | Event-triggered logic vs callable capability |

---

# 14. Beginner Practice Examples

## Example 1: Start Claude Code

```bash
cd shopassist
claude
```

## Example 2: Explore a Project

```text
Explain the ShopAssist project structure.
Identify the main entry point.
Do not modify files.
```

## Example 3: Find Refund Classes

```text
Find all Java classes related to refund processing.
List their responsibilities and dependencies.
```

## Example 4: Inspect Tests

```text
Find tests for RefundService.
Identify missing edge cases.
Do not change code.
```

## Example 5: Understand an API Request

Given:

```json
{
  "model": "MODEL_NAME",
  "max_tokens": 1024,
  "messages": [
    {
      "role": "user",
      "content": "Where is my order?"
    }
  ]
}
```

Identify:
- `model`: selected model.
- `max_tokens`: output limit.
- `messages`: conversation input.
- `role`: message speaker.
- `content`: message text.

## Example 6: Understand Tool Use

Claude requests:

```json
{
  "type": "tool_use",
  "id": "toolu_123",
  "name": "lookup_order",
  "input": {
    "order_id": "ORD-1001"
  }
}
```

The application:
1. Reads the tool name.
2. Validates the input.
3. Executes the Order Service call.
4. Returns a correlated `tool_result`.
5. Sends the result back to Claude.

---

# 15. Learning Recommendation

Learn these topics in order:

1. Claude Code CLI and slash commands.
2. Built-in tools and their usage.
3. CLAUDE.md, rules, commands, and skills.
4. API, endpoint, request, and response.
5. Messages API fields and content blocks.
6. Tool use and tool result.
7. Agent, coordinator, and subagent.
8. MCP, hooks, and guardrails.
9. Context management and session operations.
10. Complete ShopAssist workflows.

**Learning rule:** Understand the purpose of a term first, then practice its example. Avoid memorizing commands without understanding where and why they are used.

---

# 16. Official Documentation

### Claude Code

- [Claude Code Overview](https://code.claude.com/docs/en/overview)
- [CLI Reference](https://code.claude.com/docs/en/cli-reference)
- [Claude Code Commands](https://code.claude.com/docs/en/commands)
- [Claude Code Features](https://code.claude.com/docs/en/features-overview)
- [MCP Integration](https://code.claude.com/docs/en/mcp)
- [Hooks](https://code.claude.com/docs/en/hooks)

### Claude API

- [Messages API](https://docs.anthropic.com/en/api/messages)
- [API Documentation](https://docs.anthropic.com/)
- [Tool Use Documentation](https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/overview)

---

**End of Document**

Document name: `Claude-Code-API-and-Technical-Glossary`

Suggested GitHub Wiki page: `Claude-Code-API-and-Technical-Glossary`