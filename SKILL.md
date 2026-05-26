---
name: first-step
description: |
  First-run project initialization skill. Automatically generates CLAUDE.md, .claudeignore, and Rules/ directory for projects that don't have them yet. Use this skill when:
  - User opens a new or existing project for the first time with Claude Code
  - No CLAUDE.md exists in the project root
  - User asks to "set up Claude for this project" or "initialize Claude config"
  - User says "first step" or "get started" with a project
  - Any request to generate project documentation or configuration for Claude Code
---

# First Step - Project Initialization

When this skill triggers, you are initializing Claude Code configuration for a project that doesn't have it yet. Your goal is to analyze the project and generate three things:

1. **CLAUDE.md** - A comprehensive project guide for Claude
2. **Rules/** directory - Modular specification files
3. **.claudeignore** - Files to exclude from context

## Step 1: Analyze the Project

Before generating anything, thoroughly understand the project:

1. **Read package.json** (if exists) - Extract: project name, description, scripts, dependencies, devDependencies, engines
2. **Scan directory structure** - Use `ls` and explore key directories (src/, app/, lib/, etc.)
3. **Identify tech stack** - Look for config files: tsconfig.json, next.config.js, vite.config.ts, tailwind.config.js, .eslintrc, docker-compose.yml, etc.
4. **Check for existing patterns** - Read a few key source files to understand coding style, imports, naming conventions
5. **Look for existing docs** - README.md, CONTRIBUTING.md, docs/ folder
6. **Check git history** - `git log --oneline -10` to understand recent activity

## Step 2: Generate CLAUDE.md

Create a CLAUDE.md that reflects the ACTUAL project. Do NOT use generic templates - every project is different.

### CLAUDE.md Structure

```markdown
# {Project Name}

{One-line description from package.json or README}

## Tech Stack
{List the actual technologies used}

## Project Structure
{Describe the actual directory layout}

## Development
### Prerequisites
{Node version, package manager, etc.}

### Commands
{List the actual npm scripts from package.json}

### Environment Variables
{If .env.example or similar exists, list required vars}

## Architecture
{Describe the actual patterns: routing, state management, API structure, etc.}

## Coding Conventions
{Infer from existing code: naming, imports, formatting}

## Testing
{How to run tests, test framework used}

## Important Notes
{Any gotchas, special configurations, or things Claude should know}
```

### Rules for CLAUDE.md

- **Be specific**: Reference actual file paths, actual commands, actual patterns
- **Be honest**: If you're unsure about something, say so
- **Be concise**: Claude will read this every session - keep it useful, not verbose
- **Include actual commands**: Copy from package.json, not generic "npm start"
- **Reference real files**: Point to actual config files, not hypothetical ones

## Step 3: Create Rules/ Directory

Create a `Rules/` directory with modular files. Each file covers one concern.

### Default Rules Files

Create these based on what the project actually uses:

| File | When to create | Content |
|------|----------------|---------|
| `frontend.md` | Has React/Vue/Svelte/Angular | Component patterns, styling, state |
| `backend.md` | Has Express/Fastify/Nest | API patterns, middleware, routes |
| `database.md` | Has Prisma/Drizzle/Mongoose | Schema, queries, migrations |
| `testing.md` | Has Jest/Vitest/Playwright | Test patterns, fixtures |
| `devops.md` | Has Docker/CI config | Build, deploy, containers |
| `mobile.md` | Has React Native/Expo | Platform-specific patterns |
| `monorepo.md` | Has workspaces/turborepo/nx | Package structure, shared code |

### Rules File Content

Each rules file should:
- Start with when to apply it
- Describe the actual patterns used in THIS project
- Include code examples from the codebase if helpful
- Be under 200 lines

## Step 4: Generate .claudeignore

Create a `.claudeignore` file to prevent Claude from reading large, generated, or irrelevant files.

### What to ignore (check which exist):

```
# Dependencies
node_modules/
.pnpm-store/

# Build output
dist/
build/
.next/
.nuxt/
out/

# Coverage
coverage/
.nyc_output/

# Environment
.env
.env.local
.env.*.local

# IDE
.vscode/settings.json
.idea/

# OS
.DS_Store
Thumbs.db

# Lock files (large, not useful for context)
package-lock.json
yarn.lock
pnpm-lock.yaml

# Generated types
*.generated.ts
*.generated.tsx

# Logs
*.log
logs/

# Large data files
*.csv
*.xlsx
*.sqlite

# Cache
.cache/
.parcel-cache/
```

### Rules for .claudeignore

- Only include files that ACTUALLY exist or are common in this project type
- Don't ignore source code files - Claude needs those
- Don't ignore config files that contain useful project info
- Explain WHY each entry is ignored with a comment

## Step 5: Confirm with User

After generating all files, present a summary:

```
Generated for {project name}:
- CLAUDE.md ({X} lines)
- Rules/ ({Y} files: frontend.md, backend.md, ...)
- .claudeignore ({Z} patterns)

Would you like me to adjust anything?
```

## Important Notes

- **Don't hallucinate**: If you can't determine something, ask or leave it blank
- **Don't over-engineer**: A 50-line CLAUDE.md that's accurate beats a 500-line one that's generic
- **Respect existing files**: If CLAUDE.md already exists, ask before overwriting
- **Project-specific**: Every project is different - the output should reflect THIS project, not a generic template
