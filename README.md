# Faiz Khairi

I'm a senior full-stack engineer in Kuala Lumpur (TypeScript, Vue/Nuxt, NestJS, MySQL, AWS) with 4+ years of production work. At my job I build web systems end to end and run their CI/CD and AWS deployments. That work is in private repos, so this page lists my public projects and demos.

## Where to look

| Area | Work |
|---|---|
| Claude Code and AI tooling | [claude-code-blueprint](https://github.com/faizkhairi/claude-code-blueprint): hooks, agents, skills and rules for Claude Code, with a guards-only plugin. [ai-code-reviewer](https://github.com/faizkhairi/ai-code-reviewer) ([demo](https://ai-code-reviewer-two-pi.vercel.app)): streaming code review with GPT-4o or Claude Sonnet, using your own API key. [file2md](https://github.com/faizkhairi/file2md) ([demo](https://file2md.onrender.com)): converts PDF and DOCX files to Markdown |
| Testing | [consensus-lab](https://github.com/faizkhairi/consensus-lab) ([demo](https://faizkhairi.github.io/consensus-lab/)): a Raft simulator in the browser that checks Raft's safety rules after every event and shrinks failing runs to a shorter fault schedule ([how it works](https://github.com/faizkhairi/consensus-lab/blob/main/docs/deterministic-simulation-testing.md)). [loadtest-cli](https://github.com/faizkhairi/loadtest-cli) and its [GitHub Action](https://github.com/faizkhairi/loadtest-action) |
| DevOps and databases | [migra-cli](https://github.com/faizkhairi/migra-cli): migrations for PostgreSQL, MySQL and SQLite with rollback and a prompt before destructive SQL, plus a MySQL migration linter (table rebuilds, locking DDL, statements MySQL rejects) with SARIF output for code scanning ([how it works](https://github.com/faizkhairi/migra-cli/blob/main/docs/mysql-migration-lint.md)). [microservices-demo](https://github.com/faizkhairi/microservices-demo), [db-patterns-demo](https://github.com/faizkhairi/db-patterns-demo) |
| Config and security | [envguard](https://github.com/faizkhairi/envguard), which also runs as a GitHub Action with SARIF output for code scanning, and its [VS Code extension](https://github.com/faizkhairi/envguard-vscode) ([Marketplace](https://marketplace.visualstudio.com/items?itemName=faizkhairi.envguard-vscode)). The blueprint's guard plugin checks Claude Code's own tool calls. It blocks pushes to remotes you list and commits where gitleaks finds a secret, and asks before edits to lint, build or safety config. |
| Full-stack apps | [Interchange](https://github.com/faizkhairi/interchange-demo) ([demo](https://interchange-livid.vercel.app/demo); the repo holds the docs; the source is private), [Invoicify](https://github.com/faizkhairi/invoicify) ([demo](https://invoicify-chi.vercel.app)), [ApprovalKit](https://github.com/faizkhairi/approvalworkflow) |
| Starters | [Nuxt](https://github.com/faizkhairi/nuxt-boilerplate), [Next.js](https://github.com/faizkhairi/next-boilerplate), [Laravel](https://github.com/faizkhairi/laravel-boilerplate), [Expo](https://github.com/faizkhairi/expo-boilerplate), [Vue + Spring Boot](https://github.com/faizkhairi/vue-springboot-boilerplate). Each runs lint, type check, tests, build, audit and a secret scan in CI |

## Packages

npm: [fetch-backoff](https://www.npmjs.com/package/fetch-backoff), [@faizkhairi/flatfile-js](https://www.npmjs.com/package/@faizkhairi/flatfile-js), [@faizkhairi/loadtest-cli](https://www.npmjs.com/package/@faizkhairi/loadtest-cli), [@faizkhairi/migra-cli](https://www.npmjs.com/package/@faizkhairi/migra-cli), [@faizkhairi/envguard](https://www.npmjs.com/package/@faizkhairi/envguard). PyPI: [file2md](https://pypi.org/project/file2md/). All five publish from CI with npm provenance.

## Merged upstream work

- nuxt/ui: forward `$attrs` when `to` is absent ([#6628](https://github.com/nuxt/ui/pull/6628)); menu auto focus for focus trapping ([#6266](https://github.com/nuxt/ui/pull/6266))
- biome: two a11y rules ported from JSX to HTML ([#9716](https://github.com/biomejs/biome/pull/9716), [#9617](https://github.com/biomejs/biome/pull/9617))
- directus: show the real error on invite acceptance ([#26971](https://github.com/directus/directus/pull/26971))
- dify: typed Bedrock retrieval settings ([#34080](https://github.com/langgenius/dify/pull/34080))
- sedekah-je: server-side QR extraction ([#560](https://github.com/khrnchn/sedekah-je/pull/560))
- servercn: Prisma MySQL starter ([#56](https://github.com/AkkalDhami/servercn/pull/56))
- Project-AI-MemoryCore: reminders and decision log, plus cross-platform time detection ([#3](https://github.com/Kiyoraka/Project-AI-MemoryCore/pull/3), [#4](https://github.com/Kiyoraka/Project-AI-MemoryCore/pull/4))
- nusmods: Vercel build config ([#4375](https://github.com/nusmodifications/nusmods/pull/4375)) and scraper file logger ([#4376](https://github.com/nusmodifications/nusmods/pull/4376))
- Smaller fixes: wagmi Nuxt ESM fix ([#5028](https://github.com/wevm/wagmi/pull/5028)), physical-ai-toolchain Vitest coverage in Codecov ([#345](https://github.com/microsoft/physical-ai-toolchain/pull/345)), eslint-stylistic migration guide ([#1389](https://github.com/eslint-stylistic/eslint-stylistic/pull/1389))

## Contact

[faizkhairi.github.io](https://faizkhairi.github.io) · [LinkedIn](https://www.linkedin.com/in/faizkhairi/) · ifaizkhairi@gmail.com
