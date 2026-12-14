# Noir Browser releases

Signed, binary-only builds of Noir Browser. The source is proprietary and is not
distributed.

## Download

**Noir Browser 1.0.2 — Windows x64 developer preview**

- [GitHub Releases](https://github.com/noirstackllc/noir-releases/releases)
- [GitLab Releases](https://git.noirstack.com/noirstackllc/noir-releases/-/releases)

Download `noir-1.0.2-win-x64.zip` from the latest release.

| | |
|---|---|
| Version | 1.0.2 |
| Platform | Windows 10/11 x64 + Microsoft WebView2 Runtime |
| Publisher | `CN=Noir Stack LLC, O=Noir Stack LLC, L=Manassas, S=Virginia, C=US` |
| SHA-256 | `4d6b91420b63e47b8efafc1634f4e916d26413e32b50802c42a566e8609ec8ca` |
| Timestamp | Microsoft Public RSA Time Stamping Authority |

The ZIP container is not Authenticode-signed. The application and installer
inside are signed, timestamped, and verified. See [verification.md](verification.md).

## Verify before running

```powershell
Get-FileHash .\noir-1.0.2-win-x64.zip -Algorithm SHA256
Expand-Archive .\noir-1.0.2-win-x64.zip -DestinationPath .\noir-verify
Get-AuthenticodeSignature .\noir-verify\NoirSetup-1.0.2.exe |
  Select-Object Status, SignerCertificate, TimeStamperCertificate
signtool verify /pa /all /v /tw .\noir-verify\NoirSetup-1.0.2.exe
```

Extract the portable ZIP and verify `NoirBrowser.exe` the same way.

## Developer preview limitations

- Not production-qualified; no independent browser security review yet.
- No clean Windows VM qualification yet.
- No automatic application updater; check the latest release.
- Tor Browser is separate; Noir does not route ordinary tabs through Tor.
- Local history, favorites, settings, and session files are plaintext JSON.
- The iPhone app is not part of this Windows release.

Use at your own risk. Do not treat this as a security-maintained production
browser.

## Documents

- [Release notes](release-notes.md)
- [Verification](verification.md)
- [Privacy notice](privacy.md)
- [Security policy](security.md)
- [Support](support.md)
- [Preview terms](terms.md)
- [License](license)
- [Third-party notices](third-party-notices.md)
- [Threat model](docs/threat-model.md)
- [Update policy](docs/update-policy.md)
- [Trademarks](docs/trademarks.md)

Security reports: `security@noirstack.com`  
Support: `info@noirstack.com`  
Privacy: `privacy@noirstack.com`

Copyright (c) 2026 Hira Barton and Noir Stack LLC. All rights reserved.
