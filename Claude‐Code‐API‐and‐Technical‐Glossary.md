# Claude Code, Claude API & Technical Terms
## Beginner Quick Reference – Basic Details and Examples

# 1. Claude Code – Basic Commands

Claude Code is an AI coding assistant that can explore, understand, modify, and test a software repository.

## 1.1 Basic CLI Commands

| Command | Basic purpose | Example |
|---|---|---|
| `claude` | Start Claude Code | `claude` |
| `claude --help` | Display available command options | `claude --help` |
| `claude -p` | Run a prompt in non-interactive mode | `claude -p "Explain this project"` |
| `claude --version` | Display installed version | `claude --version` |
| `claude --resume` | Resume an existing session | `claude --resume` |
| `claude --continue` | Continue the most recent conversation | `claude --continue` |

**Example:**

```bash
cd shopassist
claude
```

This starts Claude Code in the ShopAssist project directory.

*Note: Available command-line options can vary by Claude Code version. Use `claude --help` to check your installation.*

## 1.2 Common Slash Commands

Slash commands are entered inside the Claude Code interactive session.

| Command | Basic purpose | Example |
|---|---|---|
| `/help` | Show help | `/help` |
| `/clear` | Clear the current conversation | `/clear` |
| `/compact` | Compact conversation context | `/compact` |
| `/resume` | Resume a previous session | `/resume` |
| `/memory` | Inspect memory and instruction files | `/memory` |
| `/config` | Open configuration options | `/config` |
| `/agents` | Manage or inspect agents | `/agents` |
| `/skills` | Explore available skills | `/skills` |

**Example:**

```text
/compact
```

Use this when the conversation becomes long and you want to reduce the context being used.

*Note: Slash command availability and behavior may vary by version and configuration.*

## 1.3 Common Command-Line Flags

| Flag | Basic purpose | Example |
|---|---|---|
| `-p` | Print a response without interactive mode | `claude -p "Explain RefundService"` |
| `--help` | Show command help | `claude --help` |
| `--version` | Show version | `claude --version` |
| `--resume` | Resume a session | `claude --resume` |
| `--continue` | Continue the latest session | `claude --continue` |
| `--fork-session` | Start an independent branch of a session | `claude --resume --fork-session` |

**Important:** A session fork creates a separate conversation branch, not a separate copy of the project files.

## 1.4 Built-in Tools

These are tools Claude Code can use while working with a repository.

| Tool | Purpose | Example |
|---|---|---|
| `Grep` | Search text inside files | Find `processRefund` |
| `Glob` | Find files by path pattern | Find `**/*Test.java` |
| `Read` | Read a file | Read `RefundService.java` |
| `Edit` | Modify a specific section | Change a refund condition |
| `Write` | Create or replace a file | Create `RefundPolicy.java` |
| `Bash` | Execute a command | Run `mvn test` |

**Example task:**

```text
Find all Java files that call processRefund.
Read the relevant classes and identify the callers.
Do not modify any files.
```

Claude Code can use repository exploration tools to investigate the request.

---

# 2. Claude Code – Configuration Terms

## 2.1 CLAUDE.md

**Meaning:** A Markdown file containing instructions for Claude Code.

**Why used:** To provide project context, conventions, and development rules.

**Example:**

```markdown
# Project Instructions

- Use Java 21.
- Use Spring Boot.
- Follow existing package structure.
- Write JUnit tests.
- Do not modify files without approval.
```

## 2.2 User-Level CLAUDE.md

**Location:** `~/.claude/CLAUDE.md`

**Meaning:** Personal instructions that apply across projects.

**Example:**

```markdown
- Prefer simple explanations.
- Explain architectural decisions.
- Use Java examples where applicable.
```

## 2.3 Project-Level CLAUDE.md

**Location:** `./CLAUDE.md`

**Meaning:** Instructions shared by developers working on the repository.

**Example:**

```markdown
- Follow the project's coding standards.
- Use JUnit 5 and Mockito.
- Run tests before completing a change.
```

## 2.4 Rules

**Location:** `.claude/rules/`

**Meaning:** Reusable instructions that can apply to specific files or paths.

