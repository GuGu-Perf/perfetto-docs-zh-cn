# 使用自定义轨道、flow 与关联 ID 跟踪异步工作

默认的线程轨道适合单线程上的同步调用栈。一旦工作跨越线程池、异步回调或多个进程，就需要组合以下三种机制：

| 机制 | 用途 | 在 Perfetto UI 中的呈现 |
| --- | --- | --- |
| 自定义 / 嵌套轨道 | 为异步操作或逻辑子系统提供专属的时间线行 | 专属的水平轨道（可选择分组到可折叠的树中） |
| Flow（`FLOW` / `TERMINATING_FLOW`） | 从生产 slice 到消费 slice 的因果链路 | 选中时连接各 slice 的弧形箭头 |
| 关联 ID | 对属于同一请求或帧的事件做非因果分组 | slice 共享颜色以及 `correlation_id` 参数 |

## {#async-slices} 跨线程记录异步 slice

在发起线程上发出 `SLICE_BEGIN`，在完成线程上发出 `SLICE_END`。两次调用传入相同的自定义轨道标识符。

<?tabs>

TAB: C

```c
// Thread A (starts the async request):
PERFETTO_TE(pipeline, PERFETTO_TE_SLICE_BEGIN("HandleRequest"),
            PERFETTO_TE_NAMED_TRACK("AsyncRequest", req_id,
                                    PerfettoTeProcessTrackUuid()));

// Thread B (finishes the same request later):
PERFETTO_TE(pipeline, PERFETTO_TE_SLICE_END(),
            PERFETTO_TE_NAMED_TRACK("AsyncRequest", req_id,
                                    PerfettoTeProcessTrackUuid()));
```

对于轨道固定的热路径，可用 `PerfettoTeNamedTrackRegister` 把每条轨道注册一次，再用 `PERFETTO_TE_REGISTERED_TRACK(&track)` 引用它。

<!-- TODO(sashwinbalaji): add support for static track names in PERFETTO_TE_NAMED_TRACK and a PERFETTO_TE_ASYNC_BEGIN/END convenience macro in te_macros.h. -->

TAB: Java

```java
// Thread A:
PerfettoTrace.begin(PIPELINE, "HandleRequest")
    .usingProcessNamedTrack(reqId, "AsyncRequest")
    .emit();

// Thread B:
PerfettoTrace.end(PIPELINE)
    .usingProcessNamedTrack(reqId, "AsyncRequest")
    .emit();
```

全局轨道请使用 `.usingNamedTrack(id, name, PerfettoTrace.getGlobalTrackUuid())`。如果轨道名称在运行期计算，请使用 `*WithDynamicName`。

TAB: Rust

```rust
let parent = TrackEventTrack::process_track_uuid();

// Thread A:
track_event_begin!("pipeline", "HandleRequest", |ctx: &mut EventContext| {
    ctx.set_named_track("AsyncRequest", req_id, parent);
});

// Thread B:
track_event_end!("pipeline", |ctx: &mut EventContext| {
    ctx.set_named_track("AsyncRequest", req_id, parent);
});
```

</tabs?>

## {#nested-tracks} 构建带排序与合并的嵌套轨道层级

嵌套轨道会把相关时间线分组为 Perfetto UI 中可折叠的父/子行。你还可以在每一层控制两个布局属性：

- 子级排序：把父级的 `child_ordering` 设为 `EXPLICIT`，并为每个子级指定 `sibling_order_rank`。无论发出顺序如何，数值越小的越靠前。其他模式还有 `LEXICOGRAPHIC` 和 `CHRONOLOGICAL`。
- 同级合并：默认情况下，同名的同级轨道会合并为一个 UI 行。把 `sibling_merge_behavior` 设为 `NONE` 可保持它们独立。要把名称不同的 worker 轨道折叠到一行，请使用 `BY_SIBLING_MERGE_KEY` 并指定共享的字符串或整数键。

<?tabs>

TAB: C（内联嵌套轨道）

在 `PERFETTO_TE_NESTED_TRACKS(...)` 内部，从最外层父级到最内层目标依次列出轨道。链从全局根（`uuid = 0`）开始，必须以 `PERFETTO_TE_NESTED_TRACK_PROCESS()`、`_THREAD()` 或 `_REGISTERED()` 开头。否则，同名的不同进程会合并到同一条全局轨道上：

