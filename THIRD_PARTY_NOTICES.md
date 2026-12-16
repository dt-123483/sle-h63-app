# 第三方许可索引

## 闪钥 3.0.50 公开测试版

- [Android 依赖、版本及许可全文](./licenses/Shanyao-Android-3.0.50-NOTICES.txt)
- [H63 固件相关组件的版权与许可声明](./licenses/Shanyao-H63-PCB1-3.0.50-NOTICES.txt)

发布页亦提供以上两个文件。各项许可仅适用于相应的第三方组件。转发文件时请保留所附版权和许可声明。

## Android 2.4.60 历史资料

本页列出[闪钥 Android 2.4.60](./RELEASE_NOTES.md) 的主要第三方运行时依赖。版本依据该版的依赖锁定记录和 APK 内的组件信息整理，同系列模块合并列出。

下列组件采用 [Apache License 2.0](./licenses/Apache-2.0.txt)。各组件原有的版权声明、许可条款和免责声明继续适用。组件名称链接至上游许可文件。

| 组件 | 版本或主要模块 |
| --- | --- |
| [AndroidX](https://github.com/androidx/androidx/blob/androidx-main/LICENSE.txt) | Activity 1.11.0、Core 1.15.0、Lifecycle 2.9.4、SavedState 1.3.3、Graphics Path 1.0.1 |
| [Jetpack Compose](https://github.com/androidx/androidx/blob/androidx-main/LICENSE.txt) | UI、Foundation、Animation 和 Runtime 均为 1.9.4，Material 3 为 1.4.0 |
| [Kotlin 标准库](https://github.com/JetBrains/kotlin/blob/v2.3.21/license/LICENSE.txt) | 2.3.21 |
| [kotlinx.coroutines](https://github.com/Kotlin/kotlinx.coroutines/blob/1.8.1/LICENSE.txt) | Core 和 Android 1.8.1 |
| [kotlinx.serialization](https://github.com/Kotlin/kotlinx.serialization/blob/v1.7.3/LICENSE.txt) | Core 1.7.3 |
| [Guava ListenableFuture](https://github.com/google/guava/blob/master/LICENSE) | 1.0 |
| [JetBrains Annotations](https://github.com/JetBrains/java-annotations/blob/master/LICENSE.txt) | 23.0.0 |
| [JSpecify](https://github.com/jspecify/jspecify/blob/main/LICENSE) | 1.0.0 |

Android 2.4.60 安装包已下架。如已保存原 APK，可先核对[历史校验值](./archive/2.4.60/SHA256SUMS.txt)。AndroidX 的 Annotation、Collection 和 Lifecycle 等模块在 APK 的 `META-INF/androidx/` 目录下附带了 `LICENSE.txt`。

[返回项目许可说明](./README.md#许可) · [Apache 2.0 官方原文](https://www.apache.org/licenses/LICENSE-2.0)