**Example:**

```markdown
---
paths:
  - "**/*Test.java"
---

# Test Rules

- Use JUnit 5.
- Include edge-case tests.
```

## 2.5 Commands

**Location:** `.claude/commands/`

**Meaning:** Repository-level reusable slash-command workflows.

**Example:**

A team may create a command to review code changes using the project's coding standards.

## 2.6 Skills

**Meaning:** Reusable instructions and workflows for specific tasks.

**Example:**

A `log-analysis` skill can guide Claude through:
1. Reading application logs.
2. Finding exceptions.
3. Identifying related requests.
4. Producing a short diagnosis.

## 2.7 MCP Configuration

**File:** `.mcp.json`

**Meaning:** Project-level configuration for MCP servers.

**Example:**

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

The example illustrates the configuration structure. Use a real server package and its documented settings in an actual project.

Never commit API keys or secrets.

---

# 3. Claude API – Basic Terms

An API allows one software application to communicate with another.

The Claude API allows an application to send requests to Claude and receive model responses.

## 3.1 API

**Meaning:** Application Programming Interface.

**Example:**

ShopAssist sends a customer question to Claude through an API request and receives a response.

## 3.2 API Key

**Meaning:** A credential used to authenticate an application with an API provider.

**Example:**

```text
ANTHROPIC_API_KEY=your_api_key
```

Keep API keys in environment variables or a secure secret manager.

Never hardcode or share them.

**Important:** A Claude Pro subscription and Anthropic API usage are separate products and billing arrangements.

## 3.3 Endpoint

**Meaning:** The URL where an API request is sent.

**Example:**

```text
POST https://api.anthropic.com/v1/messages
```

This is the Messages API endpoint.

## 3.4 HTTP Methods

| Method | Purpose | Example |
|---|---|---|
| `GET` | Retrieve information | Get customer details |
| `POST` | Submit data or perform an operation | Send a Claude API request |
| `PUT` | Replace a resource | Replace a customer record |
| `PATCH` | Partially update a resource | Update an order status |
| `DELETE` | Remove a resource | Delete a saved record |

## 3.5 Request

**Meaning:** Information sent from the application to the API.

**Example:**

ShopAssist sends a customer question and relevant conversation history to Claude.

## 3.6 Response

**Meaning:** Information returned by the API.

**Example:**

Claude returns a text answer or a tool-use request.

## 3.7 JSON

**Meaning:** A common data format used to exchange structured information.

**Example:**

```json
{
  "customer_id": "CUST-1001",
  "order_id": "ORD-1001",
  "amount": 89.00
}
```

---

# 4. Claude Messages API – Important Fields

## 4.1 Messages API

The Messages API is used to send messages to Claude and receive model responses.

**Basic request structure:**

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

The model name is illustrative. Use a currently supported model identifier.

## 4.2 Model

**Meaning:** The Claude model selected to process the request.

**Example:**

```json
{
  "model": "MODEL_NAME"
}
```

Different models can have different capabilities, performance, and pricing.

## 4.3 max_tokens

**Meaning:** The maximum number of output tokens requested for a response.

**Example:**

```json
{
  "max_tokens": 1024
}
```

It limits the response generation budget. It does not mean the response will always contain exactly 1,024 tokens.

## 4.4 System Prompt

**Meaning:** Instructions that establish the assistant's role and behavior.

**Example:**

```text
You are ShopAssist, a customer-support assistant.
Follow refund policies and never guess customer identity.
```

**Purpose:** Defines the assistant's role, constraints, and expected behavior.

## 4.5 Messages

**Meaning:** Conversation content exchanged with Claude.

Common roles:

| Role | Meaning |
|---|---|
| `user` | User or application input |
| `assistant` | Claude's response |

**Example:**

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

## 4.6 Content Blocks

**Meaning:** Individual pieces of content inside a message.

Examples include:
- Text.
- Tool-use requests.
- Tool results.
- Refusal indicators.

A message can contain multiple content blocks.

## 4.7 Token

**Meaning:** A unit of text processed by the model.

A token may be a complete word, part of a word, or punctuation.

**Example:**

