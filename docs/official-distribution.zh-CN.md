[English](official-distribution.md) | **简体中文**

# Sailens 官方 Android 发行版定位

本文说明以 Sailens 名义公开发行、持续维护的一方 Android 应用。已发布版本以
[正式发版记录](https://github.com/wnbotoo/sailens-app/releases)及每个 release manifest 记录的精确
平台提交为准。平台 `main` 可能包含尚未随官方应用发布的变更。

跨仓库的权威决策见 Sailens Android：
[`sailens/docs/distribution-model.zh-CN.md`](../sailens/docs/distribution-model.zh-CN.md)。

## 1. 产品角色

本仓库是 **Sailens 官方维护的一方 Android 发行版**。

Sailens Android（`wnbotoo/sailens-android`）实现可复用 capability；本仓库负责选择、配置、
打包、验证并把这些 capability 作为面向最终用户的产品发布。

产品名为 **Sailens**，目前免费提供，并以志愿、非商业、尽力而为的方式维护。Guidance 是实验性软件，尝试根据摄像头画面中的部分特征提供有限的语音和触觉提示。它不是导航系统或安全服务，不能判断路线是否安全，并可能漏掉危险或给出延迟、不完整、错误的提示。它不能替代既有出行辅助工具，也不能用于判断是否可以行走或过马路。详见[官网](https://sailens.com/)和当前 pin 对应的[能力边界](https://github.com/wnbotoo/sailens-android/blob/25c848799b4807f13163b498fd7494e4862eb6ab/docs/guidance-operating-envelope.zh-CN.md)。GitHub Releases 是公开下载渠道，reference host 不是面向最终用户的发行版。

本仓库不是第二个平台，也不是平台 fork，而应一直保持为薄 host。

## 2. 产品 identity

| 项目 | Identity |
|---|---|
| 仓库 | `wnbotoo/sailens-app` |
| 产品名 | **Sailens** |
| Android namespace | `com.sailens` |
| applicationId | `com.sailens` |
| 平台依赖 | `sailens-android` submodule |
| 消费方式 | Gradle composite build |
| 当前 licence | AGPL-3.0 |

namespace 与 applicationId 用途不同；两个仓库均保留 `com.sailens` namespace。

## 3. 本仓库负责什么

官方发行版负责产品选择与 release material：

- 薄 Android host 与一方官方 application identity；
- 官方打包模型；
- 模型 hash、provenance、attribution、licence 记录；
- 官方 release 承诺哪些 Sailens capability 必须可用；
- 官方支持/默认的 runtime 与 perception 配置；
- release signing 与 release channel 配置；
- 产品图标/名称、商店 metadata，以及 distribution-specific privacy/release 配置；
- release tag 与 release notes。

当前发行版声明 Guidance required。因此官方打包的 Guidance model 缺失或不兼容时，就是坏掉的
distribution，必须在 static configuration validation 阶段失败，而不是像零模型 reference host
那样安静进入 zero-pipeline。

## 4. 哪些东西继续留在 Sailens Android

可复用实现归 Sailens Android：

- camera/runtime/vision infrastructure；
- Guidance 与 Describe capability implementation；
- shared output/accessibility mechanism；
- reusable shell；
- generic model/runtime abstraction；
- native code 与 reusable tests。

如果本仓库需要的是一般 Sailens consumer 都可复用的行为，应经过 licence review 后在 Sailens
Android 实现，再通过 submodule bump 进入这里。不要让官方 App 长出一份平行平台代码。

## 5. 模型来源与产品命名

产品名称不依赖当前打包的模型家族。用户看到的是 **Sailens**；YOLO 与 Ultralytics
仅在模型来源、归属声明、兼容性及许可记录等相关场合使用。打包模型与数据集的许可义务仍然有效，
见 [`DISTRIBUTION_NOTICE.zh-CN.md`](../DISTRIBUTION_NOTICE.zh-CN.md)
及[模型来源](model-provenance.zh-CN.md)。更换模型不需要更改产品名。

## 6. Source dependency 与版本边界

本仓库继续从源码消费 Sailens Android：

```text
sailens-app
├── app/
├── app/src/main/assets/
└── sailens/ -> wnbotoo/sailens-android @ 精确 commit SHA
```

`settings.gradle.kts` 继续：

```kotlin
includeBuild("sailens")
```

当前阶段不发布 Maven。一个 app release 所 pin 的 Sailens Android commit，就是这个 release 的
平台版本边界。

产品 release 应记录：

```text
Sailens v1.x.y
├── Sailens Android @ <commit SHA>
├── semantic model @ <version/hash/provenance>
├── detection model @ <version/hash/provenance>
└── official product configuration
```

产品版本/tag 由本仓库负责。为了这种关系，Sailens Android 不需要 Maven artifact version。

## 7. Licence boundary

Sailens Android 继续是 Apache-2.0、零权重。

官方发行版当前继续是 AGPL-3.0，因为它打包的模型及相关许可选择如此。产品名称不影响
这些义务；当前 model provenance 文档仍是 release-critical material。

如果未来官方 model bundle 改变，可以在适当法律审查下单独重新评估 distribution licence。

## 8. 已实施 identity boundary

发行版使用：

```text
repository:    wnbotoo/sailens-app
product:       Sailens
namespace:     com.sailens
applicationId: com.sailens
source:        https://github.com/wnbotoo/sailens-app
```

Sailens Android reference host 使用 `com.sailens.reference`，所以两个应用可以并存安装。
应用 identity 独立于平台架构、package 名、composite build 机制及 capability model。
