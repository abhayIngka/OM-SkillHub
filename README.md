# OM-SkillHub

One GitHub Copilot marketplace for three roles.

| Role | Plugin | Status |
| --- | --- | --- |
| Product Owner | [po](./plugins/po) | Available: agent, skill, templates, and workflow references |
| Architect | [architect](./plugins/architect) | Coming soon: manifest only |
| Developer | [dev](./plugins/dev) | Coming soon: manifest only |

## Install Product Owner

```sh
copilot plugin marketplace add abhayIngka/OM-SkillHub
copilot plugin marketplace browse om-skillhub
copilot plugin install po@om-skillhub
copilot plugin list
```

Try in Copilot: `Use product-owner to draft a PRD for a reading list.`

## Publish Architect and Developer

Both plugins are already listed in [marketplace.json](./.github/plugin/marketplace.json).
Add the first skill for each role at:

- `plugins/architect/skills/architect/SKILL.md`
- `plugins/dev/skills/developer/SKILL.md`

For each release, keep the plugin name and source path unchanged. Update the
description and version in both the plugin's `plugin.json` and its marketplace
entry, then update the status above.
