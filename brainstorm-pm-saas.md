# AI-Native Project Management SaaS - Brainstorm Document

## Product Vision

**Name:** TBD (suggestions: AgentFlow, MultiMind, Parallel, HiveMind, Orchestra)

**Tagline:** "Project management where AI agents are team members, not tools"

**Core Concept:** A project management platform built from the ground up for human-AI collaboration. AI agents are first-class participants that can brainstorm, plan, and execute alongside human team members.

---

## Key Differentiators (vs "AI Slapped On")

### 1. Agents as Team Members (Not Sidebars)
| Traditional PM + AI | AI-Native |
|---------------------|-----------|
| AI chat in sidebar | Agents have avatars, presence, assigned tasks |
| You ask AI questions | Agents proactively contribute to discussions |
| AI suggests | Agents execute and deliver |
| Single AI assistant | Multiple specialized agents with different roles |

### 2. Parallel Brainstorming
- Spawn 5-10 agents with different personas simultaneously
- Each agent contributes ideas in real-time
- Human synthesizes and decides
- Reduces week-long alignment meetings to 30-minute sessions

### 3. Execution Autonomy
Agents don't just plan—they do:
- Research agent: Competitor analysis, market research
- Spec agent: Write PRDs, technical specs
- Code agent: Generate scaffolding, boilerplate
- Review agent: Check for issues, suggest improvements
- Test agent: Generate test cases, run validations

### 4. Persistent Agent Memory
- Agents remember across projects
- Build organizational knowledge base
- New team members get instant context
- Survives employee turnover

---

## Target Customer Segments

### Primary: Tech Startups (20-200 people)
**Why:**
- Coordination pain is real but not bureaucratic
- AI-curious and willing to experiment
- Move fast, can adopt new tools quickly
- Budget-conscious but will pay for productivity

**Personas:**
1. **Founder/CEO** - Wants to move faster, reduce meeting overhead
2. **Engineering Lead** - Wants better specs, less context-switching
3. **Product Manager** - Wants to validate ideas faster

### Secondary: Digital Agencies
**Why:**
- Multiple client projects
- Need consistent quality across teams
- Repetitive work that agents can automate

### Tertiary: Enterprise (Future)
**Why:**
- Standalone mode addresses compliance concerns
- Can start without AI, enable later
- Large budgets once value is proven

---

## Business Model & Pricing

### Hybrid Pricing Model

**Base Tier (Free/$10 per user/month):**
- Full PM functionality (standalone mode)
- 1 active agent at a time
- 100 agent messages/month
- Basic integrations

**Pro Tier ($25 per user/month):**
- Unlimited agents
- 1,000 agent messages/month
- Parallel brainstorming (up to 5 agents)
- MCP integrations
- Priority support

**Team Tier ($50 per user/month):**
- Unlimited everything
- Custom agent training
- Advanced analytics
- SLA guarantees
- Dedicated support

**Enterprise (Custom):**
- Self-hosted option
- Custom LLM providers
- Advanced security/compliance
- Dedicated success manager

### Usage-Based Component
- Additional agent messages: $0.01 per message
- Token consumption passed through at cost + 20%
- Pre-purchase message packs for discounts

### Why This Model?
- Per-seat alone discourages AI usage (misaligned incentives)
- Pure usage-based is unpredictable for customers
- Hybrid captures value while managing costs

---

## Core Feature Set

### Phase 1: MVP (Standalone + Basic AI)

**Project Management (Standalone):**
- [ ] Projects with kanban/board views
- [ ] Tasks with assignees, due dates, priorities
- [ ] Comments and activity feed
- [ ] File attachments
- [ ] Basic search and filtering
- [ ] Team member management

**AI Features:**
- [ ] Single agent chat per project
- [ ] Agent can create tasks from conversations
- [ ] Basic task breakdown suggestions
- [ ] Simple code generation via MCP

### Phase 2: Multi-Agent (Core Differentiator)

**Agent System:**
- [ ] Spawn multiple agents with personas
- [ ] Parallel brainstorming sessions
- [ ] Agent-to-agent collaboration
- [ ] Agent assignment to tasks
- [ ] Agent activity tracking

