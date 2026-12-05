# Agent Upskill 0.10.0 export review

This candidate syncs the public Marketplace package with the reviewed generator
for Agent Upskill 0.10.0. The generator's 13 files match the candidate byte for
byte. The package retains its Marketplace identity and uses Sync for onboarding.

The Skills bridge and Sync use listed skill resources. Save and Sync allow five
preparation attempts and use the server-provided retry interval. Sync requests
an explicit limit and recovers omitted documents. Save keeps a local draft
through verification and documents immutable revision paths. The new connection
manifest and README request memory access, Skills identity and Skills read.

Two clean exports on Node 24.22.3 yielded identical files. The host export
digest is `63f1cea8614947ac492e6f58665d7c1b2f541a4b239827ad08183c9f49fd9442`, computed over sorted paths, Git modes and
per-file SHA-256 values. Codex CLI 0.156.1 installed the package from a local
Marketplace fixture in a disposable home, and the installed plugin files
matched the export. This check covers a fresh local install.

The existing Export integrity workflow hashes the committed export and this
review document. Publication requires separate approval after production
validation of all five long Skills files or deployment of their remediation.
