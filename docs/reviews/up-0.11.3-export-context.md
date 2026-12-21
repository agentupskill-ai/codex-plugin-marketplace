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

## Compatibility review

Confirm the matching service is deployed before publication. This note is
outside the installed plugin. These examples explain how the Sync guidance
and the advertised service contract work together. They are a static
review, with no live prompt evaluation.

- The service describes `knowledge` for orientation and compiled topics.
  Sync explicitly selects it for topics. The former unconditional start
  instruction changed. The skill leaves the wording of a response to an
  older server without activity support open. An absent selector means
  the activity view is unavailable.
- A mixed request needs separate calls. Apply the topic search instructions
  to knowledge. The service rejects a query or focus on activity.
- A continuation offset belongs to one source commit. If that commit goes
  stale the service rejects the continuation. Refresh discovery as in Sync
  step 2 and use offsets only from the new result. Keep revisions separate.
- The service checks the overview against the conversation, note revision
  and content hash. A current overview has a path. An unavailable one
  leaves the original note link. A delivery omission for a listed path
  follows the ordinary packet and recovery rules.
- Sync steps 2 through 4 limit reads to relevant complete documents within
  budget and require acknowledgment. Stop at the end of the requested
  period or the last page. Report any remaining gaps. There is no fixed
  total activity count.

## Package checks

Two clean exports matched on all 13 generated paths, file contents and
Git modes (`100644`). The seven guidance files matched the expected
0.11.3 digest. Sync uses 6,654 UTF-8 bytes and Save uses 7,480, both
within the 7,500-byte limit. All relative skill links resolve.

The owner checked fresh installs and upgrades in disposable homes with
Codex CLI 0.178.0 and the Desktop bundled CLI 0.179.0-alpha.5.1. For each
upgrade a local Git fixture started at 0.11.2 and moved to this candidate's
generated content. After `codex plugin marketplace upgrade agentupskill-setup`,
a separate CLI process listed one enabled `up@agentupskill-setup` version
0.11.3 with authentication on use. All nine installed files matched the
export. Remote distribution, live access, existing grants and assisted
setup remain unverified.

| Input | SHA-256 |
| --- | --- |
| Generated files | `c9be2d849cf3962dfbeb4f6f9081d5955a53037b102ac352f67ca3df1376414a` |
| Plugin manifest | `45e407e796395faa8e9bb3db3f4639295482b6dda73835ad9de658619614fe67` |
| Sync SKILL.md | `a248e9913fa934705ebdbcc9644323772ad8ca193901dd39d73174abbf541859` |
| Guidance | `c1cf1904b6d1b21a83e97e34c1456865811152de48368b475dc5f5d29e98091d` |

Use the [existing digest procedure](up-0.11.2-export-context.md) for
the 13 generated files and seven guidance files. For the guidance hash,
use the full paths in this order to avoid locale differences.

1. Save references, compilation then structured writes
2. Save SKILL.md
3. Skills SKILL.md
4. Sync references, discovery then history
5. Sync SKILL.md

The [workflow](../../.github/workflows/verify-export.yml)
checks the [receipt](../../.github/reviewed-export.sha256) for 19 files,
including six review notes. The receipt excludes itself and the workflow.
Compare the workflow separately with trusted main and verify the payload
against an independent export before publication.
