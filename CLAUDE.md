# Encore Skills - Agent Instructions

This repository contains skills for building backend applications with Encore v1 (Encore.ts and Encore Go). Skills for the Encore Cloud SDK (Encore v2) live in `encoredev/skills`. Every skill's `name` starts with `encore-v1-` and its `description` with `Encore v1 - `, so that the skills can be installed next to the Cloud SDK skills without overwriting them. The plugin is named `encore-skills-v1`.

## What is Encore.ts?

Encore.ts is a TypeScript backend framework where your code defines infrastructure. Write your application → Encore provisions databases, Pub/Sub, cron jobs, and more in your AWS/GCP account automatically.

## When to Use These Skills

### Shared Skills

| Skill | Trigger Keywords |
|-------|------------------|
| `encore-v1-install` | install Encore, encore: command not found, PATH, update CLI, encore version update, Docker not running |
| `encore-v1-login` | log in, sign up, encore auth login, not logged in, auth key, ENCORE_AUTH_KEY, CI login |
| `encore-v1-link-app` | link app, connect to Encore Cloud, register app, encore app link, encore app init, empty id, no encore remote, not linked |
| `encore-v1-create-app` | new app, encore app create, scaffold, template, --example, encore app init, encore app clone |
| `encore-v1-run` | run locally, encore run, encore check, localhost:4000, local dashboard, port in use, background run |
| `encore-v1-mcp` | MCP, encore mcp, local MCP, Cloud MCP, api.encore.dev/mcp, encore-local, encore-cloud, connect Claude Code or Cursor, API key |
| `encore-v1-architecture` | architecture, service boundaries, monolith vs microservices, split or merge, API vs Pub/Sub, data ownership |
| `encore-v1-deploy` | deploy, git push encore, GitHub deploy, Encore Cloud, staging, production, deploy again, redeploy, deploy failed, no encore remote, encore app clone |

### TypeScript Skills

| Skill | Trigger Keywords |
|-------|------------------|
| `encore-v1-getting-started` | set up Encore, brand new, first time, get started, hello world, just starting out |
| `encore-v1-logging` | structured logging, log.info, log.error, log fields, log levels, noisy logs |
| `encore-v1-api` | typed endpoint, route, REST, GET/POST, request/response, validation |
| `encore-v1-webhook` | webhook, /webhooks/*, raw HTTP, api.raw, Stripe, GitHub, signature |
| `encore-v1-auth` | auth, login, bearer token, JWT, Authorization header, 401, 403 |
| `encore-v1-database` | postgres, table, sql, query, migration, drizzle, prisma, schema |
| `encore-v1-pubsub` | pub/sub, topic, subscription, broadcast, event, queue, fan out |
| `encore-v1-cron` | cron, schedule, daily, hourly, periodic, batch job, every N |
| `encore-v1-bucket` | bucket, object storage, S3, GCS, file upload, image upload, blob |
| `encore-v1-cache` | cache, redis, key-value, TTL, rate limit, leaderboard, expire |
| `encore-v1-secret` | secret, API key, credentials, signing key, encore secret set |
| `encore-v1-service` | add service, create service, microservice, encore.service.ts, service directory, lay out, systems folder, ~encore/clients |
| `encore-v1-testing` | test, vitest, unit test, integration, encore test, isolated database |
| `encore-v1-frontend` | frontend, client, react, nextjs, cors, fetch, generate client |
| `encore-v1-code-review` | review, audit, anti-pattern, best practices, before merge |
| `encore-v1-migrate` | migrate, convert, port, transition, express, fastify, hono |

### Go Skills

| Skill | Trigger Keywords |
|-------|------------------|
| `encore-v1-go-getting-started` | set up Encore Go, brand new Go, first time, get started, hello world, just starting out |
| `encore-v1-go-logging` | go, structured logging, rlog.Info, rlog.Error, log fields, noisy logs |
| `encore-v1-go-api` | go, typed endpoint, //encore:api, route, REST, GET/POST, request/response |
| `encore-v1-go-webhook` | go, webhook, /webhooks/*, //encore:api raw, Stripe, GitHub, signature |
| `encore-v1-go-auth` | go, auth, login, bearer token, JWT, Authorization header, 401, 403 |
| `encore-v1-go-database` | go, postgres, table, sql, query, migration, sqldb |
| `encore-v1-go-pubsub` | go, pub/sub, topic, subscription, broadcast, event, queue, fan out |
| `encore-v1-go-cron` | go, cron, schedule, daily, hourly, periodic, batch job, every N |
| `encore-v1-go-bucket` | go, bucket, object storage, S3, GCS, file upload, image upload, blob |
| `encore-v1-go-cache` | go, cache, redis, key-value, TTL, rate limit, leaderboard, expire |
| `encore-v1-go-secret` | go, secret, API key, credentials, secrets struct, encore secret set |
| `encore-v1-go-service` | add Go service, create Go service, microservice, service package, project layout, internal package, cross-service call |
| `encore-v1-go-testing` | go, test, *_test.go, encore test, isolated database |
| `encore-v1-go-code-review` | go, review, audit, anti-pattern, best practices, before merge |
| `encore-v1-frontend` | frontend, client, react, nextjs, cors, fetch, generate client |

## Key Patterns to Remember

### Infrastructure is Declarative

All infrastructure (databases, topics, cron jobs, buckets, secrets) must be declared at package level:

```typescript
// CORRECT: Package level
const db = new SQLDatabase("mydb", { migrations: "./migrations" });

// WRONG: Inside functions
function setup() {
  const db = new SQLDatabase("mydb", { migrations: "./migrations" });
}
```

### APIs are Functions, Not Routes

```typescript
// CORRECT: Encore
export const getUser = api(
  { method: "GET", path: "/users/:id", expose: true },
  async ({ id }) => findUser(id)
);

// WRONG: Express-style routes
app.get('/users/:id', handler);
```

### Cross-Service Calls Use ~encore/clients

```typescript
// CORRECT
import { user } from "~encore/clients";
await user.getUser({ id });

// WRONG: Direct imports across services
import { getUser } from "../user/api";
```

### Use ES6 Imports

```typescript
// CORRECT
import { api } from "encore.dev/api";

// WRONG
const { api } = require("encore.dev/api");
```

## Common Mistakes to Avoid

1. Declaring infrastructure inside functions
2. Using `require()` instead of `import`
3. Direct imports between services instead of `~encore/clients`
4. String concatenation in SQL (use template literals)
5. Returning error objects instead of throwing `APIError`
6. Non-idempotent Pub/Sub subscription handlers

## Skill Files Location

All skills are in `plugins/encore-skills-v1/skills/*/SKILL.md`
