# AI-Native PM SaaS - Technical Specification

**Version:** 1.0  
**Date:** 2026-02-26  
**Based on:** PRD v1.0 + Architectural deep-dive

---

## 1. Core Architectural Principles

### 1.1 Agent-First State Model

Traditional PM: `User → Task → Comment`  
AI-Native: `Session → Participants → Intent → Artifacts → Conversation → Actions`

**Key insight:** Agents are equal citizens, not API consumers.

### 1.2 Ephemeral vs Persistent Workspaces

| Aspect | Traditional | AI-Native |
|--------|-------------|-----------|
| Container | Long-lived projects | Intent-specific sessions |
| Data lifecycle | Accumulates forever | Graduates or decays |
| Conversation | Historical record | Active reasoning surface |

**Dual Storage Strategy:**
- **Hot (Redis/CRDT):** Active sessions, real-time collaboration
- **Cold (PostgreSQL):** Graduated artifacts, audit history

### 1.3 Intent-Driven Routing

Not menu-driven AI features. System understands intent and orchestrates:

```
User: "Launch feature in 2 weeks"
  ↓
Meta-Agent: Spawns Planning Agent
  ↓
Planning Agent: Analyzes scope → suggests Task Breakdown Agent
  ↓
Spawns 3 parallel Estimation Agents
  ↓
Surfaces conflicts → invites human resolution
```

---

## 2. Data Model

### 2.1 Core Entities

```typescript
// Session: Ephemeral workspace for collaboration
interface Session {
  id: string;
  projectId: string;
  intent: string;                    // "Plan Q3 roadmap"
  status: 'active' | 'paused' | 'completed' | 'abandoned';
  participants: Participant[];
  artifacts: Artifact[];
  conversation: Message[];
  createdAt: Date;
  expiresAt: Date;                   // Auto-cleanup
}

// Participant: Polymorphic (human or agent)
interface Participant {
  id: string;
  sessionId: string;
  type: 'human' | 'agent';
  userId?: string;                   // If human
  agentId?: string;                  // If agent
  persona?: Persona;                 // Agent personality
  status: 'online' | 'working' | 'idle' | 'offline';
  joinedAt: Date;
}

// Agent: Definition and runtime config
interface Agent {
  id: string;
  name: string;
  persona: Persona;
  capabilities: Capability[];
  constraints: Constraints;
  memory: VectorEmbedding[];         // Persistent learnings
  version: number;
}

interface Persona {
  name: string;
  description: string;
  systemPrompt: string;
  tone: 'analytical' | 'creative' | 'skeptical' | 'supportive';
  focus: string[];                   // ["scalability", "ux", "security"]
  avoid: string[];                   // ["hype", "unproven tech"]
}

// Artifact: Versioned output from sessions
interface Artifact {
  id: string;
  sessionId: string;
  type: 'spec' | 'plan' | 'code' | 'decision' | 'task';
  title: string;
  content: unknown;                  // Structured based on type
  createdBy: string;                 // Participant ID
  version: number;
  previousVersion?: string;
  status: 'draft' | 'review' | 'approved' | 'rejected';
  graduatedAt?: Date;                // Moved to cold storage
}

// Message: Structured conversation
interface Message {
  id: string;
  sessionId: string;
  participantId: string;
  type: 'text' | 'structured' | 'action' | 'tool_call';
  content: string | StructuredOutput;
  replyTo?: string;                  // Threading
  metadata: {
    tokensUsed?: number;
    latencyMs?: number;
    confidence?: number;
  };
  createdAt: Date;
}

// Structured Output: Parseable agent responses
type StructuredOutput = 
  | { type: 'task_proposal'; tasks: TaskProposal[]; rationale: string }
  | { type: 'conflict'; conflicts: Conflict[]; resolutionOptions: Option[] }
  | { type: 'question'; blocking: boolean; contextNeeded: string }
  | { type: 'tool_call'; mcpServer: string; tool: string; params: unknown; result?: unknown }
  | { type: 'insight'; category: string; content: string; confidence: number };
```

### 2.2 Database Schema (PostgreSQL)

