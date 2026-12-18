# The conversation overview

Complete the overview before dispatch. Save writes only the note and one generated overview, their history copies and a marker. No other conversation or library read is required. If preparation fails, keep the draft. If blocked before sending, report that no new note was published by this attempt. Keep any uncertain earlier send pending under its original ID until save_status and proof resolve it.

Check save_prepare.limits and the discovered Save schema together. If they conflict, retain the draft and refresh discovery. Use one to 64 nonempty generated sections, at most 240 words across their bodies. Respect bodyBytes in UTF-8 for the note and each section and documentBytes for rendered files. Use single-line titles without control characters, at most 1024 characters for a note or document and 256 per section. Omit NUL throughout. If necessary evidence is missing or limits prevent a complete note and overview, stop before dispatch. Keep the cumulative note and proposed changes, name the precise limit or gap and ask how to narrow the work. Never split a Save to bypass a limit.

Use one compilation with schemaVersion 1, role note-overview, key equal to conversationId, compilerVersion own-save-v1, sources containing just {prospective:true} and coverage {omitted:0}. Send no authority, itemRefs, insights or assessment. The server resolves the source and computes sourceFingerprint. Give revisionOrigin only when supported, agent-proposed by default or operator-directed for explicit direction.

If overview is null, create it. Each section needs ownership generated and refresh explicit-save. Otherwise update the prepared overviewId with its contentHash as expectedHash. Include every sectionId exactly once as id with its complete new body. Never invent IDs or infer identity from a title. Use save_prepare.sessionHash as expectedSessionHash in either case, even for a first overview on an existing note.

Generate each new operationId as a lowercase UUID v4 before storing it. Preserve it exactly once sent. A status error alone cannot establish that an ID belongs to another Save. Keep the original selectors until you can check the outcome. For unknown with published: true, verify the returned commit with save_read under the same IDs. Report legacy evidence separately, without claiming a new overview or retrying a published operation. Before any send, store the complete request in the user-only draft file, including conversationId, operationId, title, full body, expectedSessionHash, overview, and revisionOrigin if supplied. Keep it through saved proof. Never overwrite a recoverable draft when resuming. For changed or lost drafts, rebuild from this chat and the prepared note. Never retry a final ID, including failures for contention or overview_changed. Reconcile the current note and preserve the full cumulative body on a new Save. If proof is missing or access is blocked, keep the operation pending.

In the note, distinguish operator acceptance from agent findings and proposals. Label failed attempts and why they failed. When complete, give completion evidence and distinguish optional follow-ups. Keep later context at H2 without duplicating the pickup headings. Link immutable or version-qualified reports and retain their essential conclusions and basis if local or inaccessible. Suggest only verified skills as advice. Never rewrite history or add a final or partial switch.

Keep versions separate. For example, in the user-only temporary directory for this operation, keep request-1.json and request-2.json with their send states and the same operation ID. Remove verified copies after proof. If failure is final and publication impossible, keep unsaved work until reconciled or explicitly discarded by the user. Rejection alone does not establish this.

These short examples show the wire shape. Replace every example ID, hash and text. Use the full pickup format in the core.

~~~json
{"conversationId":"example","operationId":"11111111-1111-4111-8111-111111111111","expectedSessionHash":null,"title":"Review","body":"Review is pending.","overview":{"action":"create","title":"Review progress","sections":[{"title":"Recap","body":"Review is pending.","ownership":"generated","refresh":"explicit-save"}],"compilation":{"schemaVersion":1,"role":"note-overview","key":"example","compilerVersion":"own-save-v1","sources":[{"prospective":true}],"coverage":{"omitted":0}}}}
~~~

~~~json
{"conversationId":"example","operationId":"22222222-2222-4222-8222-222222222222","expectedSessionHash":"aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa","title":"Review","body":"Review finished. Await approval.","overview":{"action":"update","overviewId":"33333333-3333-4333-8333-333333333333","expectedHash":"bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb","sections":[{"id":"44444444-4444-4444-8444-444444444444","body":"Await approval after review."}],"compilation":{"schemaVersion":1,"role":"note-overview","key":"example","compilerVersion":"own-save-v1","sources":[{"prospective":true}],"coverage":{"omitted":0}}}}
~~~

