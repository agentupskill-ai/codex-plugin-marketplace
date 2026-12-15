# Agent Upskill 0.11.0 export review

This export updates 0.10.1 at marketplace base
`c4886e9559c476a2aa9a4338bf15fb13f8812ff5`. Publication waits for the
matching service deployment and separate release approval.

## Changes

Save prepares the conversation and writes its cumulative note, one overview,
their history copies and a marker. Proposals stay in the note for separate
filing. Keep the draft and the open operation ID through recovery. Use
`save_status` to resolve uncertainty and compare the prepared note before
saving new work when a different version landed. Verify the exact note and
overview before reporting success.

Sync labels pinned content when the head moves. It acknowledges complete
deliveries and refreshes stale ones. For library preparation, progress resets
the wait count. Pause after five consecutive waits with unchanged or missing
counts. Keep the original selectors.

If `sync_ack` returns `source_unavailable`, wait `retryAfterSeconds` before
repeating the same acknowledgment. If it still fails that way after five
retries, pause, report the delivery as unacknowledged and retain its
conversation, project and delivery IDs.

The manifest, Save and its two references, Sync and its history reference
change. The other seven generated files retain their bytes, including the
Skills workflow, connector configuration and marketplace identity.

## Owner verification

The owner generated the package from the reviewed source in a clean,
detached checkout with Node 26.13.1. All 13 paths, bytes and modes matched
the reviewed inventory. Each Git mode is `100644`.

| Input | SHA-256 |
| --- | --- |
| 13 generated files | `e7f60bd949af3050355ab9e3a6d23288a09ebff3325a1187b519cd25c241b423` |
| Guidance | `28376a41b13bb949ba51cb418449250e48f5ff3dc9e1a5b89faf41b4f582a0db` |
| Save SKILL.md | `d2caa7efef2c472906676c41e0e1197a2388ea72b8d63590d1fed791a4225f1a` |
| Skills SKILL.md | `87522817c1b52020e95bb2fc5f544d9b42bd0e1cc511d1fd88719aa9dbb31716` |
| Sync SKILL.md | `4979b1ec68b1792f9ceb743f119e57077ee9a418ea9e63b23a59bd9eff1523ad` |

The guidance digest hashes the UTF-8 JSON object mapping generated paths
containing `/skills/` to their text, sorted by JavaScript `localeCompare` on
path and serialized with `JSON.stringify`. The owner verified the sort with
locale `en-US` and ICU 79.1. The 13-file digest uses the
[workflow](../../.github/workflows/verify-export.yml) algorithm on the
generated set alone. In raw path order, hash each path, NUL, Git mode, NUL,
lowercase content SHA-256 and LF as one stream.

The [receipt](../../.github/reviewed-export.sha256) adds all three review
documents to those 13 files. It excludes itself and the workflow. Verify the
workflow against the base and compare the committed payload with the
independent export separately. A matching receipt alone establishes neither
generator provenance nor a successful installation.
