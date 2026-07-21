# SPM-Only iOS Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the iOS CocoaPods plugin package with an SPM-only Objective-C package that builds in the example application without changing redirect behavior.

**Architecture:** The existing Objective-C plugin moves into Flutter's standard nested Swift package layout and is exposed through a `store-redirect` library target linked to `FlutterFramework`. The example app becomes an SPM-only consumer: Flutter owns the generated package bridge and Xcode integration, while all CocoaPods references are removed.

**Tech Stack:** Flutter 3.44+, Dart 3, Objective-C, Swift Package Manager 5.9, Xcode 15+

## Global Constraints

- Require Flutter `>=3.44.0`.
- Require Dart `>=3.0.0 <4.0.0`.
- Target iOS 13.0.
- Use Swift tools version 5.9.
- Do not retain a podspec, Podfile, Pods project reference, or CocoaPods build phase.
- Preserve the Dart API and every iOS redirect behavior except for the header import required by the new layout.
- Do not bump package version `2.0.4`.
- Keep `example/ios/Flutter/ephemeral/` generated, ignored, and untracked.
- Preserve the untracked `.codegraph/` index and never stage it.
- Leave the pre-existing `pubspec.yaml:4:1` deprecated `author` warning unchanged.

---

## File Structure

- Create `ios/store_redirect/Package.swift`: declares the SPM product, iOS platform, Flutter framework dependency, and Objective-C header search path.
- Move `ios/Classes/StoreRedirectPlugin.m` to `ios/store_redirect/Sources/store_redirect/StoreRedirectPlugin.m`: retains the existing method-channel implementation.
- Move `ios/Classes/StoreRedirectPlugin.h` to `ios/store_redirect/Sources/store_redirect/include/store_redirect/StoreRedirectPlugin.h`: exposes the Objective-C plugin header.
- Delete `ios/store_redirect.podspec`: removes the plugin's CocoaPods entrypoint.
- Delete `ios/Assets/.gitkeep`: removes the unused legacy asset directory.
- Modify `.gitignore`: ignores `.build/` and `.swiftpm/` wherever SwiftPM creates them.
- Modify `pubspec.yaml`: raises the package Dart and Flutter constraints.
- Modify `example/pubspec.yaml`: raises the example constraints and pins SPM on in project configuration.
- Modify `CHANGELOG.md`: records the unreleased packaging break and compatibility floors.
- Delete `example/ios/Podfile`: removes CocoaPods from the example.
- Modify `example/ios/.gitignore`: ignores Flutter's generated SPM integration directory and removes the obsolete Pods rule.
- Modify `example/ios/Flutter/Debug.xcconfig` and `example/ios/Flutter/Release.xcconfig`: remove Pods configuration includes.
- Modify `example/ios/Runner.xcworkspace/contents.xcworkspacedata`: remove the Pods project reference.
- Modify `example/ios/Runner.xcodeproj/project.xcworkspace/contents.xcworkspacedata`: use the current self-reference form.
- Modify `example/ios/Runner.xcodeproj/project.pbxproj`: remove Pods objects and add Flutter's generated SPM package reference, product dependency, and iOS 13 target.
- Modify `example/ios/Runner.xcodeproj/xcshareddata/xcschemes/Runner.xcscheme`: add Flutter's framework preparation pre-action and LLDB initialization paths.
- Modify `example/ios/Flutter/AppFrameworkInfo.plist`: let Flutter remove the obsolete hard-coded minimum OS key during its iOS 13 migration.

---

### Task 1: Create the SPM-Only Native Package

**Files:**

- Create: `ios/store_redirect/Package.swift`
- Move: `ios/Classes/StoreRedirectPlugin.m` → `ios/store_redirect/Sources/store_redirect/StoreRedirectPlugin.m`
- Move: `ios/Classes/StoreRedirectPlugin.h` → `ios/store_redirect/Sources/store_redirect/include/store_redirect/StoreRedirectPlugin.h`
- Delete: `ios/store_redirect.podspec`
- Delete: `ios/Assets/.gitkeep`
- Modify: `.gitignore:9-12`

**Interfaces:**

- Consumes: Flutter's generated local package named `FlutterFramework` at `ios/FlutterFramework` when resolved inside a consuming app.
- Produces: SPM library product `store-redirect` backed by target `store_redirect`; public Objective-C type `StoreRedirectPlugin` implementing `FlutterPlugin`.