```sql
-- Organizations
create table organizations (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  slug text unique not null,
  plan text not null default 'free',
  settings jsonb default '{}',
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

-- Users
create table users (
  id uuid primary key default gen_random_uuid(),
  org_id uuid references organizations(id),
  email text unique not null,
  name text not null,
  avatar_url text,
  preferences jsonb default '{}',
  created_at timestamptz default now()
);

-- Projects (persistent)
create table projects (
  id uuid primary key default gen_random_uuid(),
  org_id uuid references organizations(id),
  name text not null,
  description text,
  status text default 'active',
  settings jsonb default '{}',
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

-- Tasks (persistent)
create table tasks (
  id uuid primary key default gen_random_uuid(),
  project_id uuid references projects(id),
  title text not null,
  description text,
  status text default 'backlog',
  priority text default 'medium',
  assignee_id uuid references users(id),
  parent_id uuid references tasks(id), -- Subtasks
  metadata jsonb default '{}', -- Flexible fields
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

-- Agents (definitions)
create table agents (
  id uuid primary key default gen_random_uuid(),
  org_id uuid references organizations(id),
  name text not null,
  persona jsonb not null, -- Persona object
  capabilities text[],
  constraints jsonb default '{}',
  is_system boolean default false, -- Built-in vs custom
  created_by uuid references users(id),
  created_at timestamptz default now()
);

-- Sessions (ephemeral, archived to S3 after expiry)
create table sessions (
  id uuid primary key default gen_random_uuid(),
  project_id uuid references projects(id),
  intent text not null,
  status text default 'active',
  created_by uuid references users(id),
  created_at timestamptz default now(),
  expires_at timestamptz not null,
  archived_at timestamptz -- When moved to cold storage
);

-- Session Participants
create table session_participants (
  id uuid primary key default gen_random_uuid(),
  session_id uuid references sessions(id),
  type text not null check (type in ('human', 'agent')),
  user_id uuid references users(id),
  agent_id uuid references agents(id),
  status text default 'online',
  joined_at timestamptz default now(),
  left_at timestamptz
);

-- Artifacts (versioned outputs)
create table artifacts (
  id uuid primary key default gen_random_uuid(),
  session_id uuid references sessions(id),
  type text not null,
  title text not null,
  content jsonb not null,
  created_by uuid references session_participants(id),
  version int default 1,
  previous_version uuid references artifacts(id),
  status text default 'draft',
  graduated_at timestamptz,
  created_at timestamptz default now()
);

-- Messages (conversation history)
create table messages (
  id uuid primary key default gen_random_uuid(),
  session_id uuid references sessions(id),
  participant_id uuid references session_participants(id),
  type text default 'text',
  content jsonb not null, -- Text or StructuredOutput
  reply_to uuid references messages(id),
  metadata jsonb default '{}',
  created_at timestamptz default now()
);

-- Agent Memory (vector embeddings)
create table agent_memories (
  id uuid primary key default gen_random_uuid(),
  agent_id uuid references agents(id),
  project_id uuid references projects(id),
  content text not null,
  embedding vector(1536), -- pgvector extension
  metadata jsonb default '{}',
  created_at timestamptz default now()
);

-- MCP Servers (integrations)
create table mcp_servers (
  id uuid primary key default gen_random_uuid(),
  org_id uuid references organizations(id),
  name text not null,
  transport text not null check (transport in ('stdio', 'sse')),
  endpoint text, -- For SSE
  command text, -- For stdio
  tools jsonb not null, -- Tool definitions
  is_active boolean default true,
  created_at timestamptz default now()
);
```

### 2.3 Redis Data Structures

```
# Active Sessions
session:{id}:meta -> Hash { intent, status, created_at }
session:{id}:participants -> Set { participant_ids }
session:{id}:presence -> Hash { participant_id -> last_seen }

# Real-time Collaboration
session:{id}:messages -> Sorted Set (timestamp -> message_id)
session:{id}:typing -> Set { participant_ids currently typing }
session:{id}:cursor -> Hash { participant_id -> { x, y, task_id } }

# Agent Runtime
agent:{id}:session -> String { current_session_id }
agent:{id}:state -> Hash { status, current_task, tokens_used }
agent:{id}:queue -> List [ pending_actions ]

# Rate Limiting
ratelimit:agent:{id} -> Counter (tokens per minute)
ratelimit:user:{id} -> Counter (requests per minute)

# Caching
cache:task:{id} -> String (JSON)
cache:project:{id}:tasks -> Set { task_ids }
```

---

## 3. Agent Runtime Architecture

### 3.1 Agent Lifecycle

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Spawn     │────▶│ Initialize  │────▶│   Active    │
│  Request    │     │  (500ms)    │     │  Session    │
└─────────────┘     └─────────────┘     └──────┬──────┘
                                               │
                          ┌────────────────────┼────────────────────┐
                          │                    │                    │
                          ▼                    ▼                    ▼
                   ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
                   │   Process   │     │   Await     │     │   Tool      │
                   │   Message   │     │   Human     │     │   Call      │
                   └─────────────┘     └─────────────┘     └─────────────┘
                                               │                    │
                                               ▼                    ▼
                                        ┌─────────────┐     ┌─────────────┐
                                        │   Resume    │     │   Execute   │
                                        │             │     │   MCP Tool  │
                                        └─────────────┘     └─────────────┘

