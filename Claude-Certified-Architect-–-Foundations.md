<html>
<body>
<!--StartFragment--><h1><span>CCAR-F Study Notes – ShopAssist</span></h1><blockquote><p><strong><span>Certification:</span></strong><span> Claude Certified Architect – Foundations (CCAR-F)</span><br><strong><span>Project:</span></strong><span> ShopAssist</span><br><strong><span>Purpose:</span></strong><span> Architecture learning, practical implementation guidance and exam preparation.</span></p></blockquote><div><hr></div><h2><span>On this page</span></h2><ul><li><p><a href="#1-the-support-agent"><span>1. The Support Agent</span></a></p></li><li><p><a href="#2-multi-agent-system"><span>2. Multi-Agent System</span></a></p></li><li><p><a href="#3-claude-code-configuration-and-workflow"><span>3. Claude Code Configuration and Workflow</span></a></p></li><li><p><a href="#4-end-to-end-shopassist-architecture"><span>4. End-to-End ShopAssist Architecture</span></a></p></li><li><p><a href="#5-architecture-comparison-tables"><span>5. Architecture Comparison Tables</span></a></p></li><li><p><a href="#6-exam-revision-notes"><span>6. Exam Revision Notes</span></a></p></li><li><p><a href="#7-knowledge-check"><span>7. Knowledge Check</span></a></p></li></ul><div><hr></div><h1><span>1. The Support Agent</span></h1><h2><span>1.1 Agentic Loop</span></h2><p><span>An agentic loop allows an LLM to decide which tool to call, receive the result, and continue reasoning until it can provide a final response.</span></p><h3><span>ShopAssist example</span></h3><p><span>A customer asks:</span></p><blockquote><p><span>Please refund my damaged coffee machine.</span></p></blockquote><p><span>The agent needs to:</span></p><ol start="1"><li><p><span>Understand the request.</span></p></li><li><p><span>Look up the order.</span></p></li><li><p><span>Verify the customer and order.</span></p></li><li><p><span>Check refund eligibility.</span></p></li><li><p><span>Process the refund or escalate.</span></p></li><li><p><span>Explain the result.</span></p></li></ol><h3><span>Workflow</span></h3><pre><code><span>flowchart TD
    A[User Request] --&gt; B[Claude / Agent]
    B --&gt; C{Tool required?}

    C --&gt;|Yes| D[Tool Request]
    D --&gt; E[Application Executes Tool]
    E --&gt; F[Tool Result]
    F --&gt; B

    C --&gt;|No| G[Final Response]
    G --&gt; H[User]</span></code></pre><h3><span>Sequence</span></h3><pre><code><span>sequenceDiagram
    actor User
    participant App as ShopAssist
    participant Claude
    participant Order as Order Service
    participant Refund as Refund Service

    User-&gt;&gt;App: Request refund
    App-&gt;&gt;Claude: Send conversation
    Claude--&gt;&gt;App: lookup_order tool request
    App-&gt;&gt;Order: Lookup order
    Order--&gt;&gt;App: Order details
    App-&gt;&gt;Claude: Tool result
    Claude--&gt;&gt;App: process_refund tool request
    App-&gt;&gt;Refund: Process refund
    Refund--&gt;&gt;App: Refund confirmation
    App-&gt;&gt;Claude: Refund result
    Claude--&gt;&gt;User: Final response</span></code></pre><h3><span>Important concepts</span></h3>
Concept | Purpose
-- | --
Messages API | Sends requests and receives model responses
Tool use | Allows Claude to request external actions
Tool result | Returns application execution result
tool_use_id | Correlates a tool result with its request
stop_reason | Indicates why Claude stopped generating
Agent SDK | Handles much of the agent loop automatically

