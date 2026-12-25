# dpx Agent Workflow & Documentation Standards - v1d6

This document provides operational directives for AI coding assistants (GitHub Copilot, Claude Code, Cursor, etc.) working on dubpixel projects. These rules ensure consistent workflow automation, code quality, and documentation maintenance across all repositories.

> **This is NOT the canonical template.** This is `dpx_new_project`'s own
> stamped-and-customized copy (generic sections 0-10, plus the `PROJECT:`
> section below describing this repo specifically). The canonical source of
> truth for the generic sections is `dpx_readme_template/AGENTS.md`. If
> you're about to add a directive that should apply to *every* dpx project —
> not something specific to this script/repo — add it there instead, or it
> will never sync out and will just look like more drift the next time
> someone diffs the two.

---

## PROJECT: DPX New Project Template

**Purpose:** Template generator for standardized dubpixel hardware/software projects  
**Version File:** `VERSION` (root directory)

### Architecture (2-minute summary)

Bash-based template generator (`src/dpx_newProject.sh`) that creates standardized dubpixel hardware/software projects with proper structure, documentation, and GitHub workflows. Uses Jekyll for docs.

| Component | Location | Purpose | Notes |
|-----------|----------|---------|-------|
| Generator script | `src/dpx_newProject.sh` | Interactive project creation | All copy/rename logic centralized |
| Hardware README | `README-hardware_template.md` | Template for hardware projects | Schematics, BOMs, fabrication files |
| Software README | `README-software_template.md` | Template for software projects | API docs, setup instructions |
| Changelog template | `CHANGELOG-dpx-template.md` | Template changelog | Copied to new projects |
| GitHub templates | `.github/` | Issue/PR templates, workflows | Copied to new projects |
| Agent directives | `AGENTS.md` (template root) | AI assistant operational rules | Copied to new projects as root file |

### Key Decisions

- **Dual README templates**: Hardware needs schematics/BOMs, software needs API docs - fundamentally different documentation needs
- **.git excluded during copy**: New projects get fresh git history, prevents version control conflicts
- **String replacement post-copy**: Generic template → customized project names immediately after copy

### Script Flags

`./src/dpx_newProject.sh <project_name> [flags]`

`<project_name>` is lowercased and gets a `dpx_` prefix added automatically
if missing (`testproject` → `dpx_testproject`; already-prefixed names are
left alone). If none of `-H`/`-S`/`-D` is given, the script prompts
interactively instead of defaulting — a forgotten type flag also picks the
destination directory, so it's never silently guessed.

Before anything is created or stamped (either mode), the script prints a
summary of exactly what's about to happen — project name, type, resolved
destination path, tagline/description if set — and asks `y/N` to proceed.
`-Y`/`--yes` skips that prompt.

| Flag | Description | Default |
|------|-------------|---------|
| `-H` | Hardware project — copies `hardware/` + `firmware/` trees, prompts for `platformio.ini` and firmware code templates | Prompted interactively if none of `-H`/`-S`/`-D` given |
| `-S` | Software project — creates `src/` + `images/`, places project in `_...CODE` (not `_...CIRCUIT_PROJECTS`) | — |
| `-D` | 3D project — creates `src/STL/` + `images/`, places project in `_.DPX_3d_LIB/DPX_3d/_.3D_PROJECTS/`; no code template prompts | — |
| `-I` / `--indoctrinate [target_path]` | Indoctrinate mode — stamps current template files into an **existing** project directory instead of creating a new one; `target_path` optional (offers a recent-projects picker if omitted) | — |
| `--force` | (indoctrinate only) Skip the per-file `y/n/m/a/M` conflict prompt; does **not** skip the `images/`/`ibom/` set-up-or-skip prompts | — |
| `-P` | Interactively pick a README template from `readme_templates/` | Auto-selects based on project type |
| `-C` | Force project into `_...CODE` directory (hardware projects use this to override default) | Auto-enabled for `-S` |
| `-V` | Verbose output — shows every file copied and directory created | Off |
| `-M 'text'` | Sassy tagline — replaces placeholder in README | — |
| `-T 'text'` | Project description — replaces placeholder in README | — |
| `-Y` / `--yes` | Skip the confirm-before-create/indoctrinate `y/N` prompt | Off |

