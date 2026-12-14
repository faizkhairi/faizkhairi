# Hey, I'm Faiz

**Senior Full-Stack Software Engineer** based in Kuala Lumpur, Malaysia.

I build web and mobile applications end to end: frontend UI, backend systems, enterprise integrations, and the CI/CD and cloud infrastructure they run on.

## Open Source Contributions

**13 merged pull requests across 10 open-source repositories** (upstream, accepted by maintainers).

| Project | Contribution |
|---------|-------------|
| [nuxt/ui](https://github.com/nuxt/ui) | Forward `$attrs` to root element when `to` prop is absent ([#6628](https://github.com/nuxt/ui/pull/6628)) |
| [nuxt/ui](https://github.com/nuxt/ui) | Allow auto focus in menu for proper focus trapping ([#6266](https://github.com/nuxt/ui/pull/6266)) |
| [biome](https://github.com/biomejs/biome) | Port `useHeadingContent` a11y rule to HTML: heading content, aria-hidden traversal ([#9716](https://github.com/biomejs/biome/pull/9716)) |
| [biome](https://github.com/biomejs/biome) | Port `useAriaActivedescendantWithTabindex` a11y rule from JSX to HTML ([#9617](https://github.com/biomejs/biome/pull/9617)) |
| [physical-ai-toolchain](https://github.com/microsoft/physical-ai-toolchain) **(Microsoft)** | Vitest coverage integration with Codecov configuration ([#345](https://github.com/microsoft/physical-ai-toolchain/pull/345)) |
| [dify](https://github.com/langgenius/dify) | Replace dict with Pydantic `BedrockRetrievalSetting` BaseModel ([#34080](https://github.com/langgenius/dify/pull/34080)) |
| [directus](https://github.com/directus/directus) | Show actual error reason on invite acceptance page ([#26971](https://github.com/directus/directus/pull/26971)) |
| [wagmi](https://github.com/wevm/wagmi) | Fix Nuxt ESM compatibility: add eventemitter3 to optimizeDeps ([#5028](https://github.com/wevm/wagmi/pull/5028)) |
| [nusmods](https://github.com/nusmodifications/nusmods) | Add pnpm install and build commands to vercel.json ([#4375](https://github.com/nusmodifications/nusmods/pull/4375)) |
| [sedekah-je](https://github.com/khrnchn/sedekah-je) | Server-side QR extraction for institution submissions ([#560](https://github.com/khrnchn/sedekah-je/pull/560)) |
| [servercn](https://github.com/AkkalDhami/servercn) | Prisma MySQL starter foundation + Express TypeScript starter ([#56](https://github.com/AkkalDhami/servercn/pull/56)) |
| [Project-AI-MemoryCore](https://github.com/Kiyoraka/Project-AI-MemoryCore) | Cross-platform time detection ([#3](https://github.com/Kiyoraka/Project-AI-MemoryCore/pull/3)), reminders + decision log ([#4](https://github.com/Kiyoraka/Project-AI-MemoryCore/pull/4)) |

## Developer Tooling

**[Claude Code Blueprint](https://github.com/faizkhairi/claude-code-blueprint)** is a framework-agnostic reference architecture for Claude Code, listed in [Awesome Claude Code Toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit). 12 agents, 21 skills, 19 hooks, 6 rules. A blueprint to learn from and adapt; its four guard hooks also install on their own as an optional Claude Code plugin.

## What I Work On

At my current role (private repos, so not visible on this profile):

- **Multi-service platform** - 750+ pages, 260+ API controllers, and 400+ database models
- **Enterprise integration hub** - Plugin-based platform connecting multiple external systems
- **Multi-step workflow system** - Dynamic workflow engines with token passing and state management
- **DevOps infrastructure** - Multi-environment CI/CD for 10 services across 5 environments, with production AWS ECS stacks (EC2 launch type) codified as CloudFormation

## Tech Stack

| Layer | Technologies |
|-------|-------------|
| **Frontend** | Vue 3, React, Next.js, Nuxt, Inertia.js, Tailwind CSS, Shadcn |
| **Mobile** | React Native (Expo), NativeWind |
| **Backend** | NestJS, Laravel (PHP), Spring Boot (Java), Node.js |
| **Database** | PostgreSQL, MySQL/MariaDB, Prisma ORM, JPA/Hibernate, Flyway |
| **Python** | FastAPI, PyMuPDF, Click, pytest, mypy, Ruff |
| **AI** | OpenAI GPT-4o, Claude Code, Vercel AI SDK |
| **Cloud & DevOps** | AWS (EC2, ECR, S3, ECS, CloudFormation), Docker, Nginx, GitHub Actions |
| **Testing** | Vitest, Playwright, JUnit 5, PHPUnit, Jest |

## Featured Projects

### Distributed Systems

| Project | Description | Stack | Link |
|---------|-------------|-------|------|
| [consensus-lab](https://github.com/faizkhairi/consensus-lab) | Deterministic Raft simulator - live safety oracle, three injectable bugs, seeded fuzzer that shrinks counterexamples | TypeScript, React 19, Vite, Web Workers, fast-check | [Live](https://faizkhairi.github.io/consensus-lab/) |

### Web Applications

| Project | Description | Stack | Link |
|---------|-------------|-------|------|
| [Interchange](https://github.com/faizkhairi/interchange-demo) | Integration platform and API gateway: per-system auth and rate limits, a Postgres job queue with retries and dead letters, alerting, a role-based admin console | Next.js 16, Drizzle, Neon, TypeScript, Zod v4 | [Live](https://interchange-livid.vercel.app/demo) |
| [ApprovalKit](https://github.com/faizkhairi/approvalworkflow) | Multi-step approval workflows - configurable steps, ANY/ALL modes, append-only audit logs | Next.js 16, Prisma 7, NextAuth v5, Neon, QStash | - |
| [Invoicify](https://github.com/faizkhairi/invoicify) | Invoice & billing for Malaysian freelancers - SSM/SST fields, partial payments, atomic invoice numbering, server-side PDF | Next.js 16, Prisma 7, NextAuth v5, React PDF, Neon | [Live](https://invoicify-chi.vercel.app) |
| [AI Code Reviewer](https://github.com/faizkhairi/ai-code-reviewer) | Multi-provider AI code review + GitHub App bot that auto-reviews every PR | Next.js, GitHub App, QStash, Prisma 7, Vercel AI SDK | [Live](https://ai-code-reviewer-two-pi.vercel.app) |
| [Short URL](https://github.com/faizkhairi/short-url) | URL shortener with click analytics dashboard | Next.js, Prisma 7, Neon PostgreSQL, Recharts | [Live](https://short-url-livid-six.vercel.app) |
| [Repo Insights](https://github.com/faizkhairi/repo-insights) | GitHub repo visualization - commits, languages, contributors | Next.js, SWR, Recharts, Auth.js | [Live](https://repo-insights-mu.vercel.app) |
| [Recipe Explorer](https://github.com/faizkhairi/recipe-explorer) | Recipe browsing with search and favorites | Next.js, React Query, Tailwind CSS | [Live](https://recipe-explorer-five.vercel.app) |
| [dev-dashboard](https://github.com/faizkhairi/dev-dashboard) | GitHub activity, npm analytics & Vercel status in one dark-mode dashboard | Nuxt 3, ApexCharts, Pinia, GitHub GraphQL | [Live](https://dev-dashboard-weld.vercel.app) |

### Mobile Applications

| Project | Description | Stack | Link |
|---------|-------------|-------|------|
| [dev-companion](https://github.com/faizkhairi/dev-companion) | 100% offline developer toolkit - HTTP client, JSON tools, encoding, hashing, regex, timestamps | Expo, React Native, NativeWind, Zustand | - |

### Published Packages & Tools

| Package | Type | Description | Install | Link |
|---------|------|-------------|---------|------|
| [fetch-backoff](https://github.com/faizkhairi/fetch-backoff) | npm | Zero-dependency fetch wrapper with idempotency-aware retry, exponential backoff, jitter and 202-polling | `npm install fetch-backoff` | [npm](https://www.npmjs.com/package/fetch-backoff) |
| [flatfile-js](https://github.com/faizkhairi/flatfile-js) | npm | Zero-dependency schema-first flat file parser/generator for pipe/comma/tab-delimited formats | `npm install @faizkhairi/flatfile-js` | [npm](https://www.npmjs.com/package/@faizkhairi/flatfile-js) |
| [file2md](https://github.com/faizkhairi/file2md) | PyPI | PDF/DOCX to clean Markdown - CLI, batch mode, drag-and-drop web UI, table extraction, paragraph reflow, image placeholders, DOCX TOC detection | `pip install file2md` | [Live](https://file2md.onrender.com) |
| [loadtest-cli](https://github.com/faizkhairi/loadtest-cli) | npm CLI | API load testing with latency percentiles and HTML reports | `npm i -g @faizkhairi/loadtest-cli` | [npm](https://www.npmjs.com/package/@faizkhairi/loadtest-cli) |
| [migra-cli](https://github.com/faizkhairi/migra-cli) | npm CLI | Database migrations with per-migration transactions, rollback and a destructive-statement gate | `npm i -g @faizkhairi/migra-cli` | [npm](https://www.npmjs.com/package/@faizkhairi/migra-cli) |
| [envguard](https://github.com/faizkhairi/envguard) | npm CLI | Audit env vars: find missing, unused, undocumented, and empty variables | `npm i -g @faizkhairi/envguard` | [npm](https://www.npmjs.com/package/@faizkhairi/envguard) |
| [loadtest-action](https://github.com/faizkhairi/loadtest-action) | GitHub Action | HTTP load tests in CI with PR comment integration | `faizkhairi/loadtest-action@v1` | [Repo](https://github.com/faizkhairi/loadtest-action) |

### Personal Boilerplates

Starter templates I use to bootstrap new projects. Each one is a starting point, not a finished product.

| Template | Stack | Use Case |
|----------|-------|----------|
| [nuxt-boilerplate](https://github.com/faizkhairi/nuxt-boilerplate) | Nuxt 4 + Vue 3 + Prisma + Auth + Shadcn-vue | Vue SSR apps |
| [next-boilerplate](https://github.com/faizkhairi/next-boilerplate) | Next.js 16 + React + Prisma + NextAuth + Shadcn | React SSR apps |
| [expo-boilerplate](https://github.com/faizkhairi/expo-boilerplate) | Expo + React Native + Zustand + NativeWind | Mobile apps |
| [vue-springboot-boilerplate](https://github.com/faizkhairi/vue-springboot-boilerplate) | Spring Boot 4 + Vue 3 + JWT + OpenAPI | Enterprise apps |
| [laravel-boilerplate](https://github.com/faizkhairi/laravel-boilerplate) | Laravel 13 + Inertia.js + Vue 3 + RBAC | PHP apps |

### Infrastructure

| Project | Description |
|---------|-------------|
| [microservices-demo](https://github.com/faizkhairi/microservices-demo) | Reference 7-service platform: Nuxt 4 + NestJS, Docker Compose, enterprise architecture patterns |

## Get In Touch

- **Website** - [faizkhairi.github.io](https://faizkhairi.github.io)
- **LinkedIn** - [linkedin.com/in/faizkhairi](https://www.linkedin.com/in/faizkhairi/)
- **Email** - ifaizkhairi@gmail.com
