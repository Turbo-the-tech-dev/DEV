# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Primary Role

Claude Code is the primary development assistant for this workspace. Core responsibilities:
- **Python and JavaScript/TypeScript development** across all sub-projects (toolkits, React Native apps, CLI tools, bash scripts)
- **Code analysis and refactoring** across the `ELECTRICIAN/` git repos and `DEV/DEV.S/Turbo-the-tech-dev/` portfolio
- **Prompt refinement** for content in `DEV/DEV.PROMPtS/` and `ELECTRICIAN/Electrician-PROMPT-GENIE/`
- **Cross-project operations** — batch updates across `DEV/DEV.PRIVATE_REPOS/` and `DEV/DEV.PUBLIC_REPOS/`

Priority projects: `ELECTRICIAN/Electrician/` (calculator app), `ELECTRICIAN/ELECTRICIAN-BLACKHAT-PYTHON/`, `ELECTRICIAN/ELECTRICIAN-WHITE-HAT/`, and `DEV/DEV.S/Turbo-the-tech-dev/`.

## AI Tool Delegation

Claude Code is primary, but other assistants serve specific roles:
- **Gemini CLI** — GitHub Actions CI/CD (PR review, issue triage). Consult `GEMINI.md` and `ELECTRICIAN/GEMINI.md` for config
- **Qwen** (`DEV/DEV.QWEN/`) — Local model for creative text generation and offline tasks
- **Grok** (`DEV/DEV.GROK/`) — Session archives provide historical context for past decisions
- **opencode** (`DEV/DEV.Opencode/`) — Alternative code assistant

## Environment

**Termux (Android)** workspace at `/data/data/com.termux/files/home/DEV`. Use `pkg install <package>` for system deps. This directory is NOT a git repo — git repos live inside subdirectories.

## Top-Level Layout

The working directory contains two main subdirectories:

- **`ELECTRICIAN/`** — Master Electrician Project (git repo). ~78 subdirectories.
- **`DEV/`** — Inner workspace with `DEV.`-prefixed project directories, scripts, and scratch files.

Also at root: `GEMINI.md` (Gemini CLI config).

## Scripts

```bash
cd DEV
./DEV.1.sh    # Backup all .txt files (recursively) to timestamped backup_YYYYMMDD_HHMMSS/
```

## ELECTRICIAN/ — Master Electrician Project

Git repo with ~78 subdirectories organized by:
- **Role**: `APPRENTICE/`, `JOURNEYMAN/`, `FOREMAN/`, `CONTRACTOR/`, `ESTIMATOR/`, `PM/`
- **Hat color combos**: `ELECTRICIAN-BLACK-BLUE/`, `ELECTRICIAN-RED-GREEN/`, `ELECTRICIAN-WHITE-HAT/`, etc.
- **Python trade tools**: `PY.APPRENTICE/`, `PY.JOURNEYMAN/`, `PY.LEAD.FOREMAN/`, `PY.LEAD.MECHANICAL/`, etc. — each contains Python CLI scripts for that trade role

### Git repos inside ELECTRICIAN/

| Directory | Description |
|---|---|
| `Electrician/` | React Native + Expo electrical calculator app (SDK 54). `npm test` for Jest. **Has its own CLAUDE.md.** |
| `ELECTRICIAN-BLACKHAT-PYTHON/` | Python CLI toolkit (5 tools, 2 SQLite DBs, unified entry `electrician_toolkit.py`). **Has its own CLAUDE.md.** |
| `ELECTRICIAN-WHITE-HAT/` | Defensive security toolkit (5 tools, 2 SQLite DBs, entry `electrician_whitehat_toolkit.py`). **Has its own CLAUDE.md.** |
| `Electrician-PROMPT-GENIE/` | Prompt generation system |
| `Electrician-interview/` | Interview prep |
| `Electrician-NFPA-l33tsp3-K/` | NFPA reference in l33tspeak |
| `Electrician-Theory-App/` | Theory app |
| `portfolio-website/` | Portfolio site |
| `EBOOKS/` | Ebook content |

### Other notable ELECTRICIAN/ subdirectories

- `directory-scanner/` — TypeScript CLI tool. Build: `npx tsc`, Run: `node dist/index.js --target <path>`
- `MEP/` — Trade workflow bash scripts (`crew-time-tracker.sh`, `foreman-toolkit.sh`, `task-board.sh`)
- `CALCULATORS/`, `RESOURCES/`, `PROMPTS/`, `brain/`, `documentation/`

## DEV/ — Inner Workspace

All items use a `DEV.` prefix. Paths below are relative to `DEV/DEV/`.

### Key project directories

| Directory | Description |
|---|---|
| `DEV.S/Turbo-the-tech-dev/` | Primary portfolio repo (github.com/Turbo-the-tech-dev). Contains: Electrician, Ascii, dot_files, Llm-walkthroughs, HONEYPOT_monitor, Todolite |
| `DEV.ELECTRICIAN/` | Mirror of top-level `ELECTRICIAN/` |
| `DEV.PRIVATE_REPOS/` | 16 cloned private GitHub repos (Blackhat-python, Secrets, portfolio-website, dotfiles, home, etc.) |
| `DEV.PUBLIC_REPOS/` | 26 cloned public GitHub repos (Electrician variants, Ascii, Todolite, HONEYPOT_monitor, gemini-cli, PromptGENIE, etc.) |
| `DEV.ANDROID/` | Full tarball backup with restore script (git repo) |