**Indoctrinate-mode notes** (see `.claude/skills/dpx-project-indoctrinate/SKILL.md`
for the full agent-facing version of this):
- Merge (`m`/`M`) is disabled for `CHANGELOG.md` and any `*.yml`/`*.yaml` —
  naive line-append merging can't safely represent dated changelog sections
  or YAML nesting. Those files only offer `y`/`n`/`a`.
- If a customized `AGENTS.md`/`CLAUDE.md` exists somewhere other than
  project root (e.g. `.github/AGENTS.md`), the script detects it and offers
  to relocate it to `<name>.old` before stamping a fresh root copy, rather
  than silently shadowing it.
- `VERSION` is always rewritten to `0.1.0` in this mode, never copied from
  the template.

**Destination directory resolution order:**
1. `DPX_3D_DIR` env var → 3D projects only (explicit override)
2. `DPX_PROJECTS_DIR` env var → hardware/software (explicit override)
3. `-D` type → walks up tree to find `_.DPX_3d_LIB/DPX_3d/_.3D_PROJECTS/`
4. `-C` flag (or `-S` type) → walks up tree to find `_...CODE/`
5. Default → walks up tree to find `_...CIRCUIT_PROJECTS/`
6. Fallback → current working directory

### Working with an AI Agent

Use the `dpx-project-indoctrinate` skill (`.claude/skills/dpx-project-indoctrinate/SKILL.md`)
instead of re-reading `src/dpx_newProject.sh` for flag/mode context — it
already documents new-project vs. indoctrinate mode, flag semantics,
destination resolution, and the indoctrinate caveats above. The script
needs a real terminal (several prompts read from `/dev/tty`), so the skill
builds the command and hands it to the user to run rather than executing it
itself. Human-readable mirror of the same content: https://dubpixel.github.io/dpx_new_project/

### Testing Before Merge (interactive/UX changes)

Any change that touches a `/dev/tty` prompt (the confirm-before-create
step, the README/images/ibom pickers, indoctrinate's per-file conflict
prompts) can't be verified by running the script yourself in an agent
session — there's no real tty here, so a prompt read either fails
immediately or gets silently skipped, which looks like "it worked" even
when the prompt never actually fired. That's not good enough signal to ask
for a merge on.

Before asking the user to merge a PR that changes any interactive
behavior, give them a ready-to-run command **on the PR's branch**, pointed
at a scratch/throwaway destination so it can't touch real projects, for
them to run themselves in a real terminal:

```bash
git checkout <pr-branch>
DPX_SOFTWARE_DIR=/tmp/dpx-test-scratch bash src/dpx_newProject.sh testproject -S
# (swap DPX_SOFTWARE_DIR for DPX_PROJECTS_DIR / DPX_3D_DIR / -I as the change requires)
```

Per the standing rule on SSH/user-input flows (AGENTS.md §7), open a
visible terminal for this rather than running it yourself and reporting
the result — the whole point is for the user to see the actual prompt
fire, not take your word for it. Only after they confirm the live UX is
right should the merge happen.

### Common Operations

**Create new project:** `./src/dpx_newProject.sh` (interactive prompts for type/name/path)

**Modify template behavior:** Edit `src/dpx_newProject.sh` - all logic centralized

**Add template files:** Add to repo, update `dpx_newProject.sh` if special handling needed

**Template processing:**
- Hardware projects: `README-dpx_hardware_template.md` → `README.md`
- Software projects: `README-dpx_software_template.md` → `README.md`
- 3D projects: `README-dpx_3d_template.md` → `README.md`
- All types: `CHANGELOG-dpx-template.md` → `CHANGELOG.md`
- `.git`, `readme_templates`, `code_templates`, `ini_files` always excluded from copy

---
## 0. Mid-Session Issue Triage (MANDATORY)
**Default: log it, don't fix it mid-session.**

- If something broken or wanted comes up, file a GitHub issue and move on
- Only fix immediately if you explicitly say *"fix this"* or *"fix it now"*
- Start of session: `gh issue list --repo <owner>/<repo>`
- End of session: `gh issue create --repo <owner>/<repo> --title "..." --body "..."`