┌─────────────┐
│   Cleanup   │
│  (archive)  │
└─────────────┘
```

### 3.2 Agent Isolation (gVisor)

```yaml
# Kubernetes Pod spec for agent runtime
apiVersion: v1
kind: Pod
spec:
  runtimeClassName: gvisor  # gVisor sandbox
  containers:
  - name: agent
    image: agentflow/runtime:latest
    resources:
      limits:
        cpu: "500m"
        memory: "512Mi"
        ephemeral-storage: "1Gi"
    env:
    - name: SESSION_ID
      value: "{session_id}"
    - name: AGENT_ID
      value: "{agent_id}"
    - name: REDIS_URL
      valueFrom: { secretKeyRef: { name: redis, key: url } }
    - name: LLM_API_KEY
      valueFrom: { secretKeyRef: { name: llm, key: api_key } }
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop: ["ALL"]
    volumeMounts:
    - name: tmp
      mountPath: /tmp
  volumes:
  - name: tmp
    emptyDir: { sizeLimit: 100Mi }
  activeDeadlineSeconds: 1800  # 30 min max lifetime
```

### 3.3 Meta-Agent Orchestrator

The orchestrator decides when to spawn agents, when to merge, when to escalate:

```typescript
interface Orchestrator {
  // Analyze intent and propose agent topology
  planSession(intent: string): AgentTopology;
  
  // Monitor active sessions, spawn additional agents as needed
  monitorSessions(): void;
  
  // Detect conflicts between agents, propose resolution
  resolveConflicts(sessionId: string): ConflictResolution;
  
  // Graduate artifacts from ephemeral to persistent
  graduateArtifacts(sessionId: string): Artifact[];
}

interface AgentTopology {
  primary: AgentConfig;           // Main coordinator
  specialists: AgentConfig[];     // Domain experts
  validators: AgentConfig[];      // Review/QA agents
  parallel: boolean;              // Run specialists in parallel?
}
```

---

## 4. MCP (Model Context Protocol) Integration

### 4.1 MCP Server Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     MCP Gateway (Go)                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │  SSE Server │  │  Registry   │  │  Auth Middleware    │  │
│  │  (Web)      │  │  (Discovery)│  │  (Token validation) │  │
│  └──────┬──────┘  └─────────────┘  └─────────────────────┘  │
│         │                                                    │
│  ┌──────┴──────────────────────────────────────────────┐    │
│  │              Tool Router                             │    │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌──────────┐  │    │
│  │  │ GitHub  │ │ Linear  │ │  Slack  │ │  Custom  │  │    │
│  │  │  MCP    │ │  MCP    │ │  MCP    │ │  MCPs    │  │    │
│  │  └─────────┘ └─────────┘ └─────────┘ └──────────┘  │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 MCP Tool Schema (AgentFlow Native)

```json
{
  "name": "agentflow",
  "tools": [
    {
      "name": "list_projects",
      "description": "Get all projects for the current user",
      "inputSchema": {
        "type": "object",
        "properties": {}
      }
    },
    {
      "name": "get_project_context",
      "description": "Retrieve project summary, recent activity, and key metrics",
      "inputSchema": {
        "type": "object",
        "properties": {
          "projectId": { "type": "string" }
        },
        "required": ["projectId"]
      }
    },
    {
      "name": "create_task",
      "description": "Create a new task in a project",
      "inputSchema": {
        "type": "object",
        "properties": {
          "projectId": { "type": "string" },
          "title": { "type": "string" },
          "description": { "type": "string" },
          "assigneeId": { "type": "string" },
          "priority": { "type": "string", "enum": ["low", "medium", "high"] }
        },
        "required": ["projectId", "title"]
      }
    },
    {
      "name": "spawn_agent",
      "description": "Start an AI agent session for brainstorming or execution",
      "inputSchema": {
        "type": "object",
        "properties": {
          "projectId": { "type": "string" },
          "persona": { "type": "string" },
          "intent": { "type": "string" },
          "context": { "type": "object" }
        },
        "required": ["projectId", "persona", "intent"]
      }
    },
    {
      "name": "send_agent_message",
      "description": "Send a message to an active agent",
      "inputSchema": {
        "type": "object",
        "properties": {
          "sessionId": { "type": "string" },
          "message": { "type": "string" }
        },
        "required": ["sessionId", "message"]
      }
    },
    {
      "name": "get_agent_response",
      "description": "Poll for agent response (blocking with timeout)",
      "inputSchema": {
        "type": "object",
        "properties": {
          "sessionId": { "type": "string" },
          "timeout": { "type": "number", "default": 30000 }
        },
        "required": ["sessionId"]
      }
    }
  ]
}
```

### 4.3 IDE Integration Flow

```
1. User installs VS Code extension
2. Extension prompts for AgentFlow API key
3. Extension spawns local MCP client (stdio)
4. MCP client connects to AgentFlow MCP Gateway (SSE)
5. User highlights code, right-clicks "Ask Agent"
6. Extension calls agentflow.send_agent_message
7. Agent receives context (code + project context)
8. Agent responds with suggestions
9. Extension displays inline or in panel
```

---

## 5. Multi-LLM Abstraction

### 5.1 LLM Router

```typescript
interface LLMRouter {
  // Route request to appropriate provider
  async complete(request: CompletionRequest): Promise<CompletionResponse>;
  
