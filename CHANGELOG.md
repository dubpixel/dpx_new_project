# Changelog

All notable changes to the DPX New Project Creator will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v0.12.3] - 2026-12-31

### Changed
- `dpx-project-indoctrinate` skill synced from the installed copy: lowercase name and `dpx_` prefix rules, confirm the plan before writing, no silent Hardware default, never copy a license from the template, git workflow stays in `AGENTS.md`, `-Y` flag.

## [v0.12.2] - 2026-12-25

### Added
- `AGENTS.md`: `Never Choose a License Unprompted` subsection (under Core Principles) and a checklist line, synced from `dpx_readme_template`. Agents must not create, copy, change or delete a LICENSE file unless the owner names the license in the session.
- `src/dpx_newProject.sh`: license files (`LICENSE`, `LICENSE.*`, `LICENCE*`, `COPYING*`, `UNLICENSE*`) are now explicitly never copied, at any depth, in every project type (`is_license_file()` basename check, since `is_excluded()` only matches path prefixes); a successful run prints a reminder that no license was set. `README.md` License section notes the template LICENSE is not copied.

## [v0.12.1] - 2026-12-16

### Changed
- `dpx-project-indoctrinate` skill: the personal firmware flash alert note now says the alert speaks the project name, where the name is stored (`~/.claude/scripts/shipping-names/<folder-name>.txt`), to write that one-line file once for a new project, and the automatic fallback name.

## [v0.12.0] - 2026-12-12

### Changed
- New-project mode no longer silently defaults to Hardware (`-H`) when no project type flag is given — it now prompts interactively (the same picker indoctrinate mode already used), since a forgotten flag picking the project type (and therefore the destination directory) on your behalf was exactly the kind of silent wrong-location mistake the v0.11.0 confirm prompt was meant to catch, and defaulting before that confirm step ran defeated the point.
- The project name is now prefixed with `dpx_` automatically if it's missing, after lowercasing (e.g. `testproject` → `dpx_testproject`). Already-prefixed names are left alone (`dpx_foo` stays `dpx_foo`, no double prefix). Every dpx project is named `dpx_*` anyway — this removes the one typo-prone, purely-repetitive part of typing it out every time.

### Fixed
- Removed a stray `### Mid-Session Discoveries` subsection from `AGENTS.md` -- a near-duplicate of the existing mandatory Section 0 (`Mid-Session Issue Triage`), but with `gh issue` commands pointed at `dubpixel/dpx_tc002_frm` (an unrelated hardware repo). An uncommitted `### Flashing / Uploading to Hardware` subsection sitting in the working tree (also tc002_frm-flavored, also never applicable to this repo) was discarded rather than committed. Both pieces of real content now live in `dpx_readme_template`'s canonical `AGENTS.md` instead, where they belong.

## [v0.11.0] - 2026-12-12

### Added
- Both new-project and indoctrinate modes now print a summary of exactly what's about to happen (project name, type, resolved destination path, tagline/description if set) and ask for `y/N` confirmation before touching disk. All flags are parsed and every path is resolved first, so the summary reflects the real outcome rather than a partial guess. Add `-Y`/`--yes` to skip the prompt (useful for scripted/non-interactive runs). Fixes the common failure mode of forgetting a flag (e.g. `-S` vs default `-H`, or `-C`) and discovering the project landed in the wrong directory only after it was already created.

## [v0.10.1] - 2026-11-27

### Fixed
- New-project mode created the destination folder using the project name exactly as typed (e.g. `./dpx_newProject.sh MyProject -S` created a folder literally named `MyProject`). The local `_...CIRCUIT_PROJECTS` folder tree has plenty of legacy UPPERCASE names that never got renamed, but the real convention — dubpixel's actual GitHub repos — is overwhelmingly lowercase `dpx_*` already; uppercase ones there are rare outliers. `replace_readme_strings()` already lowercased the name wherever it appeared inside README content, but never touched the actual folder name. `PROJECT_NAME` is now lowercased immediately after being read from the first positional arg, so every downstream use (destination path, `mkdir`, echoed messages) is consistent with that GitHub-wide convention.

