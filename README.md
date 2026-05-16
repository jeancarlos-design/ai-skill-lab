# ai-skill-lab

Custom AI skills for Claude Code and other AI tools.

## Installation

```bash
claude install jecar/ai-skill-lab
```

## Skills

| Skill | Description | Status |
|-------|-------------|--------|
| [opportunity-solution-tree](./skills/opportunity-solution-tree/SKILL.md) | Cria, estrutura e visualiza Opportunity Solution Trees (OST) baseadas na metodologia de Teresa Torres | ✅ |

## Adding a new skill

1. Create a folder under `skills/your-skill-name/`
2. Add a `SKILL.md` file with the required frontmatter:

```yaml
---
name: your-skill-name
description: |
  Describe when Claude should invoke this skill (triggers, keywords, use cases).
---

# Your Skill Title

Skill content here...
```

3. Update the skills table in this README
4. Commit and push

## License

MIT
