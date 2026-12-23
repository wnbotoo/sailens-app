# Sailens

An experimental Android app for blind and low-vision users. It attempts to provide limited audio
and haptic cues about selected objects and visual features in part of the rear-camera view. It does
not determine whether a route is safe or provide reliable navigation.

[Official website / 官网](https://sailens.com/) · [Downloads / 下载](https://github.com/wnbotoo/sailens-app/releases)

## On-device analysis samples / 本机分析实景样例

Each image pairs the original camera view (left) with the model’s segmentation overlay (right).
The model can miss objects. The colors do not indicate where it is safe to walk.

每张图左侧是相机原图，右侧是语义分割叠加图。模型可能漏掉物体，图中颜色不能用来判断哪里可以安全通行。

<p align="center">
  <a href="docs/images/sailens-sample-03.webp"><img src="docs/images/sailens-sample-03.webp" width="32%" alt="Tree-lined path. The overlay shows the path in purple and vegetation in green."></a>
  <a href="docs/images/sailens-sample-04.webp"><img src="docs/images/sailens-sample-04.webp" width="32%" alt="Indoor corridor. The overlay marks people at the far end in red and the floor in purple."></a>
  <a href="docs/images/sailens-sample-05.webp"><img src="docs/images/sailens-sample-05.webp" width="32%" alt="Sidewalk with parked bicycles. The overlay marks parts of the bicycles in dark red and the sidewalk in pink."></a>
</p>

[View all samples](https://sailens.com/#samples) · [查看全部样例](https://sailens.com/zh/#samples)

## About this repository

This repository is the **official first-party Sailens Android distribution**. It is the application
intended for end users and app-store releases under the product name **Sailens**.

The reusable Android platform lives in
[`wnbotoo/sailens-android`](https://github.com/wnbotoo/sailens-android) and is consumed here as the
`sailens/` git submodule through a Gradle composite build. This repository stays thin: it owns the
product host and identity, official model bundle, capability expectations, release configuration and
distribution-specific notices.

**Current distribution licence: AGPL-3.0.** The platform remains Apache-2.0; the stronger
distribution licence comes from the current bundled-model/licensing choices. See
[`DISTRIBUTION_NOTICE.md`](DISTRIBUTION_NOTICE.md) and
[`docs/model-provenance.md`](docs/model-provenance.md).

## Free and non-commercial

Sailens is a free, public-interest project. The maintainers currently offer the official
distribution free of charge and maintain it on a voluntary, non-commercial, best-effort basis.
This describes current practice; it does not add restrictions to the rights granted by AGPL-3.0.
The bundled models remain subject to their own upstream and dataset terms.
See [`DISTRIBUTION_NOTICE.md`](DISTRIBUTION_NOTICE.md) ([简体中文](DISTRIBUTION_NOTICE.zh-CN.md)).

## Maintenance and Support

The maintainers are volunteers. Sailens is not a professional navigation, mobility, emergency, or
safety service. No update schedule, ongoing maintenance, device compatibility, availability,
support response, or emergency assistance is guaranteed. The project may be paused or discontinued.

## Safety

The app shows this notice before Guidance is started for the first time; after that it is available
under Safety in Settings.

1. Sailens is experimental software, not a navigation system or safety device. It may miss hazards,
   misidentify objects, or provide delayed, incomplete, incorrect, or no cues. Do not use it as your
   primary or sole mobility aid, or to decide whether it is safe to walk or cross a road. Continue
   using your established mobility aids and safety practices, including a white cane, guide dog, or
   orientation and mobility training. Do not reduce or change their use because of Sailens.
2. A cue is not a safety guarantee, and no cue is not evidence that the way is clear. Sailens does
   not detect stairs, curbs, or drop-offs; it does not assess traffic or guide road crossings; and it
   sees only part of the scene within the camera's field of view. It may also miss glass, water,
   unusual objects, or hazards not represented in its models. Never rely on Sailens to rule out danger.
3. Guidance is intended for walking only, but has not been validated as safe for walking. It is not
   designed for running or other movement. Limited field recordings used a phone held upright at
   chest height with the rear camera facing forward; other positions have not been evaluated.
4. When the screen turns off or the app moves to the background, the camera stops and no new scene
   analysis is performed. Do not assume Sailens is still analyzing the scene in these states.
5. In the official Sailens distribution, Guidance camera frames are processed on this device and
   are not sent to a Sailens-operated server.

### 安全须知（简体中文）

第一次开启辅助之前，应用会显示这份须知；之后在设置的“安全须知”里随时可以再看。

1. Sailens 是实验性软件，不是导航系统或安全设备。它可能漏掉危险、误认物体，或给出延迟、不完整、错误的提示，也可能完全没有提示。不要将它作为主要或唯一的出行辅助工具，也不要依靠它判断是否可以行走或过马路。请继续使用你原本依赖的辅助工具和安全方法，包括盲杖、导盲犬、定向与行走训练。不要因为 Sailens 而减少或改变它们的使用。
2. 任何提示都不构成安全保证；没有提示也不能证明前方安全。Sailens 不检测楼梯、路缘或落差，不评估道路交通，也不提供过马路指引；它只能处理摄像头视野内的部分画面。模型可能漏掉玻璃、水面、不常见物体，以及未被模型涵盖的危险。绝不要依靠 Sailens 排除危险。
3. Guidance 仅面向步行场景，但尚未经过安全步行验证。它不适用于跑步或其他移动方式。有限的实地录制使用的是竖直拿在胸前、后置摄像头朝向前方的手机；其他持握方式尚未评估。
4. 熄屏或应用进入后台时，摄像头会停止，也不会继续分析新的画面。处于这些状态时，不要认为 Sailens 仍在分析周围环境。
5. 官方 Sailens 发行版中的 Guidance 相机画面只在本机处理，不会发送到 Sailens 运营的服务器。

What Guidance has been tried under, what it does not do, and what may happen when it stops working:
the [operating envelope](https://github.com/wnbotoo/sailens-android/blob/25c848799b4807f13163b498fd7494e4862eb6ab/docs/guidance-operating-envelope.md) ([简体中文](https://github.com/wnbotoo/sailens-android/blob/25c848799b4807f13163b498fd7494e4862eb6ab/docs/guidance-operating-envelope.zh-CN.md)).

## Identity

```text
repository:    wnbotoo/sailens-app
product name:  Sailens
namespace:     com.sailens
applicationId: com.sailens
```

The Sailens Android reference host uses `applicationId = "com.sailens.reference"`, so both can be
installed side by side.

## Structure

```text
app/                         thin official host, identity, expectations and model weights
app/src/main/assets/         sem.tflite, det.tflite
docs/model-provenance.md     bundled-model provenance and licence records
DISTRIBUTION_NOTICE.md       distribution/licence boundary and release-source requirements
sailens/                     Sailens Android, pinned as an exact git submodule commit
settings.gradle.kts          includeBuild("sailens") + Sailens Android's version catalog
```

The submodule commit is the platform version boundary for a product build. The `sailens-*`
libraries are not published to Maven in the current phase.

For the automatic and manual update procedure, including squash-merge handling and host-mirror
validation, see [Updating the Sailens Android submodule](docs/updating-sailens-android.md)
([简体中文](docs/updating-sailens-android.zh-CN.md)).

## Build

```bash
git clone --recurse-submodules https://github.com/wnbotoo/sailens-app.git
cd sailens-app
./gradlew :app:assembleDebug
```

If cloned without submodules:

```bash
git submodule update --init
```

`ANDROID_HOME` must point at an Android SDK. The build produces an arm64-v8a APK.

## Platform relationship

Reusable work — capture, runtime, vision, Guidance, Describe, output, accessibility and the
presentation shell — belongs in Sailens Android and arrives here through an exact submodule bump
after the appropriate licence review.

This repository owns only distribution choices: bundled models, product identity, required
capabilities, supported defaults and release material. It must not grow a parallel implementation
of the Sailens platform.

The current official distribution declares **Guidance required**. Missing or incompatible packaged
Guidance models are therefore static configuration failures rather than a legal zero-pipeline state.

## Model provenance

"YOLO" is not part of the Sailens product brand. It appears only where technically and legally
relevant to the current bundled models. Full hashes, upstream sources, model/dataset licences and
release gates are in [`docs/model-provenance.md`](docs/model-provenance.md).

## Product/distribution contract

See [`docs/official-distribution.md`](docs/official-distribution.md). The authoritative
cross-repository policy is also present in the pinned platform checkout at
[`sailens/docs/distribution-model.md`](sailens/docs/distribution-model.md).

## Releases

GitHub Releases are the current official distribution channel. Pushing a semantic-version tag such
as `v1.0.0` builds a **signed, installable APK**, records the exact platform/model/artifact hashes
and signing-certificate fingerprint, attaches corresponding source, and creates a **Draft Release**.
The exact Draft APK must pass the physical-device release gate before the Release is made public.

Google Play publication is currently **pending** while the developer account is re-established. The
tag workflow does not call Google Play. When Play distribution is added later, it must preserve the
same app-signing identity so existing GitHub-installed copies can be updated in place.

See [`docs/release-policy.md`](docs/release-policy.md) for the versioning/signing/distribution
contract and [`docs/releasing.md`](docs/releasing.md) for the exact operational release procedure.

## Feedback / 反馈

Use GitHub Issues for app behavior and device compatibility. For a suspected security vulnerability,
use the private reporting channel. [Report an app issue](https://github.com/wnbotoo/sailens-app/issues/new/choose) · [Security policy](SECURITY.md)

使用问题和机型兼容问题请通过 GitHub 反馈。疑似安全漏洞请使用私密报告入口。 [反馈使用问题](https://github.com/wnbotoo/sailens-app/issues/new/choose) · [安全漏洞报告](SECURITY.md)
