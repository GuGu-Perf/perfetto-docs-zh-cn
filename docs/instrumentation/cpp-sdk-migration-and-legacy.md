# 从 C++ SDK 迁移到 C SDK

C++ SDK（`perfetto.h` 和 `perfetto.cc`）处于维护模式，没有计划任何新特性。它的文档仍保留在 [C++ SDK 快速入门](/docs/getting-started/in-app-tracing.md)和 [C++ TrackEvent 指南](/docs/instrumentation/track-events.md)。C SDK 的 ABI 稳定性目标定于 27Q1 末达成。正在迁移的团队可以按照下表把 C++ 调用转换为对应的 C 写法。

## {#api-map} API 并排对照表

| 特性 | C++ SDK（`perfetto.h`）到 C SDK（`perfetto_c.h`）的对应 |
| --- | --- |
| 合并单文件 | C++ `perfetto.h`, `perfetto.cc`<br>C `perfetto_c.h`, `perfetto_c.cc` |
| 初始化后端 | C++ `perfetto::Tracing::Initialize(args)` with `perfetto::kInProcessBackend`<br>C `PerfettoProducerInit(args)` with `PERFETTO_PRODUCER_INIT_ARGS_INIT()` and `PERFETTO_BACKEND_IN_PROCESS` |
| 注册 TrackEvent | C++ `perfetto::TrackEvent::Register()`<br>C `PerfettoTeInit()` + `PERFETTO_TE_REGISTER_CATEGORIES(MY_CATS)` |
| 定义类别 | C++ `PERFETTO_DEFINE_CATEGORIES(...)` + `PERFETTO_TRACK_EVENT_STATIC_STORAGE()`<br>C `#define MY_CATS(C) C(rendering, "rendering", "desc", "gfx")` + `PERFETTO_TE_CATEGORIES_DEFINE(MY_CATS)` |
| 作用域 Slice（C++17） | C++ `TRACE_EVENT("rendering", "Draw")`<br>C `PERFETTO_TE_SCOPED(rendering, PERFETTO_TE_SLICE("Draw"))` *(仅默认线程 track)* |
| 手动 begin / end | C++ `TRACE_EVENT_BEGIN("rendering", "Draw")` / `TRACE_EVENT_END("rendering")`<br>C `PERFETTO_TE(rendering, PERFETTO_TE_SLICE_BEGIN("Draw"))` / `PERFETTO_TE_SLICE_END()` |
| Instant 事件 | C++ `TRACE_EVENT_INSTANT("rendering", "VSync")`<br>C `PERFETTO_TE(rendering, PERFETTO_TE_INSTANT("VSync"))` |
| 调试参数 | C++ `TRACE_EVENT("cat", "Op", "n", count, "s", str)`<br>C `PERFETTO_TE(cat, PERFETTO_TE_SLICE_BEGIN("Op"), PERFETTO_TE_ARG_UINT64("n", count), PERFETTO_TE_ARG_STRING("s", str))` |
| 动态事件名 | C++ `TRACE_EVENT("cat", perfetto::DynamicString{s})`<br>C `PERFETTO_TE(cat, PERFETTO_TE_SLICE_BEGIN(s), PERFETTO_TE_NO_INTERN())` |
| 动态类别 | C++ `perfetto::DynamicCategory dyn{"foo"}` with `TRACE_EVENT_BEGIN(dyn, "Op")`<br>C `PERFETTO_TE_DYNAMIC_CATEGORY` with `PERFETTO_TE_DYNAMIC_CATEGORY_STRING` (`"foo"`) |
| 类别启用检查 | C++ `TRACE_EVENT_CATEGORY_ENABLED("rendering")`<br>C `PERFETTO_TE_IS_CATEGORY_ENABLED(rendering)` |
| 类别状态回调 | C++ `perfetto::TrackEvent::AddSessionObserver(...)`<br>C `PerfettoTeCategorySetCallback(&rendering, cb, user_arg)` |
| 计数器值 | C++ `TRACE_COUNTER("cat", "FPS", 60.0)`<br>C `PERFETTO_TE(cat, PERFETTO_TE_COUNTER(), PERFETTO_TE_REGISTERED_TRACK(&fps), PERFETTO_TE_DOUBLE_COUNTER(60.0))` |
| 带单位的计数器 track | C++ `perfetto::CounterTrack("FPS", "fps").set_unit_multiplier(1)`<br>C `PerfettoTeCounterTrackParamsDefault()`, set `p.unit_name = "fps"`, then `PerfettoTeCounterTrackRegister(&fps, "FPS", PerfettoTeProcessTrackUuid(), p)` |
| 状态轨道 | C++ `perfetto::StateTrack st("State")` + `TRACE_STATE("cat", "RUNNING", st)`<br>C `PerfettoTeStateTrackRegister(...)` + `PERFETTO_TE(cat, PERFETTO_TE_STATE("RUNNING"), PERFETTO_TE_REGISTERED_TRACK(&st))` |
| 异步 / 命名 track | C++ `perfetto::NamedTrack("Name", id)` (or `perfetto::Track(id)` + `SetTrackDescriptor`)<br>C `PERFETTO_TE_NAMED_TRACK("Name", id, PerfettoTeProcessTrackUuid())` or `PerfettoTeNamedTrackRegister(...)` |
| 进程作用域 Flow | C++ `perfetto::Flow::ProcessScoped(id)`<br>C `PERFETTO_TE_FLOW` with `PerfettoTeProcessScopedFlow(id)` |
| 命名作用域 Flow | C++ `perfetto::Flow::Global(id, "scope")` / `Flow::ProcessScoped(id, "scope")`<br>C `PERFETTO_TE_FLOW` with `PerfettoTeNamedGlobalFlow(id, "scope")` / `PerfettoTeNamedProcessScopedFlow(id, "scope")` |
| 终止 Flow | C++ `perfetto::TerminatingFlow::ProcessScoped(id)`<br>C `PERFETTO_TE_TERMINATING_FLOW` with `PerfettoTeProcessScopedFlow(id)` |
| 自定义时间戳 | C++ `TRACE_EVENT_INSTANT("cat", "Op", ts_ns)`<br>C `PERFETTO_TE(cat, PERFETTO_TE_INSTANT("Op"), PERFETTO_TE_TIMESTAMP(ts))` |
| 类型化 proto 字段 | C++ `TRACE_EVENT("cat", "Op", [&](perfetto::EventContext ctx) { ... })`<br>C `PERFETTO_TE(cat, PERFETTO_TE_INSTANT("Op"), PERFETTO_TE_PROTO_FIELDS(...))` |
| Flush | C++ `perfetto::TrackEvent::Flush()`<br>C `PERFETTO_TE_FLUSH()` or `PerfettoTracingSessionFlushBlocking(session, 5000)` |
| 激活触发器 | C++ `perfetto::Tracing::ActivateTriggers({"name"}, 5000)`<br>C `PerfettoProducerActivateTrigger("name", 5000)` |
| 自定义数据源 | C++ `class MyDs : public perfetto::DataSource<MyDs> { ... }`<br>C `static struct PerfettoDs my_ds = PERFETTO_DS_INIT()` + `PerfettoDsRegister(&my_ds, "name", params)` |
| Tracing session | C++ `perfetto::Tracing::NewTrace()`<br>C `PerfettoTracingSessionCreate` with `PERFETTO_BACKEND_IN_PROCESS` |

