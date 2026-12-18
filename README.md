# AgentFlow – AI Agent Platform

A full-stack AI agent platform built with **Next.js** and **LangGraph.js**. Agents can call external tools through **MCP servers**, pause for **human approval** before acting, and keep **persistent conversations** across sessions.

![Demo](docs/images/hero-demo.gif)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](https://nextjs.org/)
[![LangGraph](https://img.shields.io/badge/LangGraph.js-1.x-green?logo=langchain)](https://langchain-ai.github.io/langgraphjs/)

**Live Demo:** [AgentFlow](https://your-deployed-url.com) <!-- replace with your real link, or delete this line -->

> **Attribution:** Built on top of the open-source [fullstack-langgraph-nextjs-agent](https://github.com/agentailor/fullstack-langgraph-nextjs-agent) template by agentailor (MIT License). The **My Contributions** section lists what I added or changed.

## Features

| Feature | Description |
|---|---|
| MCP integration | Connect tools via stdio and HTTP MCP servers from the UI, with OAuth support |
| Human-in-the-loop | Approve or reject each tool call before the agent runs it |
| Persistent chat | Conversation history stored in PostgreSQL via LangGraph's checkpointer |
| File uploads | Images, PDFs and text files with validation and S3-compatible storage |
| Streaming | Real-time responses over Server-Sent Events |
| Multi-model | OpenAI, Google and Anthropic models supported |
| Observability | Tracing and monitoring with Langfuse |

## My Contributions

<!-- Fill in ONLY what you actually did. Delete lines that don't apply. -->

- Added: _e.g., a custom MCP server / tool for ..._
- Modified: _e.g., the approval flow to support ..._
- Improved: _e.g., UI, error handling, prompts, tests_
- Deployed: _platform + link_

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js, React, TypeScript, Tailwind CSS |
| Agent framework | LangGraph.js, MCP |
| Database | PostgreSQL, Prisma |
| Infra | Docker, Docker Compose |
| Observability | Langfuse |

## Architecture

```
User --> Next.js UI --> API routes (SSE stream)
                             |
                       LangGraph agent --> LLM (OpenAI / Google / Anthropic)
                             |
             +---------------+----------------+
        MCP servers    Approval step      PostgreSQL
       (stdio / HTTP)  (human-in-loop)    (checkpointer)
```

## Getting Started (Local)

### Prerequisites

- Node.js 20.9+
- pnpm
- Docker
- An API key from OpenAI, Google, or Anthropic

### Installation

```bash
git clone https://github.com/shruti487/<your-repo-name>.git
cd <your-repo-name>
pnpm install
cp .env.example .env
```

Set at least one of `OPENAI_API_KEY`, `GOOGLE_API_KEY`, or `ANTHROPIC_API_KEY` in `.env`.

```bash
docker compose up -d          # starts PostgreSQL and other services
pnpm prisma:generate          # generate Prisma client
pnpm prisma:deploy            # apply migrations
pnpm dev                      # http://localhost:3000
```

## Deployment

### Environment Variables

| Variable | Required | Purpose |
|---|---|---|
| `OPENAI_API_KEY` / `GOOGLE_API_KEY` / `ANTHROPIC_API_KEY` | At least one | LLM provider |
| `DATABASE_URL` | Yes | PostgreSQL connection string |
| S3 credentials | Optional | File upload storage |
| Langfuse keys | Optional | Tracing and monitoring |

See `.env.example` for the full list.

### Deploy to Vercel (or similar)

1. Create a managed PostgreSQL database (e.g. Neon, Supabase, or Railway) and copy its connection string.
2. Push the repo to GitHub and import it in Vercel.
3. Add the environment variables above in the project settings.
4. Run migrations against the production database:
   ```bash
   pnpm prisma:deploy
   ```
5. Deploy and open the generated URL.

### Self-hosting with Docker

```bash
docker compose up -d
pnpm build
pnpm start
```

### Before going public

> **Authentication is not included.** All routes, including MCP server management and uploaded files, are open to anyone who can reach the app. MCP management can also start local processes, and local `pnpm dev` binds to `127.0.0.1` for this reason. Add authentication before exposing a deployment publicly.

> **Migrations:** On existing installs use `pnpm prisma:deploy`, not `prisma migrate dev`. Prisma may treat the checkpointer tables as drift and suggest a reset, which deletes conversations.

## Documentation

- [Usage Guide](docs/USAGE.md): features, MCP server configuration, tool approval
- [Architecture](docs/ARCHITECTURE.md): components, data flow, project structure
- [MCP OAuth](docs/OAUTH.md): authentication for MCP servers
- [Observability](docs/OBSERVABILITY.md): monitoring and tracing
- [API Documentation](docs/API.md): API reference, OpenAPI docs at `/api-docs`

## Roadmap

- [ ] Authentication
- [ ] Tests for the agent and approval flow
- [ ] Additional custom MCP tools

## Acknowledgements

- Original template: [agentailor/fullstack-langgraph-nextjs-agent](https://github.com/agentailor/fullstack-langgraph-nextjs-agent)
- [LangGraph.js](https://langchain-ai.github.io/langgraphjs/) and [Model Context Protocol](https://modelcontextprotocol.io/)

## License

MIT. See [LICENSE](LICENSE). The original copyright notice is retained as the license requires.

## Author

**Shruti Chopra** · [GitHub](https://github.com/shruti487) · [LinkedIn](https://www.linkedin.com/in/shruti-chopra-3aa747220)