## [v0.10.0] - 2026-11-01

### Added
- New-project mode and indoctrinate mode now stamp `_layouts/`, `_sass/`, and `assets/` from `TEMPLATE_DIR` — the self-hosted dark GitHub Pages theme (`dpx-midnight`) that replaced `dpx_readme_template`'s old `remote_theme: pages-themes/midnight` dependency. Every freshly-scaffolded project now gets the theme with no third-party attribution banner, and `dpx-project-indoctrinate`'s file plan documents it as the main thing older indoctrinate targets need patched in.

## [v0.9.0] - 2026-10-31

### Changed
- `dpx-project-indoctrinate` skill rewritten so agent-performed, judgment-based indoctrination is the primary path, not a fallback. The skill now reads the real template source and the target's real current content directly (Read/Edit/Write) and merges with structural judgment — correct placement for new sections, folding overlapping real content into template slots, structured edits for `CHANGELOG.md`/YAML instead of line-append — rather than building a CLI invocation and handing it to the user to run interactively. The script itself still exists and can be handed off on explicit request, but that is now the exception path.

## [v0.8.0] - 2026-09-14

### Added
- Claude Code skill (`.claude/skills/dpx-project-indoctrinate/SKILL.md`) that teaches an agent this repo's CLI surface — new-project mode and indoctrinate (`-I`) mode, flag semantics, destination resolution order, and the merge-safety/root-doc-relocation caveats in indoctrinate mode — so an agent can build the correct command and know what to ask the user, without re-reading `src/dpx_newProject.sh` every session.
- GitHub Pages instructions page (`index.md`) documenting the script and the skill for humans, published via GitHub Actions.
- README and AGENTS.md now reference the skill under a "Working with an AI Agent" section.

## [v0.7.2] - 2026-08-14

### Fixed
- Indoctrinate mode (`-I`) merge (`m`/`M`) could corrupt structured files: naive line-append merging dumped `CHANGELOG-dpx-template.md`'s placeholder `[0.1.0] - YYYY-MM-DD` entry below real changelog history, and appended `_config.yml`'s `- jekyll-remote-theme` list line as a dangling entry outside its `plugins:` parent. `CHANGELOG.md` and `*.yml`/`*.yaml` files now only offer `[y]es / [n]o / [a]ll-overwrite` — merge is disabled for these since naive line-merging can't safely represent their structure. Bulk merge-all mode also now skips these files instead of silently corrupting them.
- `merge_append_unique()` could concatenate the first merged line onto the destination's existing last line when the destination file lacked a trailing newline (e.g. `.github/PULL_REQUEST_TEMPLATE.md`, issue templates) — now ensures a trailing newline before appending.
- Indoctrinate mode's dot-directory stamping (Step 2) no longer copies `.idea/` into target projects — it now matches the normal new-project flow, which already excluded it.
- Indoctrinate mode no longer silently creates a new blank root `AGENTS.md`/`CLAUDE.md` shadowing an existing customized copy at an alternate location (e.g. `.github/AGENTS.md`). It now detects this and prompts to move the old file to `<name>.old` at root before stamping the fresh template, leave both in place, or skip stamping root entirely.

## [v0.6.0] - 2026-06-24

### Added
- `-D` flag: 3D project type — creates `src/STL/` + `images/` structure, skips code template prompts
- 3D projects auto-resolve destination to `_.DPX_3d_LIB/DPX_3d/_.3D_PROJECTS/` by walking up the directory tree (same pattern as `-S` finding `_...CODE`); falls back gracefully to `_...CIRCUIT_PROJECTS`
- `DPX_3D_DIR` env var for explicit 3D project destination override
- `README-dpx_3d_template.md` — dedicated 3D README template with print settings table (slicer, material, layer height, infill, supports, bed adhesion, print time)
- Updated help text with `-D` examples and `DPX_3D_DIR` env var documentation
- Updated AGENTS.md: `-D` flag row, `DPX_3D_DIR` in destination resolution order, 3D template processing entry

## [v0.5.11] - 2026-06-05

