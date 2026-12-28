# 跟踪计数器与状态轨道

对于数值时间序列（FPS、吞吐量、队列深度、内存），请使用计数器轨道；对于在命名状态之间流转的组件（连接、编解码器、生命周期），请使用状态轨道。请选择适合你数据的原语：

| 原语 | 适用场景 | 相邻两次发出之间的行为 | SQL 表 |
| --- | --- | --- | --- |
| 计数器轨道 | 连续数值指标（FPS、字节数、队列深度） | 保持上一个数值，并绘制为阶梯图 | `counter` + `counter_track` |
| 状态轨道 | 离散的命名状态（`IDLE`、`CONNECTING`、`CONNECTED`） | 保持当前标签，下一个状态会闭合前一个状态，而 `NULL` / `""` 会清除为空闲 | `state` + `track` |
| Slice | 带 begin/end 调用栈的嵌套定时操作 | 需要显式配对的 end 调用 | `slice` + `track` |

## {#basic-counters} 绘制整数或浮点计数器

计数器轨道随时间展示数值采样，同时支持 `int64` 和 `double` 值。

<?tabs>

TAB: C（已注册轨道，推荐）

在启动时用 `PerfettoTeCounterTrackRegister` 把轨道注册一次，之后在热路径上用 `PERFETTO_TE_REGISTERED_TRACK` 引用它。使用完毕后请注销轨道，以释放其描述符缓冲区。

```c
static struct PerfettoTeRegisteredTrack queue_depth_track;

void InitTracks(void) {
  struct PerfettoTeCounterTrackParams params =
      PerfettoTeCounterTrackParamsDefault();
  params.track.is_name_static = true;
  PerfettoTeCounterTrackRegister(&queue_depth_track, "QueueDepth",
                                 PerfettoTeProcessTrackUuid(), params);
}

void RecordQueueDepth(int64_t items) {
  PERFETTO_TE(net, PERFETTO_TE_COUNTER(),
              PERFETTO_TE_REGISTERED_TRACK(&queue_depth_track),
              PERFETTO_TE_INT_COUNTER(items));
}

void ShutdownTracks(void) {
  PerfettoTeRegisteredTrackUnregister(&queue_depth_track);
}
```

浮点值请使用 `PERFETTO_TE_DOUBLE_COUNTER(val)`。

TAB: C（内联轨道）

对于低频计数器，可以省去预先注册，直接用 `PERFETTO_TE_COUNTER_TRACK(name, parent_uuid)` 内联描述轨道：

```c
PERFETTO_TE(net, PERFETTO_TE_COUNTER(),
            PERFETTO_TE_COUNTER_TRACK("QueueDepth", PerfettoTeProcessTrackUuid()),
            PERFETTO_TE_INT_COUNTER(items));
```

TAB: Java

`PerfettoTrace.counter(category, value, trackName)` 会发出到一条进程级计数器轨道上，轨道名称为编译期常量（运行期名称请使用 `counterWithDynamicName`）：

```java
// Integer (long) counter on a process-scoped track:
PerfettoTrace.counter(NET, queueItems, "QueueDepth").emit();

// Floating-point (double) counter:
PerfettoTrace.counter(NET, 59.8, "Framerate").emit();
```

TAB: Rust

用 `TrackEventTrack::register_counter_track` 注册计数器轨道，并用 `track_event_counter!` 发出采样：

```rust
let queue_track = TrackEventTrack::register_counter_track(
    "QueueDepth",
    TrackEventTrack::process_track_uuid(),
)?;

track_event_counter!("net", |ctx: &mut EventContext| {
    ctx.set_track(&queue_track);
    ctx.set_counter(TrackEventCounter::Int64(queue_items));
});

// Floating-point counter:
track_event_counter!("net", |ctx: &mut EventContext| {
    ctx.set_track(&fps_track);
    ctx.set_counter(TrackEventCounter::Double(59.8));
});
```

</tabs?>

## {#counter-scope} 将计数器限定到进程、线程或全局轨道

传入父 UUID，以控制计数器行在 Perfetto UI 轨道树中的位置：

- 进程作用域（当前进程轨道之下）
  - C：`PerfettoTeProcessTrackUuid()`
  - Java：`.usingProcessCounterTrack("Name")`
  - Rust：`TrackEventTrack::process_track_uuid()`
- 线程作用域（特定线程轨道之下）
  - C：`PerfettoTeThreadTrackUuid()`
  - Java：`.usingThreadCounterTrack(tid, "Name")`
  - Rust：`TrackEventTrack::process_track_uuid() ^ tid`
- 全局作用域（跨进程共享的顶层轨道）
  - C：`PerfettoTeGlobalTrackUuid()`（`0`）
  - Java：`.usingCounterTrack(PerfettoTrace.getGlobalTrackUuid(), "Name")`
  - Rust：`0`

