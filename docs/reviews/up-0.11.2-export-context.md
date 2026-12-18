# Agent Upskill 0.11.2 export review

This candidate updates 0.11.1 on marketplace main at
`dd2ae085481330fa5b744e5f10c0c98490656858`. Publication requires separate
approval after the matching service deployment.

## Connector change

Version 0.11.1 left the timeout unset. Version 0.11.2 sets
`tool_timeout_sec` to the number 570 on `agentupskill-bundled-connect`.
The value budgets nine minutes for one long-running request and 30 seconds
for client and transport overhead.

The plugin keeps one bundled connector so users can retain their existing
setup. Its server-wide default can affect other tools and resource reads.
It does not change individual service limits. Shorter caller or transport
limits can end a request earlier. Stalled calls can take longer to return.
Keep following each tool’s existing retry and recovery instructions.
No user configuration change is required.

The single HTTP endpoint remains `https://app.agentupskill.ai/mcp`.
The five scopes, setup consent, Sync onboarding and all skill files are
unchanged. Preserve prior access choices. Review the access request
before granting consent. Restart Codex after upgrading.

## Owner verification

The release owner compared all 13 generated files by path, bytes and Git
mode with a clean export from the reviewed source. All modes are `100644`.
Only the plugin manifest version and the connector changed. An isolated
offline install using the Desktop runtime `0.178.0-alpha.5` matched all
nine plugin files. The runtime reported one enabled bundled server at
the expected URL with the numeric timeout. This check does not establish
the effective wait on a live connection or confirm an in-place upgrade.
It makes no compatibility claim for other CLI or Desktop versions.

After publication and service alignment, the release owner will check
the upgrade from 0.11.1 after restart. Verify the official main source,
enabled version, installed bytes, single unshadowed HTTP connector, URL,
numeric timeout, exact five declared scopes and available tools. Stop on
a mismatch. Preserve earlier consent decisions. A matching scope list in
a file does not prove what access a user granted.

The publication check covers the configured default. Measuring the
effective wait on a live connection requires separate authorization.
A configuration readback cannot establish how long a request will last.

| Input | SHA-256 |
| --- | --- |
| 13 generated files | `520c952238bd2c947eaf81f5b1a6611da9c1e2628cfc3679d1ad888b8915b74a` |
| Plugin manifest | `53f83cc62dc49f7081db90bbd37c869f0b36bebf861a4827c3d822b19d6e1c00` |
| Connector | `18fb9f608cb01c3e67d44df2dd7f97ae01a2de0b05f513619c50618936656303` |
| Guidance | `13f7538b4bb2c904294def025d91f75e7a8a11dd66815a7493f5e24bcc886689` |
| Save SKILL.md | `50240a620348ed8f929f0c4c38281a62773307cba39ba086111c427f076799f0` |
| Skills SKILL.md | `87522817c1b52020e95bb2fc5f544d9b42bd0e1cc511d1fd88719aa9dbb31716` |
| Sync SKILL.md | `4979b1ec68b1792f9ceb743f119e57077ee9a418ea9e63b23a59bd9eff1523ad` |

To reproduce the generated digest, use the [workflow algorithm](../../.github/workflows/verify-export.yml)
on the 13 files outside `.github/` and `docs/reviews/`. Hash the records
in raw path order, each with path, NUL, Git mode, NUL, lowercase SHA-256
of the file content and LF. For the guidance digest, sort the seven paths
containing `/skills/` using JavaScript `localeCompare` (Node 26.13.1,
en-US, ICU 79.1). Map each path to its exact UTF-8 text in order and hash
the UTF-8 bytes of `JSON.stringify` on the resulting object.

The [receipt](../../.github/reviewed-export.sha256) covers 18 files,
including the five review documents. It excludes itself and the workflow.
Compare the workflow separately with trusted main and verify the generated
files independently before publication.
