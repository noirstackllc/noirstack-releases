# Noir Browser 1.0.2 — Windows developer preview

Release date: 2026-12-13

## Included

- Windows 10/11 x64 WPF/WebView2 browser.
- Per-user installer and portable package.
- Tabs, windows, favorites, searchable history, settings, and normal-session
  restore.
- InPrivate windows excluded from Noir favorites, history, and saved sessions.
- Downloads and a separate Tor Browser handoff.
- No analytics, advertising SDK, account system, or cloud sync.

## Security and integrity

- Both first-party EXEs are obfuscated, Authenticode-signed, timestamped, and
  verified.
- Publisher: Noir Stack LLC.
- No source or debug files in the package.
- See `VERIFICATION.md` for hashes and verification commands.

## Known limitations

- Developer preview; not production-qualified.
- No independent browser security review yet.
- No clean Windows VM qualification yet.
- No automatic application update; check this page for newer signed builds.
- Tor Browser is separate; Noir does not route ordinary tabs through Tor.
- Windows local history/favorites/settings/session files are plaintext JSON.
- iPhone source is a separate project and is not part of this Windows release.

## Support

`info@noirstack.com`  
Security: `security@noirstack.com`  
Privacy: `privacy@noirstack.com`
