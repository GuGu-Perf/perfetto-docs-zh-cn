# Tracing SDK

Perfetto 提供了一个 C tracing 库（libperfetto_c），并在其上构建了多种语言绑定。对于新的原生 C 和 C++ 代码，请使用 C SDK。它将其运行时隐藏在 C ABI 之后（稳定性目标为 27Q1 末）。它的构建速度更快、调用点更小，还支持较新的 TrackEvent 原语，例如内联嵌套 track 排序和关联 ID。较旧的 C++ SDK 处于维护模式，没有计划新增特性。

## {#pick-sdk} 应该使用哪个 SDK？

```mermaid
flowchart TD
    Start["What are you instrumenting?"] --> Native["C or C++ code"]
    Start --> Android["Android Java or Kotlin"]
    Start --> Rust["Rust code"]
    Native --> Existing{"Already using the C++ SDK?"}
    Existing -- "No (new code)" --> CSDK["C SDK (Recommended)"]
    Existing -- "Yes" --> CppChoice["Keep C++ SDK or migrate to C SDK"]
    Android --> Platform{"Android platform / framework / JNI?"}
    Platform -- "Yes, timeline TrackEvents" --> JavaSDK["Java SDK (dev.perfetto.sdk)"]
    Platform -- "Yes, custom non-TrackEvent proto" --> AndroidDS["android.tracing.perfetto.DataSource"]
    Platform -- "No (Play Store app)" --> ATrace["androidx.tracing or android.os.Trace"]
    Rust --> RustSDK["Rust SDK (perfetto-sdk)"]
```

