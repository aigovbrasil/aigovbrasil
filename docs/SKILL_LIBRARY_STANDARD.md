# Skill Library Standard

**Version:** 1.0  
**Repository:** aigovbrasil/aigovbrasil

---

## Required Files per Skill

Every skill in this library must include:

| File | Required | Description |
|------|----------|-------------|
| `SKILL.md` | ✅ Yes | Claude-readable skill definition |
| `README.md` | ✅ Yes | Human-readable documentation |
| `manifest.json` | ✅ Yes | Skill metadata |

## SKILL.md Structure

```markdown
# [Skill Name]

## Identity
[Brief description of what this skill is]

## Activation
[Trigger phrases that activate this skill]

## Instructions
[Detailed operating instructions for Claude]

## Constraints
[Safety boundaries and limitations]
```

## manifest.json Structure

```json
{
  "name": "skill-name",
  "version": "1.0",
  "category": "category-name",
  "status": "production",
  "language": "pt-BR / en",
  "sensitivity": "low | medium | high"
}
```

## Quality Criteria

- [ ] SKILL.md is complete and Claude-readable
- [ ] README.md explains use cases and triggers
- [ ] manifest.json has all required fields
- [ ] No sensitive data in skill files
- [ ] Safety constraints documented
- [ ] Tested in claude.ai before publishing
