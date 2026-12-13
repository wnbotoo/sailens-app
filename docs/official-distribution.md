**English** | [简体中文](official-distribution.zh-CN.md)

# Official Sailens Android distribution positioning

This document describes the maintained, first-party Android application distributed as Sailens.
For released builds, consult the [official releases](https://github.com/wnbotoo/sailens-app/releases)
and the exact platform commit recorded in each release manifest. Platform `main` may contain
changes not yet distributed in the app.

The authoritative cross-repository decision is in Sailens Android:
[`sailens/docs/distribution-model.md`](../sailens/docs/distribution-model.md).

## 1. Product role

This repository is the **official first-party Sailens Android distribution**.

Sailens Android (`wnbotoo/sailens-android`) implements reusable capabilities. This repository
selects, configures, packages, validates and releases those capabilities as the end-user product.

The product name is **Sailens**. It is currently offered free of charge and maintained on a voluntary, non-commercial, best-effort basis. Guidance is experimental software that attempts to provide limited audio and haptic cues from selected camera-frame features. It is not a navigation system or safety service, does not determine whether a route is safe, and may miss hazards or provide delayed, incomplete, or incorrect cues. It must not replace established mobility aids or be used to decide whether to walk or cross a road. See the [official website](https://sailens.com/) and the pinned [operating envelope](https://github.com/wnbotoo/sailens-android/blob/df531280664fe71148f0fa88447a44b48e07fd85/docs/guidance-operating-envelope.md). GitHub Releases are the public download channel; the reference host is not the end-user app.

This is not a second platform and not a fork of the platform. It should remain a thin host.

## 2. Product identity

| Item | Identity |
|---|---|
| Repository | `wnbotoo/sailens-app` |
| Product name | **Sailens** |
| Android namespace | `com.sailens` |
| applicationId | `com.sailens` |
| Platform dependency | `sailens-android` submodule |
| Distribution mechanism | Gradle composite build |
| Current licence | AGPL-3.0 |

Namespace and application ID serve different purposes; both repositories retain the `com.sailens` namespace.

## 3. What this repository owns

The official distribution owns product decisions and release material:

- the thin Android host and first-party application identity;
- the official bundled models;
- model hashes, provenance, attribution and licence records;
- which Sailens capabilities are required by an official release;
- supported/default runtime and perception configuration;
- release signing and release-channel configuration;
- product icon/name, store metadata and distribution-specific privacy/release configuration;
- release tags and release notes.

The current distribution declares Guidance required. A broken or incompatible packaged Guidance
model is therefore a broken distribution and must fail static configuration validation rather than
quietly behave like the zero-model reference host.

## 4. What stays in Sailens Android

Reusable implementation belongs upstream in Sailens Android:

- camera/runtime/vision infrastructure;
- Guidance and Describe capability implementation;
- shared output/accessibility mechanisms;
- the reusable shell;
- generic model/runtime abstractions;
- native code and reusable tests.

If this repository needs generally useful behaviour, implement it in Sailens Android and consume it
here with a submodule bump after licence review. Do not let the official app grow a parallel copy of
the platform.

## 5. Model provenance, not product branding

The product name is independent of the current bundled model family. Users see **Sailens**;
YOLO and Ultralytics are named where relevant to model provenance, attribution, compatibility
and licence records. Bundled model and dataset obligations continue to apply; see
[`DISTRIBUTION_NOTICE.md`](../DISTRIBUTION_NOTICE.md) and [model provenance](model-provenance.md).
A model change does not require a product rename.

## 6. Source dependency and version boundary

This repository continues to consume Sailens Android from source:

```text
sailens-app
├── app/
├── app/src/main/assets/
└── sailens/ -> wnbotoo/sailens-android @ exact commit SHA
```

`settings.gradle.kts` continues to use:

```kotlin
includeBuild("sailens")
```

There is no Maven publication in the current phase. The pinned Sailens Android commit is the
platform version boundary for an app release.

A product release should record:

```text
Sailens v1.x.y
├── Sailens Android @ <commit SHA>
├── semantic model @ <version/hash/provenance>
├── detection model @ <version/hash/provenance>
└── official product configuration
```

The app repository owns product versioning/tags. Sailens Android does not need Maven artifact
versions for this relationship.

## 7. Licence boundary

Sailens Android remains Apache-2.0 and zero-weights.

This official distribution currently remains AGPL-3.0 because of the models and licensing choices
it bundles. The product name does not weaken or remove those obligations. The current model
provenance documents remain release-critical.

If the official model bundle changes later, the distribution licence may be re-evaluated separately
with appropriate legal review.

## 8. Implemented identity boundary

The distribution uses:

```text
repository:    wnbotoo/sailens-app
product:       Sailens
namespace:     com.sailens
applicationId: com.sailens
source:        https://github.com/wnbotoo/sailens-app
```

The Sailens Android reference host uses `com.sailens.reference`, so the two applications remain
installable side by side. The application identity is independent of the platform architecture, package names, composite-build mechanism and capability model.