The sentence:

```text
Check my order.
```

is converted into tokens before model processing.

Tokens matter because they affect context limits and API usage costs.

---

# 5. Claude API – Tool Use Terms

## 5.1 Tool

**Meaning:** A function or capability that the model can request the application to execute.

**Example:**

```text
lookup_order(order_id)
```

This tool retrieves an order from ShopAssist.

## 5.2 Tool Schema

**Meaning:** A definition of the tool's name, description, and expected input structure.

**Example:**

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

## 5.3 tool_use

**Meaning:** A content block indicating that Claude wants the application to execute a tool.

**Example:**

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

Claude is requesting the operation; the application must execute it.

## 5.4 tool_result

**Meaning:** The application returns the result of executing the requested tool.

**Example:**

```json
{
  "type": "tool_result",
  "tool_use_id": "toolu_123",
  "content": "Order delivered successfully."
}
```

The `tool_use_id` connects the result to the original tool request.

## 5.5 stop_reason

**Meaning:** Indicates why Claude stopped generating.

Example:

```json
{
  "stop_reason": "tool_use"
}
```

Common values:

| Value | Meaning |
|---|---|
| `tool_use` | Tool execution requested |
| `end_turn` | Assistant turn completed |
| `max_tokens` | Output limit reached |
| `stop_sequence` | Stop sequence encountered |
| `pause_turn` | Turn paused |
| `refusal` | Refusal response |

## 5.6 Tool Calling Workflow

```mermaid
sequenceDiagram
    participant User
    participant App as ShopAssist
    participant Claude
    participant Order as Order Service

    User->>App: Where is my order?
    App->>Claude: Send message and tool definitions
    Claude-->>App: lookup_order tool_use
    App->>Order: Lookup order
    Order-->>App: Order details
    App->>Claude: Send tool_result
    Claude-->>App: Final text response
    App-->>User: Your order was delivered
```

**Important:** Claude requests the tool; the application executes it and returns the result.

---

# 6. API and Agent Development Terms

| Term | Basic meaning | Example |
|---|---|---|
| SDK | Software Development Kit | Claude Agent SDK |
| API Client | Code that sends API requests | Anthropic Java/Python client |
| HTTP Header | Metadata sent with an HTTP request | Authentication header |
| Authentication | Verifies application identity | API key |
| Authorization | Determines permitted operations | User can view their own order |
| Schema | Defines data structure | JSON Schema |
| Validation | Checks whether data is acceptable | Order ID is not empty |
| Serialization | Converts objects into a transferable format | Java object to JSON |
| Deserialization | Converts received data into objects | JSON to Java object |
| Retry | Attempts an operation again | Retry a temporary timeout |
| Timeout | Maximum waiting period | API request times out |
| Rate Limit | Restricts request frequency | Requests per minute |
| Streaming | Delivers response in pieces | Text arrives progressively |
| Error Handling | Manages failed operations | Handle API errors |
| Logging | Records application events | Record refund request ID |
| Idempotency | Repeating an operation does not duplicate its effect | Prevent duplicate refund |
| Observability | Helps understand system behavior | Logs, metrics, traces |

## 6.1 SDK vs API

| API | SDK |
|---|---|
| Defines how to communicate with a service | Provides code libraries to simplify communication |
| Can be called directly using HTTP | Usually wraps API operations |
| Requires more manual request handling | Reduces boilerplate |

**Example:**

- API: Send an HTTP request to Claude's Messages endpoint.
- SDK: Use a client library to construct and send that request.

## 6.2 Authentication vs Authorization

**Authentication:** Who are you?

**Authorization:** What are you allowed to do?

ShopAssist example:

- Authentication verifies the application or user identity.
- Authorization checks whether the user can access a particular order or request a refund.

## 6.3 Idempotency

**Meaning:** Repeating an operation should not create unintended duplicate effects.

Example:

A customer clicks the refund button twice because the first response is slow.

Without appropriate safeguards, two refunds could be created.

An idempotency key helps the backend recognize repeated requests as the same logical operation.

---

# 7. Agent and Architecture Terms

