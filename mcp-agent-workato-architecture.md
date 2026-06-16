# MCP + Agent + Workato Architecture: End-to-End Flow

## Example Scenario

User request:

> Onboard John Doe into Engineering

Technology Stack:

* Frontend: Chat UI
* Agent Runtime: Spring Boot Service
* LLM: GPT-5
* MCP Server: Workato Enterprise MCP
* Backend Applications:

  * Google Workspace
  * Slack
  * Jira

---

# High-Level Architecture

```text
┌───────────────┐
│     User      │
└───────┬───────┘
        │
        ▼
┌────────────────────┐
│ Chat UI / Frontend │
└─────────┬──────────┘
          │ HTTP
          ▼
┌──────────────────────────────┐
│ Agent Runtime (Spring Boot)  │
│                              │
│ - Conversation State         │
│ - MCP Client                 │
│ - Tool Registry              │
│ - OpenAI Client              │
└───────┬──────────────┬───────┘
        │              │
        │              │
        ▼              ▼
 ┌─────────────┐   ┌──────────────┐
 │ GPT-5 API   │   │ Workato MCP  │
 └─────────────┘   └──────┬───────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │ Workato Recipe  │
                  └──────┬──────────┘
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
     Slack API      Jira API     Google API
```

---

# Phase 1: Agent Startup

When the agent starts, it discovers available tools from Workato MCP.

## Agent → Workato MCP

```json
{
  "method": "tools/list"
}
```

## Workato MCP → Agent

```json
{
  "tools": [
    {
      "name": "onboard_employee",
      "description": "Onboard a new employee",
      "inputSchema": {
        "type": "object",
        "properties": {
          "name": {
            "type": "string"
          },
          "department": {
            "type": "string"
          }
        }
      }
    }
  ]
}
```

## Agent Tool Registry

Internally, the agent stores:

```text
onboard_employee
    ->
Workato MCP Server
```

---

# Phase 2: User Request

Frontend sends:

```http
POST /chat
```

Request:

```json
{
  "message": "Onboard John Doe into Engineering"
}
```

---

# Phase 3: Agent Calls GPT

The agent builds an LLM request using the discovered tool metadata.

## Agent → GPT

```json
{
  "model": "gpt-5",
  "messages": [
    {
      "role": "user",
      "content": "Onboard John Doe into Engineering"
    }
  ],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "onboard_employee",
        "description": "Onboard a new employee",
        "parameters": {
          "type": "object",
          "properties": {
            "name": {
              "type": "string"
            },
            "department": {
              "type": "string"
            }
          }
        }
      }
    }
  ]
}
```

---

# Phase 4: GPT Selects a Tool

GPT sees:

```text
User:
Onboard John Doe into Engineering

Available Tool:
onboard_employee(name, department)
```

GPT decides to invoke the tool.

## GPT → Agent

```json
{
  "tool_calls": [
    {
      "id": "call_123",
      "function": {
        "name": "onboard_employee",
        "arguments": {
          "name": "John Doe",
          "department": "Engineering"
        }
      }
    }
  ]
}
```

Important:

At this point no API has been called.

This is only model output.

---

# Phase 5: Agent Executes the Tool

The agent looks up:

```text
onboard_employee
```

in its registry and determines:

```text
Workato MCP Server
```

owns the tool.

## Agent → Workato MCP

```json
{
  "method": "tools/call",
  "params": {
    "name": "onboard_employee",
    "arguments": {
      "name": "John Doe",
      "department": "Engineering"
    }
  }
}
```

---

# Phase 6: Workato Executes Recipe

Workato maps:

```text
onboard_employee
```

to a recipe.

Recipe:

```text
1. Create Google Account
2. Create Slack User
3. Create Jira User
4. Add User to Engineering Group
5. Send Welcome Email
```

---

# Phase 7: Workato Calls External APIs

## Google Workspace

```http
POST /admin/directory/v1/users
```

Request:

```json
{
  "name": {
    "givenName": "John",
    "familyName": "Doe"
  }
}
```

Response:

```json
{
  "id": "google-123"
}
```

---

## Slack

```http
POST /users.admin.invite
```

Response:

```json
{
  "user_id": "slack-456"
}
```

---

## Jira

```http
POST /rest/api/3/user
```

Response:

```json
{
  "accountId": "jira-789"
}
```

---

# Phase 8: Workato Returns Result

## Workato MCP → Agent

```json
{
  "content": [
    {
      "type": "text",
      "text": "Employee onboarded successfully"
    }
  ]
}
```

---

# Phase 9: Agent Sends Tool Result Back to GPT

## Agent → GPT

```json
{
  "messages": [
    {
      "role": "user",
      "content": "Onboard John Doe into Engineering"
    },
    {
      "role": "assistant",
      "tool_calls": [
        {
          "id": "call_123",
          "function": {
            "name": "onboard_employee"
          }
        }
      ]
    },
    {
      "role": "tool",
      "tool_call_id": "call_123",
      "content": "Employee onboarded successfully"
    }
  ]
}
```

---

# Phase 10: GPT Generates Final Response

GPT receives the tool result and produces a human-readable answer.

## GPT → Agent

```json
{
  "role": "assistant",
  "content": "John Doe has been successfully onboarded into Engineering."
}
```

---

# Phase 11: Agent Returns Response to Frontend

```json
{
  "message": "John Doe has been successfully onboarded into Engineering."
}
```

Frontend displays:

> John Doe has been successfully onboarded into Engineering.

---

# Responsibilities of Each Component

## GPT (LLM)

Responsibilities:

* Understand user intent
* Select the appropriate tool
* Generate tool arguments
* Generate final response

Does NOT:

* Call APIs
* Execute workflows
* Access Workato directly

---

## Agent Runtime

Responsibilities:

* Discover tools from MCP servers
* Maintain tool registry
* Call GPT
* Execute tool calls
* Route requests to the correct MCP server
* Return tool results to GPT

---

## Workato MCP Server

Responsibilities:

* Expose available tools
* Receive tool invocations
* Execute mapped recipes
* Return execution results

---

## Workato Recipe Engine

Responsibilities:

* Execute business workflows
* Call external APIs
* Handle retries
* Manage orchestration logic
* Handle failures and compensating actions

---

## External Systems

Examples:

* Slack
* Jira
* Google Workspace

Responsibilities:

* Execute actual business operations
* Create users
* Send messages
* Manage resources

---

# Key Insight

The LLM never talks directly to Slack, Jira, Google, or Workato.

The flow is:

```text
LLM
  -> selects tool

Agent
  -> executes tool via MCP

Workato
  -> executes workflow

Workflow
  -> calls actual APIs

Result
  -> back through Agent

LLM
  -> generates final response
```

The LLM acts as the decision engine.

The Agent acts as the execution engine.

The MCP Server acts as the tool exposure layer.

Workato acts as the workflow orchestration engine.
