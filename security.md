# Security policy

Noir Explorer is a developer preview. It has not completed an independent
browser security audit and does not carry a production security-support
commitment.

## Reporting a vulnerability

Do not open a public issue for a security problem.

Email `info@noirstack.com` with the subject `Noir security report`. Include:

- the affected component and version or commit;
- the operating system and browser runtime version;
- reproduction steps or a proof of concept;
- the security impact you believe is relevant; and
- whether you want public credit.

Do not include passwords, session cookies, personal browsing data, private keys,
or other secrets. If sensitive material is required, ask for a safer transfer
method first.

## Scope

In scope:

- the Windows application, installer, uninstaller, update-check path, and build
  scripts in this repository;
- the iPhone source project and its local data handling;
- URL and protocol handling, private-data persistence, permission handling,
  download handling, and installer boundaries.

Out of scope:

- vulnerabilities in Microsoft WebView2, Windows, Apple WebKit, iOS, the App
  Store, or Tor Browser itself; report those upstream;
- denial of service, social engineering, physical access, or attacks requiring
  an already-compromised device;
- testing third-party websites, services, or devices without authorization.

## Research rules

- Test only devices, accounts, and data you own or are explicitly authorized to
  test.
- Do not access, modify, retain, or disclose another person's data.
- Do not degrade services or run destructive testing.
- Give us a reasonable opportunity to investigate and fix the issue before
  public disclosure. We aim to acknowledge reports within five business days and
  to coordinate disclosure within 90 days, but this is a best-effort preview
  process, not a warranty.

There is currently no bug bounty. Good-faith research conducted under these
rules will not be pursued by Noirstack. This statement is not a legal safe
harbor and does not override applicable law.

## Current limitations

- Windows binaries and installers are not code-signed in this source tree.
- There is no automatic application update mechanism yet; see
  docs/update-policy.md.
- The iPhone app has not been compiled, signed, device-tested, or uploaded to
  TestFlight.
- Tor Browser is separately installed and is not audited or controlled by Noir.
- See docs/threat-model.md for the current security model and residual risks.

