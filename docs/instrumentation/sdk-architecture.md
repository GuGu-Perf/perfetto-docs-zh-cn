# tracing SDK 的工作原理

## {#producers-and-backends} 生产者、后端与共享内存

每个经过插桩的进程都作为一个 Perfetto 生产者运行，把 protobuf `TracePacket` 消息写入共享内存缓冲区（SMB），无需为每个事件付出系统调用或 IPC。后台线程把完成的块提交给 tracing 服务，再由服务把它们复制到中央 trace 缓冲区。

完整的 producer/service/consumer 协议与缓冲区生命周期请参阅 [基于 Service 的模型](/docs/concepts/service-model.md)、[缓冲区和数据流](/docs/concepts/buffers.md)以及 [API 和 ABI 接口](/docs/design-docs/api-and-abi.md)。

从 SDK 调用方的角度看，这两种后端发出相同的传输格式，区别仅在于 tracing 服务所在的位置：

- **进程内模式**在你进程内的一个内部线程上运行该服务，因此应用无需守护进程或额外的 OS 权限即可控制 session 并读取 trace 字节。
- **系统模式**通过只写的 producer socket（在 Windows 上则是 TCP 加命名共享内存）连接到 `traced`。生产者无法从 `traced` 回读 trace 数据，从而保持进程之间相互隔离。

## {#protocol-evolution} 协议演进：tracing v2 与 TraceBufferV3

经典的 v1 共享内存协议对线程较少的进程工作良好。要把它扩展到 Android `system_server` 这类进程（200 到 1,000 个线程），会遇到四个限制：

1. 每个线程为每个数据源实例占用一个 4 KiB 的块，并一直持有到块填满或线程退出。在 256 KiB 的 SMB 中，64 个线程各写一个事件就可能耗尽缓冲区，而此时缓冲区大部分仍是空的。
2. 进程内的所有数据源共享同一个 SMB。当 `TraceConfig` 把快照路由到不同的中央缓冲区时，正在转储大型快照的线程仍可能让其他线程饿死。
3. 环形缓冲区的回绕可能丢弃先前定义了驻留字符串 ID 的数据包，迫使配置去猜测周期性的 `clear_period_ms` 间隔。
4. protobuf 子消息带有长度前缀，因此跨多个块的数据包在最终长度确定后，还需要通过 IPC 发出事后补丁请求。

近期的协议工作在三个层面解决这些限制：

