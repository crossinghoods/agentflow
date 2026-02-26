# AgentFlow MCP Server Specification

**Version:** 1.0  
**Protocol:** Model Context Protocol (MCP)  
**Transport:** SSE (Server-Sent Events) + HTTP POST  
**Date:** 2026-02-26

---

## 1. Overview

The AgentFlow MCP server exposes project management capabilities to AI agents and IDE integrations. It follows the [Model Context Protocol](https://modelcontextprotocol.io) specification.

**Use Cases:**
- IDE extensions (VS Code, Cursor) can create tasks, spawn agents
- CLI tools can interact with AgentFlow projects
- External AI systems can integrate with AgentFlow workflows
- Agent-to-agent communication via standardized tools

---

## 2. Transport

### 2.1 SSE Endpoint (Server → Client)

```
GET /mcp/v1/sse
Authorization: Bearer {api_key}
```

**Events:**
- `endpoint` - Contains the POST URL for client messages
- `message` - JSON-RPC message from server
- `error` - Error information

### 2.2 HTTP Endpoint (Client → Server)

```
POST /mcp/v1/messages?session_id={session_id}
Authorization: Bearer {api_key}
Content-Type: application/json
```

**Body:** JSON-RPC 2.0 message

---

## 3. Capabilities

### 3.1 Server Capabilities

```json
{
  "protocolVersion": "2024-11-05",
  "capabilities": {
    "tools": {
      "listChanged": true
    },
    "resources": {
      "subscribe": true,
      "listChanged": true
    },
    "prompts": {
      "listChanged": true
    }
  },
  "serverInfo": {
    "name": "agentflow-mcp",
    "version": "1.0.0"
  }
}
```

---

## 4. Tools

### 4.1 Project Management

#### `list_projects`

List all projects accessible to the user.

**Input:**
```json
{
  "status": "active"
}
```

**Output:**
```json
{
  "projects": [
    {
      "id": "proj_123",
      "name": "Mobile App Redesign",
      "description": "Q1 2026 mobile redesign initiative",
      "status": "active",
      "taskCount": 24,
      "agentCount": 3
    }
  ]
}
```

---

#### `get_project_context`

Retrieve comprehensive project context including recent activity.

**Input:**
```json
{
  "projectId": "proj_123",
  "includeHistory": true,
  "includeAgents": true
}
```

**Output:**
```json
{
  "project": {
    "id": "proj_123",
    "name": "Mobile App Redesign",
    "description": "Q1 2026 mobile redesign initiative",
    "status": "active"
  },
  "recentActivity": {
    "tasksCompleted": 5,
    "tasksCreated": 8,
    "lastActivity": "2026-02-26T10:30:00Z"
  },
  "activeAgents": [
    {
      "id": "agent_456",
      "name": "Technical Architect",
      "status": "working",
      "currentTask": "Reviewing API design"
    }
  ],
  "upcomingDeadlines": [
    {
      "taskId": "task_789",
      "title": "Finalize navigation",
      "dueDate": "2026-02-28T00:00:00Z"
    }
  ]
}
```

---

### 4.2 Task Management

#### `create_task`

Create a new task in a project.

**Input:**
```json
{
  "projectId": "proj_123",
  "title": "Implement dark mode",
  "description": "Add system-wide dark mode toggle with persistence",
  "priority": "high",
  "assigneeId": "user_789",
  "dueDate": "2026-03-01T00:00:00Z",
  "labels": ["ui", "theme"],
  "parentId": "task_456"
}
```

**Output:**
```json
{
  "task": {
    "id": "task_999",
    "projectId": "proj_123",
    "title": "Implement dark mode",
    "status": "backlog",
    "createdAt": "2026-02-26T15:30:00Z"
  }
}
```

---

#### `update_task`

Update an existing task.

**Input:**
```json
{
  "taskId": "task_999",
  "status": "in_progress",
  "assigneeId": "user_789"
}
```

**Output:**
```json
{
  "task": {
    "id": "task_999",
    "status": "in_progress",
    "updatedAt": "2026-02-26T15:35:00Z"
  }
}
```

---

#### `list_tasks`

List tasks in a project with filtering.

**Input:**
```json
{
  "projectId": "proj_123",
  "status": ["backlog", "in_progress"],
  "assigneeId": "user_789",
  "limit": 50
}
```

**Output:**
```json
{
  "tasks": [
    {
      "id": "task_999",
      "title": "Implement dark mode",
      "status": "in_progress",
      "priority": "high",
      "assignee": {
        "id": "user_789",
        "name": "Alex Chen"
      }
    }
  ],
  "total": 24
}
```

---

### 4.3 Agent Management

#### `spawn_agent`

Start an AI agent session.

**Input:**
```json
{
  "projectId": "proj_123",
  "persona": "technical_architect",
  "intent": "Review API design for dark mode implementation",
  "context": {
    "relatedTasks": ["task_456", "task_789"],
    "focusAreas": ["performance", "accessibility"]
  },
  "constraints": {
    "maxTokens": 50000,
    "maxDuration": 1800
  }
}
```

**Output:**
```json
{
  "session": {
    "id": "sess_abc",
    "agentId": "agent_789",
    "agentName": "Technical Architect",
    "status": "initializing",
    "createdAt": "2026-02-26T15:30:00Z"
  }
}
```

---

#### `send_agent_message`

Send a message to an active agent.

**Input:**
```json
{
  "sessionId": "sess_abc",
  "message": "What do you think about using CSS variables vs React context for theming?",
  "context": {
    "codeSnippet": "const theme = useTheme();",
    "filePath": "src/hooks/useTheme.ts"
  }
}
```

**Output:**
```json
{
  "messageId": "msg_xyz",
  "status": "delivered"
}
```

---

#### `get_agent_response`

Poll for agent response (blocking with timeout).

**Input:**
```json
{
  "sessionId": "sess_abc",
  "timeout": 30000,
  "streaming": true
}
```

**Output (non-streaming):**
```json
{
  "response": {
    "type": "structured",
    "content": {
      "type": "insight",
      "category": "technical_design",
      "content": "CSS variables are preferred for theming because...",
      "confidence": 0.92,
      "recommendations": [
        "Use CSS custom properties for static values",
        "Use React context for dynamic theme switching"
      ]
    }
  },
  "tokensUsed": 1250,
  "latencyMs": 3200
}
```

**Streaming events:**
```
event: agent_chunk
data: {"chunk": "CSS variables are preferred..."}

event: agent_complete
data: {"type": "insight", "confidence": 0.92}
```

---

#### `list_active_agents`

List currently active agents in a project.

**Input:**
```json
{
  "projectId": "proj_123"
}
```

**Output:**
```json
{
  "agents": [
    {
      "sessionId": "sess_abc",
      "agentId": "agent_789",
      "name": "Technical Architect",
      "status": "working",
      "currentActivity": "Analyzing theme implementation options",
      "startedAt": "2026-02-26T15:30:00Z",
      "tokensUsed": 12500
    }
  ]
}
```

---

### 4.4 Multi-Agent Collaboration

#### `spawn_agent_swarm`

Spawn multiple agents for parallel brainstorming.

**Input:**
```json
{
  "projectId": "proj_123",
  "intent": "Design the authentication flow",
  "personas": [
    "security_expert",
    "ux_researcher", 
    "devil_advocate",
    "backend_engineer"
  ],
  "moderator": "product_manager",
  "duration": 600,
  "consensusThreshold": 0.7
}
```

**Output:**
```json
{
  "swarmId": "swarm_xyz",
  "sessions": [
    {"id": "sess_1", "persona": "security_expert", "status": "active"},
    {"id": "sess_2", "persona": "ux_researcher", "status": "active"},
    {"id": "sess_3", "persona": "devil_advocate", "status": "active"},
    {"id": "sess_4", "persona": "backend_engineer", "status": "active"}
  ],
  "moderatorSessionId": "sess_0"
}
```

---

#### `get_swarm_results`

Get consolidated results from a swarm session.

**Input:**
```json
{
  "swarmId": "swarm_xyz",
  "format": "consensus" // or "individual", "conflicts"
}
```

**Output:**
```json
{
  "consensus": {
    "agreedPoints": [
      "Use OAuth 2.0 with PKCE for mobile",
      "Implement refresh token rotation"
    ],
    "disagreedPoints": [
      {
        "topic": "Session duration",
        "security_expert": "15 minutes max",
        "ux_researcher": "24 hours with biometric"
      }
    ],
    "recommendation": "Implement OAuth 2.0 + PKCE with 1-hour sessions, biometric re-auth for sensitive actions"
  },
  "confidence": 0.82
}
```

---

## 5. Resources

### 5.1 Project Resource

**URI:** `agentflow://project/{project_id}`

```json
{
  "uri": "agentflow://project/proj_123",
  "name": "Mobile App Redesign",
  "mimeType": "application/json",
  "text": "{...project json...}"
}
```

### 5.2 Task Resource

**URI:** `agentflow://task/{task_id}`

```json
{
  "uri": "agentflow://task/task_999",
  "name": "Implement dark mode",
  "mimeType": "application/json",
  "text": "{...task json...}"
}
```

### 5.3 Agent Session Resource

**URI:** `agentflow://session/{session_id}`

```json
{
  "uri": "agentflow://session/sess_abc",
  "name": "Technical Architect Session",
  "mimeType": "application/json",
  "text": "{...session json...}"
}
```

---

## 6. Prompts

### 6.1 Task Breakdown Prompt

**Name:** `breakdown_task`

**Description:** Break down a high-level task into subtasks

**Arguments:**
- `taskDescription` (string): The task to break down
- `projectContext` (string): Relevant project information

**Template:**
```
You are a project planning expert. Break down the following task into specific, actionable subtasks.

Task: {{taskDescription}}

Project Context: {{projectContext}}

Provide:
1. 3-7 subtasks with clear acceptance criteria
2. Estimated effort (hours) for each
3. Dependencies between subtasks
4. Suggested assignee skills
```

---

### 6.2 Code Review Prompt

**Name:** `review_code`

**Description:** Review code for quality and best practices

**Arguments:**
- `code` (string): The code to review
- `language` (string): Programming language
- `context` (string): What this code does

---

## 7. Error Handling

### 7.1 Error Codes

| Code | Description | HTTP Status |
|------|-------------|-------------|
| `INVALID_REQUEST` | Malformed request | 400 |
| `UNAUTHORIZED` | Invalid or missing API key | 401 |
| `FORBIDDEN` | Insufficient permissions | 403 |
| `NOT_FOUND` | Resource not found | 404 |
| `RATE_LIMITED` | Too many requests | 429 |
| `AGENT_BUSY` | Agent at capacity | 503 |
| `TIMEOUT` | Operation timed out | 504 |

### 7.2 Error Response

```json
{
  "jsonrpc": "2.0",
  "id": "req_123",
  "error": {
    "code": -32600,
    "message": "Invalid request",
    "data": {
      "details": "Missing required field: projectId"
    }
  }
}
```

---

## 8. Rate Limits

| Endpoint | Limit |
|----------|-------|
| `spawn_agent` | 10/minute per user |
| `send_agent_message` | 60/minute per session |
| `create_task` | 100/minute per user |
| All other tools | 300/minute per user |

---

## 9. Authentication

All requests require a Bearer token:

```
Authorization: Bearer af_live_xxxxxxxxxxxxxxxx
```

Tokens are scoped to organizations. Obtain from AgentFlow dashboard.

---

## 10. SDK Examples

### 10.1 TypeScript

```typescript
import { Client } from '@modelcontextprotocol/sdk/client/index.js';
import { SSEClientTransport } from '@modelcontextprotocol/sdk/client/sse.js';

const client = new Client(
  { name: 'my-ide-extension', version: '1.0.0' },
  { capabilities: { tools: {} } }
);

const transport = new SSEClientTransport(
  new URL('https://api.agentflow.dev/mcp/v1/sse'),
  { auth: { type: 'bearer', token: 'af_live_xxx' } }
);

await client.connect(transport);

// Spawn an agent
const result = await client.callTool('spawn_agent', {
  projectId: 'proj_123',
  persona: 'technical_architect',
  intent: 'Review API design'
});
```

### 10.2 Python

```python
from mcp import ClientSession, SSETransport

async with ClientSession(
    SSETransport('https://api.agentflow.dev/mcp/v1/sse', 
                 headers={'Authorization': 'Bearer af_live_xxx'})
) as session:
    await session.initialize()
    
    result = await session.call_tool('spawn_agent', {
        'projectId': 'proj_123',
        'persona': 'technical_architect',
        'intent': 'Review API design'
    })
```

---

## 11. Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-02-26 | Initial specification |

---

*Specification Status: Complete*  
*Next: Implementation and SDK development*
