---
name: skills
description: Use when the user's task may match one of their selected Agent Upskill skills, or they ask to use one. Lists and loads their skills.
---

Use only the bundled agentupskill-bundled-connect at https://app.agentupskill.ai/mcp. Discover its registered name. Stop on unknown provenance or a shadowing host/project entry, even disabled. Stop if the registered name differs.

When the user's task may match one of their selected Agent Upskill skills, or they ask to use one, call `list_mcp_resources` with server `agentupskill-bundled-connect` once in this conversation. Match the task against the listed skill descriptions, then call `read_mcp_resource` with that server on the listed `skill://agentupskill/<id>/SKILL.md`. Read the complete file from start to end before you act, and follow every instruction in it, including any at the end. Then open only the references it links, by their listed `skill://` URIs. Do not guess paths. If a read is refused, list resources again.
Explain the outcome in plain language.
