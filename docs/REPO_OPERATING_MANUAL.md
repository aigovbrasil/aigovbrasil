# Repository Operating Manual

**Repository:** aigovbrasil/aigovbrasil  
**Version:** 1.0  
**Date:** 2026-05-14

---

## Overview

This manual explains how to use, maintain, and extend the aigovbrasil repository.

---

## 1. Repository Structure

```
aigovbrasil/
├── README.md                     ← Start here
├── LICENSE                       ← MIT License
├── .gitignore
├── BUILD_STATUS.md               ← Build validation
├── DELIVERY_MANIFEST.md          ← Complete file inventory
├── DELIVERY.md                   ← Delivery summary
├── docs/                         ← Documentation hub
├── skills/                       ← 24 Claude skills
├── assets/html/                  ← HTML assets
├── workflows/                    ← Operational workflows
├── tools/                        ← Build tools
├── reports/                      ← Generated reports
├── _archive/                     ← Archived files
└── _quarantine/                  ← Pending review
```

---

## 2. Installing Skills in Claude.ai

1. Navigate to the skill directory (e.g., `skills/major-os/`)
2. Download the `.skill.zip` file
3. Go to [claude.ai](https://claude.ai) → Settings → Skills → Add skill
4. Upload the `.skill.zip` file
5. The skill is now active in your Claude account

---

## 3. Finding the Right Skill

**Option A:** Use trigger phrases from `docs/MASTER_INDEX.md`

**Option B:** Ask Claude with `x-ray-self-knowledge` installed:
> "Which X-Ray skill should I use for [task]?"

**Option C:** Use `cmd-03-maro` for research tasks, `cmd-01-pps` for packaging tasks.

---

## 4. Using the Batch Skill Builder

```bash
python tools/batch-skill-builder/skill_builder_batch.py \
  --input ./skills/[category] \
  --output ./reports/batch/[run-name] \
  --overwrite
```

---

## 5. Maintenance

### Adding a new skill

1. Create directory: `skills/[category]/[skill-name]/`
2. Add required files: `SKILL.md`, `README.md`, `manifest.json`
3. Update `docs/MASTER_INDEX.md`
4. Update `skills/README.md` skill count
5. Update `README.md` badges
6. Commit and push

### Archiving old versions

```bash
mv skills/[category]/[old-skill] _archive/duplicates/
git add . && git commit -m "Archive: [skill-name] moved to _archive"
```

---

## 6. Quality Standards

See `docs/SKILL_LIBRARY_STANDARD.md` for the complete quality checklist.

---

## 7. Governance

See `docs/AI_GOVERNANCE_DISCLAIMER.md` for legal and safety information.

---

**Maintained by:** Leonardo Batista · aigovbrasil  
**License:** MIT