WARNING: 计数器事件必须指向计数器轨道，而不是命名的 slice 轨道。在 Java 中，不要把 `PerfettoTrack` 传给 `PerfettoTrace.counter(...).usingTrack(...)`，否则采样会被静默丢弃；请改用 `usingProcessCounterTrack`、`usingThreadCounterTrack` 或 `usingCounterTrack`。在 C 中，请先以 `PERFETTO_TE_NESTED_TRACK_PROCESS()` 或 `_THREAD()` 开头、再写 `PERFETTO_TE_NESTED_TRACK_COUNTER(NAME)`，来启动 `PERFETTO_TE_NESTED_TRACKS`。否则，不同进程中同名的计数器会合并到同一条全局轨道上。

## {#counter-units} 配置单位、倍率、增量差值与共享 Y 轴

为计数器轨道设置单位（`"KB/s"`、`"fps"` 或 `CounterDescriptor_Unit`）之后，在 UI 中更容易比较。你还可以用 `unit_multiplier` 缩放整数值，或用 `y_axis_share_key` 把多个计数器关联到同一 Y 轴。

<?tabs>

TAB: C

在调用 `PerfettoTeCounterTrackRegister` 之前，先填好 `struct PerfettoTeCounterTrackParams`：

```c
// Two counters sharing a single Y-axis scale ("net_throughput"):
struct PerfettoTeCounterTrackParams rx_params =
    PerfettoTeCounterTrackParamsDefault();
rx_params.track.is_name_static = true;
rx_params.unit_name = "KB/s";
rx_params.y_axis_share_key = "net_throughput";
PerfettoTeCounterTrackRegister(&rx_track, "Network Rx",
                               PerfettoTeProcessTrackUuid(), rx_params);

struct PerfettoTeCounterTrackParams tx_params =
    PerfettoTeCounterTrackParamsDefault();
tx_params.track.is_name_static = true;
tx_params.unit_name = "KB/s";
tx_params.y_axis_share_key = "net_throughput";
PerfettoTeCounterTrackRegister(&tx_track, "Network Tx",
                               PerfettoTeProcessTrackUuid(), tx_params);

// Memory counter reporting KiB samples scaled by 1024 into bytes:
struct PerfettoTeCounterTrackParams mem_params =
    PerfettoTeCounterTrackParamsDefault();
mem_params.track.is_name_static = true;
mem_params.unit = perfetto_protos_CounterDescriptor_UNIT_SIZE_BYTES;
mem_params.unit_multiplier = 1024;
PerfettoTeCounterTrackRegister(&mem_track, "SocketBuffer",
                               PerfettoTeProcessTrackUuid(), mem_params);
```

`PerfettoTeCounterTrackParams` 还支持 `is_incremental = true`（每个采样都是相对于序列上一个值的差值）。你也可以设置 `categories` 与 `num_categories`，为计数器分类。

TAB: Java

Java SDK 目前以默认描述符创建计数器轨道。自定义 `unit_name`、`unit_multiplier`、`is_incremental` 与 `y_axis_share_key` 选项即将推出。

<!-- TODO(sashwinbalaji): add support for counter units, multipliers, incremental deltas, and y_axis_share_key in dev.perfetto.sdk. -->

TAB: Rust

在 Rust 中，通过 `TrackEventProtoTrack` 传入 `CounterDescriptor` 字段：

```rust
use perfetto_sdk::protos::trace::track_event::{
    counter_descriptor::CounterDescriptorFieldNumber,
    track_descriptor::TrackDescriptorFieldNumber,
};

let parent = TrackEventTrack::process_track_uuid();
track_event_counter!("net", |ctx: &mut EventContext| {
    ctx.set_proto_track(&TrackEventProtoTrack {
        uuid: TrackEventTrack::counter_track_uuid("Network Rx", parent),
        fields: &[
            TrackEventProtoField::VarInt(TrackDescriptorFieldNumber::ParentUuid as u32, parent),
            TrackEventProtoField::Cstr(TrackDescriptorFieldNumber::Name as u32, "Network Rx"),
            TrackEventProtoField::Nested(
                TrackDescriptorFieldNumber::Counter as u32,
                &[
                    TrackEventProtoField::Cstr(
                        CounterDescriptorFieldNumber::UnitName as u32,
                        "KB/s",
                    ),
                    TrackEventProtoField::Cstr(
                        CounterDescriptorFieldNumber::YAxisShareKey as u32,
                        "net_throughput",
                    ),
                ],
            ),
        ],
    });
    ctx.set_counter(TrackEventCounter::Double(240.5));
});
```

<!-- TODO(sashwinbalaji): add support for CounterTrackParams on TrackEventTrack::register_counter_track in contrib/rust-sdk. -->

</tabs?>

## {#state-tracks} 跟踪随时间变化的命名状态

状态轨道（`TYPE_STATE`）记录文本状态而非数值，例如 `IDLE`、`CONNECTING`、`AUTHENTICATING`、`CONNECTED` 和 `DISCONNECTING`。

与成对的 `SLICE_BEGIN` 与 `SLICE_END` 调用不同，只需在切换时记录每个新状态，Perfetto 会在该时间戳结束上一个状态。重复发出的同一状态会连同其 debug 参数合并为一个区间。传入 `NULL` 或 `""` 会把轨道清除回空闲状态。