```c
// GPU (rank 1) always sorts above CPU (rank 2) under RenderPipeline:
PERFETTO_TE(
    pipeline, PERFETTO_TE_SLICE_BEGIN("UploadTexture"),
    PERFETTO_TE_NESTED_TRACKS(
        PERFETTO_TE_NESTED_TRACK_PROCESS(),
        PERFETTO_TE_NESTED_TRACK_NAMED_ORDERED(
            "RenderPipeline", 0, 0, PERFETTO_TE_HL_CHILD_ORDERING_EXPLICIT),
        PERFETTO_TE_NESTED_TRACK_NAMED_ORDERED("GPU", 0, 1, 0)));

// Merge differently named worker tracks ("Worker-A", "Worker-B") into one row
// using a shared string merge key ("decode_pool"):
PERFETTO_TE(
    pipeline, PERFETTO_TE_SLICE_BEGIN("DecodePayload"),
    PERFETTO_TE_NESTED_TRACKS(
        PERFETTO_TE_NESTED_TRACK_PROCESS(),
        PERFETTO_TE_NESTED_TRACK_NAMED_MERGED(
            worker_label, req_id,
            PERFETTO_TE_HL_SIBLING_MERGE_BEHAVIOR_BY_SIBLING_MERGE_KEY,
            "decode_pool", 0)));
```

如果同一条轨道既要显式排序又要同级合并，请从以下两种方式中择一。用 `struct PerfettoTeNamedTrackParams` 注册该轨道（其 `track` 字段同时容纳两者），或者使用 `PERFETTO_TE_NESTED_TRACK_PROTO`。

<!-- TODO(sashwinbalaji): add support for PERFETTO_TE_NESTED_TRACK_NAMED_EX combining rank, ordering, and sibling merge fields in te_macros.h. -->

TAB: Java

创建不可变的 `static final PerfettoTrack` 句柄，并在 slice 与 instant 事件上把它们传给 `.usingTrack(...)`。计数器事件请改用 `usingCounterTrack*`。首次使用会惰性初始化原生描述符，稳态调用不会产生分配。

```java
private static final PerfettoTrack RENDER_PIPELINE =
    PerfettoTrack.process("RenderPipeline")
        .setChildOrdering(PerfettoTrack.CHILD_ORDERING_EXPLICIT);

private static final PerfettoTrack GPU =
    RENDER_PIPELINE.child("GPU").setSiblingOrderRank(1);

private static final PerfettoTrack CPU =
    RENDER_PIPELINE.child("CPU").setSiblingOrderRank(2);

private static final PerfettoTrack WORKER_A =
    PerfettoTrack.process("Workers")
        .child(1, "Worker-A")
        .setSiblingMergeBehavior(
            PerfettoTrack.SIBLING_MERGE_BEHAVIOR_BY_SIBLING_MERGE_KEY)
        .setSiblingMergeKey("decode_pool");

// Emit onto a nested track:
PerfettoTrace.begin(PIPELINE, "UploadTexture").usingTrack(GPU).emit();
try {
  upload();
} finally {
  PerfettoTrace.end(PIPELINE).usingTrack(GPU).emit();
}
```

TAB: Rust

传入 `TrackEventNestedTracks`，其中的 `TrackEventNestedTrack` 条目按从最外层到最内层排列：

```rust
track_event_begin!("pipeline", "UploadTexture", |ctx: &mut EventContext| {
    ctx.set_nested_tracks(&TrackEventNestedTracks {
        tracks: &[
            TrackEventNestedTrack::Process,
            TrackEventNestedTrack::Named("RenderPipeline", 0),
            TrackEventNestedTrack::Named("GPU", 0),
        ],
    });
});
```

在 Rust 中，请通过 `TrackEventNestedTrack::Proto(id, &[...])` 配合 `TrackDescriptorFieldNumber` 来设置 `child_ordering`、`sibling_order_rank` 或 `sibling_merge_behavior`。

<!-- TODO(sashwinbalaji): add support for ordering and sibling merge helpers on TrackEventNestedTrack::Named in contrib/rust-sdk. -->