  // Stream response for real-time UI
  async stream(request: CompletionRequest): AsyncIterable<StreamChunk>;
  
  // Track usage per org/user
  getUsageMetrics(orgId: string): UsageMetrics;
}

interface CompletionRequest {
  model: string;           // "gpt-4", "claude-3.5-sonnet", "local/llama3"
  messages: Message[];
  temperature?: number;
  maxTokens?: number;
  tools?: Tool[];          // Function calling
  responseFormat?: JSONSchema;
}

interface ProviderConfig {
  name: string;
  baseUrl: string;
  apiKey: string;
  models: ModelConfig[];
  rateLimits: RateLimitConfig;
  fallback?: string;       // Provider to use if this fails
}
```

### 5.2 Supported Providers

| Provider | Models | Best For |
|----------|--------|----------|
| OpenAI | GPT-4o, GPT-4, GPT-3.5 | General purpose, function calling |
| Anthropic | Claude 3.5 Sonnet, Opus | Long context, reasoning |
| Local | Ollama, vLLM | Privacy, cost control |
| Custom | Any OpenAI-compatible | Enterprise endpoints |

---

## 6. Real-Time Sync

### 6.1 Transport Strategy

| Client | Transport | Reason |
|--------|-----------|--------|
| Web App | SSE | HTTP-friendly, auto-reconnect, corporate proxy compatible |
| IDE/CLI | WebSocket | Bidirectional, binary data, MCP protocol |
| Mobile | SSE + Push | Battery efficient |

### 6.2 Event Types

```typescript
type ServerEvent =
  | { type: 'participant_joined'; participant: Participant }
  | { type: 'participant_left'; participantId: string }
  | { type: 'message_created'; message: Message }
  | { type: 'agent_typing'; agentId: string }
  | { type: 'artifact_updated'; artifact: Artifact }
  | { type: 'session_status_changed'; status: SessionStatus }
  | { type: 'presence_updated'; participantId: string; status: Presence };
```

### 6.3 Conflict Resolution

For concurrent edits to tasks/documents:
- Use CRDTs for document content
- Last-write-wins for metadata (with vector clocks)
- Operational transforms for structured data

---

## 7. Security & Isolation

### 7.1 Agent Sandbox

- gVisor container with no network egress
- Read-only filesystem (except /tmp)
- Resource limits enforced (CPU, memory, disk)
- No access to other sessions' data
- All actions logged to audit trail

### 7.2 Data Access Controls

```typescript
interface AccessPolicy {
  // What data can agent access?
  projectIds: string[];           // Specific projects only
  taskIds?: string[];             // Specific tasks (optional)
  includeHistory: boolean;        // Past sessions?
  includeOtherAgents: boolean;    // Other agents' outputs?
}
```

### 7.3 Cost Controls

```typescript
interface CostControls {
  maxTokensPerSession: number;    // Default: 100k
  maxTokensPerMessage: number;    // Default: 10k
  maxSessionDuration: number;     // Default: 30 min
  maxConcurrentAgents: number;    // Default: 5
  requireApprovalFor: string[];   // ['task_delete', 'project_update']
}
```

---

## 8. Deployment Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                         CDN (Vercel)                         │
│                    Next.js Frontend                          │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      Kubernetes (GKE)                        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │  API Pods   │  │  MCP GW     │  │  Temporal Workers   │  │
│  │  (Node.js)  │  │  (Go)       │  │  (Node.js)          │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │  Agent      │  │  LLM Router │  │  Background         │  │
│  │  Runtime    │  │  (Go)       │  │  Jobs               │  │
│  │  (gVisor)   │  │             │  │  (BullMQ)           │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
          ┌───────────────────┼───────────────────┐
          ▼                   ▼                   ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│  Cloud SQL      │  │  Memorystore    │  │  Cloud Storage  │
│  (PostgreSQL)   │  │  (Redis)        │  │  (Artifacts)    │
└─────────────────┘  └─────────────────┘  └─────────────────┘
```

---

## 9. Open Questions

1. **Agent persistence:** Should agents maintain memory across sessions by default?
2. **Human-in-the-loop:** When should the system pause for human approval vs. continue autonomously?
3. **MCP marketplace:** Curated only or open ecosystem?
4. **Migration:** How to import from Linear/Jira/Asana?
5. **Offline mode:** Should agents work offline?

---

*Document Status: Technical Spec v1.0*  
*Next: Implementation task breakdown*