- [ ] **Step 1: Run the pre-change package-contract check and verify it fails**

Run:

```bash
bash -c 'set -e; test -f ios/store_redirect/Package.swift; test ! -e ios/store_redirect.podspec; test ! -d ios/Classes; test ! -d ios/Assets'
```

Expected: FAIL on `ios/store_redirect/Package.swift` because the SPM package does not exist yet.

- [ ] **Step 2: Create the Swift package manifest**

Create `ios/store_redirect/Package.swift` with exactly:

```swift
// swift-tools-version: 5.9
// The swift-tools-version declares the minimum version of Swift required to build this package.

import PackageDescription

let package = Package(
    name: "store_redirect",
    platforms: [
        .iOS("13.0")
    ],
    products: [
        .library(name: "store-redirect", targets: ["store_redirect"])
    ],
    dependencies: [
        .package(name: "FlutterFramework", path: "../FlutterFramework")
    ],
    targets: [
        .target(
            name: "store_redirect",
            dependencies: [
                .product(name: "FlutterFramework", package: "FlutterFramework")
            ],
            cSettings: [
                .headerSearchPath("include/store_redirect")
            ]
        )
    ]
)
```

- [ ] **Step 3: Move the Objective-C files and change only the implementation import**

Move the header without changing its contents:

```objective-c
#import <Flutter/Flutter.h>

@interface StoreRedirectPlugin : NSObject<FlutterPlugin>
@end
```

Move the implementation and use the new relative header path; keep every other line unchanged:

```objective-c
#import "./include/store_redirect/StoreRedirectPlugin.h"

@implementation StoreRedirectPlugin
+ (void)registerWithRegistrar:(NSObject<FlutterPluginRegistrar>*)registrar {
    FlutterMethodChannel* channel = [FlutterMethodChannel
                                     methodChannelWithName:@"store_redirect"
                                     binaryMessenger:[registrar messenger]];
    StoreRedirectPlugin* instance = [[StoreRedirectPlugin alloc] init];
    [registrar addMethodCallDelegate:instance channel:channel];
}

- (void)handleMethodCall:(FlutterMethodCall*)call result:(FlutterResult)result {
    if ([@"redirect" isEqualToString:call.method]) {
        NSString *appId = call.arguments[@"ios_id"];
        if (!appId.length) {
            result([FlutterError errorWithCode:@"ERROR"
                                       message:@"Invalid app id"
                                       details:nil]);
        } else {
            NSString* iTunesLink;
            if([[[UIDevice currentDevice] systemVersion] floatValue] >= 11) {
                iTunesLink = [NSString stringWithFormat:@"itms-apps://itunes.apple.com/xy/app/foo/id%@", appId];
            } else {
                iTunesLink = [NSString stringWithFormat:@"itms-apps://itunes.apple.com/WebObjects/MZStore.woa/wa/viewContentsUserReviews?type=Purple+Software&id=%@", appId];
            }
            if (@available(iOS 10, *)) {
                [[UIApplication sharedApplication] openURL:[NSURL URLWithString:iTunesLink] options:@{} completionHandler:^(BOOL success) {
                    if (success) {
                        result(nil);
                    } else {
                        result([FlutterError errorWithCode:@"ERROR"
                                                   message:@"Link was not opened"
                                                   details:nil]);
                    }
                }
                ];
            } else {
                [[UIApplication sharedApplication] openURL:[NSURL URLWithString:iTunesLink]];
            }
        }
    } else {
        result(FlutterMethodNotImplemented);
    }
}

@end
```

- [ ] **Step 4: Remove CocoaPods package files and ignore SwiftPM artifacts**

Delete `ios/store_redirect.podspec` and `ios/Assets/.gitkeep`. Append to `.gitignore`:

```gitignore
.build/
.swiftpm/
```

- [ ] **Step 5: Validate the manifest, layout, ignore rules, and behavior-preserving move**

Run:

```bash
swift package dump-package --package-path ios/store_redirect
bash -c 'set -e; test -f ios/store_redirect/Package.swift; test ! -e ios/store_redirect.podspec; test ! -d ios/Classes; test ! -d ios/Assets'
git check-ignore -v ios/store_redirect/.build/check ios/store_redirect/.swiftpm/check
cmp <(git show 6856cc7:ios/Classes/StoreRedirectPlugin.h) ios/store_redirect/Sources/store_redirect/include/store_redirect/StoreRedirectPlugin.h
diff -u <(git show 6856cc7:ios/Classes/StoreRedirectPlugin.m | sed '1d') <(sed '1d' ios/store_redirect/Sources/store_redirect/StoreRedirectPlugin.m)
```

