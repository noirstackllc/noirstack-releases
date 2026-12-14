# Noir threat model

Status: developer-preview draft. This is a design and review aid, not a
completed independent security audit.

## Components

- Windows WPF host using Microsoft WebView2 (Evergreen Runtime).
- Per-user installer/uninstaller, app manifest, URL protocol registration, and a
  single-instance named-pipe launch path.
- Local JSON store for favorites, history, settings, and normal-tab sessions.
- Separate Tor Browser handoff; Tor is not bundled and is not controlled by Noir.
- iPhone SwiftUI app using Apple WebKit, with local JSON storage and
  nonpersistent private-tab stores.

## Assets

- Browsing history, favorites, saved sessions, downloads, and settings.
- Credentials typed into websites; Noir disables password autosave and general
  autofill, but web content can still request input.
- Website cookies and storage managed by WebView2 or WebKit.
- The integrity of the installed application, installer, and update path.
- User trust in the privacy and Tor boundaries.

## Trust boundaries

1. Untrusted web content and remote sites.
2. WebView2/WebKit engine and operating-system browser runtime.
3. Windows host application and its local files.
4. Installer, uninstaller, and update artifacts.
5. Named-pipe launch path and local user session.
6. Separate Tor Browser process.
7. Apple App Store/TestFlight and Microsoft distribution channels.
8. Build and dependency supply chain.

## Threats and current posture

| Threat | Current posture | Residual risk |
|---|---|---|
| Malicious page exploits engine | WebView2/WebKit process isolation and vendor updates; no host objects or native bridges exposed | Engine vulnerabilities remain; app has not had an independent browser audit |
| Script or privileged URL escapes into the browser | HTTP/HTTPS-only navigation; `file:`, `javascript:`, and other schemes are rejected; `about:blank` is the narrow exception | Web-content behavior still needs adversarial testing |
| Onion address leaks over the normal connection | Onion hosts are intercepted before navigation; Windows hands them to a separately installed Tor Browser; iOS rejects them | Tor Browser itself is outside Noir's control; no anonymity claim |
| Private browsing leaks into persistent records | Private windows/tabs excluded from favorites, history, and saved sessions; tests cover cookies and records | OS-level artifacts, network observers, and extensions are out of scope |
| Website permission abuse | Windows now prompts explicitly and denies by default; iPhone uses WebKit prompts | Permission UX and persistence need device testing |
| Malicious download | User-initiated downloads; no automatic execution; downloads page shows progress | No malware scanning or file-type policy; user judgment required |
| Installer or updater tampering | Payload manifest and SHA-256 checks; rollback; path-traversal checks; Microsoft bootstrapper signature verified at build time | Release binaries are unsigned; build-time checks do not protect a tampered installer |
| Supply-chain compromise | WebView2 NuGet package is version- and hash-pinned | Pinned SDK can become outdated; no continuous dependency monitoring |
| Stale application with no security updates | WebView2 Evergreen updates the engine; manual release-page check exists | No automatic app update channel yet; users can remain on an old shell |
| Local attacker or another user reads browsing data | Per-user `%LOCALAPPDATA%` storage; named-pipe ACL restricted to the current SID | Windows JSON files are plaintext; no DPAPI encryption yet |
| Local process injects launch requests | Single-instance pipe uses a per-user ACL and bounded JSON parsing | Local code running as the same user is outside the browser boundary |
| Tor branding or behavior misleads users | Tor is separate and unbundled; docs state Noir does not route through Tor | Trademark/endorsement wording still needs legal review |
| iOS data exposure | File protection and recovery copies; private WebKit stores | App has never run under Apple SDK/device testing; privacy policy is a draft |
| App Store policy rejection or misleading privacy claims | Review notes and privacy draft exist | Final policy, ATS justification, export answers, and App Review remain |

## Security invariants to preserve

- Only HTTP and HTTPS navigate inside Noir tabs.
- Onion addresses never use Noir's ordinary network path.
- Private records do not enter favorites, history, session files, or backups.
- Password autosave and general autofill remain disabled.
- Installer extraction rejects traversal, unexpected entries, and non-empty
  destinations.
- The launch pipe remains restricted to the current user.
- Release artifacts must be signed and verified before public distribution.

## Required work before a production claim

- Independent browser/security review covering navigation, permissions,
  downloads, persistence, installer, and update boundaries.
- Authenticode signing and a signed application update channel.
- Clean Windows 10/11 VM qualification, including upgrade/uninstall and WebView2
  absent/present cases.
- Final privacy policy, support process, security contact, and legal/trademark
  review.
- Apple SDK build, XCTest/device QA, signing, TestFlight, and App Store review.
- Consider DPAPI-backed local storage and a documented data-retention policy.

## Review triggers

Revisit this model when adding host objects, native messaging, extensions,
downloads automation, sync, accounts, telemetry, auto-update, new URL schemes,
or any change to Tor handling or persistent storage.