**Advanced AI:**
- [ ] PRD generation from ideas
- [ ] Technical spec writing
- [ ] Code scaffolding
- [ ] Test case generation
- [ ] Documentation writing

### Phase 3: Ecosystem

**Integrations:**
- [ ] MCP servers for major IDEs
- [ ] GitHub/GitLab automation
- [ ] Slack/Discord notifications
- [ ] CI/CD pipeline integration
- [ ] Custom MCP server SDK

**Advanced:**
- [ ] Custom agent training
- [ ] Organization knowledge base
- [ ] Analytics and insights
- [ ] Workflow automation

---

## Technical Architecture

### High-Level Components

```
┌─────────────────────────────────────────────────────────────┐
│                      Client Layer                            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │   Web App   │  │  VS Code    │  │  CLI Tool           │  │
│  │  (Next.js)  │  │  Extension  │  │  (Rust/Go)          │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      API Gateway                             │
│              (Authentication, Rate Limiting)                 │
└─────────────────────────────────────────────────────────────┘
                              │
          ┌───────────────────┼───────────────────┐
          ▼                   ▼                   ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│   Core API      │  │  Agent Runtime  │  │   MCP Server    │
│   (GraphQL/     │  │  (WebSocket +   │  │  (SSE/stdio)    │
│    REST)        │  │   Event Stream) │  │                 │
└─────────────────┘  └─────────────────┘  └─────────────────┘
          │                   │                   │
          └───────────────────┼───────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      Data Layer                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │ PostgreSQL  │  │    Redis    │  │  Vector DB          │  │
│  │ (Primary)   │  │  (Cache/    │  │  (Agent Memory)     │  │
│  │             │  │   PubSub)   │  │                     │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   LLM Provider Abstraction                   │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌────────────────┐  │
│  │ OpenAI  │  │Anthropic│  │  Local  │  │  Custom        │  │
│  │         │  │         │  │  Models │  │  Providers     │  │
│  └─────────┘  └─────────┘  └─────────┘  └────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### Key Architectural Decisions

**1. Real-Time Collaboration**
- WebSocket for agent-human real-time chat
- Event sourcing for state changes
- CRDTs for conflict resolution on concurrent edits

**2. Agent Isolation**
- Each agent runs in isolated sandbox
- Separate context/memory per agent
- Resource limits (tokens, time, API calls)

**3. State Management**
- PostgreSQL: Source of truth for projects/tasks
- Redis: Real-time presence, session state
- Vector DB: Agent memory, embeddings

**4. MCP Integration**
- MCP server exposes tools to IDEs
- Tools: create_task, update_task, spawn_agent, etc.
- Bidirectional: IDE can trigger agents, agents can update IDE

**5. Multi-LLM Support**
- Abstraction layer for LLM providers
- Provider-specific optimizations
- Fallback chains

---

## Competitive Analysis

| Tool | AI Approach | Our Advantage |
|------|-------------|---------------|
| **Linear** | Sidebar assistant | Agents as team members |
| **Notion AI** | Content generation | Execution, not just content |
| **GitHub Copilot** | Code completion | Full project context |
| **Asana Intelligence** | Task suggestions | Autonomous execution |
| **Monday.com AI** | Automation recipes | Custom agent logic |
| **Jira AI** | Natural language queries | Parallel multi-agent |

### Moat/Defensibility

1. **Agent Ecosystem**: Community-created agent personas
2. **Organization Memory**: Proprietary knowledge built over time
3. **Workflow Integration**: Deep MCP integrations
4. **Network Effects**: More users = better agent training

---

## Open Questions

1. How do we handle agent hallucinations in production?
2. What's the right balance of agent autonomy vs human oversight?
3. How do we price token consumption fairly?
4. Should agents have different "confidence levels"?
5. How do we prevent agent spam/abuse?
6. What's the migration path from existing PM tools?

---

## Next Steps

1. **Validate positioning** with 5-10 target customers
2. **Build clickable prototype** of multi-agent brainstorming
3. **Define MCP server spec** for IDE integration
4. **Create technical spike** for agent orchestration
5. **Draft PRD** for Phase 1 MVP

---

*Document created: 2026-02-26*
*Status: Brainstorm v1.0 - Ready for review*
