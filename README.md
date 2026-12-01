# Encore v1 Skills

> **These skills are for Encore v1 apps**: an `encore.app` file (no `.json`), `encore.dev/api` imports or `//encore:api` comments. For the Encore Cloud SDK (Encore v2: `encore.app.json`, any web framework, TypeScript, Go, Python or Rust), install [encoredev/skills](https://github.com/encoredev/skills) instead. This repository is maintained for v1 apps and receives fixes only.

Agent skills for building backend applications with [Encore](https://encore.dev) v1, the backend framework for Go and TypeScript.

## What These Skills Do

Encore is a backend framework with built-in infrastructure. You declare what you need (databases, Pub/Sub, cron jobs, etc.) in code, and Encore understands how to run it.

These skills help AI agents use Encore's declarative patterns correctly:

- **Declarative infrastructure** - define resources in code
- **Type-safe APIs** - request/response validation built-in
- **Service-to-service calls** - automatic type safety across service boundaries
- **Built-in observability** - tracing, metrics, and logging out of the box

The setup skills take an agent from a machine without Encore to a running app: install the CLI, log in, create the app, and run it. An agent with these skills installed needs no other context to start using Encore.

### How Infrastructure Works

- **Local development** (`encore run`) - Encore provisions Docker containers automatically (Postgres, Redis, etc.)
- **Production deployment** - Either use [Encore Cloud](https://encore.dev/cloud) to provision in your AWS/GCP account, or self-host using the generated infrastructure configuration

## Installation

```bash
npx skills add encoredev/skills-v1
```

Works with Cursor, Claude Code, Codex, OpenCode, and 10+ other agents.

```bash
# List available skills
npx skills add encoredev/skills-v1 --list

# Install specific skills
npx skills add encoredev/skills-v1 --skill encore-getting-started --skill encore-api

# Install to specific agents
npx skills add encoredev/skills-v1 -a cursor -a claude-code

# Global installation
npx skills add encoredev/skills-v1 -g
```

### Claude Code Marketplace

If you prefer to use Claude Code directly:

```bash
claude plugin marketplace add encoredev/skills-v1
claude plugin install encore-skills-v1@encore-skills-v1
```

### Manual Installation

Copy the `SKILL.md` files from `encore/` to your agent's skills directory.

## Available Skills

### Setup

| Skill | Description |
|-------|-------------|
| `encore-install` | Install, update, and find the Encore CLI, plus Docker and Node.js for local development |
| `encore-login` | Log in to Encore Cloud, including without a browser using an auth key |
| `encore-link-app` | Link a local app to Encore Cloud, or register it as a new Encore Cloud app |
| `encore-create-app` | Create an app with `encore app create` without prompts, or register or clone an existing one |
| `encore-run` | Run an app locally, check it with `encore check`, and fix startup errors |
| `encore-mcp` | Connect an AI tool to Encore's local MCP server and the Encore Cloud MCP server |

### Architecture

| Skill | Description |
|-------|-------------|
| `encore-architecture` | Design service boundaries, data ownership, and communication |

### Deploying

| Skill | Description |
|-------|-------------|
| `encore-deploy` | Deploy to Encore Cloud from the Encore git remote or GitHub, deploy again, and fix failed deploys |

### TypeScript

| Skill | Description |
|-------|-------------|
| `encore-getting-started` | Set up Encore.ts from scratch: install, log in, create an app, run it, and connect MCP |
| `encore-logging` | Add useful structured logging |
| `encore-api` | Define typed API endpoints (`api(...)`) |
| `encore-webhook` | Receive inbound webhooks via `api.raw(...)` |
| `encore-auth` | Protect endpoints with authentication |
| `encore-database` | Postgres queries, migrations, ORM integration |
| `encore-pubsub` | Pub/Sub topics and subscriptions |
| `encore-cron` | Scheduled / periodic jobs |
| `encore-bucket` | Object storage (file uploads, images, blobs) |
| `encore-cache` | Redis-backed caching with typed keyspaces |
| `encore-secret` | API keys, credentials, signing secrets |
| `encore-service` | Implement services and project layout |
| `encore-testing` | Test APIs with Vitest |
| `encore-frontend` | Connect React/Next.js apps |
| `encore-code-review` | Review code for best practices |
| `encore-migrate` | Migrate existing backends to Encore |

### Go

| Skill | Description |
|-------|-------------|
| `encore-go-getting-started` | Set up Encore Go from scratch: install, log in, create an app, run it, and connect MCP |
| `encore-go-logging` | Add useful structured logging |
| `encore-go-api` | Define typed API endpoints (`//encore:api`) |
| `encore-go-webhook` | Receive inbound webhooks via `//encore:api raw` |
| `encore-go-auth` | Protect endpoints with authentication |
| `encore-go-database` | Postgres queries and migrations |
| `encore-go-pubsub` | Pub/Sub topics and subscriptions |
| `encore-go-cron` | Scheduled / periodic jobs |
| `encore-go-bucket` | Object storage (file uploads, images, blobs) |
| `encore-go-cache` | Redis-backed caching with typed keyspaces |
| `encore-go-secret` | API keys, credentials, signing secrets |
| `encore-go-service` | Implement services and project layout |
| `encore-go-testing` | Test APIs and services |
| `encore-go-code-review` | Review code for best practices |

## References

- [Encore.ts Documentation](https://encore.dev/docs)
- [Encore GitHub](https://github.com/encoredev/encore)

## License

Apache-2.0
