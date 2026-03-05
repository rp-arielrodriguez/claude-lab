# Claude Lab — Reference Handout

> Keep this open during the lab session. It has everything you need.

---

## Setup Checklist

```bash
# Verify Claude CLI
claude --version

# Verify Go (for Liga project)
go version

# Verify Docker/Podman
docker info  # or: podman info

# AWS credentials
aws sts get-caller-identity

# Set Go private modules (Liga)
export GOPRIVATE=github.com/recarga/*
```

---

## Claude Quick Reference

| Action | Command |
|--------|---------|
| Start session | `claude` |
| Clear context | `/clear` |
| Save progress | type `checkpoint` |
| See available actions | `ctrl+p` |
| Exit | `ctrl+c` or `/exit` |

### Prompting Tips

1. **Be specific** — "Find all `@Configuration` classes and list their `@Bean` methods" > "look at the config"
2. **Iterate** — Short prompts, build on responses. Don't write essays.
3. **Ask for plans** — "Create a plan before making changes" avoids wasted work.
4. **Constrain scope** — "Only look at files in `src/main/java/.../configuration/`"
5. **Verify** — Claude can be confidently wrong. Always test/check outputs.

---

## Project 1: Bean Loading Detective

### Problem Statement

`recarga-ts` has non-deterministic Spring bean initialization in the **dev environment**. The same Docker image sometimes starts fine, sometimes fails with bean wiring errors. Locally it works consistently.

### What You Know

- It's a Spring Boot application in the `recarga/recarga-ts` repo
- **Canary deployments fail in dev** — pods never become ready
- Bean dependency wiring errors cause `APPLICATION FAILED TO START`
- The failure is **non-deterministic** — same image, different outcomes
- Locally, the same code starts fine

**You don't have pre-mapped clues.** Part of this project is using Claude to explore an unfamiliar codebase and discover the architecture from scratch.

### Canary Failures & Observability

The failures are visible in **New Relic** — this is a key part of the investigation. Use Claude to help you mine observability data:

- **NR App:** `ts-worker-app` (dev environment)
- **Where to look:** Deployments tab, Logs, Errors
- Real canary failure logs with stack traces and bean wiring errors exist there
- Correlate timestamps — which deploys failed vs succeeded, what changed?
- Feed real error logs into Claude to pattern-match across failures
- Look for: which beans/configurations appear in errors, are they always the same or different each time?
- There's more than one way to query New Relic. The UI is one. Ask Claude what else is available — you might find a more programmatic approach useful for correlating data across deploys. An API key has been provisioned for this.

### Investigation Strategy

Ask Claude to help you with each phase:

**Phase 1 — Explore the codebase**
- What's the module structure?
- Where are the `@Configuration` classes?
- How is the application bootstrapped?
- What Spring profiles exist?

**Phase 2 — Map dependencies**
- Find all `@Bean` methods and their dependency chains
- Search for `@Lazy`, `@DependsOn`, `@PostConstruct`, `@Order`
- Check for `allow-circular-references` or `allow-bean-definition-overriding`
- Identify beans that depend on external resources (DB, Redis, queues)

**Phase 3 — Compare environments**
- Diff the dev vs local profile configurations
- Look for differences in connection pools, timeouts, endpoints
- Check conditional beans (`@ConditionalOn*`) that differ by profile

**Phase 4 — Hypothesize and propose**
- What environmental factors cause non-deterministic bean ordering?
- What's the minimal fix? What's the proper long-term refactor?

### Starter Prompts

Copy-paste and adapt:

```
# 1. Explore from scratch
"Explore the recarga-ts codebase. What's the module structure? Where are
the Spring @Configuration classes? How is the application bootstrapped?"

# 2. Map bean dependencies
"Find all @Configuration classes and list every @Bean method with its
dependencies. Flag any circular references you detect."

# 3. Find fragile patterns
"Search the codebase for all uses of @Lazy, @DependsOn, @PostConstruct,
@EventListener(ContextRefreshedEvent), allow-circular-references, and
allow-bean-definition-overriding. Explain why each exists."

# 4. Compare profiles
"Compare the dev and local profile configurations. What differences
could affect Spring bean initialization order or timing?"

# 5. Mine the canary failures
"Help me query New Relic for recent canary deployment failures in
ts-worker-app (dev). I want to find the startup error logs —
specifically APPLICATION FAILED TO START messages. Let's correlate
which beans fail across different deploys."

# 6. Root cause hypothesis
"Given the canary failure logs we found and that the app starts fine
locally, what environmental factors could cause bean creation order
to differ? Consider: JVM class loading, connection pool timing,
conditional beans, network latency, resource availability."
```

### Deliverable

A markdown document with:
- Codebase architecture overview (discovered via Claude)
- Root cause analysis (or top 3 hypotheses ranked by likelihood)
- Bean dependency graph (text-based or mermaid diagram)
- Profile comparison table
- Proposed fix strategy (minimal fix vs long-term refactor)
- (Bonus) A test that reproduces the failure

