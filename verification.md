# Noir Browser 1.0.2 — Windows preview verification

Verified on the development host, 2026-12-13. This is not a clean-VM or
independent security qualification.

## Artifact

| Item | Value |
|---|---|
| Download | `noir-1.0.2-win-x64.zip` |
| Size | 2,819,860 bytes |
| SHA-256 | `4d6b91420b63e47b8efafc1634f4e916d26413e32b50802c42a566e8609ec8ca` |
| Installer | `NoirSetup-1.0.2.exe` |
| Installer SHA-256 | `a297d981f299e4de2110a6e4bd7d0c0ad6c315bb9ca19f88b7deba3d0cfc2b93` |
| App | `NoirBrowser.exe` |
| App SHA-256 | `280d04096ba0397f281bd561c484a4f06bd1e519e5d5233c31e6ce10ed1bffad` |
| Publisher | `CN=Noir Stack LLC, O=Noir Stack LLC, L=Manassas, S=Virginia, C=US` |
| Timestamp | Microsoft Public RSA Time Stamping Authority |

The ZIP container is not Authenticode-signed. The two first-party EXEs inside it
are signed, timestamped, and verified. The portable ZIP contains the same signed
application that the installer extracts.

## Verification

```powershell
Get-FileHash .\noir-1.0.2-win-x64.zip -Algorithm SHA256
Expand-Archive .\noir-1.0.2-win-x64.zip -DestinationPath .\noir-verify
Get-AuthenticodeSignature .\noir-verify\NoirSetup-1.0.2.exe |
  Select-Object Status, SignerCertificate, TimeStamperCertificate
signtool verify /pa /all /v /tw .\noir-verify\NoirSetup-1.0.2.exe
```

Extract the portable ZIP and verify `NoirBrowser.exe` the same way. Expect
`Status = Valid`, the publisher above, and a timestamp certificate.

## Evidence

- 54 application checks passed on the unobfuscated validation build.
- 23 signing-policy checks passed.
- 20 release-integrity checks passed.
- Installer and portable payload byte parity passed for 12 files.
- The signed application opened a real window in an isolated disposable profile.
- No source, PDB, project, map, or environment files are included.
- Obfuscation is applied before signing. Obfuscation raises reverse-engineering
  cost; it is not confidentiality.

## Open gates

Clean Windows VM signed install/uninstall, independent browser security review,
signed automatic update channel, final legal/privacy/support review, public
hosting approval, and post-release monitoring remain open. This is a developer
preview, not a production security clearance.

