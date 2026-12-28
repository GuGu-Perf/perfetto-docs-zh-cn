# 选择 tracing SDK

Perfetto 提供一个共享的 C tracing 库（`libperfetto_c`），并在其上构建各语言绑定。它同时保留较早期的独立 C++ 客户端库（`perfetto.h` 和 `perfetto.cc`）。所有 track-event SDK 都写入相同的 `perfetto.protos.TrackEvent` 传输格式。来自 C、C++、Java 与 Rust 的事件在 [ui.perfetto.dev](https://ui.perfetto.dev) 和 Trace Processor 中合并到同一条时间线上。

## {#why-c-over-cpp} 为什么新的 C 和 C++ 项目应使用 C SDK

对于新的 C 或 C++ 代码，请从 C SDK（`perfetto_c.h` 和 `perfetto_c.cc`，或 `libperfetto_c`）开始。

- 新的 SDK 特性与优化会落地在 C SDK 中。C++ SDK 处于维护模式，没有计划任何新特性。
- C SDK 将其运行时隐藏在 `include/perfetto/public/abi/` 中的 C ABI 之后：
  - C++ SDK 在头文件中暴露模板和 STL 类型，因此每个二进制文件都必须静态链接 Perfetto。
  - 使用 `libperfetto_c` 时，原生模块可以共享同一个库，不会出现 C++ STL 或编译器 ABI 不匹配的问题。完整的 C ABI 稳定性目标定于 27Q1 末达成。
- `te_macros.h` 和 `track_event.h` 直接支持较新的 TrackEvent 原语，包括状态轨道（`PERFETTO_TE_STATE`）、类型化 track 注册结构体、内联 track 排序与合并、命名作用域 Flow、`correlation_id` 以及 `PERFETTO_TE_NO_INTERN`。
- 调用点更小、构建更快：
  - C++ 的 `TRACE_EVENT` 宏会在每个调用点实例化可变参数模板。
  - `PERFETTO_TE` 构建一个由小型结构体组成的扁平栈数组，并调用单个非内联入口点（`PerfettoTeHlEmitImpl`）。
- 混合 C 与 C++ 的代码库共享同一个头文件（`perfetto_c.h`），并且可以在运行时注册或注销类别（C++ SDK 使用固定的编译期列表）：
  - C++17 文件仍可通过 `PERFETTO_TE_SCOPED` 获得 RAII 作用域 Slice。
  - Android Java SDK 和 Rust SDK 封装的都是这同一个 C ABI。

## {#when-cpp} 什么情况下 C++ SDK 仍然适用

如果你的代码库已经依赖 C++ SDK（`include/perfetto/tracing/`，或 `perfetto.h` 和 `perfetto.cc`），或需要某个尚未移植的特性，可以继续使用它。

- 现有的 C++ SDK 或 Chromium 项目可以继续使用它，也可以参照[从 C++ SDK 迁移到 C SDK](/docs/instrumentation/cpp-sdk-migration-and-legacy.md)一次迁移一个模块。
- `TrackEventConfig.filter_debug_annotations` 和 `filter_dynamic_event_names` 目前只在 C++ SDK 中生效，C、Java 和 Rust 会忽略它们。C SDK 的对等支持计划在未来几个月内推出。
- 结构化 `TracedValue` 参数、多类别事件（`"cat1,cat2"`）以及 `enable_thread_time_sampling` 目前仅限 C++ SDK。结构化参数与多类别事件很快会加入 C SDK。
- `TracingSession::Setup(cfg, fd)` 将长时间的进程内录制直接流式写入文件描述符，而不是缓冲在内存中。
- MSVC 缺少 C11 `<stdatomic.h>`，无法将 C SDK 编译为纯 `.c`。在 Windows 上把 C SDK 调用方按 C++17 编译即可正常工作。

## {#android-java-options} Android Java tracing API 对比

Android 在技术栈的不同层次上提供四种 Java tracing API：

1. [`dev.perfetto.sdk`](https://github.com/google/perfetto/tree/main/src/android_sdk)
   （Perfetto Java SDK）
   - 面向 Android 平台 Java 与 Kotlin 代码的官方 Perfetto SDK，基于通过 JNI 调用的 `libperfetto_c` 构建。
   - 支持自定义类别、类型化参数、计数器、状态轨道、带排序与合并的嵌套 track、Flow、关联 ID、调用栈，以及零稳态堆分配的类型化 proto 字段。
   - 在 AOSP 中经 jarjar 重打包为 `com.android.internal.dev.perfetto.sdk`（framework、SystemUI）和 `dalvik.system.dev.perfetto.sdk`（libcore）。
   - `experimental_raw_proto_events` 正在成为 Java 的默认传输格式，Perfetto SDK 也很快将取代 `atrace` 成为 Android 平台默认的 tracing 路径。
2. [`android.os.Trace`](/docs/getting-started/atrace.md)（ATrace）
   - 旧版 Android API。每个事件都要格式化文本，并通过内核 `write()` 系统调用写入 ftrace（`trace_marker`），且所有事件都在同一个全局 ftrace 环形缓冲区上竞争。
   - 只支持基本 Slice、平台 Instant 和整数计数器。
   - Android 平台组件正在从 `atrace` 迁移到 Perfetto SDK。
3. [`androidx.tracing`](https://developer.android.com/jetpack/androidx/releases/tracing)
   （Jetpack）
   - 面向 Play Store 应用的公开 Jetpack 库，提供 Kotlin 协程辅助功能和 API 级别兼容性。Play Store 应用请使用它，而不是捆绑 `dev.perfetto.sdk`。
4. [`android.tracing.perfetto.DataSource`](https://cs.android.com/android/platform/superproject/main/+/main:frameworks/base/core/java/android/tracing/perfetto/DataSource.java)
   - Android `frameworks/base` 中的纯 Java API（基于 `libperfetto_c` 构建），用于 SurfaceFlinger 或 WindowManager 这类自定义的非 TrackEvent `TracePacket` 转储。
   - 计划与 `dev.perfetto.sdk` 一起迁入 Perfetto 的 GitHub 仓库。

### 调用线程性能：`atrace` vs Perfetto Java SDK

下面 Perfetto Java SDK 的数据使用 `experimental_raw_proto_events`（正在成为 Java 的默认传输格式）。Android `TracePerfTest` 实验室测试覆盖 Pixel 8、Pixel 9 Pro XL 和 Pixel 10 Pro（每臂取 5 次运行的中位数）。与 `android.os.Trace` 相比，Perfetto Java SDK 将调用线程延迟降低了 67% 到 75%。

![比较 atrace 与 Perfetto Java SDK（experimental_raw_proto_events）在 Pixel 8、Pixel 9 Pro XL 和 Pixel 10 Pro 上的 TracePerfTest 调用线程延迟](/docs/images/sdk/java-sdk-vs-atrace-perf.png)

Googler 可以在 [go/perfetto-java-sdk-atrace-perf](http://go/perfetto-java-sdk-atrace-perf) 查看完整的实验室对比，以及持续运行的 `TracePerfTest` 结果（位于 [go/perfetto-java-sdk-perf-dash](http://go/perfetto-java-sdk-perf-dash)）。

## {#rust-positioning} Rust SDK 的定位

位于 `/contrib/rust-sdk/` 下的 Rust SDK（crates.io：[`perfetto-sdk`](https://crates.io/crates/perfetto-sdk)、`perfetto-sdk-derive`、`tracing-perfetto-sdk` 和 `perfetto-sdk-protos-gpu`）由 [David Reveman](https://github.com/dreveman) 与其他 Meta 工程师以社区方式维护。

它在 `libperfetto_c` 之上封装了安全的构建器、基于 drop 的 `scoped_track_event!`、自动函数 tracing（`#[tracefn]`）、自定义 `DataSource` 支持以及 `tracing-subscriber` 层，并发出与 C SDK 相同的传输格式。

## {#parity-diffs} 当前各 SDK 之间的功能差异

由于 Java 和 Rust 封装了 C SDK，大多数 TrackEvent 特性在各语言中的行为一致。仍存在少量差距，计划尽快补齐。

### C、Java、Rust 与 C++ SDK 的差异

- 在 C、Java 和 Rust 中，未匹配的类别默认禁用；而 C++ SDK 默认启用它们。
- `filter_debug_annotations`、`filter_dynamic_event_names`、结构化 `TracedValue` 参数、多类别事件、`enable_thread_time_sampling` 以及 `Setup(cfg, fd)` 文件流式写入目前仅限 C++ SDK。隐私过滤、结构化参数与多类别事件很快会加入 C SDK。

### Java SDK（`dev.perfetto.sdk`）与 C SDK 的差异

- 计数器 track 目前使用默认描述符（尚不支持自定义单位、倍数、增量差分或共享 Y 轴键）。
- Flow 仅限进程作用域（尚不支持跨进程的全局 Flow）。
- 调试参数覆盖 `long`、`double`、`boolean` 和 `String`（没有单独的 `uint64` 或指针类型）。
- 独立的自定义数据源目前仍位于 Android 的 `android.tracing.perfetto.DataSource` 中，等待迁入 Perfetto 仓库。

### Rust SDK（`perfetto-sdk`）与 C SDK 的差异

- 状态轨道（`PERFETTO_TE_TYPE_STATE`）、用于关联 ID 的 `EventContext` 辅助方法、命名作用域 Flow 以及结构化 `CounterTrackParams` 尚未封装到高层宏中。针对关联 ID 和计数器描述符已有 proto 字段层面的变通方案。

<!-- TODO(sashwinbalaji): update parity differences section as C, Java, and Rust close remaining gaps. -->

## 后续步骤

- 从[使用 C SDK 记录 Trace](/docs/getting-started/c-sdk.md)、[使用 Java SDK 记录 Trace](/docs/getting-started/java-sdk.md)或[使用 Rust SDK 记录 Trace](/docs/getting-started/rust-sdk.md)开始。
- 阅读 [tracing SDK 的工作原理](/docs/instrumentation/sdk-architecture.md)，了解 tracing v2、TraceBufferV3、C ABI 分层以及 Java SDK 内部实现。
- 如果你在维护现有的 C++ SDK 插桩，请查阅[从 C++ SDK 迁移到 C SDK](/docs/instrumentation/cpp-sdk-migration-and-legacy.md)。
