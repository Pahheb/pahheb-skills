# AUR Skills Installation Guide

This directory contains AI agent skills for working with the Arch User Repository (AUR).

## Skills Included

- **aur-guides** - Main dispatcher skill
- **aur-pkgbuild** - PKGBUILD syntax and creation
- **aur-package-guidelines** - Official Arch packaging guidelines
- **aur-submission** - Submitting packages to AUR
- **aur-audit** - Reviewing and auditing packages
- **aur-makepkg** - Building packages with makepkg
- **aur-vcs-packages** - Version control system packages
- **aur-pacman** - Pacman package management
- **aur-helpers** - AUR helpers (yay, paru, etc.)

## Installation

### Claude Code

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/Pahheb/pahheb-skills ~/.claude/skills/aur-guides
```

### Codex

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/Pahheb/pahheb-skills ~/.agents/skills/aur-guides
```

### Gemini CLI

```bash
mkdir -p ~/.gemini/skills
git clone https://github.com/Pahheb/pahheb-skills ~/.gemini/skills/aur-guides
```

### OpenCode

```bash
mkdir -p ~/.config/opencode/skills
git clone https://github.com/Pahheb/pahheb-skills ~/.config/opencode/skills/aur-guides
```

### Cursor

```bash
mkdir -p ~/.cursor/skills
git clone https://github.com/Pahheb/pahheb-skills ~/.cursor/skills/aur-guides
```

### Windsurf

```bash
mkdir -p ~/.codeium/windsurf/skills
git clone https://github.com/Pahheb/pahheb-skills ~/.codeium/windsurf/skills/aur-guides
```

### Antigravity

```bash
mkdir -p ~/.gemini/antigravity/skills
git clone https://github.com/Pahheb/pahheb-skills ~/.gemini/antigravity/skills/aur-guides
```

### GitHub Copilot

```bash
mkdir -p ~/.copilot/skills
git clone https://github.com/Pahheb/pahheb-skills ~/.copilot/skills/aur-guides
```

## Alternative: Git Submodule

If you already have a skills directory with other skills:

```bash
cd ~/.claude/skills  # or your tool's skills directory
git submodule add https://github.com/Pahheb/pahheb-skills aur-guides
```

## Usage

After installation, the AI agent will automatically detect the aur-guides skill when you ask about:
- Creating AUR packages
- Writing PKGBUILD files
- Submitting to AUR
- Building packages with makepkg
- AUR helpers (yay, paru)
- Pacman commands
- VCS packages

The aur-guides skill will dispatch to the appropriate specialized skill based on your query.
