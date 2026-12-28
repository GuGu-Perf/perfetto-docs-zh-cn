# Java / Android SDK API 参考

NOTE: `dev.perfetto.sdk` 是官方的 Android Perfetto TrackEvent SDK，很快将取代 `atrace` 成为默认选项。下文的限制描述的是 `experimental_raw_proto_events`（正在成为默认传输格式）。对于自定义的非 TrackEvent 数据源，Android 平台服务目前使用 [`android.tracing.perfetto.DataSource`](https://cs.android.com/android/platform/superproject/main/+/main:frameworks/base/core/java/android/tracing/perfetto/DataSource.java)（位于 `frameworks/base`），后续计划将其迁入 Perfetto 仓库。

## {#variants} 打包与 jarjar 变体

`src/android_sdk/java/main/` 下的一棵 Java 源码树通过 jarjar 规则构建为三个变体。Kotlin 代码直接调用相同的类。

- 独立使用与 host 测试（`dev.perfetto.sdk`）
  - 原生库：`libperfetto_jni.so`。
  - 目标：Soong `perfetto_trace_lib`（`sdk_version: "35"`）、`perfetto_trace_lib_java`（`host_supported: true`）、GN `//src/android_sdk/java/main:perfetto_trace_lib`。
  - 不强制执行 `TracingPolicy` 白名单。
- Android framework 与 SystemUI（`com.android.internal.dev.perfetto.sdk`）
  - 原生库：`libperfetto_framework_jni.so`。
  - 目标：Soong `perfetto_trace_lib_framework_java`。
  - 对系统后端强制执行 `TracingPolicy` 白名单。
- Android libcore / ART（`dalvik.system.dev.perfetto.sdk`）
  - 原生库：静态 `libperfetto_libcore_jni`（`JNI_OnLoad_Perfetto`）。
  - 目标：Soong `perfetto_trace_lib_libcore_java` filegroup。
  - 对系统后端强制执行 `TracingPolicy` 白名单。

## {#perfetto-trace} PerfettoTrace

### 注册、触发器与 UUID / flow 辅助方法

| 方法 | 说明 |
| --- | --- |
| `register(boolean isBackendInProcess)` | 返回 `boolean`。在 `std::call_once` 原生守卫下，以 1024 KiB 共享内存提示初始化进程内（`true`）或系统（`false`）后端。若 JNI 加载失败或 TracingPolicy 拒绝系统访问，返回 `false`。当它返回 `false` 时，不要调用 Category.register、`new Session` 或 activateTrigger。 |
| `registerWithDebugChecks(boolean isBackendInProcess)` | 与 register 相同，另加 Java 侧的 builder 误用检查（`IllegalStateException` / `IllegalArgumentException`）与原生内存分配跟踪。 |
| `getAttemptedSystemRegistration()` | 若 `register(false)` 通过了 policy 与 JNI 检查并已启动异步系统注册，返回 `true`。 |
| `activateTrigger(String triggerName, int ttlMs)` | 在已初始化的后端上激活一个命名触发器。若 JNI 加载失败则为 no-op。在 register 返回 `true` 之前调用会以 `SIGILL` 中止。 |
| `getFlowId()` | 返回进程内唯一的原子 `int` flow ID。 |
| `getGlobalTrackUuid()` | 返回 `0L`。 |
| `getProcessTrackUuid()` | 返回缓存的 64 位进程 track UUID（失败时返回 `0L`）。 |
| `getThreadTrackUuid(long tid)` | 返回 `getProcessTrackUuid() ^ (int) tid`。 |

<!-- TODO(sashwinbalaji): add support for configuring shmem_size_hint_kb and enabling both in-process and system backends in PerfettoTrace.register(). -->

### 事件 builder 入口

每个入口都返回一个 `PerfettoTrackEventBuilder`。每条链都以 `.emit()` 结束。

| 方法 | 签名 |
| --- | --- |
| `begin` | `PerfettoTrackEventBuilder begin(Category category, String eventName)` |
| `end` | `PerfettoTrackEventBuilder end(Category category)` |
| `instant` | `PerfettoTrackEventBuilder instant(Category category, String eventName)` |
| `counter` (long) | `counter(Category category, long value)` / `counter(Category category, long value, @CompileTimeConstant String trackName)` |
| `counterWithDynamicName` (long) | `counterWithDynamicName(Category category, long value, String trackName)` |
| `counter` (double) | `counter(Category category, double value)` / `counter(Category category, double value, @CompileTimeConstant String trackName)` |
| `counterWithDynamicName` (double) | `counterWithDynamicName(Category category, double value, String trackName)` |
| `state` | `state(Category category, String value, @CompileTimeConstant String trackName)`（`null` 或 `""` 清除回空闲状态） |
| `stateWithDynamicName` | `stateWithDynamicName(Category category, String value, String trackName)` |
| `expensiveDebugCallStack` | `expensiveDebugCallStack(Category category, String eventName, StackTraceElement[] stackTrace)` |
| `expensiveDebugCallStack` (weighted) | `expensiveDebugCallStack(Category category, String eventName, StackTraceElement[] stackTrace, double callstackWeight)` |

## {#category} PerfettoTrace.Category

| 成员 | 说明 |
| --- | --- |
| `Category(String name[, List<String> tags])` | 创建一个类别描述符，此时尚未在原生层注册。 |
| `register()` | 同步方法。分配并注册原生类别，附加 PerfettoNativeMemoryCleaner，并返回 `this`。在 `PerfettoTrace.register(...)` 返回 `true`（或 frameworks/base 中的原生 producer init）之前调用，会在 FailUninitialized 中以 `SIGILL` 中止。 |
| `unregister()` | 同步方法。注销原生类别并返回 `this`。 |
| `isEnabled()` | 若已注册且被至少一个活跃 session 启用，返回 `true`。 |
| `isRegistered()` | 当前已注册时返回 `true`。 |
| `getName()` / `getTags()` / `getPtr()` | 类别名、tag 列表与原生指针的访问器。 |

<!-- TODO(sashwinbalaji): add support for category description, dynamic categories, and category enable/disable callbacks on PerfettoTrace.Category. -->

## {#session} PerfettoTrace.Session

面向测试与自包含的 trace 采集。

| 成员 | 说明 |
| --- | --- |
| `Session(boolean isBackendInProcess, byte[] config)` | 使用序列化的 TraceConfig 字节设置并启动一个 session。若 JNI 加载失败，返回一个 no-op session。在 `PerfettoTrace.register(...)` 返回 `true` 之前调用会以 `SIGILL` 中止。 |
| `close()` | 同步方法。刷新（5000 ms 超时）、停止 session、读取 trace 字节、销毁原生 session，并返回 `byte[]`。若已关闭则抛出 `IllegalStateException`。 |

## {#builder} PerfettoTrackEventBuilder

Builder 实例按线程池化（`ThreadLocal` 深度 2）。切勿跨调用保存 builder，也不要在同一实例上调用两次 `.emit()`。

### 调试参数、Counter、flow 与关联 ID

| 方法 | 说明 |
| --- | --- |
| `emit()` | 发射事件，并将 builder 归还到线程本地池。 |
| `addArg(String name, long\|double\|boolean\|String val)` | 追加一个 DebugAnnotation。 |
| `setCounter(long\|double val)` | 为 Counter 事件设置数值。 |
| `addFlow(long id)` | 进程范围的 flow（`id ^ getProcessTrackUuid()`）。`setFlow` 已弃用。 |
| `addTerminatingFlow(long id)` | 进程范围的终止 flow。`setTerminatingFlow` 已弃用。 |
| `setCorrelationId(long id)` / `setCorrelationId(String id)` | 设置 `TrackEvent.correlation_id` 或 `correlation_id_str`。 |

<!-- TODO(sashwinbalaji): add support for global flows, custom timestamps, uint64/pointer args, and per-event flush() on PerfettoTrackEventBuilder. -->

### Track 选择

不带 `WithDynamicName` 的方法会用 `@CompileTimeConstant` 标注 `name`，并填充 `TrackDescriptor.static_name`（字段 10）。`*WithDynamicName` 方法填充 `TrackDescriptor.name`（字段 2）。

| 方法 | 说明 |
| --- | --- |
| `usingTrack(PerfettoTrack track)` | 将 slice 或瞬时事件发射到一个不可变的嵌套 PerfettoTrack 上。不要把 PerfettoTrack 传给 Counter 事件（样本会被静默丢弃）。 |
| `usingNamedTrack(long id, String name, long parentUuid)` | `parentUuid` 之下的命名 slice track（另有 `WithDynamicName` 重载）。 |
| `usingProcessNamedTrack(long id, String name)` | 进程范围的命名 track（另有 `WithDynamicName`）。 |
| `usingThreadNamedTrack(long id, String name, long tid)` | 线程范围的命名 track（另有 `WithDynamicName`）。 |
| `usingCounterTrack(long parentUuid, String name)` | `parentUuid` 之下的 counter track（另有 `WithDynamicName`）。 |
| `usingProcessCounterTrack(String name)` | 进程范围的 counter track（另有 `WithDynamicName`）。 |
| `usingThreadCounterTrack(long tid, String name)` | 线程范围的 counter track（另有 `WithDynamicName`）。 |
| `usingStateTrack(long parentUuid, String name)` | `parentUuid` 之下的 state track（另有 `WithDynamicName`）。 |
| `usingProcessStateTrack(String name)` | 进程范围的 state track（另有 `WithDynamicName`）。 |

<!-- TODO(sashwinbalaji): add support for usingThreadStateTrack and custom CounterDescriptor options (unit, unit_name, unit_multiplier, is_incremental, y_axis_share_key) in PerfettoTrackEventBuilder.java. -->

### 类型化 protobuf 字段与诊断

| 方法 | 说明 |
| --- | --- |
| `beginProto()` / `endProto()` | 在事件上打开并关闭一个 proto 字段块。 |
| `beginNested(long id)` / `endNested()` | 打开并关闭一个嵌套子消息（最大深度 64）。 |
| `addField(long id, val)` | 写入一个类型化字段（`long`、`boolean`、`double`、`String` 或 `byte[]`）。接受普通 protobuf 字段编号或 Android ProtoStream 64 位 ID（会掩码 `(int) id`）。 |
| `getNativeAllocationStats()` | 静态方法。返回 `PerfettoNativeMemoryCleaner.AllocationStats` 单例。当通过 `registerWithDebugChecks(...)` 启用 debug 检查时，会记录计数。 |

`PerfettoNativeMemoryCleaner.AllocationStats` 暴露 `getAllocCountForTarget(String)`、`getFreeCountForTarget(String)`（未跟踪时二者都抛出 `IllegalArgumentException`）、`reset()` 与 `reportStats()`。

## {#track} PerfettoTrack

指向单个或嵌套命名 track 的不可变线程安全句柄。将句柄保存在 `static final` 字段中，以避免每次事件的分配。

| 方法 / 常量 | 说明 |
| --- | --- |
| `PerfettoTrack.process(name)` | 根植于进程 track 之下（`@CompileTimeConstant` 名称）。 |
| `PerfettoTrack.thread(name)` | 根植于发射事件的线程 track 之下。 |
| `PerfettoTrack.global(name)` | 根植于全局作用域（`0`）。 |
| `child([long id,] name)` | 返回 `this` 之下的一个新子 track。 |
| `setChildOrdering(int)` | 接受 `CHILD_ORDERING_{UNKNOWN=0, LEXICOGRAPHIC=1, CHRONOLOGICAL=2, EXPLICIT=3}`。 |
| `setSiblingOrderRank(int rank)` | 同级之间的显式排序（`EXPLICIT` 下数值小者靠前）。 |
| `setSiblingMergeBehavior(int)` | 接受 `SIBLING_MERGE_BEHAVIOR_{UNSPECIFIED=0, BY_TRACK_NAME=1, NONE=2, BY_SIBLING_MERGE_KEY=3}`。 |
| `setSiblingMergeKey(long\|String key)` | 显式合并键。`long` 与 `String` 字段互斥，设置其中一个会清除另一个。 |

## {#policy} 初始化契约与 Android TracingPolicy

[`TracingPolicy`](https://github.com/google/perfetto/blob/main/src/android_sdk/java/main/dev/perfetto/sdk/TracingPolicy.java) 与 `PerfettoNativeLibrary` 都是 package-private 的内部类。务必检查 `PerfettoTrace.register(...)` 或 `registerWithDebugChecks(...)` 返回的布尔值：

- 若 JNI 加载失败，原生方法未绑定，`register(...)` 返回 `false`，`Category.register()`、`new Session(...)` 与 `activateTrigger(...)` 会短路为 no-op。
- 若 JNI 已加载但 `TracingPolicy` 拒绝了系统访问，`libperfetto_c` 保持未初始化。此时调用 `Category.register()`、`new Session(...)` 或 `activateTrigger(...)` 会在 `FailUninitialized()` 中以 `SIGILL` 中止 JVM。跳过 `Category.register()` 会让 `mPtr == 0`，事件发射会安全地返回 no-op builder。

在 framework 与 libcore 变体中（仅 `isBackendInProcess = false`）：

- 内置 [`ALLOWLIST`](https://github.com/google/perfetto/blob/main/src/android_sdk/java/main/dev/perfetto/sdk/TracingPolicy.java#L47-L55)：`system_server`、`com.android.systemui`、`com.google.android.youtube` 与 `com.google.android.googlequicksearchbox`（`:googleapp`、`:search`、`:interactor`）。
- 系统属性覆盖（通过 `android.os.SystemProperties` 反射读取）：
  - `persist.debug.perfetto.sdk_enable_tracing_all_apps`（`boolean`）：启用所有进程。
  - `persist.debug.perfetto.sdk_tracing_allowlist`（`String`）：以逗号分隔的额外进程名列表。

## {#limits} 传输格式限制、字符串编码与 debug 检查

以下细节描述 `experimental_raw_proto_events`（正在成为 Java 默认传输格式）：

| 属性 | 行为 |
| --- | --- |
| 事件名 | 内联编码（不做按线程的 interning）。 |
| 缓冲区大小 | 初始 256 B，在 Android bootclasspath 上通过 `VMRuntime` 最多保留 16 KiB 的 non-movable 数组，事件大小上限 1 MiB。 |
| 最大嵌套 proto 深度 | 64 层。 |
| 字符串编码 | Java 中的 Latin-1 快速路径（`<= U+00FF` 编码为单字节，`> U+00FF` 变为 `'?'`，在 `'\0'` 处截断）。类别名与触发器名使用 JNI UTF-8。 |
| 支持的 proto wire type | `varint`、`fixed64`（`double`）、`length-delimited`（`string`、`bytes`、`nested`）。 |

启用 `PerfettoTrace.registerWithDebugChecks(...)` 后，builder 误用会立即抛出异常，而不是静默丢弃事件：

- 在 `.emit()` 之后复用 builder -> `IllegalStateException`。
- 在 `beginProto` / `endProto` 之外调用 `addField` / `beginNested` -> `IllegalStateException`。
- 在 `beginProto` / `endProto` 之内调用 `addArg` / `using*` -> `IllegalStateException`。
- 不匹配的 `endProto()` 或 `endNested()` -> `IllegalStateException`。
- 超过 1 MiB、嵌套深度 64 或无效的 protobuf 字段编号（`<= 0` 或 `> 0x1fffffff`）-> `IllegalArgumentException`。
