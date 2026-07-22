# web-project-scaffold

A [Claude Code](https://claude.com/claude-code) skill that turns an idea into a **professional, production-shaped project skeleton** — in any stack, from an empty folder to a running, lint-clean, well-structured codebase.

Its cardinal rule is **assume nothing, verify everything**: it interviews you first, checks the *current* framework and tool versions before generating anything (your training data is always a major or two behind), scaffolds against the agreed structure, wires in code-quality tooling, and — for fullstack projects — nails down a front/back contract before either side is written.

## What it covers

- **Stack-agnostic** — JS/TS (React, Next, Angular, Vue, Svelte, Nest, Fastify, Hono), Python (FastAPI, Django, uv/Ruff), Java (Spring Boot), .NET, Go, Ruby on Rails, PHP/Laravel, and mobile (Expo, Flutter).
- **Interview-driven** — never assumes the stack, versions, or structure.
- **Version-aware** — verifies latest stable releases live and prefers each framework's official generator.
- **Quality tooling wired in** — formatter, linter (ESLint flat config / Ruff / Spotless / …), path aliases, git hooks, EditorConfig, type-check task.
- **Contract-first fullstack** — a shared source of truth (Zod / OpenAPI / tRPC / protobuf) both sides import, so a mismatch is a compile error, not a runtime surprise.
- **Verified output** — installs, lints, type-checks, builds, and boots before it's handed over.

## When it triggers

Whenever you ask Claude to start, create, scaffold, bootstrap, or set up a new project, app, frontend, backend, fullstack app, API, service, or website — even if you only name a framework ("crée-moi une app Next", "set up a Spring Boot API", "new FastAPI service", "start a Rails app"). It also triggers on requests to add code-quality tooling (ESLint, Prettier, Husky, Ruff, Spotless, path aliases, commit hooks) or to define a front/back contract.

## Install

### Option A — as a plugin (recommended)

In Claude Code:

```
/plugin marketplace add ErwanHeschung/web-project-skaffolder
/plugin install web-project-scaffold
```

### Option B — copy the skill folder

Copy the skill directory into your personal skills folder:

```bash
git clone https://github.com/ErwanHeschung/web-project-skaffolder.git
cp -r web-project-skaffolder/plugins/web-project-scaffold/skills/web-project-scaffold \
      ~/.claude/skills/web-project-scaffold
```

Restart Claude Code (or start a new session) and the skill is available.

## Repository layout

```
.
├── .claude-plugin/
│   └── marketplace.json                 # marketplace listing
├── plugins/
│   └── web-project-scaffold/
│       ├── .claude-plugin/
│       │   └── plugin.json              # plugin manifest
│       └── skills/
│           └── web-project-scaffold/
│               ├── SKILL.md             # the skill (8 phases)
│               └── references/
│                   ├── ecosystems.md    # per-stack anchors + official generators
│                   ├── tooling.md       # version table + config templates
│                   ├── structures.md    # folder layouts by type & scale
│                   └── contract.md      # front/back contract patterns
├── README.md
└── LICENSE
```

## How it works — the 8 phases

1. **Interview** — establish type, scale, stack, package manager, styling, DB, monorepo vs separate repos, deployment target.
2. **Research current state** — verify latest stable versions and the current recommended setup path (never scaffold from memory).
3. **Propose structure** — sized to the project's scale, not a one-size template.
4. **Define the front/back contract** — fullstack only, before scaffolding either side.
5. **Scaffold** — official generator, then reshape, wire the shared contract, add tooling.
6. **Code-quality tooling** — formatter, linter, aliases, hooks, EditorConfig, type-check (required, not optional).
7. **Verify integrity** — install, lint, type-check, build, boot, and confirm hooks + aliases + contract types actually work.
8. **Suggest relevant additions** — CI, tests, Docker, `.env.example`, dependency hygiene, typed API client.

> The version numbers in `references/` are dated (July 2026) anchors — the skill always re-verifies live before generating.

## License

MIT — see [LICENSE](LICENSE).
