# Save recovery and proposals

Follow only the branch for the failed step. Keep the draft, exact inputs, error and selectors.
Re-authenticate only for expired sign-in or insufficient required access. For missing tools, rediscover the bundled connector or reload this chat.
A missing tool alone cannot establish a missing grant. Do not reinstall, reset access or re-login merely to expose tools.
Confirm the latest complete approved scope set from the user or their approval record,
including any reductions. A prior combined setup used memory:identity,memory:read,memory:write,skills:identity,skills:read. Do not infer
consent from discovery, credentials or an older grant. Never inspect token stores.
Use only explicit scopes. Never restore withdrawn scopes or use unscoped login. Show the proposed scope union before login. For confirmed first-time Memory-only
access, use exactly the required Memory scopes. Stop on broader browser consent.
- not_initialized: memory setup is not finished. Ask the user to finish setup on
  their Agent Upskill setup page or sign in to Codex again, then retry once. If it
  persists, do not retry repeatedly, reinstall or reset anything. Tell the user:
  "Message the person who invited you to Agent Upskill."
- source_preparing: keep the draft. Wait the full retryAfterSeconds from receipt.
  Repeat only the read or ACK that was preparing, with that call's own selectors.
  For source_preparing continue while pagesDone grows. After five consecutive waits with counts unchanged or missing, pause and retain the draft and original selector.
  Reset the wait count only on growth. On a decrease, keep the selector and report the lower count. Slow growth alone is no reason to restart.
  Work serially. The tools save and save_prepare never require preparation.
  Report a pause as unfinished and suggest resuming the same request later. On sync_ack source_unavailable wait retryAfterSeconds and repeat the same ACK. If still unavailable after five retries, pause, report unacknowledged and keep all three IDs.
- rate_limited: the call did not run. Wait retryAfterSeconds and repeat the same
  call once (same operationId for a save). If still rate_limited, stop and ask
  the user to try again in a few minutes.
- capacity with reason: "delivery_quota", from any call including a Sync made
  while saving: never escalate this one. Finish reading each pending packet and
  acknowledge it with the projectId and deliveryId from that packet's own Sync
  response, then fetch one selection at a time. If none can be acknowledged,
  wait for a pending packet to expire.
- capacity without reason: "delivery_quota", including from save itself: a limit
  the user cannot fix. Keep the draft and operationId; do not retry repeatedly.
  Tell the user: "Message the person who invited you to Agent Upskill."
Whenever a response gives action: contact_operator or says to contact the
operator, tell the user "Message the person who invited you to Agent Upskill." instead of naming an operator,
after following its other guidance: when it says to call save_status, do so with
the same selector. Keep any returned selector or operationId.

For a migration error keep the draft and seek help. Do not reset the account.

For stale_delivery on ACK or replay: The packet is stale. Keep your draft and stop queued work at the old commit. Refresh session_context and discovery, then pin a new Sync delivery at the new source commit. Account for every returned document. Reuse a complete, previously read body only after verifying its hash. Read changed, missing or clipped bodies in full. ACK with complete:true using the original conversationId and the projectId and deliveryId from this fresh packet. Reconcile changed sources before continuing.

For an explicit rejected result, correct the input under the same ID. With
invalid_request recheck the schema, every proposal and UUID, limits, overview
section IDs and hashes. Never drop a proposal or silently convert it to prose to bypass rejection.
If correction would change the operation ID or the request is rejected again,
stop and report the blocker with the draft intact. This rejection says nothing
about another send under that ID. Check save_status for that send. Otherwise,
when its outcome is uncertain, check save_status before resending.

After two rejections, explain the blocker and use the help line above.
Resume only after resolving it. Check save_status and save_prepare first. A rejected payload
never closes the ID. Keep the original ID for a corrected resend unless settlement or
foreign ownership requires comparison. Never start fresh while a send is uncertain.

Check save_status before recovery under any open ID. Honor the pending wait and count
the one resend across interruptions. Record the resend with your draft before sending it.
If you cannot tell whether it ran, check status and pause for help instead of sending again.
The save_status description summarizes comparison. After a lost reply, recover the
original proof before comparing with currentText, even if no work remains.
If a stuck Save belongs to another chat, leave it to that chat.
If overview_changed occurs again after fresh preparation, stop and report the conflict.
For own_note_changed, integrate new work into the full cumulative note.