NOTE: 目前状态轨道只在状态变化时发出数据包。如果某个状态在 tracing 开始之前就已存在且从未变化，它就不会出现在 trace 中。设计背景参见 [RFC-0023](https://github.com/google/perfetto/discussions/5549)。

<?tabs>

TAB: C（已注册状态轨道）

```c
static struct PerfettoTeRegisteredTrack conn_state_track;

void InitStateTrack(void) {
  struct PerfettoTeStateTrackParams params =
      PerfettoTeStateTrackParamsDefault();
  params.track.is_name_static = true;
  PerfettoTeStateTrackRegister(&conn_state_track, "ConnectionState",
                               PerfettoTeProcessTrackUuid(), params);
}

void OnConnectionStateChanged(const char* new_state) {
  // Pass NULL or "" to clear back to idle.
  PERFETTO_TE(net, PERFETTO_TE_STATE(new_state),
              PERFETTO_TE_REGISTERED_TRACK(&conn_state_track));
}
```

<!-- TODO(sashwinbalaji): add support for PERFETTO_TE_NESTED_TRACK_STATE(NAME) in te_macros.h. -->

TAB: C（内联状态轨道）

```c
PERFETTO_TE(net, PERFETTO_TE_STATE("CONNECTED"),
            PERFETTO_TE_STATE_TRACK("ConnectionState",
                                    PerfettoTeProcessTrackUuid()));
```

TAB: Java

```java
PerfettoTrace.state(NET, "CONNECTING", "ConnectionState").emit();
// ...
PerfettoTrace.state(NET, "CONNECTED", "ConnectionState").emit();
// Clear back to idle:
PerfettoTrace.state(NET, null, "ConnectionState").emit();
```

如果轨道名称在运行期计算，请使用 `PerfettoTrace.stateWithDynamicName(...)`。父级不是进程时，请使用 `.usingStateTrack(parentUuid, "ConnectionState")`。

TAB: Rust

状态轨道（`PERFETTO_TE_TYPE_STATE`）尚未封装到 `perfetto-sdk` 的高层宏中，即将推出。

<!-- TODO(sashwinbalaji): add support for TrackEventType::State and state track registration in contrib/rust-sdk. -->

</tabs?>

在 Perfetto UI 中，状态轨道渲染为带颜色编码的连续色带。`y_axis_share_key` 相同的计数器共享同一垂直刻度（`Network Rx` 与 `Network Tx` 为 `450 KB/s`）：

![Perfetto UI showing ConnectionState above Network Rx, Network Tx, and SocketBuffer](/docs/images/sdk/state-and-counters-ui.png)

将鼠标悬停在计数器轨道上，可以查看精确的采样值和单位；点击状态轨道上的任意色带，可以在选择面板中查看其状态值和持续时间：

![Animated GIF inspecting ConnectionState transitions and Network Rx samples](/docs/images/sdk/counters-and-states-hover.gif)

## {#verify-sql} 在 PerfettoSQL 中查询计数器与状态

对计数器轨道做聚合（注意：以 KiB 发出且 `unit_multiplier = 1024` 的 `SocketBuffer` 采样会自动换算为字节）：

```sql
SELECT
  t.name,
  t.unit,
  COUNT(*) AS samples,
  MIN(c.value) AS min_val,
  MAX(c.value) AS max_val
FROM counter c
JOIN counter_track t ON c.track_id = t.id
GROUP BY t.id
ORDER BY t.name;
```

示例输出：

```text
name          unit   samples  min_val   max_val
Network Rx    KB/s   9        0.000000  410.200000
Network Tx    KB/s   9        0.000000  160.400000
SocketBuffer  bytes  9        65536.0   786432.0
```

从 `state` 视图查询状态切换：

```sql
SELECT
  t.name AS track_name,
  s.value AS state_val,
  ROUND(s.dur / 1e6, 2) AS dur_ms
FROM state s
JOIN track t ON s.track_id = t.id
WHERE t.name = 'ConnectionState'
ORDER BY s.ts;
```

示例输出（连续发出的 `"CONNECTED"` 合并为一个 `24.44 ms` 区间，`NULL` 结束了 `"DISCONNECTING"`）：

```text
track_name       state_val       dur_ms
ConnectionState  IDLE            8.23
ConnectionState  CONNECTING      8.13
ConnectionState  AUTHENTICATING  8.12
ConnectionState  CONNECTED       24.44
ConnectionState  RECONNECTING    8.13
ConnectionState  CONNECTED       8.16
ConnectionState  DISCONNECTING   8.12
```

## 另请参阅

- [自定义轨道、flow 与关联 ID](/docs/instrumentation/tracks-flows-and-correlation.md)
- [TrackEvent 配置与 SQL schema 参考](/docs/reference/track-event-config.md)
- [C SDK API 与宏参考](/docs/reference/c-sdk-api.md)
