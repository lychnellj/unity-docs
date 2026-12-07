# Unity agent instructions

## Scope and workflow

The developer owns scope and architecture. Before work, read `CLAUDE.md`, the root backlog, delivery plan, API spec, permissions matrix, relevant architecture and security specs, and applicable ADRs. Resolve document conflicts with the developer.

Inspect the repository and plan the outcome, acceptance criteria, files, contracts, dependencies, risks, tests and permitted commands. Keep inspection read-only until authorised. A request to keep building authorises the next in-scope delivery slice. Ask before materially changing scope, architecture, security, dependencies or approved contracts. Review new dependencies and ADRs with the developer.

Use isolated worktrees and native subagents for independent packages. Specify scope, ownership, contracts, constraints, tools, tests and escalation conditions. Subagents report changes, actual results and blockers. The main agent owns shared contracts and migrations, reviews diffs and integrates in dependency order. Use sequential work if isolation or delegation is unavailable and report it. No recursive delegation or direct subagent merges.

Run combined tests, including negative paths for isolation and governance. Follow the backlog definition of done. Report verified changes, commands and results, risks and remaining work. Commit each verified slice locally. Pushes, deployments, production credentials and live-source changes require explicit authority.

## Delivery and provider gates

Keep fallback independently deployable in one codebase with additive contracts. Track core and extensions separately. Report gate evidence and forecast weekly, and recalibrate review effort after week one. Pause extensions if core slips. Fallback verification and developer approval gate extension integration.

Use synthetic data and least privilege. Keep secrets and sensitive records out of prompts, tests, logs and handoffs. Independently review sensitive changes, especially personal credentials and reference resolution. Preserve native provider models and solve local issues in the provider or renderer. Changes to shared contracts or dependencies need approval. OpenBao and Vault are outside scope.

The two-day interoperability spike covers isolated PostgreSQL, MongoDB and MinIO experiments for type encoding, identity, pagination, authentication and lookup. Compare Grafana's contract patterns. Verify a PostgreSQL key resolving a MinIO object and a nested MongoDB mapping, including type mismatches, case/collation, unusual keys, null/missing values and denied targets. Record actual results and propose the ADR. Production adapters follow contract approval and the verified PostgreSQL slice. Fallback cannot depend on live resolution, Grafana runtime or adapter-to-adapter calls.