Expected:

- `swift package dump-package` exits 0 and reports package `store_redirect`, product `store-redirect`, iOS 13.0, target `store_redirect`, and `FlutterFramework`.
- The filesystem contract command passes.
- Both probe paths are ignored by the new root rules.
- `cmp` and `diff` produce no output, proving only the implementation import changed.

- [ ] **Step 6: Commit the native package migration**

```bash
git add .gitignore ios
git commit -m "feat: migrate iOS plugin to SwiftPM"
```

---

### Task 2: Align SDK Constraints and Release Notes

**Files:**

- Modify: `pubspec.yaml:24-26`
- Modify: `example/pubspec.yaml:4-5,26-31`
- Modify: `CHANGELOG.md:1`

**Interfaces:**

- Consumes: the SPM-only native package from Task 1.
- Produces: a Flutter package contract requiring Flutter 3.44+ and Dart 3; an example that explicitly enables SPM even if a contributor's global Flutter setting disables it.

- [ ] **Step 1: Run the desired-metadata check and verify it fails**

Run:

```bash
bash -c 'set -e; rg -q "sdk: \">=3.0.0 <4.0.0\"" pubspec.yaml example/pubspec.yaml; rg -q "flutter: \">=3.44.0\"" pubspec.yaml example/pubspec.yaml; rg -q "enable-swift-package-manager: true" example/pubspec.yaml; rg -q "## Unreleased" CHANGELOG.md'
```

Expected: FAIL because the current SDK constraints and changelog do not describe the SPM-only release.

- [ ] **Step 2: Update the root package constraints**

Replace the root `environment` block with:

```yaml
environment:
  sdk: ">=3.0.0 <4.0.0"
  flutter: ">=3.44.0"
```

Keep `version: 2.0.4` unchanged.

- [ ] **Step 3: Update the example constraints and enable SPM locally**

Set the example environment to:

```yaml
environment:
  sdk: ">=3.0.0 <4.0.0"
  flutter: ">=3.44.0"
```

Start its existing `flutter` section with:

```yaml
flutter:
  config:
    enable-swift-package-manager: true

  uses-material-design: true
```

Retain the remaining existing comments below `uses-material-design`.

- [ ] **Step 4: Add the unreleased changelog entry**

Prepend:

```markdown
## Unreleased

* Added Swift Package Manager support for iOS and removed CocoaPods support.
* Updated the minimum supported versions to Flutter 3.44, Dart 3, and iOS 13.

```

- [ ] **Step 5: Resolve dependencies and re-run the metadata check**

Run:

```bash
flutter pub get
bash -c 'set -e; test "$(rg -c "sdk: \">=3.0.0 <4.0.0\"" pubspec.yaml example/pubspec.yaml)" -eq 2; test "$(rg -c "flutter: \">=3.44.0\"" pubspec.yaml example/pubspec.yaml)" -eq 2; rg -q "enable-swift-package-manager: true" example/pubspec.yaml; rg -q "## Unreleased" CHANGELOG.md'
```

Expected: dependency resolution succeeds for both the root package and example; every metadata assertion passes.

- [ ] **Step 6: Commit the compatibility contract**

```bash
git add pubspec.yaml example/pubspec.yaml CHANGELOG.md
git commit -m "chore: require the Flutter SPM toolchain"
```

---

### Task 3: Convert the Example App from CocoaPods to SPM

**Files:**

- Delete: `example/ios/Podfile`
- Modify: `example/ios/.gitignore:34-45`
- Modify: `example/ios/Flutter/Debug.xcconfig:1-2`
- Modify: `example/ios/Flutter/Release.xcconfig:1-2`
- Modify: `example/ios/Runner.xcworkspace/contents.xcworkspacedata:1-10`
- Modify: `example/ios/Runner.xcodeproj/project.xcworkspace/contents.xcworkspacedata:1-7`
- Modify: `example/ios/Runner.xcodeproj/project.pbxproj`
- Modify: `example/ios/Runner.xcodeproj/xcshareddata/xcschemes/Runner.xcscheme`
- Modify: `example/ios/Flutter/AppFrameworkInfo.plist`

**Interfaces:**