<h3><span>Recovery workflow</span></h3><pre><code><span>flowchart TD
    A[Restart Coordinator] --&gt; B[Read Manifest]
    B --&gt; C{Agent Status}

    C --&gt;|Completed| D[Keep Completed Result]
    C --&gt;|In Progress| E[Read Agent State File]
    C --&gt;|Not Started| F[Start Agent]

    E --&gt; G[Resume from Checkpoint]
    F --&gt; H[Execute Assigned Task]

    D --&gt; I[Continue Overall Workflow]
    G --&gt; I
    H --&gt; I</span></code></pre><p><strong><span>Short note:</span></strong><span> Durable state enables multi-day agent work and recovery after interruptions.</span></p><div><hr></div><h2><span>3.10 Claude Code Configuration Architecture</span></h2><p><span>Different configuration locations serve different purposes.</span></p><h3><span>Configuration architecture</span></h3><pre><code><span>flowchart TD
    A[Claude Code Configuration]

    A --&gt; B[User Level]
    A --&gt; C[Project Level]

    B --&gt; D[~/.claude/]
    D --&gt; E[Personal Instructions and Tools]

    C --&gt; F[CLAUDE.md]
    C --&gt; G[.claude/rules/]
    C --&gt; H[.claude/commands/]
    C --&gt; I[.claude/skills/]
    C --&gt; J[.mcp.json]

    F --&gt; K[Shared Team Instructions]
    G --&gt; L[Path Scoped Rules]
    H --&gt; M[Reusable Commands]
    I --&gt; N[Reusable Skills]
    J --&gt; O[Shared MCP Servers]</span></code></pre><h3><span>User-level vs project-level CLAUDE.md</span></h3><p><span>Scenario: Maria's Claude Code setup works, but Leo's does not.</span></p><p><span>Maria has a user-level </span><code><span>CLAUDE.md</span></code><span> containing:</span></p><ul><li><p><span>Test conventions.</span></p></li><li><p><span>Mock payment service details.</span></p></li></ul><p><span>Leo only has the project file.</span></p><p><span>Solution:</span></p><ol start="1"><li><p><span>Inspect loaded instructions using the memory command.</span></p></li><li><p><span>Identify missing team instructions.</span></p></li><li><p><span>Move shared conventions into project </span><code><span>CLAUDE.md</span></code><span>.</span></p></li><li><p><span>Commit changes through a PR.</span></p></li><li><p><span>Ask Leo to verify the loaded instructions.</span></p></li></ol><p><span>Do not copy Maria's personal home configuration into every developer's machine.</span></p><p><strong><span>Short note:</span></strong><span> Personal configuration belongs to the user. Team conventions belong in the repository.</span></p><div><hr></div><h2><span>3.11 Path-Scoped Rules</span></h2><p><span>Suppose test conventions apply to test files across 40 directories.</span></p><p><span>Do not create 40 nested </span><code><span>CLAUDE.md</span></code><span> files.</span></p><p><span>Use a shared rule with YAML path matching.</span></p><p><span>Example:</span></p><pre><code><span>---
paths:
  - "**/*Test.java"
  - "**/*Tests.java"
---

# Test conventions

- Use JUnit 5.
- Use Mockito for mocking.
- Follow project test naming conventions.</span></code></pre><p><span>A billing-specific </span><code><span>CLAUDE.md</span></code><span> can import a shared money-handling standard using </span><code><span>@path</span></code><span>.</span></p><p><span>This prevents duplicate instructions from drifting apart.</span></p><p><strong><span>Short note:</span></strong><span> Use path-scoped rules for cross-directory conventions and imports for shared standards.</span></p><div><hr></div><h2><span>3.12 Commands and Skills</span></h2><h3><span>Commands</span></h3><p><span>A shared release-notes command belongs in the repository:</span></p><pre><code><span>.claude/
    commands/
        release-notes.md</span></code></pre><p><span>A personal variation should have a distinct name so it does not shadow the team command.</span></p><h3><span>Skills</span></h3><p><span>Suppose a log-analysis skill returns 2,000 lines and fills the main context.</span></p><p><span>Use:</span></p><ul><li><p><code><span>context: fork</span></code><span> – isolate execution.</span></p></li><li><p><code><span>argument-hint</span></code><span> – explain required inputs.</span></p></li><li><p><code><span>allowed-tools</span></code><span> – configure the tools available or approved for skill execution according to the applicable version.</span></p></li></ul><p><span>Example frontmatter:</span></p><pre><code><span>---
name: log-analysis
description: Analyze ShopAssist application logs
context</span></code></pre><!--EndFragment-->
</body>
</html>