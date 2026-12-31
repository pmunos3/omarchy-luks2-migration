# Handling rules

A clone duplicates credentials, tokens, machine identity, filesystem identifiers and LUKS keyslots. Keep the original offline. Protect the unencrypted ESP against tampering. Keep header backups encrypted and separate: an older header can reinstate previously usable passphrases. Use a local terminal for secrets and a restricted, authenticated, temporary channel for remote work. Verify replacement host fingerprints out of band. Keep rescue access distinct from the installed OS.

Only the release tree and explicitly packaged documentation are intended for sharing. Historical Git revisions can contain operational material. Never publish the full repository history, use an unreviewed historical script or upload raw diagnostic output. Report a safety issue privately with the guide section and redacted evidence, never with credentials or disk images.
