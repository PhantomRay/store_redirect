# SPM-Only iOS Plugin Design

## Goal

Make `store_redirect` an iOS Swift Package Manager plugin for current Flutter projects. The migration intentionally removes CocoaPods support while preserving the existing Dart API and iOS redirect behavior.

## Compatibility

- Require Flutter 3.44 or newer, where Swift Package Manager integration is enabled by default.
- Require Dart 3 and allow versions below Dart 4.
- Set the iOS deployment target to 13.0, matching the current Flutter iOS minimum.
- Projects that disable Swift Package Manager will no longer be able to use the plugin.

## Package Layout

Move the existing Objective-C implementation into Flutter's Swift Package Manager layout:

```text
ios/store_redirect/
├── Package.swift
└── Sources/store_redirect/
    ├── StoreRedirectPlugin.m
    └── include/store_redirect/
        └── StoreRedirectPlugin.h
```

The implementation remains Objective-C. Its only source change is the header import required by the new layout. The method channel name, accepted arguments, App Store URLs, availability checks, and Flutter result behavior remain unchanged.

## Package Manifest

`ios/store_redirect/Package.swift` will:

- use Swift tools version 5.9;
- expose a `store-redirect` library backed by the `store_redirect` target;
- target iOS 13.0;
- depend on Flutter's generated `FlutterFramework` package at `../FlutterFramework`;
- link the `FlutterFramework` product into the plugin target; and
- add `include/store_redirect` to the Objective-C header search paths.

The package has no resources or third-party native dependencies.

## CocoaPods Removal

Delete `ios/store_redirect.podspec`. Delete the now-unused `ios/Classes` and empty `ios/Assets` directories after their contents are moved or removed. No compatibility shim or duplicate source tree will remain.

## Example Application

Use the current Flutter tooling to migrate the example application to Swift Package Manager and iOS 13. Keep only changes required for the SPM integration and build:

- the generated local `FlutterGeneratedPluginSwiftPackage` reference and product dependency;
- the Flutter framework preparation pre-action and debugger settings required by current Flutter tooling; and
- iOS deployment-target updates required by Flutter 3.44.

Avoid unrelated application metadata or runtime changes. Generated ephemeral packages remain ignored and untracked.

## Repository Metadata

- Add `.build/` and `.swiftpm/` to the repository ignore rules.
- Update the root and example SDK constraints to reflect Flutter 3.44 and Dart 3.
- Add an `Unreleased` changelog entry describing SPM support, CocoaPods removal, and the new compatibility floor.
- Do not bump the published package version as part of this implementation.

## Error Handling

The migration adds no runtime error paths. Invalid app IDs, failed URL opening, unknown method calls, and completion results continue to behave exactly as before.

Package-resolution or build failures should surface directly through Swift Package Manager or Flutter tooling rather than being hidden by fallback logic.

## Validation

Validation will cover the package contract and the example consumer:

1. Parse the Swift package manifest and confirm its declared product, platform, target, Flutter dependency, and header search path.
2. Run Flutter dependency resolution, static analysis, and the existing test suite.
3. Build the example for an iOS simulator with Swift Package Manager enabled and no code signing.
4. Confirm the build resolves `store_redirect` through `FlutterGeneratedPluginSwiftPackage`.
5. Confirm the final diff contains no podspec, duplicate iOS source tree, generated ephemeral package, or unrelated redirect behavior change.

## Source PR Assessment

PR 17 provides the general source layout and example SPM integration, but its manifest omits the now-required `FlutterFramework` dependency and it includes unrelated redirect implementation changes.

PR 18 provides the required `FlutterFramework` dependency and behavior-preserving source move. Its CocoaPods compatibility work, legacy deployment-target choices, and incomplete example integration are not needed for this SPM-only design.
