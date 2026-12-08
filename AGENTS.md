# RedClose maintenance

Native macOS menu-bar utility. Keep quit decisions conservative when window state is uncertain; preserve normal save prompts, app rules and opt-in login behavior. Do not modify a working installation or macOS approvals just to obtain test evidence.

## Build and verify

Use Apple Xcode Command Line Tools selected by `xcrun`; do not introduce Nix or a standalone Swift provider. There are no third-party runtime packages. Compile in Swift 5 language mode with warnings as errors, targeting macOS 13+.

- `./tool/build` and `./tool/build --debug`: isolated release/debug output under `dist/`.
- `./test/run`: unit, disposable installation/rollback, icon and shell checks.
- `./script/test-ui`: isolated debug UI smoke, without global monitoring/login changes.
- `./script/test-hide` and `./script/test-windows`: interactive disposable native fixtures; the latter switches Spaces.
- `./tool/check-publication --staged` and `--revision HEAD`: required before publication.

## Destinations and releases

Public source: `IgneousRed/redclose`. Independent private planning/history companion: `.private/`, destination `IgneousRed/redclose-private` (private). Neither private nor local records are build inputs.

`push` also releases: increment root `VERSION` and matching `resource/Info.plist` release metadata once, update download/installation documentation, verify, commit on `main`, push public/private main and the new public version tag, then create a GitHub Release with `./tool/package` ZIP/checksum assets. Keep releases experimental ARM64 prereleases until acceptance supports a stable claim; ad-hoc signing is intentional, with no Developer ID/notarization or automatic installer. Runtime support is not implied by the deployment target. Never upload generated apps to source Git or publish app-owned checkpoint refs.