The rationale: prevents mid-session context-switching that breaks working code.

## 1. Automatic Workflow (MANDATORY)

These actions are **required** and must happen automatically. **NEVER ask permission** for these workflow steps.

### Branching Strategy

**BEFORE starting ANY code changes:**

1. Create a new branch from the default branch (master/main)
2. Never work directly on default branch
3. Branch naming conventions:

| Type | Format | Example |
|------|--------|---------|
| New feature | `feature/brief-description` | `feature/mqtt-decoder` |
| Bug fix | `fix/issue-description` | `fix/telegraf-timeout` |
| Documentation | `docs/what-changed` | `docs/update-architecture` |
| Refactor | `refactor/component-name` | `refactor/docker-volumes` |

### Version Bumping

**BEFORE the first code change:**

Bump the version number according to semantic versioning:

| Change Type | Version Bump | Example |
|-------------|--------------|---------|
| Bug fix, typo fix, documentation update | Patch (0.0.X) | 1.2.3 → 1.2.4 |
| New feature, new endpoint, new capability | Minor (0.X.0) | 1.2.3 → 1.3.0 |
| Breaking change, API removal, incompatible change | Major (X.0.0) | 1.2.3 → 2.0.0 |

#### Semantic Versioning Principles

**Format:** `MAJOR.MINOR.PATCH` (e.g., `2.4.7`)

- **MAJOR**: Incompatible API changes, breaking existing functionality
- **MINOR**: New functionality added in a backwards-compatible manner  
- **PATCH**: Backwards-compatible bug fixes, docs, typos

**Pre-1.0 versions (0.x.y):**
- Anything goes - breaking changes allowed in minor bumps
- Common for projects in initial development
- Move to 1.0.0 when API is stable and production-ready

**Pre-release versions:**
- Alpha: `1.0.0-alpha.1` (early testing, unstable)
- Beta: `1.0.0-beta.2` (feature-complete, testing for bugs)
- Release Candidate: `1.0.0-rc.1` (final testing before release)

#### Version Bumping Decision Tree

**When multiple changes occur, use the highest level:**
- Bug fix + new feature → Minor bump (not patch)
- New feature + breaking change → Major bump (not minor)

**Edge cases:**

| Scenario | Bump Type | Reasoning |
|----------|-----------|-----------|
| Internal refactor, no API change | Patch | No external impact |
| New optional parameter with default | Minor | Backwards-compatible addition |
| Changed parameter order | Major | Breaks existing calls |
| Deprecated feature (still works) | Minor | Deprecation warning added |
| Removed deprecated feature | Major | Functionality removed |
| Performance improvement | Patch | Implementation detail |
| New dependency added | Minor | Expands capabilities |
| Security fix | Patch | Even if behavior changes slightly |
| Database schema change | Major | Requires migration |
| Config file format change | Major | Breaking existing configs |

#### Version Bump Workflow

1. **Determine bump type** based on changes planned
2. **Update version number** in code/config files
3. **Create git commit**: `bump version to X.Y.Z`
4. **Tag the commit**: `git tag vX.Y.Z` (note the `v` prefix)
5. **Push with tags**: `git push && git push --tags`
6. **Update CHANGELOG** (if present) with version and changes
7. **Proceed with feature/fix implementation**

**Version commit should be standalone** - don't mix version bump with other changes.

#### Changelog Integration

If project has CHANGELOG.md, update it with version bump:

```markdown
## [1.2.0] - 2026-02-13

### Added
- New feature description

### Fixed
- Bug fix description

### Changed
- Breaking change description
```
**If no CHANGELOG.MD file exists:** Create one in the root of the project.

**Where to bump version:**
- Python: `__version__` in `__init__.py` or `pyproject.toml`
- Node.js: `version` field in `package.json`
- General: `VERSION` file or constant in main entry point
- Docker: Version tag in `docker-compose.yml` or `Dockerfile` labels

**If no version file exists:** Create one in an appropriate location for the project.

### Version File Standards & Location

To ensure consistent version identification across projects, follow these standards:

#### Python Projects

**Preferred location: `app/__init__.py` or `src/__init__.py`**

