# OM-SkillHub

One GitHub Copilot marketplace for three roles.

| Role | Plugin | Status |
| --- | --- | --- |
| Product Owner | [po](./plugins/po) | Available: agent, skill, templates, and workflow references |
| System Architect | [architect](./plugins/architect) | Available: agent, skill, Ingka-format full and Quick-mode templates, and workflow references |
| Developer | [dev](./plugins/dev) | Coming soon: manifest only |

## Install Product Owner

```sh
copilot plugin marketplace add abhayIngka/OM-SkillHub
copilot plugin marketplace browse om-skillhub
copilot plugin install po@om-skillhub
copilot plugin list
```

Try in Copilot: `Use product-owner to draft a PRD for a reading list.`

## Install System Architect

If you haven't added the marketplace yet, run `copilot plugin marketplace add abhayIngka/OM-SkillHub`.

```sh
copilot plugin install architect@om-skillhub
copilot plugin list
```

Select the [System Architect agent](./plugins/architect/com.github.copilot/agents/system-architect.agent.md)
or use the [system-architect skill](./plugins/architect/skills/system-architect/SKILL.md) directly.
Try in Copilot: `Use system-architect to review this PRD and identify the decisions blocking the design.`

## Publish Developer

The Developer plugin is already listed in [marketplace.json](./.github/plugin/marketplace.json).
Add its first skill at `plugins/dev/skills/developer/SKILL.md`.

For each release, keep the plugin name and source path unchanged. Update the
description and version in both the plugin's `plugin.json` and its marketplace
entry, then update the status above.
