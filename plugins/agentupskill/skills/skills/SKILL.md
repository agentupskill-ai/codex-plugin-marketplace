---
name: skills
description: Use when the user's task may match one of their selected Agent Upskill skills, or they ask to use one. Lists and loads their skills.
---

Use only the bundled agentupskill-bundled-connect at https://app.agentupskill.ai/mcp. Discover its registered name. Stop on unknown provenance or a shadowing host/project entry, even disabled. Stop if the registered name differs.

When the user's task may match one of their selected Agent Upskill skills, or they ask to use one, start one initial listing sequence per conversation. First call `list_mcp_resources` with server `agentupskill-bundled-connect` and no cursor. In each listing step, the list call is the only tool call and its result is the only output. If a page has `nextCursor`, call `list_mcp_resources` again with the same server and that value as the `cursor` argument. Use a separate step for every page. Continue until a page has no `nextCursor`.

After all pages have arrived, match the task against the listed skill descriptions, then call `read_mcp_resource` with that server on the listed `skill://agentupskill/<id>/SKILL.md`. Read the complete file from start to end before you act, and follow every instruction in it, including any at the end. Then open only the references it links, by their listed `skill://` URIs. Do not guess paths.

If a read is refused, list resources again. If a list call fails at any page, also list resources again. Use at most one recovery listing per conversation across both cases. Discard all earlier pages and start that recovery from the first page without a cursor. If any list call fails or a read is refused after the recovery starts, stop and report the failure.
Explain the outcome in plain language.
