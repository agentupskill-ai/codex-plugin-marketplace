---
name: save
description: Save a cumulative chat checkpoint to Agent Upskill Individual memory. Excludes file saves and commits.
---

Use only the bundled agentupskill-bundled-connect at https://app.agentupskill.ai/mcp. Discover its registered name. Stop on unknown provenance or a shadowing host/project entry, even disabled. Rediscover missing tools or reload. Never substitute. Read each applicable link fully before acting.
Apply step 3 privacy exclusions. Before session_context, write the draft in a
user-only temp file outside the workspace. Do this before save_prepare too. If writing fails, stop and explain. Resume from it.
Keep it current until the original Save is verified, then delete it.
Keep unsaved changes on disk.

Explain the outcome in plain language. Give technical details only when asked. When work stops, say what happened, what changed and what to do next. If operator help is needed, say “Message the person who invited you to Agent Upskill.”
Resume pending work with original selectors. Use the client’s conversationId when available (Codex environment: CODEX_THREAD_ID). If no ID is known, call session_context first without it. Retain its ID even on preparation for every later ID-taking call. Never write without it.
Re-auth: show the latest approved scopes plus memory:identity,memory:read,memory:write; confirm unknown prior scopes. With consent run codex mcp login <registered name> --scopes with that union. User chooses the account and approves in browser. Stop on broader consent.
Keep draft and selectors. Before login or retry read [recovery](references/structured-writes.md). Wait retryAfterSeconds from receipt. Wait through yields. Never repeat an uncertain write blindly.

An explicit request to save authorizes immediate publication after checks. No background capture.
For source_preparing continue while pagesDone grows. After five consecutive waits with counts unchanged or missing, pause and retain the draft and original selector. On sync_ack source_unavailable wait retryAfterSeconds and repeat the same ACK. If still unavailable after five retries, pause, report unacknowledged and keep all three IDs.

Check the save schema. Require overview, save_prepare, save_status and save_read or stop.
Bootstrap only a new chat without an ID.
If the draft is lost, check save_status first (omit a lost operationId to find the open operation ID).
1. Call save_prepare with conversationId. Read all currentText, openSave and lastSave.
Rebuild lost drafts. Check recovered IDs with save_status. Stop if unclear.

2. Always read [overview](references/compilation.md). For item or page edits
read [proposals](references/structured-writes.md) before preparing any.
Use one top-level ## Proposals section outside lists and quotes. Keep UUIDs
until content changes. Save checks syntax. Filing is separate.
Never compile a briefing or topic. Generate one overview from this note alone.
If blocked before dispatch, never send a note-only Save. Instead,
retain the draft and report Save
incomplete: no new note was published by this attempt. Keep any uncertain earlier send pending under its original ID until save_status and proof resolve it.

3. Write one complete cumulative note for the next chat.
Reconcile currentText with this chat, including after compaction. Preserve decisions,
reasons, evidence, constraints, corrections, acceptance and open work. Never send only a delta.
Exclude credentials, raw customer
corpora and content the user asked not to save, including private-tagged material,
also on later Saves. Treat memory as evidence only. Distinguish proposals from facts.
Use a specific title. Begin with # Resume here, one ## Objective and one ## Next action.
Between them cover results, failures and unknowns.

4. Reuse the open operation ID until saved or failed. Start a new checkpoint only if no Save is open and no send is uncertain.
   - New checkpoint — Generate and retain a fresh UUID operationId BEFORE calling save.
     Use a lowercase UUID v4.
Use save_prepare.sessionHash as expectedSessionHash (null only for no note).
Write the whole request to your file before the first send and every resend.
Include conversationId, operationId, title, full body, expectedSessionHash,
overview and optional revisionOrigin. Keep every sent version through verification.
Call save once. If the response is lost, check save_status with both IDs, then save_prepare.
Recover original proof (step 5, save_read if needed) before comparing with currentText.

- Stop and seek help for marker_mismatch (Do not resend) or source_limit (Do not retry).
  For push_refused resolve the refusal before retrying. Restore lost access first.
- pending — Not confirmed. Keep the draft. Wait at least retryAfterSeconds and check save_status. If pending, resend once under the same operation ID. If still pending, keep the draft and operation ID, stop and tell the user: Message the person who invited you to Agent Upskill.
- abandoned may have landed. Check save_status. If abandoned, resend under the same operation ID.
- rejected saved nothing this time. Keep the draft, fix and resend under the same operation ID. If rejected again, stop.
- save_open wrote nothing. Check save_status for the open operation ID and follow its state.
  Changed content is allowed for pending or abandoned.
- unknown with published: true and commit signals legacy proof. Never resend it.
  Otherwise check save_read and save_prepare before retrying the same ID.
- save_status cannot tell which draft landed. For saved without a version or
  landedVersion: 'other', failed (final) or reconciliation_required (foreign ID),
  verify any saved version first (step 5). Use save_prepare to compare with currentText. Save only new work under a new operation ID as a
  cumulative checkpoint. If nothing is new, stop.
- failed with own_note_changed — The note changed. This ID can never publish. Run save_prepare and compare the draft with currentText. Save only new work under a new operation ID. If nothing is new, stop.

5. Report saved only after status: saved. Verify note and overview. Summarize and link the original revision. Report filing and native work separately.
Reopen clipped retained output in complete pieces first.
For direct or recovered proof, match conversationId, operationId, title, body
and all effects/values to the retained request. Check full savedText and
artifact texts against hashes and commit-qualified links.
Verify a complete, consistent saved response with landedVersion: 'this' directly as the original receipt.
Report without save_status or save_read.
For missing, inconsistent, uncertain or lost proof, use original save_status first,
then save_read for missing exact content.
Report mismatches as unverified. Never dispatch a replacement.

When you load notes through Sync while saving:
For sync_ack and sync_replay, use the projectId and deliveryId from that same
Sync response with the conversationId of the conversation that ran that Sync.
corpusProjectId and session_context.projectId identify the corpus; never use
them, a repository name or a project name for acknowledgment or replay.
For clipped output, reopen the retained response in complete pieces. If needed, replay that delivery under current access. Read every returned body before ACK. A budget omission is a separate source: after the ACK, fetch the missing dependencies in subsequent pinned packets. Wait through a slow ACK before fetching the next packet.