</tabs?>

## {#flows} 用 flow 连接有因果关系的事件

flow 用于把跨线程或跨进程、具有因果关系的一串 slice 连接起来。把 `FLOW` 附加到起始 slice 和中间跳转上，把 `TERMINATING_FLOW` 附加到最终 slice 上，这样该 ID 之后才能被安全复用。

<?tabs>

TAB: C

C SDK 提供四个 flow 构造器：

- `PerfettoTeProcessScopedFlow(id)` 与 `PerfettoTeNamedProcessScopedFlow(id, "scope")` 限定在当前进程内（与进程轨道 UUID 以及可选的 FNV-1a 作用域哈希做异或）。
- `PerfettoTeGlobalFlow(id)` 与 `PerfettoTeNamedGlobalFlow(id, "scope")` 跨进程共享（例如通过 IPC 传递 64 位 RPC 请求 ID）。命名作用域变体生成的 flow ID 与 C++ SDK 的 `perfetto::Flow::Global(id, scope)` 和 `Flow::ProcessScoped(id, scope)` 完全相同。

```c
// Hop 1 (producer on CPU track):
PERFETTO_TE(
    pipeline, PERFETTO_TE_SLICE_BEGIN("PrepareCommand"),
    PERFETTO_TE_FLOW(PerfettoTeNamedProcessScopedFlow(req_id, "request_flow")));

// Hop 2 (intermediate worker):
PERFETTO_TE(
    pipeline, PERFETTO_TE_SLICE_BEGIN("DecodePayload"),
    PERFETTO_TE_FLOW(PerfettoTeNamedProcessScopedFlow(req_id, "request_flow")));

// Hop 3 (final GPU stage terminates the flow):
PERFETTO_TE(
    pipeline, PERFETTO_TE_SLICE_BEGIN("UploadTexture"),
    PERFETTO_TE_TERMINATING_FLOW(
        PerfettoTeNamedProcessScopedFlow(req_id, "request_flow")));
```

<!-- TODO(sashwinbalaji): add support for a PerfettoTeGenerateFlowId() helper in track_event.h. -->

TAB: Java

用 `PerfettoTrace.getFlowId()` 生成进程内唯一的 ID，再用 `.addFlow(id)` 和 `.addTerminatingFlow(id)` 附加它们：

```java
int flowId = PerfettoTrace.getFlowId();

PerfettoTrace.begin(PIPELINE, "PrepareCommand")
    .addFlow(flowId)
    .emit();

// Later on another thread:
PerfettoTrace.begin(PIPELINE, "UploadTexture")
    .addTerminatingFlow(flowId)
    .emit();
```

NOTE: Java SDK 的 flow 始终是进程级的（与 `PerfettoTrace.getProcessTrackUuid()` 做异或）。跨进程的全局 flow 尚未在 `PerfettoTrackEventBuilder` 上暴露。

<!-- TODO(sashwinbalaji): add support for global flows (addGlobalFlow / addTerminatingGlobalFlow) in PerfettoTrackEventBuilder.java. -->

TAB: Rust

将 `TrackEventFlow::process_scoped_flow(id)` 或 `TrackEventFlow::global_flow(id)` 与 `ctx.set_flow(&flow)`、`ctx.set_terminating_flow(&flow)` 配合使用：

```rust
let flow = TrackEventFlow::process_scoped_flow(req_id);

track_event_begin!("pipeline", "PrepareCommand", |ctx: &mut EventContext| {
    ctx.set_flow(&flow);
});

// On the consuming thread (construct from the same u64 req_id):
let end_flow = TrackEventFlow::process_scoped_flow(req_id);
track_event_begin!("pipeline", "UploadTexture", |ctx: &mut EventContext| {
    ctx.set_terminating_flow(&end_flow);
});
```

<!-- TODO(sashwinbalaji): add support for named-scope flow variants in contrib/rust-sdk. -->

</tabs?>

## {#correlation-ids} 用关联 ID 对非因果事件分组

如果多个 slice 属于同一个逻辑操作、却没有严格的因果链，请为它们附加关联 ID。Perfetto UI 会为关联 ID 相同的所有 slice 着相同的颜色，并在详情面板中显示 `correlation_id`。

