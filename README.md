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

A [Claude Code](https://claude.com/claude-code) skill that scaffolds a new project in whatever stack you're using. It doesn't guess. It asks what you're building, checks the current versions itself, then sets things up and makes sure they actually run.

## Why I made it

Most scaffolding leans on whatever the model happens to remember, and that memory is usually a version or two out of date. You ask for a Next.js app and get last year's conventions, an ESLint config that's already deprecated, and path aliases that type-check fine but break the moment you run the thing.

This skill works the other way around. Before it writes a single file it interviews you about the project, looks up the versions that are actually current, and reaches for the framework's own generator (`create-next-app`, Spring Initializr, `rails new`) instead of assembling files from memory. Then it wires in the unglamorous stuff that projects rot without: a formatter, a linter, git hooks, a type-check task. And it doesn't call the job done until install, lint, build, and boot have all passed on the machine.

Fullstack projects get one more step. The front/back contract is settled first, as a shared package of types or an OpenAPI spec that both sides import. Change one side and the other stops compiling, which is exactly when you want to hear about it, not in production.

## What it covers

- **JS/TS**: React, Next, Angular, Vue, Svelte, NestJS, Fastify, Hono
- **Python**: FastAPI, Django, Flask, with `uv` and Ruff
- **Java**: Spring Boot
- **And**: .NET, Go, Ruby on Rails, PHP/Laravel, plus mobile (Expo, Flutter)

One skill, not a pile of per-framework templates. It reads the slice of its own reference notes that matches whatever you picked, and ignores the rest.

## Installing

The easy way, from inside Claude Code:

```
/plugin marketplace add ErwanHeschung/web-project-skaffolder
/plugin install web-project-scaffold
```

Then run `/reload-plugins`, or just start a new session.

Prefer not to touch the plugin system? Drop the skill folder straight into your personal skills directory:

```bash
git clone https://github.com/ErwanHeschung/web-project-skaffolder.git
cp -r web-project-skaffolder/plugins/web-project-scaffold/skills/web-project-scaffold \
      ~/.claude/skills/web-project-scaffold
```

## Using it

You never call it by name. It wakes up whenever you ask Claude to start something: "set up a Spring Boot API", "new FastAPI service", "crée-moi une app Next", "un backend Go". It also triggers when you want tooling added to a project that already exists (ESLint, Prettier, Husky, Ruff, path aliases, commit hooks), or when you want the front/back contract pinned down before anyone writes code.

Naming a framework is enough to set it off. It'll still ask a couple of questions first, because a framework name tells you almost nothing about the project behind it.

## How it goes about it

Eight steps, in order:

1. **Interview.** Type, scale, stack, package manager, styling, database, one repo or two, where it's deploying.
2. **Check versions.** Look up the current stable releases and the recommended setup path instead of guessing.
3. **Propose a structure** sized to the project. A weekend prototype has no business carrying the same layout as something a team will live in for two years.
4. **Agree the contract.** Fullstack only, and before either side exists.
5. **Scaffold.** Run the official generator, reshape it to the structure you agreed, wire in the shared contract.
6. **Add tooling.** Formatter, linter, path aliases, git hooks, editorconfig, a type-check task.
7. **Verify.** Install, lint, type-check, build, boot. Confirm the hooks fire and the aliases resolve at runtime, not only in the type-checker.
8. **Suggest extras.** CI, tests, a Dockerfile, `.env.example`, whatever actually fits this project rather than a checklist dump.

## What's in here

```
.
├── .claude-plugin/
│   └── marketplace.json              # makes the repo installable as a marketplace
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

One thing to keep in mind: the version numbers scattered through `references/` are dated (July 2026) and will go stale. They're anchors, telling the skill which major to reach for and which generator to use, not numbers to trust on sight. It re-checks live every time it runs.

## License

MIT. See [LICENSE](LICENSE). Fork it, change it, ship it.
