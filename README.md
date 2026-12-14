# Noir Stack Releases

Public release index for Noir Stack products and tools.

This repository holds release metadata only. Binaries, wheels, installers, and
release notes stay with each product or package registry.

- Machine-readable index: [releases.json](releases.json)
- Website: [noirstack.com/releases](https://noirstack.com/releases)

## Current releases

| Product | Version | Channel | Date | Release | Source |
|---|---|---|---|---|---|
| Noir Browser | 1.0.2 | windows-preview | 2026-12-13 | [GitHub Release](https://github.com/noirstackllc/noir-explorer/releases/tag/v1.0.2-windows-preview) | Private |
| Sondrix | 0.1.3 | pypi | 2026-12-14 | [PyPI](https://pypi.org/project/sondrix/0.1.3/) | [GitHub](https://github.com/noirstackllc/sondrix) · [GitLab](https://git.noirstack.com/noirstackllc/sondrix) |
| MetaSleuth | 0.1.4 | pypi | 2026-12-14 | [PyPI](https://pypi.org/project/metasleuth-osint/0.1.4/) | [GitHub](https://github.com/noirstackllc/metasleuth) · [GitLab](https://git.noirstack.com/noirstackllc/metasleuth) |
| HeaderHawk | 0.1.4 | pypi | 2026-12-14 | [PyPI](https://pypi.org/project/headerhawk-auditor/0.1.4/) | [GitHub](https://github.com/noirstackllc/headerHawk) · [GitLab](https://git.noirstack.com/noirstackllc/headerhawk) |
| ReconKit | 0.2.5 | pypi | 2026-12-14 | [PyPI](https://pypi.org/project/reconkit/0.2.5/) | [GitHub](https://github.com/noirstackllc/reconkit) · [GitLab](https://git.noirstack.com/noirstackllc/reconkit) |
| IOCForge | 0.1.4 | pypi | 2026-12-14 | [PyPI](https://pypi.org/project/iocforge-cli/0.1.4/) | [GitHub](https://github.com/noirstackllc/iocforge) · [GitLab](https://git.noirstack.com/noirstackllc/iocforge) |

For PyPI entries, `checksum` in `releases.json` is the SHA-256 of the published
wheel. Python packages can be installed directly from PyPI, for example:

```powershell
python -m pip install sondrix==0.1.3
```

## Noir Browser preview documents

The existing Noir Browser 1.0.2 developer-preview documents are retained in this
repository:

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

The signed Noir Browser binary and its verification record are published from
[noirstackllc/noir-explorer](https://github.com/noirstackllc/noir-explorer/releases/tag/v1.0.2-windows-preview).

Security reports: `security@noirstack.com`  
Support: `info@noirstack.com`  
Privacy: `privacy@noirstack.com`

Copyright (c) 2026 Hira Barton and Noir Stack LLC. All rights reserved.
