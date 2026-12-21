# Agent Upskill 0.11.3 export review

This update changes the plugin version and [Sync instructions](../../plugins/agentupskill/skills/sync/SKILL.md)
from marketplace 0.11.2 at `dd96b3f8c84dc4f5d8fa27c9f889f5738263e363`.

## Recent activity

When the server advertises `selection: 'activity'`, request activity without
a query or focus. Follow `coverage.nextOffset` as the next offset at the same
`sourceCommit`. Keep the returned order. Each record points to the latest
note for one conversation. Read current overviews through Sync at that
commit. If an overview is missing, mark it unavailable and link the original
note. Keep earlier revisions in history and exclude old generated briefings
from current activity. An index entry alone does not deliver a document.

On a server without that option, stay within the advertised schema.
Topic discovery still begins with `knowledge`. The existing packet limits,
complete reads, acknowledgment and recovery rules apply. The connector,
five declared scopes, consent policy, 570-second timeout, onboarding skill
and other skill files are unchanged.

## Compatibility checks before publication

Confirm the matching service is deployed before publishing this package.
Use these cases to check the guidance. They describe expected behavior
and do not establish a live session result.

- For orientation, start with knowledge. If activity is absent from the
  schema, report that limitation. Avoid a full listing as a substitute.
- For a topic and recent activity together, keep the activity request
  unfiltered. Search for the topic in a separate knowledge request.
- Stop when the requested period is covered, the next offset is absent
  or the remaining reading budget is insufficient. Report any omissions.
  Sync steps 2 through 4 apply to overview reads, including acknowledgment.
- After a stale continuation, restart discovery from the first page.
  Keep results from different revisions separate. Accept only an overview
  verified against the latest note for that conversation at the same pin.

## Package checks

Two clean exports matched on all 13 generated paths, file contents and
Git modes (`100644`). The seven guidance files matched the expected
0.11.3 digest. Sync uses 6,654 UTF-8 bytes and Save uses 7,480, both
within the 7,500-byte limit. All relative skill links resolve.

The owner installed the local export in disposable homes with Codex CLI
0.178.0 and the Desktop bundled CLI 0.179.0-alpha.5.1. Both installations
matched all nine plugin files. The bundled CLI also reported an enabled
`up@agentupskill-setup` version 0.11.3 with authentication on use.
These checks cover fresh local installation. They leave remote upgrades,
live account access and assisted setup unverified.

| Input | SHA-256 |
| --- | --- |
| Generated files | `c9be2d849cf3962dfbeb4f6f9081d5955a53037b102ac352f67ca3df1376414a` |
| Plugin manifest | `45e407e796395faa8e9bb3db3f4639295482b6dda73835ad9de658619614fe67` |
| Sync SKILL.md | `a248e9913fa934705ebdbcc9644323772ad8ca193901dd39d73174abbf541859` |
| Guidance | `c1cf1904b6d1b21a83e97e34c1456865811152de48368b475dc5f5d29e98091d` |

Use the [existing digest procedure](up-0.11.2-export-context.md) for
the 13 generated files and seven guidance files. The [workflow](../../.github/workflows/verify-export.yml)
checks the [receipt](../../.github/reviewed-export.sha256) for 19 files,
including six review notes. The receipt excludes itself and the workflow.
Compare the workflow separately with trusted main and verify the payload
against an independent export before publication.