| SDK | 使用场景与支持情况 | 从这里开始 |
| --- | --- | --- |
| [C SDK](https://github.com/google/perfetto/releases/latest) | C11 和 C++17。新的原生应用、Android 原生服务和共享库。官方 SDK，处于活跃开发中（ABI 稳定性目标为 27Q1 末）。 | [使用 C SDK 采集 trace](/docs/getting-started/c-sdk.md) |
| [Java SDK](https://github.com/google/perfetto/tree/main/src/android_sdk) | Java 和 Kotlin（`dev.perfetto.sdk`）。Android 平台服务、SystemUI、libcore 和 JNI 主机测试。基于 C SDK 构建的官方 Android tracing SDK（随着 `atrace` 迁移到它，很快将成为默认选项）。 | [使用 Java SDK 采集 trace](/docs/getting-started/java-sdk.md) |
| [Android DataSource](https://cs.android.com/android/platform/superproject/main/+/main:frameworks/base/core/java/android/tracing/perfetto/DataSource.java) | Java（`android.tracing.perfetto.DataSource`）。Android 平台服务中的独立自定义 protobuf 数据源（例如 WindowManager 或 SurfaceFlinger 转储）。基于 C SDK 构建的官方 Android 平台 API，目前位于 `frameworks/base` 中。 | [自定义 Java 数据源](/docs/instrumentation/custom-data-sources-and-protos.md#android-java-ds) |
| [Rust SDK](https://crates.io/crates/perfetto-sdk) | Rust edition 2024（`perfetto-sdk`）。Rust 应用、`tracing` crate 用户和 GPU 工具。由 [David Reveman](https://github.com/dreveman) 和其他 Meta 工程师基于 C SDK 进行社区维护。 | [使用 Rust SDK 采集 trace](/docs/getting-started/rust-sdk.md) |
| [C++ SDK](https://github.com/google/perfetto/releases/latest) | C++17。现有的 Chromium 和 C++ SDK 代码库。官方 SDK，处于维护模式，没有计划新增特性。 | [C++ SDK 快速入门](/docs/getting-started/in-app-tracing.md) |
| [`androidx.tracing`](https://developer.android.com/jetpack/androidx/releases/tracing) / [`android.os.Trace`](/docs/getting-started/atrace.md) | Java、Kotlin、C/C++。公开的 Play Store 应用和旧版 Android slice。稳定的 Android / Jetpack API（`atrace` 速度慢，正在迁移到 Perfetto SDK）。 | [使用 atrace 进行插桩](/docs/getting-started/atrace.md) |

NOTE: `android.tracing.perfetto.DataSource` 目前是 Android `frameworks/base` 仓库中一个仅限 Java 的自定义数据源 API。我们计划将它与 `dev.perfetto.sdk` 一起迁移到 GitHub 上的 Perfetto 仓库，让 Android 平台之外的 Java 项目也能使用它。

<!-- TODO(sashwinbalaji): migrate android.tracing.perfetto.DataSource from Android frameworks/base into the GitHub Perfetto repository for wider use. -->

阅读[选择 tracing SDK](/docs/instrumentation/choosing-an-sdk.md)，了解完整的权衡对比、`atrace` 与 Perfetto SDK 的基准测试数据以及迁移指引。

## {#in-process-vs-system-mode} 进程内模式 vs 系统模式

在选择教程之前，请先决定你是想在自己的进程内采集 trace，还是将应用程序的事件合并到覆盖整个系统的 trace 中。两种模式写入的 `.pftrace` 格式完全相同，并且可以同时启用。

### {#in-process-mode} 进程内模式

进程内模式在应用程序内部的一个线程上运行 tracing 服务。应用程序同时拥有生产者和消费者两端，因此无需后台 daemon 或操作系统特权，即可启动、停止和读取 trace。

### {#system-mode} 系统模式

系统模式通过 IPC 将应用程序连接到覆盖整个操作系统的 `traced` daemon。这让 Perfetto 能够将应用程序的 slice 合并到与内核 CPU 调度（`ftrace`）、内存计数器以及其他进程事件相同的 Timeline 上。

### {#recording} 通过 API 采集 trace

在进程内模式下，代码通过 SDK 直接控制会话生命周期（C 中的 `PerfettoTracingSession*`、Java 中的 `PerfettoTrace.Session` 或 Rust 中的 `TracingSession`），然后由你的进程读回 `.pftrace` 字节。在系统模式下，由外部消费者（例如 `perfetto`、`tracebox` 或 `adb shell perfetto`）启动和停止会话。这样可以防止无特权的生产者读取来自其他进程的数据。

请按照下面的各语言教程查看完整的进程内采集示例，或跳转到[使用 C SDK 采集应用与系统 trace](/docs/getting-started/c-sdk-system-tracing.md)了解系统模式。有关生产者与共享内存架构，请参阅[tracing SDK 的工作原理](/docs/instrumentation/sdk-architecture.md#producers-and-backends)。

## {#start-here} 教程

每篇教程都会带你完成一个小程序的插桩、采集 trace、在 Perfetto UI 中打开它，并使用 PerfettoSQL 进行查询。

- [使用 C SDK 采集 trace](/docs/getting-started/c-sdk.md)演示如何下载双文件合并版 C SDK、在进程内采集 slice、计数器、状态和 flow，并检查 trace。
- [使用 Java SDK 采集 trace（Android）](/docs/getting-started/java-sdk.md)演示如何使用 `dev.perfetto.sdk` 对 Android 平台代码或主机 JVM 代码进行插桩、采集 trace 并查询结果。
- [使用 Rust SDK 采集 trace](/docs/getting-started/rust-sdk.md)展示如何将 `perfetto-sdk`、`#[tracefn]` 和 `tracing-perfetto-sdk` 添加到 Rust 二进制程序中，并检查生成的 trace。
- [使用 C SDK 采集应用与系统 trace](/docs/getting-started/c-sdk-system-tracing.md)切换到系统后端，让应用程序的 slice 与 OS 计数器和 CPU 调度并排呈现。
- [C++ SDK 快速入门](/docs/getting-started/in-app-tracing.md)是面向使用 C++ Client API（`perfetto.h` 和 `perfetto.cc`）的现有项目的旧版快速入门。

## {#how-to} 插桩操作指南

每篇指南都会展示可运行的 C、Java、Rust 和 C++ 配方，并辅以 Perfetto UI 可视化效果和 Trace Processor SQL 查询。

- [采集 slice、instant、注解与调用栈](/docs/instrumentation/slices-and-annotations.md)涵盖计时 span、instant 标记、调试参数、动态字符串、源码位置和内联调用栈。
- [跟踪计数器与状态轨道](/docs/instrumentation/counters-and-states.md)涵盖整数和浮点计数器、单位、共享 Y 轴以及命名状态轨道。
- [使用自定义轨道、flow 与关联 ID 跟踪异步工作](/docs/instrumentation/tracks-flows-and-correlation.md)涵盖跨线程的异步 slice、嵌套 track 树、track 排序与同级合并、因果 flow 以及关联 ID。
- [类型化 protobuf 字段与自定义数据源](/docs/instrumentation/custom-data-sources-and-protos.md)涵盖 `TrackEvent` 上的类型化 protobuf 字段、底层 TrackEvent API 和自定义数据源。其中包括 `PerfettoDs`、Android 的 `android.tracing.perfetto.DataSource`、Rust 的 `DataSource`、C++ 的 `perfetto::DataSource`，以及如何报告多个相似实体。
- [用自定义 protobuf 扩展 TrackEvent](/docs/instrumentation/extensions.md)介绍如何定义源码树之外的 protobuf 扩展，并将它们的描述符加载到 Trace Processor 中。
- [SDK 的配置、测试、发布与迁移](/docs/instrumentation/production-and-migration.md)涵盖类别过滤、守卫与回调、触发器、共享内存调优、自动化 trace 测试、ATrace 双写迁移和打包。

## {#understand} 概念与架构

- [选择 tracing SDK](/docs/instrumentation/choosing-an-sdk.md)对 C、C++、Java 和 Rust SDK 进行比较，包含 `atrace` 与 Perfetto SDK 的基准测试，并说明如何选择。
- [tracing SDK 的工作原理](/docs/instrumentation/sdk-architecture.md)介绍共享内存缓冲区、tracing v2、TraceBufferV3、禁用态快速路径、C ABI 分层、track UUID 和 Java 内部实现。
- [API 与 ABI 的接口面与稳定性](/docs/design-docs/api-and-abi.md)记录了 tracing 协议中哪些部分是二进制稳定的，以及 C SDK ABI 路线图。

## {#reference} API 与配置参考

- [C SDK API 与宏参考](/docs/reference/c-sdk-api.md)
- [Java / Android SDK API 参考](/docs/reference/java-sdk-api.md)
- [Rust SDK API 参考](/docs/reference/rust-sdk-api.md)
- [TrackEvent 配置与 SQL schema 参考](/docs/reference/track-event-config.md)
- [从 C++ SDK 迁移到 C SDK](/docs/instrumentation/cpp-sdk-migration-and-legacy.md)
- [C++ TrackEvent 指南](/docs/instrumentation/track-events.md)（维护模式）

<a name="reporting-many-similar-things" id="reporting-many-similar-things"></a>

NOTE: 遇到了与报告多个相似数据源有关的 C++ `DataSource::Register()` 警告（例如每个 GPU 一个计数器流）？在 C++ SDK 中，数据源以 C++ 类类型而不是描述符名称为键。注册同一个类两次会丢弃第二个注册。请注册单个数据源并用 track 或 ID 字段区分各个实体，或者在 C SDK 中使用相互独立的 `struct PerfettoDs` 全局变量。参见[报告多个相似实体](/docs/instrumentation/custom-data-sources-and-protos.md#reporting-many-similar-things)。
