# ActMap — AI-Powered Codebase Intelligence

**Understand large codebases. Explore dependencies. Trace the impact of code changes.**

ActMap is an AI-powered codebase intelligence platform that transforms GitHub repositories into interactive dependency maps. It helps developers understand unfamiliar projects, navigate complex codebases, discover how files depend on one another, and investigate the potential impact of code changes.

Instead of manually navigating hundreds or thousands of files, developers can explore a repository through its structure, import relationships, framework-aware analysis, and an AI assistant that can investigate the actual source code.

---

## Table of Contents

- [The Problem](#the-problem)
- [What ActMap Does](#what-actmap-does)
- [How It Works](#how-it-works)
- [Core Engineering](#core-engineering)
  - [Repository Parsing](#1-repository-parsing)
  - [Framework Detection](#2-framework-detection)
  - [Dependency Graph](#3-dependency-graph)
  - [Blast-Radius Analysis](#4-blast-radius-analysis)
  - [AI Repository Assistant](#5-ai-repository-assistant)
- [Architecture](#architecture)
- [Security and Multi-Tenancy](#security-and-multi-tenancy)
- [Performance and Optimization](#performance-and-optimization)
- [Testing](#testing)
- [Technology Stack](#technology-stack)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Available Commands](#available-commands)
- [Design Decisions](#design-decisions)

---

## The Problem

Understanding an unfamiliar codebase is expensive.

When developers join an existing project, debug an unfamiliar module, or prepare to modify a feature, they often need to answer questions such as:

- Where is a particular feature implemented?
- Which files import or depend on a specific module?
- What happens if I modify or remove this file?
- How are routes, components, and application modules connected?
- Which framework or architectural conventions does the repository use?
- Where should I look to understand a particular workflow?

Traditional file explorers and text search can locate code, but they do not provide a complete picture of how a codebase is connected.

ActMap addresses this by combining static repository analysis, dependency graph construction, framework detection, and AI-powered code exploration.

## What ActMap Does

ActMap turns a repository into a structured representation of its architecture.

| Capability | Description |
|---|---|
| Repository analysis | Parses source files and extracts project structure and imports |
| Framework detection | Identifies 31 supported frameworks |
| File intelligence | Identifies file roles and associated metadata |
| Dependency exploration | Visualizes relationships between imported and importing files |
| Route discovery | Extracts application routes where supported |
| Blast-radius analysis | Identifies files potentially affected by a change |
| Repository search | Searches indexed repository content |
| AI repository Q&A | Answers architectural and code-related questions using repository tools |
| Multi-tenant workspaces | Keeps repository access scoped to organizations |

The goal is not simply to display files. It is to make the relationships between files understandable and useful.

---

## How It Works

ActMap follows a repository-analysis pipeline.

A repository is first ingested and parsed. Its files and import relationships are then converted into structured analysis data. That data powers graph exploration, file intelligence, and the AI assistant.

### Repository analysis pipeline

```mermaid
flowchart TD
    A["GitHub Repository"] --> B["Repository Ingestion"]
    B --> C["File Discovery"]
    C --> D["Parser and Import Extraction"]
    D --> E["Framework Detection"]
    E --> F["File and Route Analysis"]
    F --> G["Dependency Graph Construction"]
    G --> H["Repository Analysis Storage"]
    H --> I["Interactive Codebase Exploration"]
    H --> J["Blast-Radius Analysis"]
    H --> K["AI Repository Assistant"]
```

The important architectural decision is that AI does not need to rediscover the entire repository for every question. ActMap builds structured repository context first, then exposes that context through dedicated analysis and graph-lookup tools.

---

## Core Engineering

### 1. Repository Parsing

The parser is the foundation of ActMap.

Its responsibility is to turn source files into structured information that can be queried and analyzed.

The parser:

- Discovers and processes repository files.
- Extracts internal module imports.
- Resolves import paths to actual repository files.
- Identifies file relationships.
- Produces structured file and dependency information.
- Handles different import patterns across supported project types.

A major focus was import resolution accuracy.

Real-world TypeScript repositories frequently contain patterns that basic import resolvers miss, including `.js`-suffixed imports and root-level `require()` calls.

ActMap's resolver was improved to handle these cases, substantially increasing dependency discovery on large TypeScript repositories.

**Parser performance:**
- Approximately 600–1,400 files processed per second.
- Supports repositories containing approximately 20,000 files.
- Handles more than 170,000 import edges.
- Achieves 99.6% internal import resolution in tested benchmarks.

### 2. Framework Detection

Different frameworks organize applications differently.

A route in one framework may be represented differently from a route in another. The same applies to middleware, components, configuration, and application entry points.

ActMap detects **31 frameworks** and uses framework-aware analysis to interpret repository structure.

This allows the platform to provide more meaningful file roles and route information instead of relying entirely on generic filename patterns.

### 3. Dependency Graph

ActMap represents internal repository imports as a directed graph.

- Each source file is represented as a node.
- Each resolved import relationship is represented as a directed edge.
- Edges preserve the direction of dependency.
- The graph supports dependency traversal and file-neighbour exploration.

For example:

```mermaid
flowchart TD
    A["app/page.tsx"] --> B["components/Header.tsx"]
    A --> C["components/Dashboard.tsx"]
    C --> D["lib/api.ts"]
    C --> E["lib/auth.ts"]
    D --> F["lib/database.ts"]
    E --> F
```

This structure makes it possible to explore both directions of a dependency:

- **Imports:** Which files does this file depend on?
- **Imported by:** Which files depend on this file?

To avoid repeatedly rebuilding expensive lookup structures, ActMap indexes repository relationships once per analysis and reuses those indexes for subsequent graph queries.

### 4. Blast-Radius Analysis

Understanding a file's direct imports is not enough when evaluating a code change.

A file may be imported by another module, which is then used by multiple components and application features.

ActMap uses graph traversal to investigate these transitive relationships.

A blast-radius query helps identify:

- Direct dependents of a file.
- Transitive dependents.
- Connected modules that may be affected by a change.
- The potential scope of a modification.

This provides developers with a way to investigate change impact before editing or removing a module.

A tested blast-radius query across a 10,000-file repository completes in approximately 100 ms.

### 5. AI Repository Assistant

ActMap includes an AI-powered repository assistant built using LangChain Deep Agents.

Rather than treating repository Q&A as a generic chatbot, the assistant can invoke dedicated repository-analysis tools to retrieve relevant information.

The agent has access to six custom graph-lookup tools covering capabilities such as:

- Repository summaries.
- File and source-code search.
- File-role exploration.
- Dependency-neighbour discovery.
- Graph traversal.
- Route and file inspection.

This tool-based approach allows the assistant to ground its responses in the analyzed repository rather than relying exclusively on the language model's prior knowledge.

**Example questions:**

- Explain the architecture of this repository.
- How are the application routes organized?
- Which files depend on this module?
- What could be affected if I modify this file?
- Find the implementation of a particular feature.
- Explain how two modules are connected.

#### Agent execution flow

```mermaid
flowchart TD
    A["Developer Question"] --> B["Repository Q&A API"]
    B --> C["Authentication and Authorization"]
    C --> D["AI Agent"]
    D --> E{"Repository Context Needed?"}
    E -->|Yes| F["Custom Repository Tools"]
    F --> G["Repository Analysis APIs"]
    G --> H["Graph and Source Data"]
    H --> D
    E -->|No| I["Generate Answer"]
    D --> I
    I --> J["Return Answer to UI"]
```

The agent uses PostgreSQL-backed checkpointing to maintain conversation state across requests.

Its credentials are HMAC-signed, scoped to an individual analysis, and expire after 10 minutes.

---

## Architecture

ActMap separates repository analysis, graph operations, AI orchestration, and application-level authorization.

```mermaid
flowchart TB
    U["Developer"] --> UI["Next.js Application"]
    UI --> AUTH["Clerk Authentication"]
    AUTH --> API["Application API"]
    API --> DB["Supabase / PostgreSQL"]
    API --> ANALYSIS["Repository Analysis"]
    ANALYSIS --> PARSER["Parser Engine"]
    PARSER --> GRAPH["Dependency Graph"]
    GRAPH --> DB
    API --> AGENT["Deep Agents"]
    AGENT --> TOOLS["Repository Tool Layer"]
    TOOLS --> API
    AGENT --> CHECK["PostgreSQL Checkpointer"]
    CHECK --> DB
    AGENT --> MODEL["Gemini"]
```

### Main architectural responsibilities

| Layer | Responsibility |
|---|---|
| Next.js application | User interface, workspace, repository exploration, and API routes |
| Clerk | User authentication and organization context |
| Parser | File discovery, import extraction, and resolution |
| Graph engine | Dependency indexing, traversal, and blast-radius queries |
| Supabase | Repository analysis data and access-controlled persistence |
| Agent layer | AI orchestration and repository tool execution |
| PostgreSQL checkpointer | Persistent agent conversation state |
| Gemini | Language-model reasoning and answer generation |

---

## Security and Multi-Tenancy

ActMap is designed to support multiple organizations without treating repository access as a global application resource.

Security is enforced across application and agent boundaries.

### Organization-level isolation

- Clerk provides authenticated user and organization context.
- Supabase Row Level Security (RLS) enforces organization-scoped data access.
- Repository analysis access is checked before agent execution.
- Agent tools operate using verified analysis and organization context.

### Secure agent credentials

The AI agent needs to access repository data through application APIs.

Instead of exposing unrestricted database access to the agent, ActMap uses signed credentials.

Each credential:

- Is signed using HMAC.
- Is scoped to a specific analysis and organization.
- Has a 10-minute expiration.
- Is verified by the tool API before repository operations are executed.

This keeps agent capabilities constrained to the repository context authorized by the application.

---

## Performance and Optimization

Performance optimization was a major part of ActMap's engineering work.

The focus was not just on making the parser faster, but also on avoiding repeated work during graph queries.

| Metric | Tested result |
|---|---:|
| Parser throughput | ~600–1,400 files/sec |
| Repository scale | ~20,000 files |
| Import graph size | 170K+ edges |
| Internal import resolution | 99.6% |
| Resolver improvement | Up to 7× |
| Graph lookup improvement | Up to 80× |
| Previous graph lookup | 241 ms |
| Optimized warm lookup | 0–3 ms |
| 10K-file blast-radius query | ~100 ms |

### Optimization 1: Import resolution

Improved handling of TypeScript `.js`-suffixed imports and root-level `require()` calls increased the number of dependency edges discovered on large TypeScript repositories by up to 7×.

### Optimization 2: Repository-level indexing

The initial graph lookup approach repeatedly performed expensive indexing work during queries.

ActMap was optimized to build repository indexes once per analysis and reuse them.

This reduced measured graph-lookup latency from 241 ms to approximately 3 ms in the tested warm-lookup scenario.

**Important:** Warm lookup measurements represent indexed graph operations, not the total time required to ingest a repository or generate an AI response. Results depend on repository structure and execution environment.

---

## Testing

ActMap includes automated tests covering important correctness and security boundaries.

The current test suite contains **92 automated tests** covering:

- Parser behavior.
- Import extraction and resolution.
- Repository graph lookups.
- Credential generation and verification.
- Analysis-scoped access behavior.

The goal is to validate the underlying analysis and authorization logic independently of the user interface.

### Run tests

```bash
npm run parser:test
npm run agent:typecheck
npm run trace:check
```

---

## Technology Stack

| Area | Technologies |
|---|---|
| Frontend | Next.js, React, TypeScript |
| Styling | Tailwind CSS |
| Authentication | Clerk |
| Database | Supabase, PostgreSQL |
| Data security | Supabase RLS |
| AI orchestration | LangChain, LangGraph, Deep Agents |
| Language model | Google Gemini |
| Agent persistence | PostgreSQL Checkpointer |
| Testing | Node.js test runner, TypeScript |

---

## Getting Started

### Prerequisites

Make sure you have:

- Node.js installed.
- npm installed.
- A Supabase project with the required ActMap database schema.
- A Clerk application configured with organization support.
- A Google Gemini API key.
- A PostgreSQL connection string for agent checkpoint persistence.

### 1. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd actmap
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env.local` file in the project root.

```env
# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_SIGN_IN_FALLBACK_REDIRECT_URL=/workspace
NEXT_PUBLIC_CLERK_SIGN_UP_FALLBACK_REDIRECT_URL=/workspace

# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=
SUPABASE_SECRET_KEY=

# PostgreSQL connection for agent checkpointing
SUPABASE_DB_URL=

# Gemini
GEMINI_API_KEY=
ACTMAP_AI_MODEL=
ACTMAP_AI_FALLBACK_MODEL=

# Agent security
AGENT_TOOL_SECRET=

# Application URL
ACTMAP_URL=http://localhost:3000

# Optional: LangSmith tracing
LANGSMITH_TRACING=false
LANGSMITH_PROJECT=
LANGSMITH_ENDPOINT=
LANGSMITH_API_KEY=
```

Use the actual environment variable names and model identifiers configured by your deployment.

`SUPABASE_DB_URL` must be a PostgreSQL connection URI, not a Supabase API key. Choose a connection method compatible with your deployment environment.

`AGENT_TOOL_SECRET` must be a randomly generated secret of at least 32 characters.

Never commit `.env.local` or expose private credentials in source code.

### 4. Set up the database

Configure the required Supabase tables, policies, and database schema using the SQL migrations included in the repository.

Make sure organization-scoped RLS policies are applied before using the application with real organization data.

The PostgreSQL connection used by the agent checkpointer must also be reachable from the application deployment.

### 5. Start the development server

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

### 6. Verify the implementation

Run the available test and type-check commands:

```bash
npm run parser:test
npm run agent:typecheck
npm run trace:check
```

---

## Available Commands

| Command | Description |
|---|---|
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Build the application |
| `npm run start` | Start the production server |
| `npm run lint` | Run ESLint |
| `npm run parser` | Run the repository parser CLI |
| `npm run parser:test` | Run parser tests |
| `npm run agent:typecheck` | Type-check agent code |
| `npm run trace:check` | Run trace validation |

---

## Design Decisions

A few engineering decisions shaped ActMap's architecture.

**1. Static analysis before AI reasoning**

Repository structure and import relationships are extracted into structured data before AI questions are answered. This gives the agent actual repository context to investigate.

**2. Graph-based exploration instead of repeated file scanning**

Dependency relationships are indexed and reused rather than recalculated for every lookup. This is central to keeping graph queries efficient at larger repository sizes.

**3. Framework-aware analysis**

File interpretation depends on framework conventions. Supporting multiple frameworks makes repository analysis more useful than a generic import scanner.

**4. Dedicated agent tools instead of unrestricted database access**

The agent interacts with repository data through narrowly scoped tools and verified application APIs. This provides clearer authorization boundaries and more predictable operations.

**5. Multi-tenant access from the application layer down**

Organization context is carried through authenticated application requests, database policies, and agent credentials rather than relying on frontend-level access restrictions alone.

---

## Why ActMap?

ActMap brings together three capabilities that are often treated separately:

- **Static code analysis** to understand what exists in a repository.
- **Graph intelligence** to understand how its modules are connected.
- **AI-assisted exploration** to make that information accessible through natural-language questions.

The result is a platform designed to help developers understand unfamiliar codebases, investigate dependencies, and make more informed changes.

---

**Built by Aryan Singh**
