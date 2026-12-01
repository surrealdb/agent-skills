# SurrealDB Agent Skills

Official [SurrealDB](https://surrealdb.com) agent skills for use in agentic
workflows. Agent Skills are folders of instructions, scripts, and resources
that agents can discover and use to do things more accurately and efficiently.
Compatible with most AI agents including Claude Code, GitHub Copilot, Cursor,
Cline, and many others.

The skills in this repo follow the [Agent Skills](https://agentskills.io/)
format.

## Installation

### As a plugin (recommended)

Claude Code:

```bash
/plugin marketplace add surrealdb/agent-skills
/plugin install surrealdb@surrealdb
```

Third-party marketplaces do not auto-update by default. We recommend enabling
it so you always get the latest skills: run `/plugin`, open the **Marketplaces**
tab, select `surrealdb`, and choose **Enable auto-update**.

Codex:

```bash
codex plugin marketplace add surrealdb/agent-skills
```

Then install `surrealdb` from the plugin directory. To pick up new releases,
run `codex plugin marketplace upgrade surrealdb` periodically.

Cursor reads `.cursor-plugin/plugin.json`.

### Install all skills

```bash
npx skills add surrealdb/agent-skills
```

### Install a specific skill

```bash
npx skills add surrealdb/agent-skills --skill surrealql
npx skills add surrealdb/agent-skills --skill surrealql-performance
npx skills add surrealdb/agent-skills --skill surrealql-functions
npx skills add surrealdb/agent-skills --skill surrealkit
npx skills add surrealdb/agent-skills --skill surrealdb-vector
npx skills add surrealdb/agent-skills --skill surrealdb-python
npx skills add surrealdb/agent-skills --skill surrealdb-js
npx skills add surrealdb/agent-skills --skill surrealdb-cli
npx skills add surrealdb/agent-skills --skill surrealdb-docs
npx skills add surrealdb/agent-skills --skill surrealdb-agent-memory-docs
```

### Local install from repository

1. Clone the repository:

   ```bash
   git clone https://github.com/surrealdb/agent-skills.git
   ```

2. Copy the `skills/` directory to the location where your coding agent reads
   its skills or context files. Refer to your agent's documentation for the
   correct path.

## Available Skills

<details>
<summary><strong>surrealql</strong></summary>

Core SurrealQL query language reference covering syntax, best practices, schema
definitions, graph relationships, and common patterns.

**Use when:**

- Writing SurrealQL queries (SELECT, CREATE, UPDATE, DELETE, RELATE)
- Designing schemas with DEFINE TABLE, DEFINE FIELD, and DEFINE INDEX
- Working with graph relationships and record IDs
- Migrating from traditional SQL to SurrealQL
- Setting up live queries for real-time updates

</details>

<details>
<summary><strong>surrealql-performance</strong></summary>

Performance optimization for SurrealDB: record ID and key design for locality and
range scans, indexing strategy, and computed/derived fields.

**Use when:**

- Designing record IDs and keys for efficient lookups and range scans
- Choosing between standard, unique, full-text, or vector indexes
- Verifying index usage with `EXPLAIN` and avoiding over-indexing
- Precomputing values with computed fields, views, or events
- Diagnosing and fixing slow queries

</details>

<details>
<summary><strong>surrealql-functions</strong></summary>

Discover and use SurrealDB's built-in SurrealQL functions with version-current
signatures via the SurrealQL language server and tree-sitter grammar, plus a
namespace catalog linking every function group to its docs.

**Use when:**

- Looking up which built-in function to use or its exact signature
- Getting editor completions, hover, and signature help for `.surql` files
- Confirming a function exists in the installed SurrealDB version
- Setting up the `surrealql-language-server` (LSP)

</details>

<details>
<summary><strong>surrealkit</strong></summary>

SurrealKit CLI for SurrealDB schema management: project scaffolding from
templates, development sync, phased production rollouts, schema modules and
database targets, static SurrealQL analysis, type generation, and a declarative
testing framework.

**Use when:**

- Scaffolding a new SurrealDB project with `surrealkit init` and templates
- Applying schema changes in development with `surrealkit sync`
- Planning, executing, or rolling back production migrations with `surrealkit rollout`
- Adopting SurrealKit on an existing database with `surrealkit rollout baseline`
- Splitting a schema into modules, or applying it to several database targets
- Statically checking SurrealQL without a database with `surrealkit check`
- Generating JSON or TypeScript types from a live schema with `surrealkit typegen`
- Writing declarative TOML tests for schemas, permissions, and API endpoints with `surrealkit test`

</details>

<details>
<summary><strong>surrealdb-vector</strong></summary>

Vector search with SurrealDB using HNSW indexes, KNN queries, and similarity
scoring.

**Use when:**

- Creating HNSW vector indexes on tables
- Querying vectors with KNN distance operators
- Building semantic search, RAG pipelines, or recommendation systems
- Tuning HNSW parameters (EFC, M, M0, distance function, type)

</details>

<details>
<summary><strong>surrealdb-python</strong></summary>

Using SurrealDB with the Python SDK, covering both client/server mode
(WebSocket) and embedded mode (in-memory or file-based persistence).

**Use when:**

- Connecting to SurrealDB from Python applications
- Using the `surrealdb` Python package (sync or async)
- Running SurrealDB embedded in Python without a server
- Performing CRUD operations from Python code

</details>

<details>
<summary><strong>surrealdb-js</strong></summary>

Using SurrealDB from JavaScript and TypeScript with the official `surrealdb`
SDK, covering remote (WebSocket/HTTP) and embedded engines, authentication,
CRUD, parameterized queries, and live queries.

**Use when:**

- Connecting to SurrealDB from Node.js, Deno, Bun, or the browser
- Using the `surrealdb` npm package
- Running SurrealDB embedded with `@surrealdb/node` or `@surrealdb/wasm`
- Performing CRUD, queries, and real-time live queries from JS/TS code

</details>

<details>
<summary><strong>surrealdb-cli</strong></summary>

The `surreal` command-line binary for running and operating SurrealDB: starting
a server, querying it interactively or via pipes, importing/exporting data, and
maintenance tasks.

**Use when:**

- Starting a SurrealDB server with `surreal start` (memory, RocksDB, SurrealKV, or TiKV)
- Opening the SQL shell or piping queries with `surreal sql`
- Backing up or restoring data with `surreal export` and `surreal import`
- Gating scripts or CI on server readiness with `surreal is-ready`
- Upgrading the binary, repairing storage, or importing and exporting SurrealML models on a 3.x database (`surreal upgrade`, `surreal fix`, `surreal ml`)

</details>

<details>
<summary><strong>surrealdb-agent-memory-docs</strong></summary>

Navigate the official SurrealDB Agent Memory (formerly Spectron) documentation
as markdown over HTTPS, or grep it over SSH via `surrealdb.sh`.

**Use when:**

- Building with SurrealDB Agent Memory (SDKs, MCP server, REST API, CLI)
- Looking up ingest, sessions, recall, reasoning, or tuning behaviour
- Following a quickstart, cookbook, or migration guide (mem0, Zep, LangMem)

</details>

## Usage

Skills are automatically available once installed. The agent will use them when
relevant tasks are detected.

**Examples:**

```
Write a SurrealQL query to find all users who follow each other
```

```
Create an HNSW vector index for semantic search on my documents table
```

```
Connect to SurrealDB from my Python application
```

## Skill Structure

Each skill follows the [Agent Skills Open Standard](https://agentskills.io/):

- `SKILL.md` — Required skill manifest with frontmatter (name, description,
  metadata)
- `references/` — (Optional) Reference files for detailed documentation

## Resources

- [SurrealDB Documentation](https://surrealdb.com/docs)
- [SurrealDB Agent Rules](https://surrealdb.com/docs/integrations/agent-rules)
- [Agent Skills Specification](https://agentskills.io/specification)