- tracing v2（`src/tracing/v2/`，按数据源用 `experimental_tracing_v2` 启用）用无锁共享环形缓冲区中更小的可回收块（默认 256 B，最大 64 KiB）取代固定的每线程 4 KiB 块。
  - `TraceWriterV2Impl` 以无锁方式占用并发布片段，把嵌套消息编码为 protobuf group（`SGROUP`/`EGROUP`）以避免 IPC 长度补丁，并用 `kFlagDataLoss` 标记被丢弃的块。
  - 参见 [RFC-0046: Tracing v2 shared ring buffer ABI](https://github.com/google/perfetto/discussions/7120)与 [RFC-0014](https://github.com/google/perfetto/discussions/4508)。
- TraceBufferV3（`src/tracing/service/trace_buffer_v3.h`，通过 `BufferConfig.buffer_type.v3` 启用）把数据包打包成 `traced` 中央环形缓冲区中经 zstd 压缩的捆，在不做每线程驻留的情况下压缩跨线程的重复字符串。参见 [RFC-0050: TBv3](https://github.com/google/perfetto/discussions/7838)。
- Java 侧的原始 proto 编码（`experimental_raw_proto_events`，很快成为默认传输格式）把 `TrackEvent` 字节写入可复用的不可移动字节数组。它通过 `@CriticalNative` 每个事件只穿越一次 JNI，并与 TraceBufferV3 压缩天然契合。

## {#fast-path} 为什么禁用的 trace point 几乎零开销

当没有 session 启用某个类别时，trace point 必须几乎不做任何工作。在 C SDK 中，`PERFETTO_TE(cat, ...)` 展开为一个由单次 relaxed 原子加载保护的三元表达式：

```c
PERFETTO_UNLIKELY(
    PERFETTO_ATOMIC_LOAD_EXPLICIT((cat).enabled, PERFETTO_MEMORY_ORDER_RELAXED))
    ? (PerfettoTeHlEmitImpl((cat).impl, ...), 0)
    : 0
```

当类别关闭时，false 分支会完全跳过参数求值，`PERFETTO_TE` 内部的表达式不会运行。在原生侧，每线程的 `TracingTLS` 会在第一个活跃事件上惰性分配。`libperfetto_c` 为每个线程保留一个缓存的根 TLS 指针，而不是 32 槽的静态 TLS 数组。

## {#benchmarks} 基准测试

即将推出。我们仍在优化 C 和 Java SDK 的热路径，等数据稳定后会在此加入可复现的微基准测试表格。

Android `TracePerfTest` 的运行结果比较了 Java SDK 与 `atrace` 在 Pixel 8、Pixel 9 Pro XL 和 Pixel 10 Pro 上的表现（延迟低 67% 到 75%）。参见 [Android Java tracing API 对比](/docs/instrumentation/choosing-an-sdk.md#android-java-options)。

<!-- TODO(sashwinbalaji): add verified C SDK vs C++ SDK (perfetto_benchmarks) and Java SDK (PerfettoTraceBenchmark) microbenchmark tables after hot-path optimizations land. -->

## {#c-sdk-layers} C SDK 的三层结构与 ABI 边界

C SDK 把 `include/perfetto/public/*.h` 中的仅头文件内联包装（编译进调用方）与 `include/perfetto/public/abi/*.h` 中的 `PERFETTO_SDK_EXPORT` 函数（由 `libperfetto_c` 导出）分离开来。完整的 C ABI 稳定性目标定于 27Q1 末达成。

```mermaid
flowchart TB
    Callers["App code / Rust SDK / Java JNI"]
    subgraph Headers["Header-only inline wrappers (include/perfetto/public/*.h)"]
      HL["High-level macros (te_macros.h, te_category_macros.h)"]
      LL["Low-level TrackEvent helpers (track_event.h)"]
      DS["Custom DataSource & ProtoZero C (data_source.h, pb_msg.h, *.pzc.h)"]
    end
    subgraph ABI["C ABI boundary (include/perfetto/public/abi/*.h -> libperfetto_c, stability targeted end of 27Q1)"]
      HLABI["PerfettoTeHlEmitImpl / PerfettoTeHlEmitRawProtoImpl"]
      LLABI["PerfettoTeLlImplBegin / Next / Intern"]
      DSABI["PerfettoDsImpl* / PerfettoProducer* / PerfettoTracingSession*"]
    end
    Callers --> HL & LL & DS
    HL --> HLABI
    LL --> LLABI
    DS --> DSABI
```

1. 高层 TrackEvent API（`te_macros.h`）是大多数应用代码和语言绑定调用的接口。它把事件参数打包进栈上结构体并调用 `PerfettoTeHlEmitImpl`。该函数只读一次时钟、只扫描一遍 extra，发出 track 描述符，并把数据包写入匹配的 session。
2. 当你需要自定义驻留或手动布局数据包时，可使用低层 TrackEvent API（`PerfettoTeLl*`）。它暴露每 session 迭代器、`InternContext` 以及原生的 ProtoZero C `TracePacket` 写入器。
3. 自定义 DataSource 与 ProtoZero C（`data_source.h`、`pb_msg.h`、`*.pzc.h`）暴露数据源生命周期回调、线程局部与增量状态，以及零分配的 protobuf 编解码。

## {#track-uuids} track 层级与确定性 UUID 推导

Perfetto 中的每个 track 都有一个 64 位 UUID。描述符可以由任意线程按任意顺序发出。因此 C、Java 和 Rust SDK 通过 XOR 与 64 位 FNV-1a，从父 UUID 和 track 标识确定性地推导子 UUID：

| Track 类型 | UUID 公式 |
| --- | --- |
| 全局根 | `0` |
| 进程 track | Random 64-bit value generated at `PerfettoTeInit()` (`perfetto_te_process_track_uuid`) |
| 线程 track | `process_uuid ^ (uint64_t)tid` |
| 命名 track | `parent_uuid ^ fnv1a(name) ^ id` |
| 计数器 track | `0xb1a4a67d7970839e ^ parent_uuid ^ fnv1a(name)` |
| 状态轨道 | `0x9b6c5d2f1e3a47c8 ^ parent_uuid ^ fnv1a(name)` |
| 进程作用域 Flow | `flow_id ^ process_uuid`（命名作用域 Flow 为 `^ fnv1a(scope)`） |

每个线程在其增量状态中记录已描述过的 UUID，并按序列各发出一次 `TrackDescriptor`（或在增量状态清除后再次发出）。如果在 `PerfettoTeHlEmitImpl` 中一个事件上出现多个 track extra，则最后一个 track extra 生效，而 `PERFETTO_TE_PROTO_FIELDS` 最后序列化。

## {#category-defaults} 为什么 C、Java 和 Rust 默认禁用未匹配的类别

C++ SDK 继承了 Chromium 的默认行为：空的 `TrackEventConfig {}` 会启用除 `"slow"` 和 `"debug"` 之外的所有类别。忘记写 `disabled_categories: "*"` 常常会让无关类别灌满 trace。

C SDK（以及 Java 和 Rust）翻转了这一默认值：

- 与 `enabled_categories` 或 `enabled_tags` 中任何显式规则都不匹配的类别保持禁用。
- 当 `disabled_tags` 留空时，默认值为 `["slow", "debug"]`（依据 `track_event_config.proto`），因此 `enabled_categories: "*"` 仍会关闭 `"slow"` 和 `"debug"` 类别，除非你显式启用这些标签。
- 通配符匹配（`src/shared_lib/track_event/category_utils.cc`）找到第一个 `'*'` 后只比较其前缀，忽略 `'*'` 之后的任何内容。`"net.*"` 这类尾部 glob 能匹配 `"net.http"`，而 `"*net*"` 会像 `"*"` 一样匹配所有内容，`"a.*.b"` 的行为则等同于 `"a.*"`。

## {#java-internals} Java / Android SDK 内部实现

Java SDK（`src/android_sdk/`）在 `libperfetto_c` 之上为 Android ART 和 host JVM 构建了四层：

```mermaid
flowchart LR
    Java["Java / Kotlin caller"] --> Builder["PerfettoTrackEventBuilder (ThreadLocal pool, depth 2)"]
    Builder -- "disabled" --> NoOp["NO_OP_BUILDER singleton (0 alloc, ART inlined)"]
    Builder -- "enabled" --> Raw["PerfettoRawProtoEvent (NonMovableByteArrays, @CriticalNative)"]
    Raw --> CSDK["libperfetto_c (C ABI)"]
```

- 当类别被禁用时，`begin`、`instant`、`counter` 和 `state` 返回静态的 `NO_OP_BUILDER` 单例。`PerfettoTrackEventBuilder` 的每个公开 setter 都保持在 ART 的 32 个 dex 单元内联上限之内，因此 ART 会以零分配内联禁用状态的调用链。
- 活跃调用会复用每线程最多 2 个根构建器的池、一个缓存最近 track 名与参数名的 16 条目 `RingBuffer`，以及 flow 与字段的固定容量池。当对象被回收时，`PerfettoNativeMemoryCleaner`（`SystemCleaner`）会释放原生句柄。
- `PerfettoRawProtoEvent`（`experimental_raw_proto_events`）直接在 Java 中编码 TrackEvent 字节：
  - 使用 256 B 初始缓冲区，并通过 Android bootclasspath 上的 `VMRuntime` 保留最大 16 KiB 的不可移动数组（事件最大 1 MiB，深度 64）。
  - 不可移动缓冲区通过 `@CriticalNative` 每个事件只穿越一次 JNI，且零数组拷贝。
  - 字符串使用 Latin-1 快速路径（`<= U+00FF` 按单字节处理，`> U+00FF` 替换为 `'?'`，并在 `'\0'` 处截断）。
- 同一份源码树经编译和 jarjar 重打包，分别产出独立版（`dev.perfetto.sdk`）、Android framework 版（`com.android.internal.dev.perfetto.sdk`）和 libcore 版（`dalvik.system.dev.perfetto.sdk`）：
  - `PerfettoNativeLibrary.isAvailable()` 只跟踪 JNI native 函数是否绑定成功，不反映后端是否已初始化。
  - 如果 JNI 加载失败，`register(...)`、`Category.register()`、`Session` 和 `activateTrigger(...)` 都会安全地变为 no-op。
  - 如果在 framework 或 libcore 构建中 JNI 加载成功，但 [`TracingPolicy`](https://github.com/google/perfetto/blob/main/src/android_sdk/java/main/dev/perfetto/sdk/TracingPolicy.java) 拒绝系统访问，`register(false)` 会返回 `false`，而 `libperfetto_c` 保持未初始化。调用方必须跳过 `Category.register()`、`new Session(...)` 和 `activateTrigger(...)`，以免在 `FailUninitialized()` 中以 `SIGILL` 中止。

## 延伸阅读

- [API 和 ABI 接口与稳定性](/docs/design-docs/api-and-abi.md)
- [Perfetto tracing session 的生命周期](/docs/design-docs/life-of-a-tracing-session.md)
- [Trace Buffer V2](/docs/design-docs/trace-buffer.md)
