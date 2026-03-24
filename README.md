# Agent Learning Skills

## Metadron Capital Agent Skill Development

This repository tracks agent skill development as Metadron Capital agents learn through continuous execution.

### Source Integration
- **Claude Cookbooks**: axel-009/claude-cookbooks (skills, patterns, SDK)
- **Metadron Capital**: axel-009/metadron-capital (34+ live agents)

### Directory Structure
```
agent-learning-skills/
├── cookbook_skills/          # Skills from Claude Cookbooks
│   ├── skill_utils.py
│   └── file_utils.py
├── metadron_agent_skills/   # Metadron-specific agent skills
│   └── skill_registry.json
├── .github/workflows/       # Automated sync
│   └── sync_skills.yml
└── SESSION_CHECK.md
```

### Integration
Skills are synced weekly from Claude Cookbooks and enhanced by Metadron Capital agent learning.

Last updated: 2026-03-24