```python
"""Project description."""

__version__ = "1.0.0"
__author__ = "dubpixel"
```

**Alternative: `pyproject.toml` (for modern Python packaging)**

```toml
[project]
name = "project-name"
version = "1.0.0"
```

**Alternative: `VERSION` file in project root**

```
1.0.0
```

Then read it in your module:
```python
from pathlib import Path
__version__ = (Path(__file__).parent / "VERSION").read_text().strip()
```

#### Node.js/JavaScript Projects

**Location: `package.json`** (standard)

```json
{
  "name": "project-name",
  "version": "1.0.0",
  "description": "Project description"
}
```

#### Docker Projects

**Location: `docker-compose.yml` labels AND `Dockerfile`**

`docker-compose.yml`:
```yaml
services:
  app:
    build: .
    labels:
      - "org.opencontainers.image.version=1.0.0"
      - "org.opencontainers.image.created=${BUILD_DATE}"
```

`Dockerfile`:
```dockerfile
LABEL org.opencontainers.image.version="1.0.0"
LABEL org.opencontainers.image.title="Project Name"
```

#### Bash Scripts/Utilities

**Location: Top of main script or separate `VERSION` file**

```bash
#!/bin/bash
VERSION="1.0.0"
SCRIPT_NAME="manage.sh"

# Or read from VERSION file:
# VERSION=$(cat VERSION)
```

#### Version Display (REQUIRED)

**Always provide a way to display the version:**

- Python CLI: `python -m myapp --version`
- Node.js: `npm run version` or built into CLI
- Docker: `docker inspect <image> | grep version`
- Bash: `./script.sh --version`

**Example implementations:**

```python
# In your main.py or CLI entry point
import argparse
from app import __version__

parser = argparse.ArgumentParser()
parser.add_argument('--version', action='version', version=f'%(prog)s {__version__}')
```

```bash
# In bash script
if [[ "$1" == "--version" ]] || [[ "$1" == "-v" ]]; then
    echo "$SCRIPT_NAME version $VERSION"
    exit 0
fi
```

#### Multi-Component Projects

For projects with multiple components (e.g., frontend + backend + Docker):

1. **Synchronized versioning**: All components share the same version
2. **Central `VERSION` file** in project root
3. **Scripts/tools read from central file**

Example structure:
```
project-root/
├── VERSION              # 1.0.0
├── backend/
│   └── __init__.py      # Reads ../VERSION
├── frontend/
│   └── package.json     # Reads ../VERSION via build script
└── docker-compose.yml   # Reads VERSION via envsubst or build args
```

### Pull Request Creation

**AFTER completing the task:**

Create a pull request with this format:

```markdown
## Changes
- [Brief list of what changed]
- [One item per significant change]

## Testing
- [How to verify the changes work]
- [Commands to run or steps to follow]

## User Prompt
[The original request from the user - verbatim]
```

**PR Title Format:** `[Component] Brief description`

Examples:
- `[MQTT] Add BLE decoder support`
- `[Docs] Consolidate architecture documentation`
- `[Telegraf] Fix enum processor deprecation`

**NEVER ask permission to create the PR - just do it.**

### Build Artifact Naming Convention

Non-`main` builds append the branch slug to the filename so artifacts are
self-identifying without opening the run log.

| Branch | Filename |
|--------|----------|
| `main` | `<name>-vX.Y.Z.<ext>` |
| anything else | `<name>-vX.Y.Z-<branch-slug>.<ext>` |

```bash
if [ "$BRANCH" = "main" ]; then
  OUT="myapp-v${VERSION}.ext"
else
  BRANCH_SLUG=$(echo "$BRANCH" | sed 's|/|-|g' | sed 's|[^a-zA-Z0-9._-]|-|g')
  OUT="myapp-v${VERSION}-${BRANCH_SLUG}.ext"
fi
```

---

## 2. Progress Tracking for Multi-Step Work

When working on tasks that span **more than 3 files** OR **more than 30 minutes of work**:

### Checkpoint Progress

Provide a status update using this template:

```markdown
## Progress Checkpoint

✅ **Completed:**
- Item 1 description
- Item 2 description

⬜ **Remaining:**
- Item 3 description
- Item 4 description

→ **Next Action:** [Specific next step you will take]
```

