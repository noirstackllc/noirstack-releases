# Qualification

## Current evidence

On 2026-12-13, a clean source checkout on the review host produced an unsigned
Windows installer and passed **54 qualification checks** with:

```powershell
.\apps\windows\build.ps1 -RunTests
```

The run covered storage, history/favorites/session persistence, private-record
exclusion, installer extraction/upgrade/rollback/uninstall, path traversal,
Tor layout/handoff, real WebView2 navigation, independent tabs, back/forward,
live settings, InPrivate cookie isolation, and session restore. The source
validator also passed.

This is host-specific evidence, not a clean-VM or production qualification. The
generated installer was **NotSigned**.

An obfuscated release build using Obfuscar 3.0.2 was also smoke-tested: the
obfuscated installer extracted its payload and the obfuscated application opened
a browser window. Full-suite testing remains on the unobfuscated validation
build; add obfuscated-build installation/UI/Tor/session checks to the release
qualification.

## Windows matrix still required

- Windows 10 22H2 and Windows 11 current releases, x64.
- Clean VM with no developer tools and a non-administrator user.
- WebView2 absent, present, outdated, and update-disabled cases.
- Install, upgrade from the previous version, rollback, repair/reinstall, and
  uninstall while preserving browser data.
- SmartScreen/antivirus behavior with a signed build.
- HTTP/HTTPS navigation, redirects, blocked schemes, `about:blank`, downloads,
  permission prompts, popups, multiple windows, and crash recovery.
- Favorites, history search/retention/clearing, session restore, private windows,
  and recovery copies.
- Tor Browser missing, wrong layout, configured, and end-to-end handoff.
- DPI scaling, multiple monitors, keyboard navigation, screen reader, high
  contrast, and long-session stability.
- Offline, proxy, captive portal, and restricted-network behavior.

Record the OS build, WebView2 version, installer signature, checksums, tester,
date, and results for every release.

## iPhone matrix still required

- Supported Xcode and Apple SDK compile.
- Five XCTest methods executed.
- Simulator and physical-device navigation, favorites, history, retention,
  private-cookie isolation, session restore, JavaScript dialogs, sharing,
  rotation, keyboard, VoiceOver, Dynamic Type, media capture, file uploads, and
  background/foreground behavior.
- Signing, archive validation, TestFlight internal/external testing, and App
  Review.

## Security review

No independent browser security review has been completed. The draft scope is
in [THREAT-MODEL.md](THREAT-MODEL.md); a reviewer should cover URL/protocol
handling, permissions, downloads, persistence, installer/update boundaries,
WebView2/WebKit configuration, and local data protection.
