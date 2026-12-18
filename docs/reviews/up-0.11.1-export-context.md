# Agent Upskill 0.11.1 export review

This release updates 0.11.0 on marketplace base
`90188f5cc3968984b75b6c1ce2a3e8495d209892`. Publication waits for the
matching service deployment and separate approval.

## Recovery changes

Save checks the required tools and overview schema before preparation.
For an abandoned Save or a reported open operation, check its status before
deciding whether to resend. Keep the original operation ID. The single
resend limit below applies to pending Saves.

On a pending Save, keep the draft and operation ID. Resolve any refusal or
lost access first. Wait at least `retryAfterSeconds` and check `save_status`.
If the Save is still pending, record the resend with the draft before
sending it once under the same ID. If the resend returns pending, stop,
keep the draft and ID and tell the user how to get help. If you cannot
tell whether the resend ran, check status and pause for help instead of
sending again. A saved result requires proof. A failed operation is final
for that ID. Do not resend a marker mismatch or retry a source limit.

When a reply is lost, recover proof for the original ID before comparing
with the current note. Use `save_read` for missing exact content once saved.
The guidance also covers changed evidence, recurring overview conflicts,
rejection recovery, draft retention, proposal examples and withdrawal text.
A rendering example shows which bytes to include when checking the note hash.

For source preparation, pause after five consecutive waits with unchanged
or missing counts. Only growth resets the count. Report a decrease and keep
the same selector.

Sync acknowledges each complete packet with that packet’s project and
delivery IDs. If a delivery is stale, refresh discovery and get a new packet.
Keep the conversation ID and use the fresh packet’s project and delivery IDs
when acknowledging it. Sync omits Save-only payload repair. The connector,
scopes, marketplace identity, onboarding skill and Skills workflow are unchanged.

## Verification

The release owner compared all 13 generated paths, file bytes and modes with
an independent export from reviewed source in a clean detached checkout.
All Git modes are `100644`. Five generated files changed, comprising the
plugin manifest, Save workflow, both Save references and Sync history
reference. The other eight are byte-identical to the base.

| Input | SHA-256 |
| --- | --- |
| 13 generated files | `814c3ad1806dada1f1f48d8d6acd327db1306510cd86587516f2efe1549fe992` |
| Guidance | `13f7538b4bb2c904294def025d91f75e7a8a11dd66815a7493f5e24bcc886689` |
| Save SKILL.md | `50240a620348ed8f929f0c4c38281a62773307cba39ba086111c427f076799f0` |
| Skills SKILL.md | `87522817c1b52020e95bb2fc5f544d9b42bd0e1cc511d1fd88719aa9dbb31716` |
| Sync SKILL.md | `4979b1ec68b1792f9ceb743f119e57077ee9a418ea9e63b23a59bd9eff1523ad` |

For the guidance digest, sort paths containing `/skills/` with JavaScript
`localeCompare` (Node 26.13.1, en-US, ICU 79.1). Map each path to its exact
text in that order and hash the UTF-8 output of `JSON.stringify` on the
object. For the generated file digest, use the
[workflow](../../.github/workflows/verify-export.yml) algorithm on those
13 files. In raw path order hash the concatenation of each path, NUL,
Git mode, NUL, lowercase content SHA-256 and LF.

The [receipt](../../.github/reviewed-export.sha256) covers those 13 files
and four review documents. It excludes itself and the workflow. Compare
the workflow separately with the trusted base and verify generator output
independently. A passing integrity check alone cannot establish how a client
handles an upgrade or follows the instructions.