- Consumes: Task 1's `store-redirect` product and Task 2's project-level SPM feature flag.
- Produces: an Xcode Runner target linked to `FlutterGeneratedPluginSwiftPackage`, with no Pods linkage or CocoaPods build phase.

- [ ] **Step 1: Run the example integration check and verify it fails**

Run:

```bash
bash -c 'set -e; test ! -f example/ios/Podfile; ! rg -n "Pods|\[CP\]" example/ios/Flutter/Debug.xcconfig example/ios/Flutter/Release.xcconfig example/ios/Runner.xcworkspace/contents.xcworkspacedata example/ios/Runner.xcodeproj/project.pbxproj; rg -q "FlutterGeneratedPluginSwiftPackage" example/ios/Runner.xcodeproj/project.pbxproj; rg -q "Run Prepare Flutter Framework Script" example/ios/Runner.xcodeproj/xcshareddata/xcschemes/Runner.xcscheme'
```

Expected: FAIL because the Podfile and Pods references still exist and the generated Flutter SPM product is not linked.

- [ ] **Step 2: Mechanically remove CocoaPods integration from the Xcode project**

Run:

```bash
(cd example/ios && pod deintegrate)
```

Expected: CocoaPods reports that it is deintegrating `Runner.xcodeproj` and removes the Pods build file, file references, groups, and `[CP] Check Pods Manifest.lock` phase.

- [ ] **Step 3: Remove the remaining CocoaPods files and includes**

Delete `example/ios/Podfile`. In `example/ios/.gitignore`, add the SPM-generated directory immediately after the other Flutter-generated paths and delete the obsolete `Pods/` rule:

```gitignore
/Flutter/ephemeral/
```

Set both `example/ios/Flutter/Debug.xcconfig` and `example/ios/Flutter/Release.xcconfig` to:

```xcconfig
#include "Generated.xcconfig"
```

Set `example/ios/Runner.xcworkspace/contents.xcworkspacedata` to:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Workspace
   version = "1.0">
   <FileRef
      location = "group:Runner.xcodeproj">
   </FileRef>
</Workspace>
```

Set `example/ios/Runner.xcodeproj/project.xcworkspace/contents.xcworkspacedata` to:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Workspace
   version = "1.0">
   <FileRef
      location = "self:">
   </FileRef>
</Workspace>
```

- [ ] **Step 4: Let Flutter apply its current SPM and iOS 13 migrations**

Run:

```bash
(cd example && flutter build ios --config-only --no-codesign)
```

Expected output includes `Adding Swift Package Manager integration` and `Updating minimum iOS deployment target to 13.0`.

Retain these generated changes:

- `FlutterGeneratedPluginSwiftPackage` as a `PBXFileReference`, framework `PBXBuildFile`, Runner `packageProductDependencies` entry, project `packageReferences` entry, `XCLocalSwiftPackageReference`, and `XCSwiftPackageProductDependency`.
- `Flutter/ephemeral/Packages/FlutterGeneratedPluginSwiftPackage` as the local relative package path.
- `Run Prepare Flutter Framework Script` as the scheme build pre-action.
- `$(SRCROOT)/Flutter/ephemeral/flutter_lldbinit` on the scheme test and launch actions.
- `IPHONEOS_DEPLOYMENT_TARGET = 13.0` in both project build configurations.
- removal of the obsolete `MinimumOSVersion` key from `Flutter/AppFrameworkInfo.plist`.

Do not retain unrelated `Runner/Info.plist` keys or changes to the Objective-C redirect implementation if Flutter happens to update other legacy app files.

- [ ] **Step 5: Re-run the example integration assertions**

Run:

```bash
bash -c 'set -e; test ! -f example/ios/Podfile; ! rg -n "Pods|\[CP\]" example/ios/Flutter/Debug.xcconfig example/ios/Flutter/Release.xcconfig example/ios/Runner.xcworkspace/contents.xcworkspacedata example/ios/Runner.xcodeproj/project.pbxproj; ! rg -q "^Pods/$" example/ios/.gitignore; git check-ignore -q example/ios/Flutter/ephemeral/check; rg -q "FlutterGeneratedPluginSwiftPackage" example/ios/Runner.xcodeproj/project.pbxproj; rg -q "Flutter/ephemeral/Packages/FlutterGeneratedPluginSwiftPackage" example/ios/Runner.xcodeproj/project.pbxproj; rg -q "Run Prepare Flutter Framework Script" example/ios/Runner.xcodeproj/xcshareddata/xcschemes/Runner.xcscheme; rg -q "flutter_lldbinit" example/ios/Runner.xcodeproj/xcshareddata/xcschemes/Runner.xcscheme; test "$(rg -c "IPHONEOS_DEPLOYMENT_TARGET = 13.0" example/ios/Runner.xcodeproj/project.pbxproj)" -eq 2; ! rg -q "MinimumOSVersion" example/ios/Flutter/AppFrameworkInfo.plist'
```