### When to Checkpoint

- After completing a logical phase of work
- Before switching to a different component
- When encountering a blocker or decision point
- Every 3-5 file edits in large refactors

### Resuming from Checkpoint

When continuing work after a checkpoint:
1. Read the last checkpoint status
2. Start with the "Next Action" item
3. Update checkpoint when that phase completes

**Purpose:** Prevents agents from getting lost in complex multi-step tasks and provides visibility to the user.

---

## 3. File Header Standards

All code files must include a comprehensive header comment section:

```
# ================================================================================
# [FILE TYPE] - [FILE PURPOSE]
# ================================================================================
# you can maybe write some stuff here - tagline etc.
# ================================================================================
# PROJECT: [project_name]
# ================================================================================
#
# File: [filename]
# Purpose: [what this file does]
# Dependencies: [key dependencies if any]
#
#
#
# ================================================================================
```

### Header Guidelines

- Use consistent separator lines (80 characters of `=`)
- Adjust comment syntax for the language (`#` for Python/bash, `//` for JS/C++, etc.)


---

## 4. Documentation Standards

### Project Context Documentation

Project-specific architecture, decisions, and operational knowledge should live in this AGENTS.md file (see Section 11 below). This keeps rules and context unified in one scannable document.

**When to use a separate CONTEXT.md:**
Only create a separate `CONTEXT.md` if reference data becomes large enough to be noisy:
- Long IP/VLAN tables
- Full API response examples  
- Hardware pinout references
- Extensive data schemas

If you create CONTEXT.md for overflow, add a reference in Section 11: "See CONTEXT.md for full network topology."

### How to Document Project Context

**DO:**
- ✅ Keep it clean, factual, and scannable
- ✅ Update when architecture changes
- ✅ Add information when you learn important project details
- ✅ Use tables, code blocks, and clear headings
- ✅ Think: "What does the next agent need to know?"
- ✅ Write in present tense, authoritative voice

**DON'T:**
- ❌ Append conversation transcripts
- ❌ Include timestamps like "On Feb 12 we discussed..."
- ❌ Make it a session log or diary
- ❌ Duplicate content from README.md (link instead)
- ❌ Let it become verbose or messy

**Update frequency:** Whenever you make architectural changes or learn critical project information.

---

## 5. Core Principles


### No Modifications to Working Code

- Do not refactor, optimize, or "improve" code that is working unless explicitly requested
- Avoid drive-by refactors when implementing a feature
- If you see potential improvements, mention them but don't implement without approval

### Comprehensive Commenting

- Document all code with clear, meaningful comments
- Preserve existing comments unless they become obsolete
- Remove or update comments that are no longer accurate
- Document WHY, not just WHAT (the code shows what, comments explain why)

### Small, Incremental Changes

- Make one logical change per commit
- Break large tasks into smaller steps
- Test each change before moving to the next
- Make it easy to review and roll back if needed

### Stay Focused

- Complete the current task before suggesting next steps
- Answer only what is asked
- Don't anticipate or propose additional work unless requested

### Document Everything

- README.md must be updated and maintaned when appropriate as per these guidelines
- CONTEXT.md must be updated and maintaned when appropriate as per these guidelines
- a comprehensive CHANGELOG.md must be kept updated and maintaned when appropriate as per these guidelines

### Never Choose a License Unprompted

- Never create, copy, change or delete a LICENSE file, and never edit a license section or badge in README or license fields in `package.json` / `pyproject.toml` / `library.json` / `platformio.ini`, unless the owner has named the license in this session
- Never copy the template's own `LICENSE.txt` (the Unlicense) into a project. It covers the template repos only
- If a project has no license, or still has the Unlicense inherited from the template, do not "fix" it. Say so and ask, or file an issue
- When asked to pick, suggest by type and wait for the answer: MIT for software/firmware, CERN-OHL-W v2 for hardware, CC BY-SA 4.0 for docs/renders/media. Get the official texts by SPDX id (MIT, CERN-OHL-W-2.0, CC-BY-SA-4.0) from https://spdx.org/licenses/.
- A public repo with no license file is all-rights-reserved: flag it, do not fill it in

