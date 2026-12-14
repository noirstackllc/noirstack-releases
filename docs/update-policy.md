# Update policy

## Current state

- Microsoft WebView2 Evergreen updates the browser engine independently.
- The Noir application shell does not yet have an automatic updater.
- The Windows menu includes a manual **Check for updates** entry that opens the
  project release page.
- Public Windows binaries must be signed before distribution; see
  [SIGNING.md](SIGNING.md).
- There is no iPhone/TestFlight update channel yet.

## Supported versions

Only the latest published developer-preview build is intended for testing. Old
builds are not security-supported. There is no production support commitment.

## User guidance

Use the manual update check, verify that downloads come from the official
release page, and confirm the installer's publisher signature before running it.
Do not install an update from an unofficial mirror.

## Required production work

A production browser needs a trusted update channel:

- an HTTPS-hosted update manifest with version, artifact URL, SHA-256, release
  notes, and rollback information;
- a signature over the manifest and verification against a pinned public key;
- Authenticode verification of the downloaded installer before execution;
- staged rollout, revocation/rollback, and a documented security-fix target;
- a user-visible update prompt and an audit trail.

Until that exists, do not describe Noir as a security-maintained production
browser.