Expected: every assertion passes and no command prints a Pods match.

- [ ] **Step 6: Review the generated diff and commit the example migration**

Run:

```bash
git diff --check
git diff -- example/ios
```

Expected: the diff contains only CocoaPods removal, Flutter's SPM bridge, scheme support, and the iOS 13 migration described above.

Commit:

```bash
git add example/ios
git commit -m "test: migrate example app to SwiftPM"
```

---

### Task 4: Verify the Complete SPM-Only Package

**Files:**

- Verify only; no planned file changes.

**Interfaces:**

- Consumes: the completed native SPM package, Flutter metadata, and SPM-only example app.
- Produces: validation evidence that the manifest parses, existing Dart behavior still passes, the Objective-C source was preserved, and Xcode links the plugin through Flutter's generated SPM bridge.

- [ ] **Step 1: Revalidate the Swift package and ignored artifacts**

Run:

```bash
swift package dump-package --package-path ios/store_redirect
git check-ignore -v ios/store_redirect/.build/check ios/store_redirect/.swiftpm/check example/ios/Flutter/ephemeral/check
```

Expected: manifest parsing succeeds, the SwiftPM artifact probes resolve to the new root rules, and the example ephemeral probe resolves to `example/ios/.gitignore`.

- [ ] **Step 2: Revalidate source preservation against the approved-design commit**

Run:

```bash
cmp <(git show 6856cc7:ios/Classes/StoreRedirectPlugin.h) ios/store_redirect/Sources/store_redirect/include/store_redirect/StoreRedirectPlugin.h
diff -u <(git show 6856cc7:ios/Classes/StoreRedirectPlugin.m | sed '1d') <(sed '1d' ios/store_redirect/Sources/store_redirect/StoreRedirectPlugin.m)
```

Expected: both commands produce no output.

- [ ] **Step 3: Resolve Flutter dependencies and run static analysis**

Run:

```bash
flutter pub get
flutter analyze
```

Expected: dependency resolution succeeds. Analysis reports only the pre-existing deprecated `author` warning at `pubspec.yaml:4:1`; it reports no errors and no new warnings.

- [ ] **Step 4: Run the existing example test**

Run:

```bash
(cd example && flutter test)
```

Expected: `00:00 +1: All tests passed!`.

- [ ] **Step 5: Build the SPM-only example for the iOS simulator**

Run:

```bash
(cd example && flutter build ios --simulator --no-codesign)
```

Expected: Xcode builds `build/ios/iphonesimulator/Runner.app` successfully through `FlutterGeneratedPluginSwiftPackage` without invoking CocoaPods.

- [ ] **Step 6: Inspect Flutter's generated package bridge**

Run:

```bash
test -f example/ios/Flutter/ephemeral/Packages/FlutterGeneratedPluginSwiftPackage/Package.swift
rg -n "store_redirect|FlutterFramework" example/ios/Flutter/ephemeral/Packages/FlutterGeneratedPluginSwiftPackage/Package.swift
```

Expected: the generated manifest contains `store_redirect` as a package dependency and target product dependency alongside Flutter's generated framework packages.

- [ ] **Step 7: Run final scope and cleanliness checks**

Run:

```bash
bash -c 'set -e; test ! -e ios/store_redirect.podspec; test ! -d ios/Classes; test ! -d ios/Assets; test ! -f example/ios/Podfile; ! rg -n "Pods|\[CP\]" example/ios/Flutter/Debug.xcconfig example/ios/Flutter/Release.xcconfig example/ios/Runner.xcworkspace/contents.xcworkspacedata example/ios/Runner.xcodeproj/project.pbxproj'
git diff --check
git status --short --branch
```

Expected: the SPM-only assertions pass, `git diff --check` is clean, all planned tracked changes are committed, `example/ios/Flutter/ephemeral/` does not appear because it is ignored, and the pre-existing untracked `.codegraph/` index remains untouched.
