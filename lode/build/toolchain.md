# Build, toolchain, and release

```mermaid
flowchart LR
  G[global.json SDK 11.0.100, rollForward latestFeature] --> E[eng/ensure-dotnet.sh]
  E --> CI[eng/ci.sh: restore, build -warnaserror, test]
  E --> PUB[eng/publish.sh: trimmed single-file per RID]
  PUB --> APP[packaging/macos/make-app.sh .app]
  CHG[CHANGELOG.md] --> FP[eng/gen-flatpak-releases.sh -> metainfo releases]
  TAG[tag vX.Y.Z] --> REL[release.yml: build, sign, notarize, flatpak, notes from CHANGELOG]
```

## SDK

- Lives at `~/.dotnet`, not on default PATH. Scripts source `eng/ensure-dotnet.sh`, which installs
  the global.json channel via `dotnet-install.sh` when `dotnet --version` fails. Ad hoc:
  `export PATH="$HOME/.dotnet:$PATH"`.
- **macOS gotcha**: `dotnet-install.sh` overwrites the signed `~/.dotnet/dotnet` host in place, and
  the kernel then SIGKILLs it (exit 137) due to the cached code signature. Fix:
  `cd ~/.dotnet && cp dotnet dotnet.new && mv dotnet.new dotnet`.

## MSBuild layout

- `Directory.Build.props`: TFM, nullable, `AnalysisLevel latest-recommended`, `EnforceCodeStyleInBuild`.
- `Directory.Packages.props`: central package management; the only place versions appear.
- `tests/Directory.Build.props`: test stack (Exe output, xunit.v3 3.x, Test.Sdk, runner.visualstudio,
  coverlet.collector), imports the root props explicitly.
- Suppressions: `.editorconfig` (Device.cs/Cart.cs, `flashkit_md` namespace), `tests/.editorconfig`,
  justified `[SuppressMessage]` (e.g. MD5/SHA-1 in RomHash are identity hashes).

## Publish

RIDs: linux-x64, linux-arm64, osx-x64, osx-arm64, win-x64 (`RIDS`, `VERSION` overrides).
Must keep `-p:IncludeNativeLibrariesForSelfExtract=true` (without it the serial native lib is not
embedded and no port opens; shipped broken twice). Trimmed + InvariantGlobalization; must stay at
zero IL2xxx warnings.

## Dependencies and Dependabot

- `.github/dependabot.yml`: weekly nuget (Avalonia* grouped: must move in lockstep), github-actions,
  dotnet-sdk.
- **xunit.v3 is held at 3.x** (major bumps ignored): Avalonia.Headless.XUnit (<= 12.1.4) is compiled
  against xunit v3 3.2.2 and GUI tests fail discovery under v4 with `MissingMethodException`. v4 also
  needs the MTP runner: `"test": {"runner": "Microsoft.Testing.Platform"}` in global.json,
  `dotnet test --solution flashkit-md.sln`, and dropping Test.Sdk/runner.visualstudio/coverlet.collector.
- Keep System.IO.Hashing and System.IO.Ports on the same servicing version.
- **Vulnerable transitive packages fail the build**: CI builds with `-warnaserror`, so a NuGet audit
  warning (NU1903) on a transitive package is an error. Fix by listing the patched version in
  `Directory.Packages.props`; `CentralPackageTransitivePinningEnabled` makes that override the
  transitive one. First used 2026-12-19 for System.Text.Json 11.0.1 (via Terminal.Gui 2.6.0; #45).
  Drop the pin once Terminal.Gui depends on a patched version.
- Self-contained publishes bundle the .NET 10 runtime pack the SDK knows: bump the SDK (global.json) to
  pick up runtime security fixes (SDK 11.0.101 -> runtime 10.0.16, v1.12.2).

## Changelog and release

HashiCorp style, `## Unreleased` gets entries with each user-visible change. Release: rename
Unreleased to `## X.Y.Z (Month D, YYYY)`, commit, tag `vX.Y.Z`. The workflow fails if the section is
missing. Signing/notarization secrets (environment `release`, tags `v*`; notarization by a
Developer-role ASC API key; signed+notarized+stapled DMG per arch, spctl-gated): `docs/RELEASING.md`. Flatpak metainfo `<releases>` is generated,
never hand-edited.

Related: [../testing/summary.md](../testing/summary.md), [../plans/backlog.md](../plans/backlog.md).
