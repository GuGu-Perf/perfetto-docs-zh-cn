# 采集 slice、instant、注解与调用栈

前置条件：初始化 SDK 并注册至少一个类别。如果还没有完成这些步骤，请先阅读 [C SDK](/docs/getting-started/c-sdk.md)、[Java SDK](/docs/getting-started/java-sdk.md) 或 [Rust SDK](/docs/getting-started/rust-sdk.md) 指南。

## {#sync-slices} 记录同步 slice

同步 slice 度量的是在同一线程上开始并结束的操作。同一线程上的嵌套 slice 会在 Perfetto UI 中形成类似调用栈的时间线。

<?tabs>

TAB: C

```c
void DrawPlayer(uint64_t player_number) {
  PERFETTO_TE(rendering, PERFETTO_TE_SLICE_BEGIN("DrawPlayer"),
              PERFETTO_TE_ARG_UINT64("player_number", player_number));
  // ... work ...
  PERFETTO_TE(rendering, PERFETTO_TE_SLICE_END());
}
```

<!-- TODO(sashwinbalaji): add support for a pure-C scoped cleanup macro (using __attribute__((cleanup))) and auto-named __func__ slices in te_macros.h. -->

TAB: Java

Java 没有 RAII 析构函数，因此请把 slice 主体包在 `try` / `finally` 中。否则，未捕获的异常会跳过 `end()`，在线程栈上留下一个未闭合的 slice：

```java
void drawPlayer(long playerNumber) {
  PerfettoTrace.begin(RENDERING, "DrawPlayer")
      .addArg("player_number", playerNumber)
      .emit();
  try {
    // ... work ...
  } finally {
    PerfettoTrace.end(RENDERING).emit();
  }
}
```

Kotlin 调用方可以直接使用同一套 Java API。你也可以把 `begin` / `end` 封装成一个小的本地 `inline` 辅助函数。

<!-- TODO(sashwinbalaji): add support for an AutoCloseable or scoped helper in dev.perfetto.sdk. -->

TAB: Rust

用 `scoped_track_event!` 实现离开作用域时自动结束的 slice，或用 `track_event_begin!` / `track_event_end!` 手动划定边界。你还可以使用 `perfetto-sdk-derive` 提供的 `#[tracefn("category")]` 来跟踪函数及其参数：

```rust
use perfetto_sdk::{scoped_track_event, track_event::*};
use perfetto_sdk_derive::tracefn;

fn draw_frame(frame_id: u64) {
    scoped_track_event!("rendering", "DrawFrame", |ctx: &mut EventContext| {
        ctx.add_debug_arg("frame_id", TrackEventDebugArg::Uint64(frame_id));
    });
    draw_player(1, 12.5);
}

#[tracefn("rendering")]
fn draw_player(player_number: u64, x: f64) {
    // Emits a "draw_player" slice with debug.player_number and debug.x.
}
```

TAB: C++（C SDK）

在使用 `perfetto_c.h`（或 `perfetto/public/te_macros.h`）的 C++17 文件中，当外层作用域退出时，`PERFETTO_TE_SCOPED` 会自动发出 `PERFETTO_TE_SLICE_END()`：

```cpp
void DrawPlayer(uint64_t player_number) {
  PERFETTO_TE_SCOPED(rendering, PERFETTO_TE_SLICE("DrawPlayer"),
                     PERFETTO_TE_ARG_UINT64("player_number", player_number));
  // ... work ...
}
```

WARNING: 不要向 `PERFETTO_TE_SCOPED` 传入自定义轨道附加参数（`PERFETTO_TE_NAMED_TRACK`、`PERFETTO_TE_REGISTERED_TRACK` 或 `PERFETTO_TE_NESTED_TRACKS`）。begin 事件会进入你的自定义轨道，而析构函数会在默认线程轨道上发出 `PERFETTO_TE_SLICE_END()`，从而闭合一个无关的 slice。请改用带相同轨道附加参数的成对 `PERFETTO_TE_SLICE_BEGIN` / `PERFETTO_TE_SLICE_END` 调用。

<!-- TODO(sashwinbalaji): add support for track parameters and __COUNTER__ in PERFETTO_TE_SCOPED in te_macros.h. -->

</tabs?>

## {#instants} 记录 instant 事件

instant 事件用于标记零时长的里程碑，例如 VSync、缓存逐出或丢包。

<?tabs>

TAB: C

```c
PERFETTO_TE(rendering, PERFETTO_TE_INSTANT("VSync"),
            PERFETTO_TE_ARG_UINT64("vsync_id", vsync_id));
```

TAB: Java

