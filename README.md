<div align="center">

# web-project-scaffold

<a href="#installing"><img alt="Claude Code plugin" src="https://img.shields.io/badge/Claude_Code-plugin-D97757?style=for-the-badge&logo=anthropic&logoColor=white" /></a>
<img alt="Stack agnostic" src="https://img.shields.io/badge/stack-agnostic-4C1?style=for-the-badge" />
<a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue?style=for-the-badge" /></a>

<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
<img alt="React" src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
<img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" />
<img alt="Vue" src="https://img.shields.io/badge/Vue-35495E?style=flat-square&logo=vuedotjs&logoColor=4FC08D" />
<img alt="Svelte" src="https://img.shields.io/badge/Svelte-FF3E00?style=flat-square&logo=svelte&logoColor=white" />
<img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
<img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
<img alt="Spring Boot" src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
<img alt=".NET" src="https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white" />
<img alt="Go" src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" />
<img alt="Rails" src="https://img.shields.io/badge/Rails-CC0000?style=flat-square&logo=rubyonrails&logoColor=white" />
<img alt="Laravel" src="https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white" />

</div>

A [Claude Code](https://claude.com/claude-code) skill that scaffolds a new project in whatever stack you're using. It doesn't guess — it asks what you're building, checks the current versions itself, then sets things up and makes sure they actually run.

## Why I made it

Most scaffolding leans on whatever the model happens to remember, and that memory is usually a major version or two out of date. So you ask for a Next.js app and get last year's conventions, an ESLint config that's already deprecated, and path aliases that type-check but break at runtime.

This skill works the other way around. Before it writes anything it interviews you about the project, looks up the actual latest versions, and prefers the framework's own generator (`create-next-app`, Spring Initializr, `rails new`, and so on) instead of hand-assembling files from memory. Then it wires in the boring-but-necessary tooling — formatter, linter, git hooks, a type-check task — and doesn't call the job done until install, lint, build, and boot have all passed.

For fullstack projects it also settles the front/back contract first: a shared package of types or an OpenAPI spec that both sides import, so if one side drifts you get a compile error instead of a surprise in production.

## What it covers

- **JS/TS** — React, Next, Angular, Vue, Svelte, NestJS, Fastify, Hono
- **Python** — FastAPI, Django, Flask, with `uv` and Ruff
- **Java** — Spring Boot
- **Also** — .NET, Go, Ruby on Rails, PHP/Laravel, and mobile (Expo, Flutter)

It's one skill, not a per-framework template. It reads the section of its own reference notes that matches whatever you picked.

## Installing

The easy way, from inside Claude Code:

```
/plugin marketplace add ErwanHeschung/web-project-skaffolder
/plugin install web-project-scaffold
```

Then run `/reload-plugins` or start a new session.

If you'd rather not use the plugin system, just drop the skill folder into your personal skills directory:

```bash
git clone https://github.com/ErwanHeschung/web-project-skaffolder.git
cp -r web-project-skaffolder/plugins/web-project-scaffold/skills/web-project-scaffold \
      ~/.claude/skills/web-project-scaffold
```

## Using it

You don't invoke it directly. It picks up whenever you ask Claude to start something — "set up a Spring Boot API", "new FastAPI service", "crée-moi une app Next", "un backend Go". It also kicks in if you ask to add tooling to an existing project (ESLint, Prettier, Husky, Ruff, path aliases, commit hooks) or to define a front/back contract before building.

Naming a framework is enough to trigger it, but it'll still ask a few questions first — a framework name isn't a spec.

## How it goes about it

Roughly eight steps, in order:

1. **Interview** — type, scale, stack, package manager, styling, database, one repo or two, where it's deploying.
2. **Check versions** — look up the current stable releases and the recommended setup path instead of guessing.
3. **Propose a structure** — sized to the project. A weekend prototype doesn't get the same layout as something a team will grow.
4. **Agree the contract** — fullstack only, and before either side is written.
5. **Scaffold** — run the official generator, reshape to the agreed structure, wire the shared contract.
6. **Add tooling** — formatter, linter, path aliases, git hooks, editorconfig, a type-check task.
7. **Verify** — install, lint, type-check, build, and boot; confirm hooks fire and aliases resolve at runtime, not just in the types.
8. **Suggest extras** — CI, tests, a Dockerfile, `.env.example`, and so on, picking what actually fits.

## What's in here

```
.
├── .claude-plugin/
│   └── marketplace.json              # so it's installable as a marketplace
├── plugins/
│   └── web-project-scaffold/
│       ├── .claude-plugin/
│       │   └── plugin.json
│       └── skills/
│           └── web-project-scaffold/
│               ├── SKILL.md          # the skill itself
│               └── references/
│                   ├── ecosystems.md # per-stack anchors + official generators
│                   ├── tooling.md    # version notes + config templates
│                   ├── structures.md # folder layouts by type & scale
│                   └── contract.md   # front/back contract patterns
├── README.md
└── LICENSE
```

The version numbers scattered through `references/` are dated (July 2026) and will age. They're there as anchors — which major to reach for, which generator to use — not as values to trust blindly. The skill re-checks live every time.

## License

MIT — see [LICENSE](LICENSE). Fork it, change it, share it.