If a new Sync delivery changes evidence, repeat save_prepare and reconcile before a new
checkpoint. Never replace an uncertain operation.

Keep the draft, original IDs and access. Honor any retry interval, then recover the original save_status first. For missing exact content, retain the same operationId and use save_read once saved. If still uncertain, keep this operation pending.
A note-only receipt does not prove the complete Save. Verify one overview and its exact sections at documents/<id>/revisions/<operation-id>.json.

## Writing a proposal

Before preparing proposals, inspect the actually discovered save tool's
input schema. It must advertise overview. Send only fields the schema
supports. Never send structured writes. Put proposed items and page edits in the cumulative note, within the user's direction. Save checks syntax only and does not apply proposals. Filing may later apply, decline, supersede or flag them. Report only observed outcomes. Filing never edits a note-overview. Correct this conversation's overview from the cumulative note using save_prepare and the typed overview update in the same Save. Never target another chat's overview. Edits to generated topic sections last only until the topic is next rewritten. Edits to authored sections require needs_operator. External sections remain unchanged.

Use at most one exact ## Proposals heading starting in column zero. The section ends at the next top-level line starting with two hashes and a space, or at the end of the note. Put the section heading and every proposal block at the top level, outside lists, block quotes, other fences, indented code and HTML blocks. A fence opened on a list-item line belongs to that item. Use one closed fence per entry with info string exactly proposal and one JSON object. Other prose is ignored. Escape line breaks inside JSON strings. No extra keys, nulls, arrays or repeated IDs. A duplicate section or malformed proposal is rejected. Keep examples inside a closed outer fence longer than every inner fence of that character. This illustration is inert.

~~~~markdown
## Proposals
~~~proposal
{"example":"This is not a live proposal."}
~~~
~~~~

Keep one live proposal per item or section in the note. Replace obsolete blocks and explain the correction in prose. Removing a block from this draft does not cancel a proposal in an earlier revision. A changed proposal has a distinct ID and both can still be considered. Competing edits can conflict. Submitting another create can produce a different item. For a correction to an applied create, use update with the verified itemId. If its outcome is pending, flag the risk and clarify the intended change before proposing a competing create.

A decline or needs_operator decision applies to its run. A proposal retained in another Save may be considered again. Keep the outcome in prose and carry a live block forward only while the proposal is intended.

Generate a unique lowercase UUID for each proposal. Keep its UUID while unchanged across Saves and retries. Generate a new UUID when content changes. Use lowercase UUIDs for all other IDs copied from verified records. All fields except target are strings. Text must be nonblank without NUL, at most 524288 UTF-8 bytes within the whole note's limit.

- For kind item include id, kind, action, category, text, authority. Choose one action from create, update, withdraw. Include itemId exactly for update, withdraw. Use the actual existing item ID, never a proposal ID. Choose one category from Decision, Observation, Learning, Preference / Constraint, Procedure, Open item, Reference, Assumption, Feedback, Goal. Choose authority from reported, checked. Use checked only for verified direct authority. Filing records it as reported. An item label grants no permission.
- For kind page-edit include id, kind, target, text. The target object contains exactly topicKey, sectionId or documentId, sectionId. Use an existing topicKey of 1–128 ASCII letters, digits, underscores or hyphens, or an existing documentId. Confirm the sectionId. Supply its complete replacement text. If the target or authority is uncertain, describe the idea as prose outside the section.

For withdraw, text replaces the item's text in the withdrawn revision. Supply the text that should remain on record.

These two examples show the format. Never submit their sample IDs or content. If quoting them in a note, enclose the entire example including the heading in a longer outer fence.

## Proposals

~~~proposal
{"id":"55555555-5555-4555-8555-555555555555","kind":"item","action":"create","category":"Observation","text":"The review finished.","authority":"reported"}
~~~

~~~proposal
{"id":"66666666-6666-4666-8666-666666666666","kind":"page-edit","target":{"topicKey":"review","sectionId":"77777777-7777-4777-8777-777777777777"},"text":"Review finished. Approval is pending."}
~~~