```java
PerfettoTrace.instant(RENDERING, "VSync")
    .addArg("vsync_id", vsyncId)
    .emit();
```

TAB: Rust

```rust
track_event_instant!("rendering", "VSync", |ctx: &mut EventContext| {
    ctx.add_debug_arg("vsync_id", TrackEventDebugArg::Uint64(vsync_id));
});
```

</tabs?>

## {#debug-args} 附加 debug 注解

debug 注解可以为任意 slice 或 instant 事件附加临时的键值对。它们在 Perfetto UI 中显示在 **Arguments -> debug** 之下，并在 `args` 表中以 `debug.` 前缀出现。

<?tabs>

TAB: C

C SDK 提供六个带类型的参数宏（`BOOL`、`INT64`、`UINT64`、`DOUBLE`、`STRING`、`POINTER`）：

```c
PERFETTO_TE(rendering, PERFETTO_TE_SLICE_BEGIN("SubmitDraw"),
            PERFETTO_TE_ARG_BOOL("wireframe", false),
            PERFETTO_TE_ARG_INT64("bias", -2),
            PERFETTO_TE_ARG_UINT64("vertices", 4096),
            PERFETTO_TE_ARG_DOUBLE("scale", 1.5),
            PERFETTO_TE_ARG_STRING("shader", "pbr_lit"),
            PERFETTO_TE_ARG_POINTER("mesh_ptr", (uintptr_t)mesh));
```

<!-- TODO(sashwinbalaji): add support for type-generic PERFETTO_TE_ARG and length-delimited string/bytes debug args in te_macros.h. -->

TAB: Java

`PerfettoTrackEventBuilder.addArg` 接受 `long`、`double`、`boolean` 和 `String`：

```java
PerfettoTrace.begin(RENDERING, "SubmitDraw")
    .addArg("wireframe", false)
    .addArg("vertices", 4096L)
    .addArg("scale", 1.5)
    .addArg("shader", "pbr_lit")
    .emit();
```

<!-- TODO(sashwinbalaji): add support for uint64 and pointer debug args in PerfettoTrackEventBuilder.java. -->

TAB: Rust

`EventContext::add_debug_arg` 接受 `TrackEventDebugArg` 的全部六个变体：

```rust
track_event_begin!("rendering", "SubmitDraw", |ctx: &mut EventContext| {
    ctx.add_debug_arg("wireframe", TrackEventDebugArg::Bool(false));
    ctx.add_debug_arg("bias", TrackEventDebugArg::Int64(-2));
    ctx.add_debug_arg("vertices", TrackEventDebugArg::Uint64(4096));
    ctx.add_debug_arg("scale", TrackEventDebugArg::Double(1.5));
    ctx.add_debug_arg("shader", TrackEventDebugArg::String("pbr_lit"));
    ctx.add_debug_arg("mesh_ptr", TrackEventDebugArg::Pointer(mesh_ptr as usize));
});
```

</tabs?>

![Selected DrawPlayer slice in the Perfetto UI showing debug.player_number and debug.player_name under Arguments](/docs/images/sdk/c-sdk-tutorial-ui.png)

