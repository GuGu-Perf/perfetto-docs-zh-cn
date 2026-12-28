# SDK 的配置、测试、发布与迁移

## {#configure-categories} 在 TraceConfig 中过滤类别与标签

在 `track_event` 数据源内部配置 `track_event_config`，以选择哪些类别和标签记录数据：

```protobuf
data_sources {
  config {
    name: "track_event"
    track_event_config {
      enabled_categories: "rendering"
      enabled_categories: "net.*"
      disabled_categories: "net.debug"
      disabled_tags: "slow"
      disabled_tags: "debug"
    }
  }
}
```

WARNING: 在 C、Java 和 Rust 中，未匹配的类别默认禁用。空的 `track_event_config {}` 不会记录任何内容。传入 `enabled_categories: "*"` 可启用所有非 slow、非 debug 的类别。类别与标签的通配符只匹配第一个 `*` 之前的前缀，其后的字符会被忽略（`"*net*"` 的行为等同于 `"*"`，`"a.*.b"` 的行为等同于 `"a.*"`）。请避免前导或位于字符串中间的 `*` 模式。

省略 `disabled_tags` 时，C、Java 和 Rust 默认将其设为 `["slow", "debug"]`（与 `track_event_config.proto` 一致）。8 步匹配顺序与字段支持情况请参阅 [TrackEvent 配置与 SQL schema 参考](/docs/reference/track-event-config.md)。

## {#share-categories} 跨多个文件共享类别（C SDK）

把 X-macro 列表和 `PERFETTO_TE_CATEGORIES_DECLARE` 放进共享头文件（`my_categories.h`），然后在启动时调用一次 `PERFETTO_TE_REGISTER_CATEGORIES`：

```c
// my_categories.h
#pragma once
#include "perfetto_c.h"

#define MY_APP_CATEGORIES(C)                            \
  C(rendering, "rendering", "Rendering events", "gfx")  \
  C(net, "net", "Network requests")                     \
  C(net_dbg, "net.debug", "Verbose network logs", "debug")

PERFETTO_TE_CATEGORIES_DECLARE(MY_APP_CATEGORIES)
```

在一个 `.c` 或 `.cc` 翻译单元（`my_categories.c`）中定义存储：

```c
// my_categories.c
#include "my_categories.h"
PERFETTO_TE_CATEGORIES_DEFINE(MY_APP_CATEGORIES)
```

<!-- TODO(sashwinbalaji): add support for PERFETTO_TE_CATEGORIES_DECLARE_EXPORTED / DEFINE_EXPORTED visibility attributes and >4 tags per category in te_category_macros.h. -->

## {#guard-work} 为高开销负载添加防护并响应 session 状态

当类别被禁用时，传入 `PERFETTO_TE(...)` 的参数会被跳过，因为该宏用 `?:` 包裹了发送逻辑。如果某个参数的计算需要多条语句，请显式加防护，或注册类别回调。

<?tabs>

TAB: C

```c
if (PERFETTO_TE_IS_CATEGORY_ENABLED(rendering)) {
  char summary[128];
  FormatRenderPassSummary(summary, sizeof(summary));
  PERFETTO_TE(rendering, PERFETTO_TE_INSTANT("RenderPass"),
              PERFETTO_TE_ARG_STRING("summary", summary));
}
```

注册回调可以在 session 启用或禁用类别时做出反应（例如打开 GPU 计时查询）。如果已有匹配的 session 在运行，回调会在注册时立即触发：

```c
static void OnRenderingChanged(struct PerfettoTeCategoryImpl* cat,
                               PerfettoDsInstanceIndex inst_id,
                               bool enabled,
                               bool global_state_changed,
                               void* user_arg) {
  (void)cat; (void)inst_id; (void)user_arg;
  if (global_state_changed) {
    SetGpuTimersEnabled(enabled);
  }
}

PerfettoTeCategorySetCallback(&rendering, OnRenderingChanged, NULL);
```

TAB: Java

```java
if (RENDERING.isEnabled()) {
  String summary = formatRenderPassSummary();
  PerfettoTrace.instant(RENDERING, "RenderPass")
      .addArg("summary", summary)
      .emit();
}
```

<!-- TODO(sashwinbalaji): add support for category enable/disable callbacks on PerfettoTrace.Category in dev.perfetto.sdk. -->

TAB: Rust