---

## Project 2: Local Dev Setup (mise + Liga)

### Problem Statement

`recarga-users` and `recarga-ts` have a streamlined local dev setup: `mise run start` goes from clone to running app. Your project probably doesn't — it likely has hardcoded connection strings, manual setup steps, and tribal knowledge. Let's fix that by replicating the pattern.

### How It Works (the full flow)

```
mise run start
  |
  ├── [1] check-aws-profile  — validates AWS SSO creds (dev account)
  ├── [2] liga                — resolves {{ }} placeholders → local containers + dev endpoints
  └── [3] app start           — Spring profiles: dev,local,liga (liga wins for infra)
```

**What runs where:**

| Local (containers via Liga) | Remote (dev environment) |
|-----------------------------|--------------------------|
| SQS, S3, SNS (LocalStack) | PostgreSQL (pgbouncer-dev) |
| Redis (Valkey) | Microservice APIs |
| Kafka, RabbitMQ, OpenSearch | Keycloak, Auth |
| Temporal | |

### Reference Implementations

Study these before starting:

**`recarga-users`:**
- `mise.toml` — tool pinning + task chain (setup → check-aws → liga → start)
- `repository/config/application.liga.properties` — ~100 placeholders
- `DEVELOP.md` — onboarding doc
- `.scripts/check-aws-profile.sh`

**`recarga-ts`:**
- Same `mise.toml` pattern + extra tasks (`rabbitmq-wait`, `rabbitmq-exchanges`)
- `src/main/resources/config/application.liga.properties` — SQS, Redis, Kafka, RabbitMQ, OpenSearch, Temporal
- Env vars for LocalStack in start task

### The Resource Catalog

All `{{ legacy/... }}` paths resolve against entries in **`devex/domains/legacy/index.ts`**. This file registers existing AWS resources (SQS, S3, Redis, MSK, etc.) using Pulumi Reference components. Liga reads the stored metadata from S3.

If your infra dependency isn't in the catalog, you need to add a Reference component in the `devex` repo.

### Key Files You'll Create

| File | Purpose | Committed? |
|------|---------|------------|
| `mise.toml` | Tool pinning + task definitions | Yes |
| `application.liga.properties` | Input template with `{{ }}` placeholders | Yes |
| `application-liga.properties` | Output with resolved localhost URLs | **No** (gitignored) |
| `.scripts/check-aws-profile.sh` | AWS account validation | Yes |
| `DEVELOP.md` | Onboarding instructions | Yes |

### Liga Placeholder Syntax

```
{{ legacy/resource-name }}              # default value (connection string)
{{ legacy/resource-name.property }}     # specific property (.host, .port, .queueUrl, etc)
```

### Step-by-Step Mission

1. **Study the reference** — Read `mise.toml`, `application.liga.properties`, and `DEVELOP.md` in recarga-users or recarga-ts
2. **Audit your project** — Find all infra dependencies (what's hardcoded? what's in env vars?)
3. **Create `mise.toml`** — Tool pinning, setup task, liga task, start task
4. **Create liga input file** — Map deps to `{{ legacy/resource-name }}` placeholders
5. **Check the devex catalog** — Are your resources in `devex/domains/legacy/index.ts`? Add missing ones
6. **Wire and test** — `mise run start`, verify app starts
7. **Ship it** — Update `.gitignore`, write `DEVELOP.md`, open PR

### Starter Prompts

```
# 1. Understand the reference implementation
"Read mise.toml, DEVELOP.md, and application.liga.properties in
recarga-users (or recarga-ts). Explain the full local dev setup
flow from clone to running app."

# 2. Audit my project
"Scan all config files in this project. List every external infra
dependency (Redis, SQS, Kafka, RabbitMQ, DBs, Temporal, etc).
Show me what's hardcoded vs. externalized."

# 3. Check the devex catalog
"Read devex/domains/legacy/index.ts. Which of my project's infra
dependencies are already registered? Which ones are missing?"

# 4. Create mise.toml
"Create a mise.toml for this project following the recarga-ts pattern.
Include: tool pinning, setup task, check-aws-profile, liga task,
and start task with the right Spring profiles."

# 5. Create the liga input file
"Create an application.liga.properties mapping each infra dependency
to its {{ legacy/resource-name }} placeholder using the resource
names from the devex catalog."

# 6. Troubleshoot
"mise run start fails because liga can't resolve {{ legacy/my-redis }}.
Help me debug: is it in the devex catalog? Do I have AWS creds?
Should I add a new Reference component?"
```

### Deliverable

- `mise run start` works from a clean clone
- PR with: `mise.toml`, liga input file, `DEVELOP.md`, `.gitignore` updates
- (Bonus) New Reference components added to `devex` if your infra wasn't in the catalog

