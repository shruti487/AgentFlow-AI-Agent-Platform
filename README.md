# AgentFlow – AI Agent Platform

AgentFlow is a full-stack AI agent platform built with Next.js and LangGraph.js. It provides a practical foundation for creating AI agents that can interact with external tools through MCP servers, request human approval before executing actions, and maintain persistent conversations.

The project focuses on keeping the architecture simple, readable, and easy to extend while supporting essential features required to build more capable AI applications.

![Demo](docs/images/hero-demo.gif)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](https://nextjs.org/)
[![LangGraph](https://img.shields.io/badge/LangGraph.js-1.x-green?logo=langchain)](https://langchain-ai.github.io/langgraphjs/)

## Features

**MCP Server Integration:** Connect external tools through stdio and HTTP-based MCP servers directly from the interface, including OAuth support for authenticated services.

**Human-in-the-Loop Approval:** Review, approve, or reject tool execution requests before the agent performs an action.

**Persistent Conversations:** Store conversation history in PostgreSQL using LangGraph's checkpointer, allowing users to continue previous conversations.

**File Uploads:** Upload images, PDFs, and text files with validation and S3-compatible storage support.

**Real-Time Streaming:** Stream agent responses using Server-Sent Events with support for OpenAI, Google, and Anthropic models.

**Observability:** Integrate Langfuse for tracing and monitoring agent execution.

For detailed instructions and configuration, see the [Usage Guide](docs/USAGE.md).

## Getting Started

### Prerequisites

Make sure you have Node.js 20.9 or later, pnpm, Docker, and an API key from OpenAI, Google, or Anthropic.

### Installation

Clone the repository and navigate to the project directory:

```bash
git clone https://github.com/agentailor/fullstack-langgraph-nextjs-agent.git
cd fullstack-langgraph-nextjs-agent
```

Install dependencies:

```bash
pnpm install
```

Configure the environment variables:

```bash
cp .env.example .env
```

Set at least one of `OPENAI_API_KEY`, `GOOGLE_API_KEY`, or `ANTHROPIC_API_KEY` in your `.env` file.

Start the required services:

```bash
docker compose up -d
```

Generate the Prisma client and apply database migrations:

```bash
pnpm prisma:generate
pnpm prisma:deploy
```

Start the development server:

```bash
pnpm dev
```

The application will be available at http://localhost:3000.

> [!WARNING]
> **Authentication is not included.** All routes, including MCP server management and uploaded files, are accessible to anyone who can reach the application. MCP server management can also start local processes. For security, `pnpm dev` binds to `127.0.0.1`. Implement authentication before exposing the application publicly. Refer to [Cameron's sign-in implementation](https://github.com/agentailor/cameron/blob/main/docs/SIGN_IN.md) for an example.

> [!NOTE]
> When updating an existing installation, use `pnpm prisma:deploy` instead of `pnpm prisma:migrate`. Prisma's `migrate dev` may detect the checkpointer's tables as schema drift and suggest a database reset, which deletes existing conversations.

## Extending the Platform with Cameron

[Cameron](https://github.com/agentailor/cameron) is a personal finance agent developed using this template. It demonstrates how the initial agent scaffold can evolve into a more complete, self-hosted AI application.

The project explores additional capabilities, with implementation details and architectural decisions documented in the repository.

Some of the key additions include:

- **Authentication and Security:** OpenID Connect sign-in, session management, same-origin checks, and Content Security Policy through [request hardening](https://github.com/agentailor/cameron/blob/main/docs/REQUEST_HARDENING.md).
- **Advanced Tool Approval:** Individual approval decisions, trusted tool allowlists, and rejection with explanations. See the [approval architecture](https://github.com/agentailor/cameron/blob/main/docs/ARCHITECTURE.md#-tool-approval-process).
- **Progressive MCP Integration:** Load tools on demand without overwhelming the agent's context using [progressive MCP disclosure](https://github.com/agentailor/cameron/blob/main/docs/MCP_DISCLOSURE.md).
- **MCP Elicitation:** Allow MCP servers to request additional user input during tool execution through [MCP elicitation](https://github.com/agentailor/cameron/blob/main/docs/MCP_ELICITATION.md).
- **Secure OAuth:** Encrypted credentials and pre-registered clients for [MCP OAuth](https://github.com/agentailor/cameron/blob/main/docs/OAUTH.md).
- **Scheduled Tasks:** Run background tasks with configurable permissions and [per-task grants](https://github.com/agentailor/cameron/blob/main/docs/TASKS.md) and [grant management](https://github.com/agentailor/cameron/blob/main/docs/GRANTS.md).
- **Agent Memory:** Maintain context and information across conversations using [persistent memory](https://github.com/agentailor/cameron/blob/main/docs/MEMORY.md).
- **Email Integration:** Interact with the agent and receive notifications through [email channels](https://github.com/agentailor/cameron/blob/main/docs/CHANNELS.md).
- **Testing and Evaluation:** Validate agent behaviour through unit tests and evaluations against the actual agent using the [testing guide](https://github.com/agentailor/cameron/blob/main/docs/TESTING.md).
- **Observability:** Monitor execution with vendor-neutral OpenTelemetry tracing, including Phoenix, Langfuse, and Jaeger. See the [observability documentation](https://github.com/agentailor/cameron/blob/main/docs/OBSERVABILITY.md).
- **Deployment and Reliability:** Explore production infrastructure and backup strategies in the [deployment guide](https://github.com/agentailor/cameron/blob/main/docs/DEPLOYING.md).

## Documentation

The repository includes documentation to help understand, configure, and extend the application.

- [Usage Guide](docs/USAGE.md) – Features, screenshots, MCP server configuration, and tool approval.
- [Architecture](docs/ARCHITECTURE.md) – Application components, data flow, and project structure.
- [MCP OAuth](docs/OAUTH.md) – Authentication and OAuth integration for MCP servers.
- [Observability](docs/OBSERVABILITY.md) – Monitoring and tracing configuration.
- [API Documentation](docs/API.md) – API reference, with OpenAPI documentation available at `/api-docs`.
- [AGENTS.md](AGENTS.md) – Development conventions, commands, and guidance for coding agents.
- [Contributing](CONTRIBUTING.md) – Guidelines for contributing to the project.

## Support and Further Development

For guidance on designing and optimizing LangGraph-based AI agents, including RAG pipelines, memory management, latency optimization, and system architecture, connect through [LinkedIn](https://www.linkedin.com/in/ali-ibrahim-junior/).

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.