```rust
use perfetto_sdk::{track_event_category_enabled, track_event_set_category_callback};

if track_event_category_enabled!("rendering") {
    let summary = format_render_pass_summary();
    track_event_instant!("rendering", "RenderPass", |ctx: &mut EventContext| {
        ctx.add_debug_arg("summary", TrackEventDebugArg::String(&summary));
    });
}

track_event_set_category_callback!("rendering", |_inst_id, enabled, global_changed| {
    if global_changed {
        set_gpu_timers_enabled(enabled);
    }
});
```

</tabs?>

## {#flush-triggers} Flush 缓冲区并激活 trace 触发器

### Flush 线程缓冲区

Track events 先缓存在每线程的共享内存块中，然后才进入中央 trace 缓冲区。在崩溃处理程序退出前或停止短 trace 之前，请显式 Flush：

- 在 C 中，为事件添加 `PERFETTO_TE_FLUSH()`，或调用 `PerfettoTracingSessionFlushBlocking(session, 5000)`。
- 在 Rust 中，在事件上调用 `ctx.set_flush()`，或调用 `session.flush_blocking(Duration::from_secs(5))`。
- 在 Java 中，`Session.close()` 会在停止前以 5000 ms 超时自动 Flush。

<!-- TODO(sashwinbalaji): add support for a per-event flush() method on PerfettoTrackEventBuilder in dev.perfetto.sdk. -->

### 激活后台 trace 触发器

在环形缓冲区（"always-on"）tracing 中，`traced` 会把最近的事件保留在内存中。当应用激活一个命名触发器（例如一次卡顿帧）时，`traced` 会保存 trace：

<?tabs>

TAB: C

```c
// 通知任何正在监听 "slow-frame" 的活跃 session（有效期 5 秒）。
PerfettoProducerActivateTrigger("slow-frame", 5000);
```

TAB: Java

```java
// 在 Android framework 服务中，如果你需要知道本进程是否在没有拉起
// 外部 trigger 二进制的情况下初始化了系统后端，请检查 getAttemptedSystemRegistration()。
PerfettoTrace.activateTrigger("slow-frame", 5000);
```

TAB: Rust

```rust
Producer::activate_trigger("slow-frame", Duration::from_secs(5))?;
```

</tabs?>

在 `TraceConfig` 中匹配该触发器的 `trigger_config`：

```protobuf
trigger_config {
  trigger_mode: STOP_TRACING
  trigger_timeout_ms: 60000
  triggers {
    name: "slow-frame"
    stop_delay_ms: 1000
  }
}
```

## {#memory-tuning} 调优共享内存、时间戳与缓冲区耗尽策略

- 初始化生产者时，设置 `shmem_size_hint_kb`（4 KiB 的倍数，最大 32 MiB）以吸收高速突发流量。在 C 中设置 `args.shmem_size_hint_kb = 2048`，在 Rust 中使用 `.shmem_size_hint_kb(2048)`。在 Java 中，JNI 会设置固定的 1024 KiB 提示值。
- 要覆盖事件时间戳，在 C 中传入 `PERFETTO_TE_TIMESTAMP(ts)`（`PerfettoTeGetTimestamp()` 或自定义的 `{clock_id, ns}`），在 Rust 中使用 `ctx.set_timestamp(...)`。
- 对自定义数据源，在 `PerfettoDsParams` 上设置 `params.buffer_exhausted_policy`（或在 Rust 中使用 `.buffer_exhausted_policy(...)`）。可选 `DROP`（默认，从不阻塞）、`STALL_AND_DROP` 或 `STALL_AND_ABORT`（超时即崩溃，仅用于测试）。

<!-- TODO(sashwinbalaji): add support for configurable shmem_size_hint_kb and custom timestamps in dev.perfetto.sdk. -->

## {#android-policy} 在 Android 白名单之外启用 Java SDK tracing

