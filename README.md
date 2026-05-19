> 📦 **Easy install:** this skill is part of the Galaxy Maps stack. Use the one-step installer instead of cloning by hand → [`Galaxy-Maps/gm-agent-galaxy-map-creator-skill-install`](https://github.com/Galaxy-Maps/gm-agent-galaxy-map-creator-skill-install)
>
# Orchestrator (Agent Teams)

Team-lead variant that delegates to Claude Code Agent Teams across phases 2–6.

Part of the [Galaxy Maps](https://github.com/Galaxy-Maps) modular skill stack — each role in the Galaxy Map creation pipeline lives in its own repo so it can be iterated on independently.

## Install

Clone into your Claude Code skills directory:

```bash
git clone https://github.com/Galaxy-Maps/gm-agent-01a-orchestrator-with-agent-teams.git ~/.claude/skills/gm-agent-01a-orchestrator-with-agent-teams
```

## Companion skills

This skill is an orchestrator and depends on the following companion skills being installed alongside it:

- [`gm-agent-02-intent`](https://github.com/Galaxy-Maps/gm-agent-02-intent)
- [`gm-agent-03a-curriculum-with-agent-teams`](https://github.com/Galaxy-Maps/gm-agent-03a-curriculum-with-agent-teams)
- [`gm-agent-04a-curriculum-critiquer-with-agent-teams`](https://github.com/Galaxy-Maps/gm-agent-04a-curriculum-critiquer-with-agent-teams)
- [`gm-agent-05a-branching-with-agent-teams`](https://github.com/Galaxy-Maps/gm-agent-05a-branching-with-agent-teams)
- [`gm-agent-06a-mission-builder-with-agent-teams`](https://github.com/Galaxy-Maps/gm-agent-06a-mission-builder-with-agent-teams)
- [`gm-agent-07a-mission-critiquer-with-agent-teams`](https://github.com/Galaxy-Maps/gm-agent-07a-mission-critiquer-with-agent-teams)

## Provenance

Forked and modularized from [`tairea/galaxy-maps-ai-skill-with-agent-teams`](https://github.com/tairea/galaxy-maps-ai-skill-with-agent-teams). See `SKILL.md` for the full skill definition.
