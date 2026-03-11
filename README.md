# pahheb-skills

A collection of AI agent skills covering diverse topics for enhanced productivity and better adherence to requirements.

## Skills

### AUR (Arch User Repository)
- **aur-guides** - Master dispatcher for AUR package development
- **aur-pkgbuild** - PKGBUILD creation and syntax
- **aur-package-guidelines** - Arch Linux packaging standards
- **aur-submission** - AUR submission and maintenance
- **aur-audit** - Package auditing and validation
- **aur-makepkg** - Build process configuration
- **aur-vcs-packages** - Version Control System packages
- **aur-pacman** - Pacman usage guide
- **aur-helpers** - AUR helper tools (yay, paru, etc.)

## Installation

First, create a symlink to this repository's aur-guides directory:

```bash
ln -s /path/to/pahheb-skills/aur-guides /tool/install/path
```

Replace `/path/to/pahheb-skills` with the actual path to this repository on your machine, and `tool/install/path` with your tool's specific path (see table below).

## Supported Tools

| Tool | Install Path | How to Invoke |
| :--- | :--- | :--- |
| Claude Code | `~/.claude/skills/` | `Use @aur-guides to help me create...` |
| Gemini CLI | `~/.gemini/skills/` | `Use aur-guides to help me create...` |
| Codex | `~/.agents/skills/` | `Use aur-guides to help me create...` |
| OpenCode | `~/.config/opencode/skills/` | `Use aur-guides to help me create...` |
| Cursor | `~/.cursor/skills/` | `@aur-guides help me create...` |
| Windsurf | `~/.codeium/windsurf/skills/` | `@aur-guides help me create...` |
| Antigravity | `~/.gemini/antigravity/skills/` | `Use @aur-guides to help me create...` |

## Usage

After installation, simply ask the AI agent about AUR-related tasks:

> "Use @aur-guides to help me create a PKGBUILD for my project"
> "Use @aur-makepkg to build this package"
> "Use @aur-submission to submit my package to the AUR"

The aur-guides skill is the main/router skill that will dispatch to the appropriate specialized skill based on your query.
The other skills are specialized in specific isolated tasks, intended for more fine-grained work and higher token efficiency.

## License

MIT License. Feel free to contribute.
