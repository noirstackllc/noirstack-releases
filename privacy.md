# Noir Browser for Windows — Developer Preview Privacy Notice

Effective for the 1.0.2 Windows developer preview: 2026-12-13.

Noir Browser is a local Windows browser built on Microsoft WebView2. This notice
describes the developer-preview build only.

## What Noir stores

Noir stores favorites, history, settings, and normal-tab session state under
`%LOCALAPPDATA%\NoirBrowser` as local JSON files. These files are currently
plaintext and may be readable by the signed-in Windows user or software running
as that user.

- Private windows use WebView2 InPrivate mode and are excluded from Noir's
  favorites, history, and saved sessions.
- Website cookies and site storage are managed by Microsoft WebView2 profiles.
- Downloads go to the user's chosen download folder.
- Uninstalling Noir keeps the browser data directory.
- Noir contains no analytics, advertising SDK, account system, or cloud sync in
  this build.
- Network requests go to the sites the user visits and to the selected search
  provider.
- Tor Browser is a separate application. Noir does not route ordinary tabs
  through Tor.

## What Noir does not do

Noir does not operate a developer telemetry service, collect browsing history,
upload investigations, or sell data. It does not provide a hosted account or
sync service.

## Retention and controls

History retention and clearing are available in Settings. Private tabs are not
written to persistent Noir records. Browser data may still appear in device
backups, crash dumps, network observations, or operating-system artifacts
outside Noir's control.

## Third parties

Visited websites, search providers, Microsoft (Windows/WebView2), and the Tor
Project receive information according to their own practices when their
services are used. Noir does not control those services.

## Children

Noir is a general-purpose browser and is not directed to children. It has no
account system or age assurance.

## Changes and contact

This is a developer-preview notice; the final hosted privacy policy for a
production release may change. Privacy questions: `privacy@noirstack.com`.

See also the site-wide privacy policy at `/privacy`.