---

## 6. Documentation Standards

### Inline Documentation

- Maintain comprehensive inline documentation
- Update comments when code changes (keep them in sync)
- Document all function parameters and return values
- Include usage examples for complex functions
- Explain algorithms and business logic


### README Files

- Keep README.md current and accurate
- README is user-facing - focus on how to USE the project
- **Confirm all changes to README with the user before committing**
- README should not duplicate CONTEXT.md (different audiences)

### CHANGELOG.MD

- Keep CHANGELOG.md current and accurate
- CHANGELOG is user-facing - focus on changes, version numbers, dates and git hashes if needed
- **keep this automated in background**
- changelog could be retroactively updated to reflect git commit names if that adds clariy
- **any changes to existing changelog line items should be confirmed with user**

### Markdown Style

- Use consistent heading hierarchy (don't skip levels)
- Use tables for structured information
- Include code blocks with language tags
- Use relative links to other project files
- Keep line length reasonable (~80-100 chars for prose)

---

## 7. Code Quality Guidelines

### General Principles

- Write clear, readable code with meaningful names
- Follow established coding patterns within the project
- Implement proper error handling (don't use bare `except:` or `catch`)
- Write testable code with clear interfaces
- Maintain consistent formatting and style

### Language-Specific

Agents should infer and follow the conventions of the language they're working in:
- Python: Follow PEP 8
- JavaScript: Follow project's ESLint config if present
- Bash: Follow Google Shell Style Guide principles
- Other languages: Use community-standard style guides

### Testing

- Add tests alongside new logic when appropriate
- Use deterministic inputs for tests (inject time/randomness, don't read system state)
- Name tests by behavior (e.g., `test_early_finish_extends_break`)
- Include both positive and negative test cases
- if the process includes: using ssh into a remote server, or user input in any way. open a terminal first for the user so you both can read it. 

---

## 8. Change Management

### Commit Practices

- **Commit message format:** Short, plain English, lowercase verb
  - Examples: `add mqtt decoder`, `fix telegraf config`, `update documentation`
- Make one logical change per commit
- Commit functional units (don't commit broken code)

### Before Committing

- Verify the code works (run/test it)
- Update all relevant documentation
- Update file change logs
- Remove debug code and console.log/print statements
- Check that no credentials or secrets are included

### After Committing

- Push to the feature branch
- Create PR (as described in Section 1)
- Include verification steps in PR description

---

## 9. Collaboration Standards

### Respect Existing Architecture

- Understand existing architectural decisions before changing them
- Ask for clarification when requirements are ambiguous
- Suggest alternatives when appropriate, but don't insist
- Consider the impact of changes on the broader codebase

### Maintain Backwards Compatibility

- Don't break existing APIs unless explicitly requested
- Provide migration paths for breaking changes
- Document any compatibility changes in PR description

### Communication

- Explain the reasoning behind suggested changes
- Provide rollback information when making significant changes
- Be transparent about limitations or uncertainties
- Keep responses concise and focused

---

## 10. Configuration & Secrets

### Environment Variables

- Use `.env` files for local development
- Provide `.env.example` with all required variables (use placeholder values)
- **NEVER commit** `.env` files or actual credentials to git
- Document all environment variables in CONTEXT.md or README.md

### Sensitive Data

- Keep credentials in environment variables, not hardcoded
- Use service account files in standard locations (e.g., `~/.config/gcloud/`)
- Add sensitive files to `.gitignore` immediately
- If secrets are accidentally committed, notify the user immediately

---

## Summary: Agent Checklist

Before starting work:
- [ ] Create feature branch
- [ ] Bump version appropriately

While working:
- [ ] Follow file header standards
- [ ] Update change logs in modified files
- [ ] Keep changes small and focused
- [ ] Checkpoint progress if task is large
- [ ] Update project context section if architecture changes

After completing work:
- [ ] Test/verify the changes
- [ ] Update relevant documentation
- [ ] Create PR with proper format
- [ ] No credentials committed
- [ ] No license file added, copied or changed unless the owner named it

---

*These standards ensure consistent, high-quality AI assistance across all Dubpixel projects.*
