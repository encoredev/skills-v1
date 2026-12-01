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
npx skills add encoredev/skills-v1 --skill encore-v1-getting-started --skill encore-v1-api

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
| `encore-v1-install` | Install, update, and find the Encore CLI, plus Docker and Node.js for local development |
| `encore-v1-login` | Log in to Encore Cloud, including without a browser using an auth key |
| `encore-v1-link-app` | Link a local app to Encore Cloud, or register it as a new Encore Cloud app |
| `encore-v1-create-app` | Create an app with `encore app create` without prompts, or register or clone an existing one |
| `encore-v1-run` | Run an app locally, check it with `encore check`, and fix startup errors |
| `encore-v1-mcp` | Connect an AI tool to Encore's local MCP server and the Encore Cloud MCP server |

### Architecture

| Skill | Description |
|-------|-------------|
| `encore-v1-architecture` | Design service boundaries, data ownership, and communication |

### Deploying

| Skill | Description |
|-------|-------------|
| `encore-v1-deploy` | Deploy to Encore Cloud from the Encore git remote or GitHub, deploy again, and fix failed deploys |

### TypeScript

| Skill | Description |
|-------|-------------|
| `encore-v1-getting-started` | Set up Encore.ts from scratch: install, log in, create an app, run it, and connect MCP |
| `encore-v1-logging` | Add useful structured logging |
| `encore-v1-api` | Define typed API endpoints (`api(...)`) |
| `encore-v1-webhook` | Receive inbound webhooks via `api.raw(...)` |
| `encore-v1-auth` | Protect endpoints with authentication |
| `encore-v1-database` | Postgres queries, migrations, ORM integration |
| `encore-v1-pubsub` | Pub/Sub topics and subscriptions |
| `encore-v1-cron` | Scheduled / periodic jobs |
| `encore-v1-bucket` | Object storage (file uploads, images, blobs) |
| `encore-v1-cache` | Redis-backed caching with typed keyspaces |
| `encore-v1-secret` | API keys, credentials, signing secrets |
| `encore-v1-service` | Implement services and project layout |
| `encore-v1-testing` | Test APIs with Vitest |
| `encore-v1-frontend` | Connect React/Next.js apps |
| `encore-v1-code-review` | Review code for best practices |
| `encore-v1-migrate` | Migrate existing backends to Encore |

### Go

| Skill | Description |
|-------|-------------|
| `encore-v1-go-getting-started` | Set up Encore Go from scratch: install, log in, create an app, run it, and connect MCP |
| `encore-v1-go-logging` | Add useful structured logging |
| `encore-v1-go-api` | Define typed API endpoints (`//encore:api`) |
| `encore-v1-go-webhook` | Receive inbound webhooks via `//encore:api raw` |
| `encore-v1-go-auth` | Protect endpoints with authentication |
| `encore-v1-go-database` | Postgres queries and migrations |
| `encore-v1-go-pubsub` | Pub/Sub topics and subscriptions |
| `encore-v1-go-cron` | Scheduled / periodic jobs |
| `encore-v1-go-bucket` | Object storage (file uploads, images, blobs) |
| `encore-v1-go-cache` | Redis-backed caching with typed keyspaces |
| `encore-v1-go-secret` | API keys, credentials, signing secrets |
| `encore-v1-go-service` | Implement services and project layout |
| `encore-v1-go-testing` | Test APIs and services |
| `encore-v1-go-code-review` | Review code for best practices |

## References

- [Encore.ts Documentation](https://encore.dev/docs)
- [Encore GitHub](https://github.com/encoredev/encore)

## License

Apache-2.0
