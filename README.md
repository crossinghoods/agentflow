# AgentFlow - AI-Native Project Management

**The first project management platform built for human-AI collaboration.**

## Vision

AI agents are team members, not tools. AgentFlow enables parallel brainstorming, execution autonomy, and persistent organizational memory through AI-native workflows.

## Key Differentiators

- **Parallel Brainstorming** - Spawn 5-10 agents with different personas simultaneously
- **Execution Autonomy** - Agents don't just plan, they execute (research, specs, code)
- **MCP Integration** - Deep IDE/CLI connectivity via Model Context Protocol
- **Works Standalone** - Full PM functionality without AI, shines with it

## Documentation

| Document | Description |
|----------|-------------|
| [BRAINSTORM.md](BRAINSTORM.md) | Initial concepts, positioning, competitive analysis |
| [PRD.md](PRD.md) | Product Requirements Document - features, user stories, pricing |
| [TECH_SPEC.md](TECH_SPEC.md) | Technical architecture, data models, deployment |
| [MCP_SPEC.md](MCP_SPEC.md) | Model Context Protocol server specification |

## Tech Stack

- **Frontend:** Next.js 15, Tailwind, Radix
- **Backend:** Node.js (API + Orchestrator), Go (MCP Gateway + LLM Router)
- **Database:** PostgreSQL, Redis, Neo4j, Pinecone
- **Agent Runtime:** gVisor (v1), Firecracker (v2)
- **Orchestration:** Temporal
- **Event Bus:** NATS JetStream

## Target Customers

Tech startups (10-50 people) - engineering teams who want to move faster with less meeting overhead.

## Status

Planning complete. 45 implementation tasks defined. Ready for development.

---

*Mission Control:* https://mission-control.crossinghoods.com/projects/2
