# vibecanvas-skills

Skills for Vibecanvas workflows.

Repo: https://github.com/vibecanvas/skills

## Installation

### pi-coding-agent

```bash
# User-level (available in all projects)
git clone https://github.com/vibecanvas/skills ~/.pi/agent/skills/vibecanvas-skills

# Or project-level
git clone https://github.com/vibecanvas/skills .pi/skills/vibecanvas-skills
```

### Codex CLI

```bash
git clone https://github.com/vibecanvas/skills ~/.codex/skills/vibecanvas-skills
```

### Amp

Amp finds skills recursively in toolboxes:

```bash
git clone https://github.com/vibecanvas/skills ~/.config/amp/tools/vibecanvas-skills
```

### Droid (Factory)

```bash
# User-level
git clone https://github.com/vibecanvas/skills ~/.factory/skills/vibecanvas-skills

# Or project-level
git clone https://github.com/vibecanvas/skills .factory/skills/vibecanvas-skills
```

### Claude Code

Claude Code only looks one level deep for `SKILL.md` files, so each skill folder must be directly under the skills directory. Clone the repo somewhere, then symlink individual skills:

```bash
# Clone to a convenient location
git clone https://github.com/vibecanvas/skills ~/vibecanvas-skills

# Symlink individual skills (user-level)
mkdir -p ~/.claude/skills
ln -s ~/vibecanvas-skills/vibecanvas-cli ~/.claude/skills/vibecanvas-cli

# Or project-level
mkdir -p .claude/skills
ln -s ~/vibecanvas-skills/vibecanvas-cli .claude/skills/vibecanvas-cli
```

## Available Skills

| Skill | Description |
|-------|-------------|
| [vibecanvas-cli](vibecanvas-cli/SKILL.md) | Read and write into a local Vibecanvas instance using the CLI |

## Skill Format

Each skill follows the pi / Claude Code format:

```markdown
---
name: skill-name
description: Short description shown to agent
---

# Instructions

Detailed instructions here...
Helper files available at: {baseDir}/
```

The `{baseDir}` placeholder is replaced with the skill's directory path at runtime.

## Requirements

Some skills need extra setup:

- **vibecanvas-cli**: Requires `vibecanvas` installed and available on `PATH`.

## License

MIT