Before dispatch, check every claim against this artifact's declared sources.
For each corrected or superseded decision, retain the original choice, its stated
reason and original source citation, then the replacement, its stated reason and
superseding source citation. Mark which choice is current, who accepted it and the
supported chronology. Preserve both reasons and both sources; the replacement's
citation does not replace evidence for the original decision. When correcting a
measurement, retain the former value explicitly as withdrawn with its original
citation and cite the correction for the current value. Do not leave both current.

Preserve unchanged relevant facts, constraints, rationale and source references
when reconciling the note. Keep source
notes and immutable revisions byte-for-byte intact. Preserve exact source paths,
revision IDs and hashes. Never invent source coordinates.

A factual dispute may remain in a complete update. Keep unresolved factual reports in prose,
attributed to their sources. Never reuse withdrawn, withheld, unreadable or
out-of-scope evidence. Retain the draft if a missing source prevents a faithful Save.

The note overview is derived ONLY from the complete cumulative note being saved:
if that note contains only Save-workflow direction, summarize only that direction.
Do not turn it into a recap of the other selected sessions. Older facts belong in
its overview only if the cumulative note itself retains them. Preserve explicit
failure behavior. If you cannot finish the overview, report the Save incomplete
and keep the whole draft without dispatching.
An unapproved schedule does not establish that none is running; leave execution
unknown unless a source proves it. A replacement's stated benefit does not prove
the former choice lacked that feature. Label such connections as inference or
omit them; never invent a deficiency, operational status or causal rationale.

Publish through the actual discovered typed Save tool arguments. Validate required
fields, declared effects, citations and bounds before dispatch. Do not substitute
a prose status or an invented response wrapper for that production interface;
a caller's separate response-format contract does not change the Save schema.

Give each event its own evidence and subject. Use cited source notes to explain
a change to a reported fact. Use the operation result or receipt to explain what
happened to a proposed edit and whether it published. When both appear, describe
them in separate sentences. Link their timing or cause only if evidence explicitly
connects the two. A stale base means the proposed edit used a different version
from the current source. Report that mismatch. An intended destination revision
requires its own evidence. If the operation outcome is unavailable, say so.

When reporting a measurement, check whether its execution date is established.
Give the actual date when a source identifies it. If it is absent, explicitly
say the test date is unknown, including when a reporting rule requires a date.
A note date, document timestamp, correction date or Save time establishes only
the event it describes. A page modification dates the page revision itself. Apply these checks to the saved page and the reader's
answer before returning either.

If using Sync for requested evidence, pin the selection and acknowledge only those source paths actually read.
For sync_ack and sync_replay, use the projectId and deliveryId from that same
Sync response with the conversationId of the conversation that ran that Sync.
corpusProjectId and session_context.projectId identify the corpus; never use
them, a repository name or a project name for acknowledgment or replay.
Reading an overview never acknowledges its full source note.

## Check publication

Keep the EXACT title/body/overview request and its selectors. For an uncertain result, follow the Save core's original-ID recovery. Compare savedText with the rendered note including the submitted title and cumulative body, using the exact rendering rule. If the body contains the literal ## Proposals anywhere (even inside an example), expect it unchanged, otherwise expect it trimmed at both ends. Hash exact UTF-8 bytes including the header and final newline. Match contentHash, commit, revisionPath and sourceURL. Check the single savedArtifacts text and its hash against the overview effect and immutable revision. Match the document and section IDs on update, or assigned IDs and requested titles on create. Verify section bodies, ownership, refresh and compilation. The resolved source must name this conversationId, revisionId equal to the operationId and contentHash equal to the saved note hash. Recompute sourceFingerprint as SHA-256 of compact UTF-8 JSON of that sources array, sorting object keys lexically. A newer head cannot substitute for original proof. Report only the version actually verified.

Example with title Review and body "  Finished.  " (no proposal heading). In the returned savedText, expect the service header, a blank line, "# Review", a blank line, the trust notice, a blank line, then "Finished." and a final newline. Check the actual header against the receipt and hash the entire returned rendering, including its generated metadata. Do not predict the timestamp.