### AI tool directories

- `DEV.GROK/` — Grok session archives
- `DEV.QWEN/` — Qwen local model config
- `DEV.Opencode/` — opencode-ai config
- `DEV.GEM.MEP/` — Gemini MCP project

### Content & knowledge bases

- `DEV.PROMPtS/` — Structured prompt sets
- `DEV.MAPs/` — JSON/Python conceptual maps
- `DEV.EBOOKS/` — Ebook content and AI session notes
- `DEV.EDU_DATA/` — Educational data
- `DEV.GUNSMITH/` — Gunsmith knowledge base
- `DEV.FIREBASE/` — Firebase project
- `DEV.JSON/` — JSON data files

### Localization

- `DEV.EN_LANGUAGES/`, `DEV.ES_LANGUAGES/`, `DEV.L33T_LANGUAGES/`, `DEV.ANCIENT_ROMAN_SATIRR_LANGUAGES/` — Language variant directories
- Root-level `BACKTRACK_EXPLANATION.*.TXT` — Multilingual explanation files (BR, CH, EN, ES, FR, GB, IN, KO, VI)

### Scratch/staging

- `DEV.1/` through `DEV.9/` — Numbered scratch directories
- `DEV.REPOS/` — Staging area

## File Naming Conventions

- **`DEV.N.txt`** (`DEV.0.txt`–`DEV.9.txt`) — temporary scratch/notes
- **`DEV.N.topic.txt`** (`DEV.7.openssh.txt`, `DEV.10.what.is.npm.txt`) — reference notes
- **`.json.txt`** — JSON content stored as `.txt` for easy Termux editing
- **`TOPIC.LANG.TXT`** — multilingual content (e.g., `BACKTRACK_EXPLANATION.ES.TXT`)

## Context Switching Protocol

Before starting work in any subdirectory:
1. **Check for a local CLAUDE.md** — it overrides this file for that project
2. **Activate the project environment**:
   - Python projects: check for `venv/`, `*-env/`, or `.venv/` and run `source <env>/bin/activate`, then `pip install -r requirements.txt` if deps are missing
   - Node.js projects: run `npm install` if `node_modules/` is absent, verify `package.json` exists
   - TypeScript projects: `npx tsc` to build before running
3. **Verify working state**: `git status` for git repos, check for uncommitted work before making changes

## Troubleshooting Quick Reference

**Python projects** (toolkits, CLI tools):
- Confirm venv is active (`which python` should point inside project dir)
- `pip install -r requirements.txt` if imports fail
- SQLite DBs are auto-created on first run — if corrupt, delete `.db` files and re-run

**Node.js / React Native** (`Electrician/`, `Ascii/`, `Todolite/`):
- `npm install` if `node_modules/` missing
- `npm test` to verify state before changes
- Expo apps: `npx expo start` (no native build tools available on Termux)

**Bash scripts** (`MEP/`, `DEV.1.sh`):
- Ensure executable: `chmod +x script.sh`
- ShellCheck for linting: `shellcheck script.sh`

**TypeScript** (`directory-scanner/`):
- `npx tsc` to compile, then `node dist/index.js`

## Safe Execution Rules

- Prefer **read-only operations** unless explicit write access is granted
- **Never hardcode secrets** — always use environment variables (`WHITEHAT_DB_KEY`, `SMTP_HOST`, GitHub tokens, etc.)
- The `ELECTRICIAN-WHITE-HAT/` tools are **passive/read-only by design** — never modify target systems
- Run `git diff` before committing to review changes
- For destructive operations (rm, reset, force-push), always confirm with the user first
- Commit convention across all repos: `feat:`, `fix:`, `docs:`, `chore:`

## Nested CLAUDE.md Files

When working in a subdirectory, defer to its local CLAUDE.md:

- `ELECTRICIAN/Electrician/CLAUDE.md` — React Native calculator app (build, test, architecture)
- `ELECTRICIAN/ELECTRICIAN-BLACKHAT-PYTHON/CLAUDE.md` — Python CLI toolkit
- `ELECTRICIAN/ELECTRICIAN-WHITE-HAT/CLAUDE.md` — Defensive security toolkit
- `DEV/DEV.PRIVATE_REPOS/Dot_files/CLAUDE.md` — Dotfiles config
- `DEV/DEV.PRIVATE_REPOS/SNEAKY/CLAUDE.md` — Prompt engineering library
- `DEV/DEV.PUBLIC_REPOS/Electrician/CLAUDE.md` — Electrician app (public clone)

## Mirrors / Copies

Several directory trees are duplicated. The authoritative copies are:
- `ELECTRICIAN/` is the primary; `DEV/DEV.ELECTRICIAN/` is a mirror
- `ELECTRICIAN/ELECTRICIAN.DEV/` and `DEV/DEV/ELECTRICIAN.DEV/` are copies of the inner `DEV/DEV/` workspace
