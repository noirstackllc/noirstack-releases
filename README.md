# Noir Stack Releases

Public release index for Noir Stack products and tools.

This repository holds release metadata only. Binaries, wheels, installers, and
release notes stay with each product or package registry.

- Machine-readable index: [releases.json](releases.json)
- Website: [noirstack.com/releases](https://noirstack.com/releases)

## Current releases

| Product | Version | Channel | Status | Date | Release | Source |
|---|---|---|---|---|---|---|
| Noir Browser | 1.0.2 | windows-preview | Preview | 2026-12-13 | [GitHub Release](https://github.com/noirstackllc/noir-explorer/releases/tag/v1.0.2-windows-preview) | Private |
| Sondrix | 0.1.3 | pypi | Stable | 2026-12-14 | [PyPI](https://pypi.org/project/sondrix/0.1.3/) | [GitHub](https://github.com/noirstackllc/sondrix) · [GitLab](https://git.noirstack.com/noirstackllc/sondrix) |
| MetaSleuth | 0.1.4 | pypi | Stable | 2026-12-14 | [PyPI](https://pypi.org/project/metasleuth-osint/0.1.4/) | [GitHub](https://github.com/noirstackllc/metasleuth) · [GitLab](https://git.noirstack.com/noirstackllc/metasleuth) |
| HeaderHawk | 0.1.4 | pypi | Stable | 2026-12-14 | [PyPI](https://pypi.org/project/headerhawk-auditor/0.1.4/) | [GitHub](https://github.com/noirstackllc/headerHawk) · [GitLab](https://git.noirstack.com/noirstackllc/headerhawk) |
| ReconKit | 0.2.5 | pypi | Stable | 2026-12-14 | [PyPI](https://pypi.org/project/reconkit/0.2.5/) | [GitHub](https://github.com/noirstackllc/reconkit) · [GitLab](https://git.noirstack.com/noirstackllc/reconkit) |
| IOCForge | 0.1.4 | pypi | Stable | 2026-12-14 | [PyPI](https://pypi.org/project/iocforge-cli/0.1.4/) | [GitHub](https://github.com/noirstackllc/iocforge) · [GitLab](https://git.noirstack.com/noirstackllc/iocforge) |
| Synarch LibreOffice Kit | 0.2.6 | npm | Stable | 2026-12-16 | [GitHub Release](https://github.com/noirstackllc/synarch-libreoffice-kit/releases/tag/libreoffice-kit-v0.2.6) · [npm](https://www.npmjs.com/package/@synarch-ai/libreoffice-kit) | [GitHub](https://github.com/noirstackllc/synarch-libreoffice-kit) · [GitLab](https://git.noirstack.com/noirstackllc/synarch-libreoffice-kit) |

For PyPI entries, `checksum` in `releases.json` is the SHA-256 of the published
wheel. Python packages can be installed directly from PyPI, for example:

```powershell
python -m pip install sondrix==0.1.3
```

The signed Noir Browser binary and its verification documents are published from
[noirstackllc/noir-explorer](https://github.com/noirstackllc/noir-explorer/releases/tag/v1.0.2-windows-preview).

Security reports: `security@noirstack.com`  
Support: `info@noirstack.com`  
Privacy: `privacy@noirstack.com`

Copyright (c) 2026 Hira Barton and Noir Stack LLC. All rights reserved.

## Noir Browser development status - 21 December 2026

### Engineering the next preview.

Development continues toward the next NOX Browser Developer Preview, emphasizing local data protection, configuration transparency, privacy-conscious architecture and release verification. Windows 1.0.3 and NOX Lens 0.1.1 remain unreleased candidates. Chrome has an unpublished Lens draft; neither extension is submitted or publicly released. Platform validation, independent assessment, privacy review and release approval remain necessary. Optional usage transmission stays disabled and consent remains OFF by default. No final release date is announced.

Version 1.0.2 Developer Preview remains the current public Windows release. The published version, download URLs and checksum above are unchanged. Use the [central release directory](https://noirstack.com/releases) for available releases and the [full engineering development update](https://n0x.noirstack.com/#development-status) for scoped evidence, outstanding requirements and privacy limitations. The optional `development_updates` field describes unreleased work separately from `products`; it does not publish a new application or activate an update feed.