NOTE: debug 注解可以附加到 slice、instant、状态事件和计数器采样上。在 C、Java 和 Rust 中，Trace Processor 会把计数器的 debug 参数导入到 `counter.arg_set_id` 的 `debug.*` 之下。对于高频事件或会被自动化指标查询的字段，请使用[类型化 protobuf 字段](/docs/instrumentation/custom-data-sources-and-protos.md#typed-proto-fields)。

## {#dynamic-names} 安全地发出动态事件名称

尽量保持 slice 名称静态，把可变的 ID 放进 debug 参数或类型化 proto 字段。把动态值固化进事件名称会破坏 SQL 的 `GROUP BY name` 聚合，也会让代码中的 trace 点更难 grep。

默认情况下，C 和 Rust SDK 会在每线程的 `InternMap` 中 intern 事件名称字符串，此后重复的静态名称在线路上只花费一个小整数 ID。

WARNING: 如果在不关闭 intern 的情况下把唯一字符串（如 `"HandleReq#42"` 或 URL）用作事件名称，`InternMap` 会无限增长，在长会话中可能造成数秒的 rehash 停顿。请把可变数据放进 debug 参数，或传入 `PERFETTO_TE_NO_INTERN()` / `ctx.set_no_intern()`。

<?tabs>

TAB: C

```c
char dyn_name[64];
snprintf(dyn_name, sizeof(dyn_name), "HandleReq#%u", req_id);
PERFETTO_TE(app, PERFETTO_TE_INSTANT(dyn_name), PERFETTO_TE_NO_INTERN());
```

TAB: Java

设置 `experimental_raw_proto_events: true` 时，Java SDK 会内联写入事件名称，不做每线程 intern。该选项很快会成为默认的线上格式。请保持事件名称静态，并把可变 ID 放进 `.addArg(...)`，这样 SQL 的 `GROUP BY name` 才能保持干净。

TAB: Rust

```rust
let dyn_name = std::ffi::CString::new(format!("HandleReq#{}", req_id)).unwrap();
track_event!(
    "app",
    TrackEventType::Instant(dyn_name.as_ptr()),
    |ctx: &mut EventContext| {
        ctx.set_no_intern();
    }
);
```

</tabs?>

在长时间的环形缓冲区 trace 中，请在 `TraceConfig` 中配置周期性的增量状态清除，以约束半动态名称的 intern 表规模：

```protobuf
incremental_state_config {
  clear_period_ms: 5000
}
```

## {#dynamic-categories} 使用运行期类别名称发出事件（C SDK）

当类别名称只在运行期才知道（来自脚本引擎或插件）时，请传入 `PERFETTO_TE_DYNAMIC_CATEGORY` 并搭配 `PERFETTO_TE_DYNAMIC_CATEGORY_STRING(name)`：

```c
PERFETTO_TE(PERFETTO_TE_DYNAMIC_CATEGORY,
            PERFETTO_TE_INSTANT("DynEvent"),
            PERFETTO_TE_DYNAMIC_CATEGORY_STRING("dynamic.plugin"));
```

WARNING: 在 C SDK 中，动态类别有两个限制。其一，`PERFETTO_TE_DYNAMIC_CATEGORY_STRING` 无法附加类别标签。其二，每线程的动态类别缓存只容纳 20 个条目，当某线程发出的不同动态类别超过 20 个之后，每次事件查找都要获取一次递归互斥锁。

<!-- TODO(sashwinbalaji): add support for dynamic categories with tags in te_macros.h and dynamic categories in dev.perfetto.sdk and Rust perfetto-sdk. -->

## {#source-locations} 附加源文件、函数与行号

在 C 中用 `PERFETTO_TE_PROTO_FIELDS`、在 Rust 中用 `set_proto_fields` 附加 `TrackEvent.source_location`（字段 33）。Trace Processor 会自动把 `source_location.file_name`、`source_location.function_name` 和 `source_location.line_number` 解析进 `args`。

<?tabs>

TAB: C

```c
PERFETTO_TE(
    app, PERFETTO_TE_INSTANT("Checkpoint"),
    PERFETTO_TE_PROTO_FIELDS(PERFETTO_TE_PROTO_FIELD_NESTED(
        perfetto_protos_TrackEvent_source_location_field_number,
        PERFETTO_TE_PROTO_FIELD_CSTR(2, __FILE__),
        PERFETTO_TE_PROTO_FIELD_CSTR(3, __func__),
        PERFETTO_TE_PROTO_FIELD_VARINT(4, __LINE__))));
```

<!-- TODO(sashwinbalaji): add support for a PERFETTO_TE_SOURCE_LOCATION() convenience macro and generated source_location.pzc.h in include/perfetto/public/. -->

TAB: Rust

```rust
use perfetto_sdk::protos::trace::track_event::{
    source_location::SourceLocationFieldNumber,
    track_event::TrackEventFieldNumber,
};

track_event_instant!("app", "Checkpoint", |ctx: &mut EventContext| {
    ctx.set_proto_fields(&TrackEventProtoFields {
        fields: &[TrackEventProtoField::Nested(
            TrackEventFieldNumber::SourceLocation as u32,
            &[
                TrackEventProtoField::Cstr(
                    SourceLocationFieldNumber::FileName as u32,
                    file!(),
                ),
                TrackEventProtoField::VarInt(
                    SourceLocationFieldNumber::LineNumber as u32,
                    line!() as u64,
                ),
            ],
        )],
    });
});
```

</tabs?>

## {#callstacks} 采集内联与加权调用栈

你可以为 track event 附加调用栈以及可选的可加权重（例如分配的字节数）。Perfetto UI 会在选择面板中显示调用栈，并为区域选择构建加权火焰图。

WARNING: 堆栈跟踪的展开（例如 `Thread.currentThread().getStackTrace()`）与编码，比发出一个普通事件慢得多。请把内联调用栈留给低频诊断或 debug 构建。

<?tabs>

TAB: C

通过 `PERFETTO_TE_PROTO_FIELDS` 传入 `TrackEvent.callstack`（字段 55，`InlineCallstack`），并可选地传入 `TrackEvent.callstack_weight`（字段 57，`double`）：

```c
PERFETTO_TE(
    app, PERFETTO_TE_INSTANT("AllocSample"),
    PERFETTO_TE_PROTO_FIELDS(
        PERFETTO_TE_PROTO_FIELD_DOUBLE(
            perfetto_protos_TrackEvent_callstack_weight_field_number, 4096.0),
        PERFETTO_TE_PROTO_FIELD_NESTED(
            perfetto_protos_TrackEvent_callstack_field_number,
            PERFETTO_TE_PROTO_FIELD_NESTED(
                1 /* frames */,
                PERFETTO_TE_PROTO_FIELD_CSTR(1 /* function_name */, "main"),
                PERFETTO_TE_PROTO_FIELD_CSTR(2 /* source_file */, "app.c"),
                PERFETTO_TE_PROTO_FIELD_VARINT(3 /* line_number */, 42)))));
```

<!-- TODO(sashwinbalaji): add support for PERFETTO_TE_INLINE_CALLSTACK and PERFETTO_TE_CALLSTACK_WEIGHT convenience macros in te_macros.h. -->

TAB: Java

```java
// Unweighted callstack:
PerfettoTrace.expensiveDebugCallStack(
        RENDERING, "SlowPath", Thread.currentThread().getStackTrace())
    .emit();

// Weighted callstack (for example bytes allocated). Set weight on all events of
// a track or none of them; weighted and unweighted samples are not mixed.
PerfettoTrace.expensiveDebugCallStack(
        RENDERING, "TextureAlloc", Thread.currentThread().getStackTrace(), 4096.0)
    .addArg("frame_id", frameId)
    .emit();
```

TAB: Rust

对未加权的内联调用栈，请将 `ctx.set_proto_fields` 与 `TrackEventFieldNumber::Callstack`（55）以及 `TrackEventProtoField::{Nested, Cstr, VarInt}`（`1 = function_name`、`2 = source_file`、`3 = line_number`）配合使用。要附加 `callstack_weight`（57，`double`），请使用 `trace_for_category!` 和 `TrackEvent::set_callstack_weight`。`TrackEventProtoField` 尚未提供 `Double` 变体。

</tabs?>

点击带有内联调用栈的事件，可以直接在 Perfetto UI 中查看它的帧：

![TextureAlloc event selected in the Perfetto UI showing Java stack frames under Callstack](/docs/images/sdk/java-callstack-ui.png)

对包含加权调用栈的轨道做区域选择，会打开 Track Event Callstacks 火焰图标签页：

![Weighted inline callstack flamegraph in the Perfetto UI](/docs/images/synthetic-track-event-callstack-weight.png)

## {#verify-sql} 在 SQL 中验证 slice、注解与调用栈

查询带有 debug 注解和源位置信息的 slice：

```sql
SELECT
  s.name,
  s.category,
  a.key,
  a.display_value AS val
FROM slice s
LEFT JOIN args a ON s.arg_set_id = a.arg_set_id
ORDER BY s.ts, a.key;
```

示例输出：

```text
name          category        key                             val
SubmitDraw    rendering       debug.bias                      -2
SubmitDraw    rendering       debug.mesh_ptr                  0x7ffd5b71f9d4
SubmitDraw    rendering       debug.scale                     1.5
SubmitDraw    rendering       debug.shader                    pbr_lit
SubmitDraw    rendering       debug.vertices                  4096
SubmitDraw    rendering       debug.wireframe                 false
HandleReq#42  app             [NULL]                          [NULL]
DynEvent      dynamic.plugin  [NULL]                          [NULL]
Checkpoint    app             source_location.file_name       app.c
Checkpoint    app             source_location.function_name   EmitCheckpoint
Checkpoint    app             source_location.line_number     42
```

查询加权内联调用栈记录以及解析后的帧名称：

```sql
SELECT
  s.name AS event_name,
  c.weight,
  f.name AS leaf_frame
FROM __intrinsic_track_event_callstacks c
JOIN slice s ON c.slice_id = s.id
JOIN stack_profile_callsite cs ON c.callsite_id = cs.id
JOIN stack_profile_frame f ON cs.frame_id = f.id;
```

## 另请参阅

- [C SDK API 与宏参考](/docs/reference/c-sdk-api.md)
- [Java / Android SDK API 参考](/docs/reference/java-sdk-api.md)
- [Rust SDK API 参考](/docs/reference/rust-sdk-api.md)
- [类型化 protobuf 字段与自定义数据源](/docs/instrumentation/custom-data-sources-and-protos.md)