在 Android framework（`com.android.internal.dev.perfetto.sdk`）和 libcore（`dalvik.system.dev.perfetto.sdk`）构建中，[`TracingPolicy`](https://github.com/google/perfetto/blob/main/src/android_sdk/java/main/dev/perfetto/sdk/TracingPolicy.java#L47-L55) 将 `PerfettoTrace.register(false)` 限制在一个白名单内。该名单包括 `system_server`、`com.android.systemui` 以及部分 Google 应用。

这可以在灰度期间防止未列入白名单的应用进程打开 producer socket 并启动 Perfetto 线程。在开发设备上启动你的进程之前，请覆盖该白名单：

```bash
# 选项 1：允许一份以逗号分隔的进程名列表
adb shell setprop persist.debug.perfetto.sdk_tracing_allowlist "com.example.myapp,com.example.service"

# 选项 2：允许设备上的所有进程
adb shell setprop persist.debug.perfetto.sdk_enable_tracing_all_apps true
```

在独立 / host-JVM 构建（`dev.perfetto.sdk`）以及进程内 session（`isBackendInProcess = true`）中，`TracingPolicy` 无条件允许注册。

JNI 注册不是致命错误。如果原生库加载失败（在 Ravenwood 或裁剪过的 host 环境下），`PerfettoTrace.register(...)` 会返回 `false`，SDK 调用会安全地变为 no-op。

WARNING: 如果 `TracingPolicy` 在 framework 或 libcore 构建中拒绝注册，JNI 会完成加载，但 `libperfetto_c` 仍处于未初始化状态。由于 `frameworks/base` 还可以通过 `Trace.nativeRegisterWithPerfetto()` 原生初始化生产者，`Category.register()` 没有 Java 层防护。当 `PerfettoTrace.register(...)` 返回 `false` 时，请跳过 `Category.register()`、`new Session(...)` 和 `activateTrigger(...)`，否则进程将以 `SIGILL` 中止。让类别保持未注册状态，事件调用会安全地变为 no-op。

## {#unit-testing} 编写自动化 trace 测试

使用进程内后端，让测试无需 `traced` 守护进程即可采集真实的 trace 字节。

<?tabs>

TAB: C

初始化 `PERFETTO_BACKEND_IN_PROCESS` 并启动 `PerfettoTracingSessionImpl`。运行你的代码，调用 `PerfettoTracingSessionStopBlocking`，再用 `PerfettoTracingSessionReadTraceBlocking` 读取 trace 字节。之后就可以检查数据包，或用 `trace_processor_shell` 查询它们。

TAB: Java

使用 `PerfettoTrace.registerWithDebugChecks(true)`，在 `beginProto`/`endProto` 不匹配或构建器被复用时以 `IllegalStateException` 失败。检查 `PerfettoTrackEventBuilder.getNativeAllocationStats()`，确保原生分配保持有界：

```java
if (!PerfettoTrace.registerWithDebugChecks(/* isBackendInProcess= */ true)) {
  return;
}
RENDERING.register();

Session session = new Session(/* isBackendInProcess= */ true, configBytes);
drawFrame(1, 60.0);
byte[] traceBytes = session.close();

// 用 Trace.parseFrom(traceBytes) 解析 traceBytes，或交给 trace_processor_shell。
var stats = PerfettoTrackEventBuilder.getNativeAllocationStats();
```

TAB: Rust

初始化 `Backends::IN_PROCESS`，打开 `TracingSession::in_process()?` 并运行你的代码。然后用 `PbDecoder` 解码数据包（参见 [/contrib/rust-sdk/perfetto/src/tracing_session.rs](/contrib/rust-sdk/perfetto/src/tracing_session.rs)）。

</tabs?>

## {#migrate-atrace} 从 ATrace 增量迁移且不产生重复 slice

当 Android 组件从 ATrace（`android.os.Trace` 或 `ATRACE_BEGIN`）迁移到 Perfetto C 或 Java SDK 时，已部署的配置会不一致：较旧的 trace 配置仍请求 ATrace 类别，较新的则请求 `track_event`。

要在不破坏旧配置、也不产生重复 slice 的前提下灰度上线：

1. 在同时采集 `linux.ftrace` 与 `track_event` 的配置中，把已迁移的类别在 `ftrace_config` 里与 `atrace_categories` 并列写入 `atrace_categories_prefer_sdk`。
2. `traced_probes` 仍会通过 `atrace` 启用所有请求的 `atrace_categories`，让未迁移的进程继续发出 ATrace 事件。如果每个请求某类别的活跃 session 都把它列入 `atrace_categories_prefer_sdk`，`FtraceConfigMuxer` 就会运行 `atrace --prefer_sdk <categories>`。双重插桩的进程随后会抑制旧的 ATrace 写入，改为通过 `track_event` 发出。
3. 如果任一并发的活跃 session 没有把该类别列入 `atrace_categories_prefer_sdk`，`FtraceConfigMuxer` 就会把它从 `--prefer_sdk` 中去掉。双重插桩的进程随后会回退到 ATrace，保证该 session 仍能收到事件。

```protobuf
data_sources {
  config {
    name: "linux.ftrace"
    ftrace_config {
      atrace_categories: "gfx"
      atrace_categories_prefer_sdk: "gfx"
    }
  }
}
data_sources {
  config {
    name: "track_event"
    track_event_config {
      enabled_categories: "gfx"
    }
  }
}
```

## {#migrate-cpp} 从 C++ SDK 迁移到 C SDK

两种 SDK 写入相同的 `track_event` protobuf 传输格式，因此可以一次迁移一个组件：

1. 把 `perfetto.h` / `perfetto.cc` 替换为 `perfetto_c.h` / `perfetto_c.cc`（或链接 `libperfetto_c`）。
2. 更新 `TrackEventConfig` 文件，显式列出 `enabled_categories`（C SDK 默认禁用未匹配的类别）。
3. 把 `PERFETTO_DEFINE_CATEGORIES` 替换为 X-macro 列表加 `PERFETTO_TE_CATEGORIES_DEFINE`。
4. 映射 `TRACE_EVENT` 与 `TRACE_COUNTER` 调用——参照[从 C++ SDK 迁移到 C SDK](/docs/instrumentation/cpp-sdk-migration-and-legacy.md)。
5. 在 `trace_processor_shell` 中检查发出的 slice、计数器和 flow。

## {#packaging} 打包与链接 C 和 Rust SDK

### C SDK：静态合并单文件 vs 共享库

- 静态合并单文件（默认）把 `perfetto_c.cc` 直接编译进你的二进制文件或静态库。在 Windows 上，请把调用方文件按 C++17 编译。
- 共享库构建（`libperfetto_c.so`、`.dylib` 或 `.dll`）需要两个宏。完整的 C ABI 稳定性目标定于 27Q1 末达成：
  - 编译构建 `libperfetto_c` 的目标文件时，定义 `PERFETTO_SDK_SHLIB_IMPLEMENTATION`。当定义了 `PERFETTO_SDK_SHLIB` 时，合并单文件 `perfetto_c.cc` 会自动设置该宏。
  - 编译动态链接的调用方时，定义 `PERFETTO_SDK_SHLIB`。在 Windows 上，这会把 `PERFETTO_SDK_EXPORT` 展开为 `dllimport`。
- 如需多机器 trace 合并，请在 `PerfettoProducerInProcessInit(backend_args)` 之前调用 `PerfettoProducerBackendInitArgsSetMachineId(backend_args, machine_id)`，并在 `TraceConfig` 中设置 `trace_all_machines: true`。

### 可选编解码器（`perfetto_sdk_config.h`）

合并单文件形式的 C 与 C++ SDK 默认不启用可选的压缩与正则库。把 `perfetto_sdk_config.h` 放到 include 路径即可启用（`build_config.h` 会通过 `__has_include` 检测到它）：

```c
// perfetto_sdk_config.h
#define PERFETTO_SDK_ENABLE_ZLIB 1  // optional
#define PERFETTO_SDK_ENABLE_ZSTD 1  // optional
#define PERFETTO_SDK_ENABLE_RE2  1  // optional
```

| 宏 | 链接选项 | 系统头文件 | 效果 |
| --- | --- | --- | --- |
| `PERFETTO_SDK_ENABLE_ZLIB` | `-lz` | `zlib.h` | 进程内后端上的 Deflate 压缩（`TraceConfig.compression { deflate {} }`） |
| `PERFETTO_SDK_ENABLE_ZSTD` | `-lzstd` | `zstd.h` | 进程内后端上的 Zstd 压缩（`TraceConfig.compression { zstd { level: N } }`） |
| `PERFETTO_SDK_ENABLE_RE2` | `-lre2` | `re2/re2.h` | 用 RE2 替换 `base::Regex` 中的 `std::regex`，加快配置匹配 |

在 Debian/Ubuntu 上安装 `zlib1g-dev`、`libzstd-dev` 或 `libre2-dev`；在 Fedora 上安装 `zlib-devel`、`libzstd-devel` 或 `re2-devel`。

<!-- TODO(sashwinbalaji): add support for machine_id directly on struct PerfettoProducerInitArgs in producer.h and compile-time strip macro PERFETTO_TE_DISABLE in te_macros.h. -->

### Rust SDK：Cargo 特性

- `vendored`（默认启用）编译并静态链接内置的 `perfetto_c`。
- `intrinsics`（可选，nightly Rust）在禁用快速路径上启用 `likely()` / `unlikely()` 分支预测提示。
- 外部 `libperfetto_c` 使用 `default-features = false` 配合 `PERFETTO_SYS_LIB_DIR` 与 `PERFETTO_SYS_INCLUDE_DIR`。

## 另请参阅

- [TrackEvent 配置与 SQL schema 参考](/docs/reference/track-event-config.md)
- [从 C++ SDK 迁移到 C SDK](/docs/instrumentation/cpp-sdk-migration-and-legacy.md)
- [tracing SDK 的工作原理](/docs/instrumentation/sdk-architecture.md)
