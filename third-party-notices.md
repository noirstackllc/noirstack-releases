# Third-party notices

## Microsoft WebView2

The Windows application builds against Microsoft.Web.WebView2 1.0.4370.26 and
uses the Microsoft WebView2 Evergreen Runtime. Microsoft's license and notices
are retained under `third_party/webview2/` and copied into generated packages.
The runtime bootstrapper is obtained from Microsoft and its Authenticode
signature is verified during the build.

## Tor Browser

Tor Browser is a separate product from The Tor Project. It is not bundled,
modified, or redistributed by this repository. If installed by the user, Noir can
launch it as a separate application for an explicit onion-address handoff. Noir
does not provide Tor routing or Tor-equivalent anonymity.

## Apple frameworks

The iPhone project uses Apple SwiftUI, UIKit, WebKit, and Foundation from the
supported Apple SDK. Those frameworks are governed by Apple's terms and are not
redistributed here.

## Build-time tools

Release packaging uses Obfuscar 3.0.2, an MIT-licensed .NET obfuscator, from the
official NuGet feed. It is a build-time tool and is not redistributed in the
application. The source is available at https://github.com/obfuscar/obfuscar.

## Other dependencies

The Windows build uses the installed Microsoft .NET Framework. The iPhone project
and its tests declare no third-party runtime packages. Generated SDK/runtime
binaries are not checked into Git.

## Branding

The Noir logo and icon assets were supplied by the owner. Their presence is not a
grant of trademark rights or an assertion of third-party ownership. See
`docs/trademarks.md`.

The controlling third-party terms are the vendor licenses and notices referenced
above; this summary is not a substitute for them.

