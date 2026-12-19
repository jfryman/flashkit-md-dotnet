# Release signing and notarization

The release workflow (`.github/workflows/release.yml`) builds, signs, and
publishes every artifact when a `vX.Y.Z` tag is pushed. Signing is driven
entirely by secrets in the `release` environment — **every signing step degrades gracefully
when its secrets are absent**, so releases always succeed; they just ship
with weaker trust:

| Secrets configured | macOS result | Windows result |
| --- | --- | --- |
| none | ad-hoc signed; Gatekeeper needs right-click → Open | unsigned; SmartScreen warns |
| macOS cert only | Developer ID + hardened runtime; Gatekeeper still warns (not notarized) | — |
| macOS cert + notarization | notarized and stapled; opens cleanly | — |
| Windows cert | — | Authenticode-signed; SmartScreen warning fades as reputation builds |

## macOS: Developer ID + notarization

Requires a paid Apple Developer Program membership.

1. The Account Holder creates a **Developer ID Application (G2)**
   certificate at developer.apple.com (the App Store Connect API cannot:
   it answers 403 "can only be performed by the Account Holder") and
   exports it with its private key as a `.p12`.
2. In App Store Connect → Users and Access → Integrations → Team Keys,
   create an API key with the **Developer** role, used only for
   notarization. Never use an Admin key or an Apple ID here: this repo
   is public.

The secrets live in the **`release` environment** (Settings →
Environments), whose deployment rule allows tags `v*` only, so branch
pushes and pull requests never see them:

| Secret | Value |
| --- | --- |
| `MACOS_CERT_P12_BASE64` | `base64 < certificate.p12` |
| `MACOS_CERT_PASSWORD` | the `.p12` export password |
| `APPLE_NOTARY_KEY_P8` | contents of `AuthKey_<id>.p8` |
| `APPLE_NOTARY_KEY_ID` | the key ID |
| `APPLE_NOTARY_ISSUER_ID` | the issuer ID shown above the keys list |

The workflow signs the CLI binaries and `.app` bundles with the hardened
runtime and the entitlements in `packaging/macos/entitlements.plist`
(the .NET JIT needs them), notarizes them and staples the `.app`
bundles. It then builds `FlashKit-MD-<tag>-<rid>.dmg` (app plus an
Applications link), signs, notarizes and staples the DMG, and fails the
release unless `stapler validate` and `spctl` accept both the app and the
DMG (`source=Notarized Developer ID`). Bare CLI binaries cannot carry a
stapled ticket — Gatekeeper verifies them online, which is normal.

Without the secrets the DMG is still built, ad-hoc signed inside.

## Windows: Authenticode

Any code-signing certificate works (OV or EV; EV builds SmartScreen
reputation immediately, OV over time). Signing runs on the macOS runner
via `osslsigncode`, so no Windows runner is needed.

| Secret | Value |
| --- | --- |
| `WINDOWS_CERT_PFX_BASE64` | `base64 < certificate.pfx` |
| `WINDOWS_CERT_PASSWORD` | the `.pfx` password |

Note: cloud/HSM-based signing services (e.g. Azure Trusted Signing) need
a different pipeline than a `.pfx` secret; revisit the workflow if the
certificate ever moves to one.

## Flatpak

The `flatpak` job needs no secrets: it builds
`flashkit-md-vX.Y.Z-linux-{x64,arm64}.flatpak` from
`packaging/flatpak/io.github.jfryman.FlashKitMD.yml` after the release is
created (aarch64 natively on GitHub's arm64 runners), uploads them, and
appends their checksums to `SHA256SUMS`. The same
build runs on every push to main (CI `flatpak` job) so manifest breakage
is caught before release day. Submitting the app to Flathub is a separate
manual process (a PR to flathub/flathub referencing this manifest); the
manifest and AppStream metainfo are written to be Flathub-ready.

## Test releases

A tag with a suffix (`v1.2.3-rc1`) runs the same workflow, including signing,
notarization and the Gatekeeper gate, but publishes a GitHub **pre-release**
(never "Latest") whose notes come from `## Unreleased`. Delete the tag and
pre-release once checked.
