<div align="center">

# 🏗️ web-project-scaffold

### Turn an idea into a professional, production-shaped project skeleton — in any stack.

A [Claude Code](https://claude.com/claude-code) skill that goes from an empty folder to a **running, lint-clean, well-structured codebase**. Its cardinal rule: **assume nothing, verify everything.**

<br />

<a href="#install"><img alt="Claude Code plugin" src="https://img.shields.io/badge/Claude_Code-plugin-D97757?style=for-the-badge&logo=anthropic&logoColor=white" /></a>
<img alt="Stack agnostic" src="https://img.shields.io/badge/stack-agnostic-4C1?style=for-the-badge" />
<a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue?style=for-the-badge" /></a>
<img alt="Version" src="https://img.shields.io/badge/version-1.0.0-informational?style=for-the-badge" />

<br /><br />

<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
<img alt="React" src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
<img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" />
<img alt="Angular" src="https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white" />
<img alt="Vue" src="https://img.shields.io/badge/Vue-35495E?style=flat-square&logo=vuedotjs&logoColor=4FC08D" />
<img alt="Svelte" src="https://img.shields.io/badge/Svelte-FF3E00?style=flat-square&logo=svelte&logoColor=white" />
<img alt="NestJS" src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white" />
<img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
<img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
<img alt="Django" src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" />
<img alt="Spring Boot" src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
<img alt=".NET" src="https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white" />
<img alt="Go" src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" />
<img alt="Rails" src="https://img.shields.io/badge/Rails-CC0000?style=flat-square&logo=rubyonrails&logoColor=white" />
<img alt="Laravel" src="https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white" />
<img alt="Expo" src="https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white" />
<img alt="Flutter" src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" />

</div>

<br />

## Why

Your training data is always a major version or two behind. This skill refuses to scaffold from memory — it **interviews you first**, checks the *current* framework and tool versions live, scaffolds against a structure you approved, wires in code-quality tooling, and — for fullstack projects — nails down a front/back contract before either side is written. What you get back is a skeleton a senior engineer would recognize as clean.

<br />

## ✨ What it does

| | |
|---|---|
| 🧩 **Stack-agnostic** | JS/TS, Python, Java, .NET, Go, Rails, PHP, and mobile — one skill, every ecosystem. |
| 🎤 **Interview-driven** | Never assumes the stack, versions, or structure. A framework name is not a spec. |
| 🔎 **Version-aware** | Verifies latest stable releases live and prefers each framework's official generator. |
| 🧹 **Quality tooling wired in** | Formatter, linter (ESLint flat config / Ruff / Spotless / …), path aliases, git hooks, EditorConfig, type-check task. |
| 🔗 **Contract-first fullstack** | A shared source of truth (Zod / OpenAPI / tRPC / protobuf) both sides import — a mismatch is a compile error, not a runtime surprise. |
| ✅ **Verified output** | Installs, lints, type-checks, builds, and boots *before* it's handed over. |

<br />

## 🚀 Install

### Option A — as a plugin (recommended)

In Claude Code:

```
/plugin marketplace add ErwanHeschung/web-project-skaffolder
/plugin install web-project-scaffold
```

Then `/reload-plugins` (or start a new session) and you're set.

### Option B — copy the skill folder

```bash
git clone https://github.com/ErwanHeschung/web-project-skaffolder.git
cp -r web-project-skaffolder/plugins/web-project-scaffold/skills/web-project-scaffold \
      ~/.claude/skills/web-project-scaffold
```

<br />

## 💬 When it triggers

Whenever you ask Claude to start, create, scaffold, bootstrap, or set up a new project, app, frontend, backend, fullstack app, API, service, or website — even if you only name a framework:

> _"crée-moi une app Next"_ · _"set up a Spring Boot API"_ · _"new FastAPI service"_ · _"start a Rails app"_ · _"un backend Go"_

It also triggers on requests to add code-quality tooling (ESLint, Prettier, Husky, Ruff, Spotless, path aliases, commit hooks) or to define a front/back contract.

<br />

## 🔄 How it works — the 8 phases

```mermaid
flowchart LR
    A["1 · Interview"] --> B["2 · Research<br/>current versions"]
    B --> C["3 · Propose<br/>structure"]
    C --> D["4 · Front/back<br/>contract"]
    D --> E["5 · Scaffold"]
    E --> F["6 · Quality<br/>tooling"]
    F --> G["7 · Verify<br/>integrity"]
    G --> H["8 · Suggest<br/>additions"]
```

<details>
<summary><b>What happens in each phase</b></summary>

<br />

1. **Interview** — establish type, scale, stack, package manager, styling, DB, monorepo vs separate repos, deployment target.
2. **Research current state** — verify latest stable versions and the current recommended setup path (never scaffold from memory).
3. **Propose structure** — sized to the project's scale, not a one-size template.
4. **Define the front/back contract** — fullstack only, before scaffolding either side.
5. **Scaffold** — official generator, then reshape, wire the shared contract, add tooling.
6. **Code-quality tooling** — formatter, linter, aliases, hooks, EditorConfig, type-check (required, not optional).
7. **Verify integrity** — install, lint, type-check, build, boot, and confirm hooks + aliases + contract types actually work.
8. **Suggest relevant additions** — CI, tests, Docker, `.env.example`, dependency hygiene, typed API client.

</details>

<br />

## 📁 Repository layout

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

> [!NOTE]
> The version numbers in `references/` are dated (July 2026) anchors — the skill always re-verifies live before generating anything.

<br />

## 📄 License

Released under the [MIT License](LICENSE). Contributions and forks welcome.

<div align="center">
<br />
<sub>Built for <a href="https://claude.com/claude-code">Claude Code</a> · by <a href="https://github.com/ErwanHeschung">ErwanHeschung</a></sub>
</div>
