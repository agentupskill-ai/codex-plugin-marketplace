# Agent Upskill 0.10.0 export review

This candidate syncs the public Marketplace package with the reviewed generator
for Agent Upskill 0.10.0. The generator's 13 files match the candidate byte for
byte. The package retains its Marketplace identity and uses Sync for onboarding.

The Skills bridge and Sync use listed skill resources. Save and Sync allow five
preparation attempts and use the server-provided retry interval. Sync requests
an explicit limit and recovers omitted documents. Save writes a user-only
temporary draft before requesting fresh session context and keeps it current
through receipt verification.

For a new connection the manifest and README request memory access, Skills
identity and Skills read. A combined 0.9.0 setup requested Skills write access
as well. During reauthorization the recovery guidance requires
confirming the latest complete approved scope set from the user or their approval
record. Server fixtures preserved existing grants and completed a legacy consent
flow with the narrower grant for the new connection.

Two clean exports on Node 24.22.3 yielded identical files. The host export digest
over sorted paths, Git modes and per-file SHA-256 values is
`63f1cea8614947ac492e6f58665d7c1b2f541a4b239827ad08183c9f49fd9442`.
Codex CLI 0.156.1 installed matching plugin files in a disposable local fixture.
A separate disposable Git Marketplace fixture upgraded 0.9.0 to matching 0.10.0
bytes. Authenticated upgrade and reauthorization are separate acceptance checks.

The paired server source declares memory index selection and a Sync limit, and
exposes both compilation and assessed compilation when the account and server
admit writes. Its regular context returns the two capabilities together, and the
admission check can withhold both. The plugin checks capabilities through the
discovered schemas and fresh session context.

The existing Export integrity workflow hashes the 13 committed export files
and this review document. It sorts raw paths and hashes each path, a NUL byte,
its Git mode, a NUL byte, its content SHA-256 in hex and a newline. The receipt
and workflow file are excluded from the input.

Publication waits for the paired server deployment, then production resource
reads that verify all five long Skills files end to end or deployment of their
remediation. The final Marketplace head requires separate release approval.