## {#semantic-diffs} 迁移时需要检查的行为差异

在迁移生产 trace 配置或测试之前，请先检查以下六点差异：

1. **未匹配的类别默认禁用。** 在 C++ 中，空的 `track_event_config {}` 会采集非 slow、非 debug 的类别；而在 C 中什么都不会采集。请为每个配置添加 `enabled_categories`（或 `"*"`）。省略 `disabled_tags` 时，两种 SDK 都默认将其设为 `["slow", "debug"]`。
2. **通配符匹配与遍历顺序不同。**
   - `category_utils.cc` 中的 `NameMatchesPattern()` 只检查第一个 `'*'` 之前的前缀，其后的字符会被忽略（`"*net*"` 的行为等同于 `"*"`，`"a.*.b"` 的行为等同于 `"a.*"`）。
   - C++ SDK 运行 3 轮匹配（精确匹配、前缀 glob、`"*"`），并在 `enabled_tags` 之前检查 `disabled_*`。C SDK 在模式轮中把 `"*"` 与 `"net.*"` 一起处理，并在 `disabled_categories` 和 `disabled_tags` 之前检查 `enabled_tags`。
   - 因此，在 C SDK 中 `enabled_categories: "*"` 会覆盖 `disabled_categories: "net.*"`。而 `disabled_categories: "net.debug"` 这类精确禁用在精确匹配轮中仍然优先。
3. `PERFETTO_TE_SCOPED` 不能接收自定义 track。传入 track extra 后，slice 会在自定义 track 上开始，却在线程 track 上结束。对自定义 track 请成对使用 `PERFETTO_TE_SLICE_BEGIN` 和 `PERFETTO_TE_SLICE_END`。
4. **C SDK 尚未实现隐私过滤。** `filter_debug_annotations` 和 `filter_dynamic_event_names` 目前只在 C++ SDK 中生效。C SDK 的支持将在未来几个月内推出。
5. **其他仅限 C++ 的特性。** `TracedValue` 嵌套字典/数组、多类别事件（`"cat1,cat2"`）以及 `enable_thread_time_sampling` 只在 C++ SDK 中可用。结构化参数与多类别事件很快会加入 C SDK。
6. **进程内 trace 回读。** `PerfettoTracingSessionSetup(session, cfg, len)` 通过 `PerfettoTracingSessionReadTraceBlocking` 回读 trace 字节，而不是流式写入文件描述符（`Setup(cfg, fd)`）。

## {#interop} 共存与增量迁移

两种 SDK 都发出 `perfetto.protos.TrackEvent` 数据包，并生成兼容的 flow ID（`PerfettoTeNamedGlobalFlow` 与带命名作用域的 `perfetto::Flow::Global` 相互匹配）。在系统后端（`traced`）下，不同的进程或共享库会写入同一个 trace。你可以逐个服务迁移，而无需改动下游的 Trace Processor SQL 查询。

不要在同一个进程内同时初始化 C++ 与 C 的进程内后端。它们各自维护独立的进程内 tracing 服务实例。

## 另请参阅

- [选择 tracing SDK](/docs/instrumentation/choosing-an-sdk.md)
- [使用 C SDK 记录 Trace](/docs/getting-started/c-sdk.md)
- [C++ SDK 快速入门](/docs/getting-started/in-app-tracing.md)
- [C++ TrackEvent 指南](/docs/instrumentation/track-events.md)
