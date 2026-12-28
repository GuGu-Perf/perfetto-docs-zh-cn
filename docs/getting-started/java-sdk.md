# 使用 Java SDK（Android）采集 trace

Perfetto Java SDK（`dev.perfetto.sdk`）是官方的 Android Perfetto Tracing SDK。它通过 JNI 封装 C SDK，为一系列 Android 平台服务（ActivityManagerService、WindowManagerService、Looper、View 和 SystemUI）提供 Tracing 能力。

它即将取代 `atrace`，成为默认的 Android 平台 Tracing 路径。预编码的 Java protobuf 输出（`experimental_raw_proto_events`）将成为默认的传输格式。

NOTE: 此 SDK 面向 Android 平台代码（framework、SystemUI、libcore）以及独立的 JNI 或宿主 JVM 测试。Kotlin 可以直接调用同样的类。对于 Play Store 应用，请使用 [`androidx.tracing`](https://developer.android.com/jetpack/androidx/releases/tracing)。对于自定义的非 TrackEvent 数据源，Android 平台代码使用 [`android.tracing.perfetto.DataSource`](https://cs.android.com/android/platform/superproject/main/+/main:frameworks/base/core/java/android/tracing/perfetto/DataSource.java)（位于 `frameworks/base` 中）。该类后续将迁移到 Perfetto 仓库。

在本教程中，你将采集一个 trace 并在 Perfetto UI 中查看它：

![Perfetto UI 中的 Java SDK trace：展示了 DrawFrame、Framerate counter、带 flow 的 RenderPipeline track 以及 RendererState](/docs/images/sdk/java-sdk-tutorial-ui.png)

## 第 1 步：添加依赖与 import 语句

Java SDK 只编译一次，并根据代码的运行位置被 jarjar 重新打包为三种包变体。请选择与你的构建环境相符的标签页。

<?tabs>

TAB: Android 平台（Soong）

在 `frameworks/base` 或 SystemUI 中，依赖 `perfetto_trace_lib_framework_java`（或直接使用 framework 的 bootclasspath 类）。包前缀会被 jarjar 重写为 `com.android.internal.dev.perfetto.sdk`：

```java
import com.android.internal.dev.perfetto.sdk.PerfettoTrace;
import com.android.internal.dev.perfetto.sdk.PerfettoTrace.Category;
import com.android.internal.dev.perfetto.sdk.PerfettoTrack;
```

在 `libcore` 中，Soong 的 source filegroup 目标是 `perfetto_trace_lib_libcore_java`，jarjar 前缀为 `dalvik.system.dev.perfetto.sdk`。

TAB: 独立 / 宿主 JVM 测试

当你通过 `tools/run_android_sdk_host_test` 或 `perfetto_trace_lib` 针对 Perfetto 仓库构建时，使用 `dev.perfetto.sdk`：

```java
import dev.perfetto.sdk.PerfettoTrace;
import dev.perfetto.sdk.PerfettoTrace.Category;
import dev.perfetto.sdk.PerfettoTrace.Session;
import dev.perfetto.sdk.PerfettoTrack;
```

</tabs?>

NOTE: 在 framework 和 libcore 构建中，[`TracingPolicy`](https://github.com/google/perfetto/blob/main/src/android_sdk/java/main/dev/perfetto/sdk/TracingPolicy.java#L47-L55) 会将系统后端限制为 `system_server` 和 `com.android.systemui` 等核心进程。要在其他进程中本地测试，请在启动进程前覆盖允许列表：
`adb shell setprop persist.debug.perfetto.sdk_enable_tracing_all_apps true`

## 第 2 步：注册 SDK、类别与 track

在进程启动时注册一次 Perfetto。注册每个 `Category`，并为嵌套的 track 层级结构定义可复用的 `static final PerfettoTrack` 句柄。

```java
public class FrameRenderer {
  private static final Category RENDERING = new Category("rendering");

  // 可复用的嵌套 track 层级结构，采用显式子项排序：
  // 无论事件顺序如何，GPU（rank 1）始终显示在 CPU（rank 2）上方。
  private static final PerfettoTrack RENDER_PIPELINE =
      PerfettoTrack.process("RenderPipeline")
          .setChildOrdering(PerfettoTrack.CHILD_ORDERING_EXPLICIT);
  private static final PerfettoTrack GPU_TRACK =
      RENDER_PIPELINE.child("GPU").setSiblingOrderRank(1);
  private static final PerfettoTrack CPU_TRACK =
      RENDER_PIPELINE.child("CPU").setSiblingOrderRank(2);

  public static boolean initTracing(boolean inProcess) {
    // 当 JNI 原生实现不可用或 TracingPolicy 拒绝访问时，安全地返回 false。
    if (!PerfettoTrace.register(inProcess)) {
      return false;
    }
    RENDERING.register();
    return true;
  }
}
```

在调用任何其他注册 API 或 session API 之前，务必检查 `PerfettoTrace.register(...)` 返回的布尔值：

- 如果 `register(...)` 返回 `false`（JNI 加载失败，或 `TracingPolicy` 拒绝了系统后端访问），请跳过 `Category.register()`、`new PerfettoTrace.Session(...)` 和 `PerfettoTrace.activateTrigger(...)`。
  - 当 JNI 已加载但 `TracingPolicy` 拒绝访问时，`libperfetto_c` 会保持未初始化，此时调用这些方法会在 `FailUninitialized()` 中以 `SIGILL` 中止进程。
- 跳过 `RENDERING.register()` 会使 `mPtr == 0` 保持不变；随后对 `begin`、`end`、`instant`、`counter`、`state` 和 `expensiveDebugCallStack` 的调用都会返回 `NO_OP_BUILDER`，并安全地空操作。

## 第 3 步：发出 slice、counter、state、flow 与调用栈

Java 没有 RAII 析构函数，因此要用 `try` / `finally` 将 slice 主体包裹在 `PerfettoTrace.begin(...)` 与 `PerfettoTrace.end(...)` 周围。否则一旦抛出异常，`end()` 会被跳过，在该线程的栈上留下一个未闭合的 slice。每条事件链都以 `.emit()` 结束。

```java
  private static void measureLayout(int viewCount) {
    PerfettoTrace.begin(RENDERING, "MeasureLayout")
        .addArg("view_count", viewCount)
        .emit();
    try {
      doLayoutWork();
    } finally {
      PerfettoTrace.end(RENDERING).emit();
    }
  }

  private static void submitGpuWork(int frameId, int flowId) {
    PerfettoTrace.begin(RENDERING, "SubmitGpuCommands")
        .usingTrack(GPU_TRACK)
        .addArg("frame_id", frameId)
        .addTerminatingFlow(flowId)
        .setCorrelationId(frameId)
        .emit();
    try {
      doGpuSubmit();
    } finally {
      PerfettoTrace.end(RENDERING).usingTrack(GPU_TRACK).emit();
    }
  }

  private static void allocateTexture(int frameId) {
    // 低频诊断调用栈，按分配字节数加权。
    PerfettoTrace.expensiveDebugCallStack(
            RENDERING,
            "TextureAlloc",
            Thread.currentThread().getStackTrace(),
            4096.0 * frameId)
        .addArg("frame_id", frameId)
        .emit();
  }

  public static void drawFrame(int frameId, double fps) {
    int flowId = PerfettoTrace.getFlowId();

    PerfettoTrace.begin(RENDERING, "PrepareFrame")
        .usingTrack(CPU_TRACK)
        .addArg("frame_id", frameId)
        .addFlow(flowId)
        .setCorrelationId(frameId)
        .emit();
    try {
      measureLayout(18 + frameId * 4);
      allocateTexture(frameId);
    } finally {
      PerfettoTrace.end(RENDERING).usingTrack(CPU_TRACK).emit();
    }

    PerfettoTrace.begin(RENDERING, "DrawFrame")
        .addArg("frame_id", frameId)
        .addArg("surface", "MainSurface")
        .setCorrelationId(frameId)
        .emit();
    try {
      submitGpuWork(frameId, flowId);
      PerfettoTrace.counter(RENDERING, fps, "Framerate").emit();
    } finally {
      PerfettoTrace.end(RENDERING).emit();
    }
  }
```

使用 `PerfettoTrace.state(...)` 表示离散的组件状态。传入 `null` 可将对应的状态轨道清除回空闲状态：

```java
double[] fpsSamples = {59.4, 60.0, 58.8};
PerfettoTrace.state(RENDERING, "WARMING_UP", "RendererState").emit();
warmUp();
PerfettoTrace.state(RENDERING, "RENDERING", "RendererState").emit();
for (int frame = 1; frame <= 3; frame++) {
  drawFrame(frame, fpsSamples[frame - 1]);
}
PerfettoTrace.state(RENDERING, null, "RendererState").emit();
```

## 第 4 步：采集 trace

在 Android 上，你可以使用 `adb shell perfetto` 采集 trace。在测试或独立的 JVM 进程中，则使用 `PerfettoTrace.Session` 自我采集。

<?tabs>

TAB: 在 Android 设备上（adb shell perfetto）

当你的服务使用 `PerfettoTrace.register(/* isBackendInProcess= */ false)` 时，可记录一条系统 trace，并为 `"rendering"` 启用 `track_event`：

```bash
adb shell perfetto \
  -c - --txt \
  -o /data/misc/perfetto-traces/java_tutorial.pftrace << 'EOF'
buffers: {
  size_kb: 8192
}
data_sources: {
  config {
    name: "track_event"
    track_event_config {
      enabled_categories: "rendering"
    }
  }
}
duration_ms: 5000
EOF

adb pull /data/misc/perfetto-traces/java_tutorial.pftrace .
```

TAB: 在测试中自我采集（PerfettoTrace.Session）

在独立的 JVM 或 instrumentation 测试中，以 `isBackendInProcess = true` 注册（或使用 `registerWithDebugChecks(true)` 捕捉不匹配的 builder 调用）。将工作负载包裹在一个 `PerfettoTrace.Session` 中：

```java
import java.nio.file.Files;
import java.nio.file.Path;
import perfetto.protos.DataSourceConfigOuterClass.DataSourceConfig;
import perfetto.protos.TraceConfigOuterClass.TraceConfig;
import perfetto.protos.TrackEventConfigOuterClass.TrackEventConfig;

if (!PerfettoTrace.registerWithDebugChecks(/* isBackendInProcess= */ true)) {
  return;
}
RENDERING.register();

TraceConfig config =
    TraceConfig.newBuilder()
        .addBuffers(TraceConfig.BufferConfig.newBuilder().setSizeKb(1024))
        .addDataSources(
            TraceConfig.DataSource.newBuilder()
                .setConfig(
                    DataSourceConfig.newBuilder()
                        .setName("track_event")
                        .setTrackEventConfig(
                            TrackEventConfig.newBuilder()
                                .addEnabledCategories("rendering"))))
        .build();

Session session = new Session(/* isBackendInProcess= */ true, config.toByteArray());
// ... 运行工作负载 ...
byte[] traceBytes = session.close();
Files.write(Path.of("java_tutorial.pftrace"), traceBytes);
```

要在 Perfetto checkout 中运行 SDK 自带的宿主 JVM 测试套件：

```bash
tools/install-build-deps --java-sdk
JAVA_HOME=/path/to/jdk tools/run_android_sdk_host_test
```

</tabs?>

## 第 5 步：在 Perfetto UI 中查看 trace

将 `java_tutorial.pftrace` 拖入 [https://ui.perfetto.dev](https://ui.perfetto.dev)，然后展开你的进程分组。你会看到：

- `MeasureLayout`、`TextureAlloc`（instant chevron）和 `DrawFrame` 出现在线程 track 上。
- `Framerate` 绘制为计数器轨道（`59.4`、`60.0`、`58.8`）。
- `RenderPipeline` 中 `GPU` 依据 `setSiblingOrderRank` 排在 `CPU` 上方，还有一条从 `PrepareFrame` 指向 `SubmitGpuCommands` 的红色 flow 箭头。
- `RendererState` 依次显示 `WARMING_UP` 与 `RENDERING`。
- 点击 `TextureAlloc` 瞬时事件，会在 Callstack 卡片中显示其捕获的 Java 堆栈：

![在 Perfetto UI 中选中 Java SDK 的 TextureAlloc 瞬时事件，Callstack 面板显示捕获的 Java 堆栈帧](/docs/images/sdk/java-callstack-ui.png)

## 第 6 步：使用 Trace Processor 查询 trace

使用 `trace_processor_shell` 检查 slice、关联 ID、counter、flow 以及捕获的 Java 调用栈帧：

```bash
trace_processor_shell -Q "
SELECT
  t.name AS track_name,
  s.name,
  ROUND(s.dur / 1e6, 2) AS dur_ms,
  EXTRACT_ARG(s.arg_set_id, 'debug.frame_id') AS frame_id,
  EXTRACT_ARG(s.arg_set_id, 'correlation_id') AS corr_id
FROM slice s
JOIN track t ON s.track_id = t.id
ORDER BY s.ts;
" java_tutorial.pftrace
```

示例输出（显示了三帧中的前两帧）：

```text
track_name  name               dur_ms  frame_id  corr_id
CPU         PrepareFrame       4.35    1         tp:#1
[NULL]      MeasureLayout      3.14    [NULL]    [NULL]
[NULL]      TextureAlloc       0.00    1         [NULL]
[NULL]      DrawFrame          6.42    1         tp:#1
GPU         SubmitGpuCommands  4.12    1         tp:#1
CPU         PrepareFrame       3.28    2         tp:#2
[NULL]      MeasureLayout      3.06    [NULL]    [NULL]
[NULL]      TextureAlloc       0.00    2         [NULL]
[NULL]      DrawFrame          6.26    2         tp:#2
GPU         SubmitGpuCommands  4.13    2         tp:#2
...
```

查询捕获到的状态转换与 Java 调用栈帧：

```sql
SELECT t.name AS track_name, s.value, ROUND(s.dur / 1e6, 2) AS dur_ms
FROM state s
JOIN track t ON s.track_id = t.id
WHERE s.value != ''
ORDER BY s.ts;

SELECT name, COUNT(*) AS frames
FROM stack_profile_frame
WHERE name LIKE '%FrameRenderer%'
GROUP BY name;
```

示例输出：

```text
track_name     value       dur_ms
RendererState  WARMING_UP  6.76
RendererState  RENDERING   39.50

name                           frames
FrameRenderer.allocateTexture  1
FrameRenderer.drawFrame        1
FrameRenderer.main             1
```

## 下一步

- 比较全部四种 Android Java Tracing API，以及实验室延迟数据与 `atrace` 的对比，参见 [Android Java Tracing API 对比](/docs/instrumentation/choosing-an-sdk.md#android-java-options)。
- 了解[类型化 proto 字段](/docs/instrumentation/custom-data-sources-and-protos.md#typed-proto-fields)、[counter 与 state](/docs/instrumentation/counters-and-states.md)以及[自定义 track 与 flow](/docs/instrumentation/tracks-flows-and-correlation.md)的实战用法。
- 阅读[tracing SDK 的工作原理](/docs/instrumentation/sdk-architecture.md#java-internals)，理解零 GC 对象池以及 `experimental_raw_proto_events`（即将成为 Java 的默认传输格式）。
- 在 [Java / Android SDK API 参考](/docs/reference/java-sdk-api.md)中查阅每个类、方法与限制。