### Fixed
- Software projects (`-S`) unconditionally use `_...CODE` directory; now properly bypass `DPX_PROJECTS_DIR` env var override
- Restructured destination resolution so USE_CODE_DIR logic runs first, preventing env vars from forcing software projects to CIRCUIT_PROJECTS

## [v0.5.10] - 2026-06-05

### Fixed
- Software projects (`-S`) now properly locate `_...CODE` at CIRCUIT_PROJECTS sibling level — adds secondary search when initial walk-up misses it

## [v0.5.9] - 2026-06-05

### Fixed
- Software projects (`-S`) now correctly place in `_...CODE` directory instead of `_...CIRCUIT_PROJECTS` — `-S` implicitly enables code directory mode
- Updated AGENTS.md with comprehensive script flag documentation and destination directory resolution order

## [v0.5.8] - 2026-03-17

### Added
- `-P` flag: interactive README template picker — scans `readme_templates/` and presents a numbered menu; pre-highlights the default for the project type (`-H`/`-S`) when combined
- `-C` flag: boolean flag to set destination directory to `_...CODE` sibling instead of `_...CIRCUIT_PROJECTS`; falls back gracefully if not found
- Interactive ini file picker (Step 6, `-H` only): scans `ini_files/` recursively, user selects one to copy to project root as `platformio.ini`; skippable
- Interactive code template picker (Step 7 for `-H`, Step 6 for `-S`): multi-select from `code_templates/`; copies to `firmware/src/` or `src/` respectively
- `select_readme_template()`, `pick_code_templates()`, `pick_ini_file()` functions

### Changed
- `-C` (description) renamed to `-T` (text) to free `-C` for the Code directory flag
- `-H`/`-S` project type flags are now optional — defaults to `-H` (hardware) if omitted
- Step 2 now only copies `hardware/` + `firmware/` trees for `-H`; creates `src/` only for `-S`
- Always excludes `readme_templates/`, `template_inspiration/`, `code_templates/`, `ini_files/`, `.github/`, `.vscode/` from all generated projects
- `ibom/` and `images/` created as empty placeholder dirs in all projects

### Fixed
- Step 4 referenced `README-hardware_template.md` and `README-software_template.md` at template root — files had been moved to `readme_templates/` with `dpx_` prefix; corrected to `readme_templates/README-dpx_hardware_template.md` and `README-dpx_software_template.md`

## [v0.5.7] - 2026-03-05

### Added
- CONTEXT.md file in .github/ directory following AGENTS.md standards
- Comprehensive architecture reference for AI agents
- Structured sections: Project Overview, Architecture, Key Decisions, File Structure, Development Setup, Configuration, Common Operations

### Changed
- Cleaned up AGENTS.md context directive sections for better clarity
- CONTEXT.md now follows clean, scannable format instead of verbose commentary style
- Improved documentation structure per agent workflow standards

## [v0.5.6] - 2026-03-05

### Added
- VERSION file in project root to manage script versioning
- Script displays version number on startup from VERSION file
- Comprehensive header following AGENTS.md file header standards
- CHANGELOG.md with complete git history documentation

### Changed
- Moved changelog from script header to CHANGELOG.md
- Simplified script file header to minimal format
- Reorganized documentation structure per AGENTS.md guidelines

### Fixed
- Fixed duplicate symlink resolution code in script

## [v0.5.5] - 2026-03-05

### Changed
- Removed LICENSE.txt copying from template folder
- New projects now initialize without license file (intentional licensing decision)

### Documentation
- Added AGENTS.md with AI assistant workflow standards
- Added PULL_REQUEST_TEMPLATE.md for GitHub workflows
- Removed legacy copilot-instructions.md

## [v0.5.4] - 2025-09-19

### Added
- Copilot instructions file for AI assistance guidelines

## [v0.5.3] - 2025-09-11

### Fixed
- Template directory path resolution for CIRCUIT_PROJECTS root structure

## [v0.5.2] - 2025-09-11

### Added
- Symlink support for script execution from bin directory
- Environment variable overrides: DPX_TEMPLATE_DIR, DPX_PROJECTS_DIR, DPX_ROOT
- Comprehensive path resolution logic for moved/symlinked scripts
- README section with installation and environment variable instructions