<?tabs>

TAB: C

```c
// Integer correlation ID (stored as "tp:#<uint64>" in SQL args):
PERFETTO_TE(pipeline, PERFETTO_TE_SLICE_BEGIN("HandleRequest"),
            PERFETTO_TE_CORRELATION_ID(req_id));

// String correlation ID (stored verbatim):
PERFETTO_TE(pipeline, PERFETTO_TE_INSTANT("BatchDone"),
            PERFETTO_TE_CORRELATION_ID_STR("batch-alpha"));
```

TAB: Java

```java
// Integer correlation ID:
PerfettoTrace.begin(PIPELINE, "HandleRequest")
    .setCorrelationId(reqId)
    .emit();

// String correlation ID:
PerfettoTrace.instant(PIPELINE, "BatchDone")
    .setCorrelationId("batch-alpha")
    .emit();
```

TAB: Rust

关联 ID 的辅助方法尚未直接封装到 `EventContext` 上。在加入之前，请传 `TrackEvent` 的字段 `52`（`correlation_id`，varint）或 `53`（`correlation_id_str`，cstr），通过 `ctx.set_proto_fields(...)` 传入。

<!-- TODO(sashwinbalaji): add support for set_correlation_id / set_correlation_id_str on EventContext in contrib/rust-sdk. -->

</tabs?>

## 在 Perfetto UI 中检查轨道、flow 与关联 ID

请求 1 的 slice 着紫色（`correlation_id: tp:#1`），请求 2 的 slice 着绿色（`tp:#2`）。`RenderPipeline` 将 `GPU` 排在 `CPU` 之上。`Worker-A` 与 `Worker-B` 通过 `sibling_merge_key = "decode_pool"` 合并到一行。点击 `DecodePayload` 可以同时看到它的入向（`PrepareCommand`）与出向（`UploadTexture`）因果 flow：

![Perfetto UI showing RenderPipeline, merged Worker-A track, flow arrows, and correlation_id](/docs/images/sdk/tracks-flows-correlation-ui.png)

在 `PrepareCommand`、`DecodePayload`、`UploadTexture` 和 `HandleRequest` 之间逐步移动，flow 箭头沿因果链延伸，而关联颜色把每个请求的所有阶段联系起来：

![Animated GIF stepping through flow arrows and correlation colors](/docs/images/sdk/flows-and-correlation.gif)

## {#verify-sql} 在 PerfettoSQL 中查询 flow 与关联 ID

查询所有 slice 及其轨道名称与关联 ID：

```sql
SELECT
  t.name AS track_name,
  s.name AS slice_name,
  EXTRACT_ARG(s.arg_set_id, 'correlation_id') AS corr_id
FROM slice s
JOIN track t ON s.track_id = t.id
ORDER BY s.ts;
```

示例输出（注意，整数关联 ID 的格式为 `tp:#<uint64>`，字符串关联 ID 则原样显示）：

```text
track_name    slice_name      corr_id
AsyncRequest  HandleRequest   tp:#1
CPU           PrepareCommand  tp:#1
Worker-A      DecodePayload   tp:#1
GPU           UploadTexture   tp:#1
AsyncRequest  HandleRequest   tp:#2
CPU           PrepareCommand  tp:#2
Worker-A      DecodePayload   tp:#2
GPU           UploadTexture   tp:#2
[NULL]        BatchDone       batch-alpha
```

从 `flow` 表查询因果 flow 跳转：

```sql
SELECT
  s_out.name AS from_slice,
  s_in.name AS to_slice
FROM flow f
JOIN slice s_out ON f.slice_out = s_out.id
JOIN slice s_in ON f.slice_in = s_in.id;
```

示例输出：

```text
from_slice      to_slice
PrepareCommand  DecodePayload
DecodePayload   UploadTexture
PrepareCommand  DecodePayload
DecodePayload   UploadTexture
```

## 另请参阅

- [计数器与状态轨道](/docs/instrumentation/counters-and-states.md)
- [Tracing SDK 的工作原理：轨道 UUID](/docs/instrumentation/sdk-architecture.md#track-uuids)
- [C SDK API 与宏参考](/docs/reference/c-sdk-api.md)