| Term | Basic meaning | ShopAssist example |
|---|---|---|
| Agent | Model-driven system that can use tools | Support agent |
| Agentic Loop | Repeated model and tool interaction | Lookup order, process refund |
| Coordinator | Manages specialist agents | Main support coordinator |
| Subagent | Performs a focused task | Billing agent |
| Orchestration | Coordinates multiple steps or agents | Coordinator delegates research |
| Prompt Chaining | Executes predefined steps | Verify customer, then lookup order |
| Dynamic Decomposition | Selects tasks based on request | Investigate a billing dispute |
| Context | Information available to the model | Conversation and case facts |
| Context Window | Amount of context the model can process | Conversation, tool outputs, instructions |
| Scratchpad | Persistent working notes | Refund investigation findings |
| Handoff | Transfers work or control | Escalate to human |
| Hook | Executes logic at a defined event | Block a high-value refund |
| Guardrail | Restricts unsafe or invalid behavior | Verify customer before refund |
| Fallback | Alternative when primary operation fails | Read directly from Order Service |
| Human-in-the-Loop | Human participates in a workflow | Approve an exception |
| MCP | Model Context Protocol | Connect Claude to GitHub tools |
| Tool Permission | Controls available operations | Billing agent can inspect charges |

## 7.1 MCP

**Full form:** Model Context Protocol.

**Meaning:** A protocol for connecting AI applications to external tools and resources through a standardized interface.

**Example:**

Claude Code connects to a GitHub MCP server to retrieve repository issues.

## 7.2 Human-in-the-Loop

**Meaning:** A human participates in a decision or operation that should not be fully automated.

**Example:**

ShopAssist escalates a refund above the configured approval threshold to a human support representative.

## 7.3 Guardrail

**Meaning:** A control that prevents invalid or unsafe operations.

**Example:**

Do not execute a refund unless the customer and order have been verified.

## 7.4 Fallback

**Meaning:** An alternative path when the primary operation fails.

**Example:**

If the cache is unavailable, retrieve the order directly from the Order Service.

---

# 8. Quick Reference – Remember the Differences

| Compare | Difference |
|---|---|
| Grep vs Glob | Search content vs search file paths |
| Read vs Edit | Inspect a file vs modify a file |
| Edit vs Write | Targeted change vs create or replace a file |
| API vs SDK | Communication interface vs supporting library |
| Authentication vs Authorization | Verify identity vs check permissions |
| Tool Use vs Tool Result | Requested operation vs execution result |
| Agent vs Subagent | Main task handler vs delegated specialist |
| Prompt Chaining vs Dynamic Decomposition | Fixed steps vs adaptive task selection |
| Resume vs Fork | Continue a session vs create a conversation branch |
| Scratchpad vs Conversation History | Durable working notes vs conversational context |
| System Prompt vs User Message | Behavior instructions vs request content |
| Context vs Context Window | Available information vs processing capacity |
| Retry vs Fallback | Repeat an operation vs use an alternative path |
| Validation vs Authorization | Check input/data correctness vs check permission |
| Hook vs Tool | Event-triggered logic vs callable capability |

---

# 9. Beginner Practice Examples

## Example 1: Start Claude Code

```bash
cd shopassist
claude
```

## Example 2: Ask Claude to explore the project

```text
Explain the ShopAssist project structure.
Do not modify any files.
```

## Example 3: Find refund-related Java files

```text
Find all Java files related to refund processing.
List their responsibilities.
```

## Example 4: Ask Claude to inspect tests

```text
Find tests for RefundService.
Identify missing edge cases.
Do not change the code.
```

## Example 5: Understand an API request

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
- `role`: identifies the message speaker.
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

# 10. Learning Recommendation

Learn these terms in this order:

1. Claude Code CLI and slash commands.
2. CLAUDE.md, rules, commands, and skills.
3. API, endpoint, request, and response.
4. Messages API fields and content blocks.
5. Tool use and tool result.
6. Agent, coordinator, and subagent.
7. MCP, hooks, and guardrails.
8. Context management and session operations.

**Learning rule:** Understand the purpose of each term first, then practice the example. Avoid memorizing commands without understanding when they are needed.