### Changed
- Improved project destination directory logic to use CIRCUIT_PROJECTS as root
- Template directory search now uses multiple fallback paths

## [v0.5.1] - 2025-09-10

### Added
- Flexible argument parsing allowing flags in any order
- -M flag for sassy tagline customization in README
- -C flag for extended project description in README
- String replacement for tagline and description placeholders

### Changed
- Project name now converted to lowercase in all README replacements
- Argument validation improved for new optional flags

## [v0.5.0] - 2025-09-10

### Added
- Software project support with -S flag
- Automatic src/ folder creation for software projects (skips hardware/firmware)
- Destination folder placement logic based on CIRCUIT_PROJECTS root

### Changed
- Hardware vs Software project folder handling differentiated
- Path resolution improved for template folder discovery

## [v0.4.0] - 2025-09-10

### Added
- String replacement function for README.md customization
- Project name placeholder replacement (dpx_replace_projectName)
- Lowercase conversion for project names in replacements

### Changed
- Completed Step 5 implementation (string replacement)

## [v0.3.0] - 2025-09-10

### Added
- Verbose output mode with -V flag
- Conditional echo statements for detailed operation logging
- Standard DPX project file structure (.gitignore, .gitattributes, _config.yml)
- Project documentation templates (CHANGELOG, README variants)
- Image assets and GitHub templates

### Changed
- Echo output behavior: default shows paths only, -V shows detailed operations
- Moved script to src/ subdirectory for better organization

## [v0.2.0] - 2025-09-10

### Added
- Parent directory creation with mkdir -p for nested folder structures
- Detailed echo statements for all file operations
- Gemfile copying from template
- .idea folder exclusion (like .git)

### Fixed
- File copy errors due to missing parent directories

## [v0.1.0] - 2025-09-10

### Added
- Initial script implementation with argument parsing
- Project name argument (required, first position)
- Project type flags: -H (hardware) or -S (software)
- Template directory resolution and validation
- Destination directory creation with existence checking
- Root-level file copying (.gitignore, .gitattributes, _config.yml, dpx_release_note_template.md)
- Recursive folder copying with .git exclusion
- README template selection and renaming based on project type
- CHANGELOG template copying and renaming
- Basic error handling and usage instructions

---

## Version History Summary

- **v0.5.x**: Version management, documentation improvements, license handling
- **v0.5.2-v0.5.3**: Symlink support and environment variables
- **v0.5.0-v0.5.1**: Flexible arguments, software project support, customization flags
- **v0.4.0**: README string replacement functionality
- **v0.3.0**: Verbose mode, project file structure
- **v0.1.0-v0.2.0**: Initial implementation, core file/folder copying

[v0.5.7]: https://github.com/dubpixel/dpx_new_project/compare/v0.5.6...v0.5.7
[v0.5.6]: https://github.com/dubpixel/dpx_new_project/compare/v0.5.5...v0.5.6
[v0.5.5]: https://github.com/dubpixel/dpx_new_project/compare/v0.5.4...v0.5.5
[v0.5.4]: https://github.com/dubpixel/dpx_new_project/compare/v0.5.3...v0.5.4
[v0.5.3]: https://github.com/dubpixel/dpx_new_project/compare/v0.5.2...v0.5.3
[v0.5.2]: https://github.com/dubpixel/dpx_new_project/compare/v0.5.1...v0.5.2
[v0.5.1]: https://github.com/dubpixel/dpx_new_project/compare/v0.5.0...v0.5.1
[v0.5.0]: https://github.com/dubpixel/dpx_new_project/compare/v0.4.0...v0.5.0
[v0.4.0]: https://github.com/dubpixel/dpx_new_project/compare/v0.3.0...v0.4.0
[v0.3.0]: https://github.com/dubpixel/dpx_new_project/compare/v0.2.0...v0.3.0
[v0.2.0]: https://github.com/dubpixel/dpx_new_project/compare/v0.1.0...v0.2.0
[v0.1.0]: https://github.com/dubpixel/dpx_new_project/releases/tag/v0.1.0