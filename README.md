# AgentFlow – AI Agent Platform

A full-stack AI agent platform built with **Next.js** and **LangGraph.js**. Agents can call external tools through **MCP servers**, pause for **human approval** before acting, and keep **persistent conversations** across sessions.

> **Attribution:** This project is built on top of the open-source [fullstack-langgraph-nextjs-agent](https://github.com/agentailor/fullstack-langgraph-nextjs-agent) template by agentailor (MIT License). Sections marked **My contributions** describe what I added or changed.

![Demo](docs/images/demo.gif)
<!-- Replace with your own screenshot or GIF of your version -->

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

- [ ] Added: _e.g., a custom MCP server / tool for ..._
- [ ] Modified: _e.g., the approval flow to support ..._
- [ ] Improved: _e.g., UI, error handling, prompts, tests_
- [ ] Deployed: _e.g., Vercel / Cloudflare / AWS, link here_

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
User ──▶ Next.js UI ──▶ API routes (SSE stream)
                              │
                        LangGraph agent ──▶ LLM (OpenAI / Google / Anthropic)
                              │
              ┌───────────────┼────────────────┐
         MCP servers   Approval step     PostgreSQL
        (stdio / HTTP) (human-in-loop)   (checkpointer)
```

## Getting Started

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
docker compose up -d
pnpm prisma:generate
pnpm prisma:deploy
pnpm dev
```

Open <http://localhost:3000>.

> **Security note:** Authentication is not included. Do not expose this app publicly without adding it. MCP server management can start local processes.

> **Tip:** Use `pnpm prisma:deploy` (not `prisma migrate dev`) on existing installs, otherwise the checkpointer tables may be flagged as drift and your conversations could be reset.

## Project Structure

```
├── app/            # Next.js routes and API endpoints
├── components/     # UI components
├── lib/            # Agent graph, MCP client, utilities
├── prisma/         # Schema and migrations
├── docs/           # Extra documentation
└── docker-compose.yml
```
<!-- Adjust folders to match your actual repo -->

## Roadmap

- [ ] Authentication
- [ ] Deployment (Vercel / Cloudflare)
- [ ] Tests for agent and approval flow

## Acknowledgements

- Original template: [agentailor/fullstack-langgraph-nextjs-agent](https://github.com/agentailor/fullstack-langgraph-nextjs-agent)
- [LangGraph.js](https://langchain-ai.github.io/langgraphjs/), [Model Context Protocol](https://modelcontextprotocol.io/)


## Author

**Shruti Chopra** · [GitHub](https://github.com/shruti487) · [LinkedIn](https://www.linkedin.com/in/shruti-chopra-3aa747220)
