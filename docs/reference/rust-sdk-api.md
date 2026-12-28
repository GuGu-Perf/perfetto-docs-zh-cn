# Rust SDK API 参考

NOTE: Rust SDK 由 [David Reveman](https://github.com/dreveman) 与其他 Meta 工程师进行社区维护，并以 [`perfetto-sdk`](https://crates.io/crates/perfetto-sdk) 的名称发布在 crates.io 上。它封装了官方 Perfetto C SDK（`libperfetto_c`），要求 Rust 1.85+（edition 2024）。

## {#crates} Crate 与 Cargo feature

| Crate | 路径与用途 |
| --- | --- |
| `perfetto-sdk` | `/contrib/rust-sdk/perfetto`。面向 producer、tracing session、track event、自定义 data source 以及 ProtoZero 编码/解码的安全 Rust API。 |
| `perfetto-sdk-sys` | `/contrib/rust-sdk/perfetto-sys`。指向 `libperfetto_c` 的底层 `unsafe` FFI 绑定。 |
| `perfetto-sdk-derive` | `/contrib/rust-sdk/perfetto-derive`。用于自动函数插桩与参数捕获的 `#[tracefn]` 过程宏。 |
| `tracing-perfetto-sdk` | `/contrib/rust-sdk/tracing-perfetto`。将 Rust 的 `tracing` crate 桥接到 Perfetto 的 `tracing-subscriber` Layer。 |
| `perfetto-sdk-protos-gpu` | `/contrib/rust-sdk/perfetto-protos-gpu`。GPU counter、渲染阶段、Vulkan 与 `gpu_api` TrackEvent 扩展绑定。 |
| `perfetto-sdk-protos-trace-processor` | `/contrib/rust-sdk/perfetto-protos-trace-processor`。Trace Processor 的 protobuf 绑定。 |

### Cargo feature（perfetto-sdk）

- `vendored`（默认启用）：编译并静态链接捆绑的 `perfetto_c`，无需任何外部系统库。若要改为链接外部 `libperfetto_c`，请设置 `default-features = false` 并导出 `PERFETTO_SYS_LIB_DIR` 与 `PERFETTO_SYS_INCLUDE_DIR`。
- `intrinsics`（默认禁用，需 nightly Rust）：在禁用快速路径上启用 `core::intrinsics::{likely, unlikely}` 分支预测提示。

## {#producer} Producer（perfetto_sdk::producer）

| 符号 | 说明 |
| --- | --- |
| `Backends` | 位标志 `Backends::IN_PROCESS` 与 `Backends::SYSTEM`（用 `\|` 组合）。 |
| `ProducerInitArgsBuilder` | `.new()`、`.backends(b)`、`.shmem_size_hint_kb(kb)`（4 KiB 的整数倍，最大 32 MiB）、`.machine_id(id)`、`.build()`。 |
| `Producer::init(&args)` | 初始化全局 Perfetto producer 后端。 |
| `Producer::activate_trigger(name, ttl)` | 返回 `Result<(), ProducerError>`。在所有已连接的后端上激活一个命名触发器。 |

## {#track-event} TrackEvent 类别与宏（perfetto_sdk::track_event）

### 初始化与类别宏

- `TrackEvent::init()` 初始化 `track_event` 数据源（幂等）。
- `TrackEvent::publish_categories()` 发布手动的类别更新。
- `track_event_categories! { pub mod my_cats { ("name", "desc", ["tag1"]), ... } }` 生成 `register() -> Result<(), TrackEventError>`、`unregister()`、`category_index(&str)`、`is_category_enabled(usize)` 与 `set_category_callback(usize, cb)`。用 `use my_cats as perfetto_te_ns;` 将该模块引入作用域。
- `track_event_category_enabled!("cat")` 执行一次 relaxed 原子检查并返回 `bool`。
- `track_event_set_category_callback!("cat", move |inst_id, enabled, global_changed| { ... })` 注册一个类别状态回调。

### 发射宏

| 宏 | 说明 |
| --- | --- |
| `track_event_instant!` | `("cat", "name"[, \|ctx\| { ... }])`。发射一个瞬时事件。 |
| `track_event_begin!` | `("cat", "name"[, \|ctx\| { ... }])`。开始一个持续时间的 slice。 |
| `track_event_end!` | `("cat"[, \|ctx\| { ... }])`。结束 track 上最内层的 slice。 |
| `scoped_track_event!` | `("cat", "name"[, begin_cb[, end_cb]])`。立即发射 begin，并在 drop 时通过 ScopeGuard 发射 end。使用自定义 track 时，需在 `end_cb` 中传入匹配的 track 设置。 |
| `track_event_counter!` | `("cat", \|ctx\| { ... })`。发射一个 Counter 样本（调用 `ctx.set_track` 与 `ctx.set_counter`）。 |
| `track_event!` | `("cat", TrackEventType::..., \|ctx\| { ... })`。通用发射宏（对动态 `CString` 名称很有用）。 |
| `trace_for_category!` | `("cat", \|ctx: &mut TraceContext\| { ... })`。底层 TrackEvent 迭代器（`track_seen`、`intern`、`add_packet`）。 |

### EventContext 方法

| 方法 | 签名 |
| --- | --- |
| `add_debug_arg` | `(&mut self, name: &str, arg: TrackEventDebugArg) -> &mut Self`（`Bool`、`Uint64`、`Int64`、`Double`、`String(&str)`、`Pointer(usize)`） |
| `set_counter` | `(&mut self, counter: TrackEventCounter) -> &mut Self`（`Int64(i64)`、`Double(f64)`） |
| `set_track` | `(&mut self, track: &TrackEventTrack) -> &mut Self` |
| `set_named_track` | `(&mut self, name: &'static str, id: u64, parent_uuid: u64) -> &mut Self` |
| `set_named_track_with_dynamic_name` | `(&mut self, name: &str, id: u64, parent_uuid: u64) -> &mut Self` |
| `set_nested_tracks` | `(&mut self, tracks: &TrackEventNestedTracks) -> &mut Self`（`Process`、`Thread`、`Named(&str, u64)`、`Registered(&TrackEventTrack)`、`Proto(u64, &[TrackEventProtoField])`） |
| `set_proto_track` | `(&mut self, track: &TrackEventProtoTrack) -> &mut Self` |
| `set_proto_fields` | `(&mut self, fields: &TrackEventProtoFields) -> &mut Self`（`Nested`、`VarInt`、`Cstr`、`Bytes`） |
| `set_flow` / `set_terminating_flow` | `(&mut self, flow: &TrackEventFlow) -> &mut Self` |
| `set_timestamp` | `(&mut self, ts: TrackEventTimestamp) -> &mut Self`（`now()`、`Monotonic`、`Boot`、`Incremental`、`Absolute`、`Custom { id, value }`） |
| `set_flush` / `set_no_intern` | `(&mut self) -> &mut Self` |

### TrackEventTrack 与 TrackEventFlow

- `TrackEventTrack::process_track_uuid() -> u64`
- `TrackEventTrack::named_track_uuid(name, id, parent_uuid) -> u64`
- `TrackEventTrack::counter_track_uuid(name, parent_uuid) -> u64`
- `TrackEventTrack::register_named_track` / `register_named_track_with_dynamic_name`
- `TrackEventTrack::register_counter_track` / `register_counter_track_with_dynamic_name`
- `TrackEventTrack::uuid(&self) -> u64`
- `TrackEventFlow::process_scoped_flow(id: u64)` 与 `global_flow(id: u64)`（非 `Copy`）

### 当前 C 到 Rust 的功能差距

这些较新的 C SDK 特性尚未封装为高层 Rust 辅助方法：

- State track（`PERFETTO_TE_TYPE_STATE`）。
- 用于 `correlation_id` / `correlation_id_str` 的 `EventContext` 辅助方法（过渡期可通过 `set_proto_fields` 传 TrackEvent 字段 52/53）。
- 命名作用域的 flow 辅助方法（`PerfettoTeNamedGlobalFlow` / `PerfettoTeNamedProcessScopedFlow`）。
- `TrackEventProtoField` 上的 `Double` / `Fixed64` 变体（不带权重的内联调用栈可用 `set_proto_fields`，而 `callstack_weight` 需使用 `trace_for_category!` 与 `TrackEvent::set_callstack_weight`）。
- `register_*_track` 上的结构化 `CounterTrackParams` / `TrackParams`（过渡期可使用 `TrackEventProtoTrack` / `TrackEventNestedTrack::Proto`）。

<!-- TODO(sashwinbalaji): add support for state tracks, correlation IDs, named-scope flows, TrackEventProtoField::Double, and TrackParams/CounterTrackParams in contrib/rust-sdk. -->

## {#data-source} 自定义 DataSource（perfetto_sdk::data_source）

- `DataSource::new()` / `new_with_incremental_state_type()` 暴露 `.register(name, args)`、`.is_enabled()` 与 `.trace(|ctx: &mut TraceContext| { ... })`。
- `DataSourceArgsBuilder::new()` 可配置 `.on_setup(cb)`、`.on_start(cb)`、`.on_stop(cb)`、`.on_flush(cb)`、`.buffer_exhausted_policy(p)`、`.buffer_exhausted_policy_configurable(bool)`、`.will_notify_on_stop(bool)`、`.handles_incremental_state_clear(bool)`、`.supports_tracing_v2(bool)` 与 `.build()`。
- `OnStopArgs::postpone() -> StopGuard` 让实例保持存活，直到 `StopGuard` 被 drop。
- `OnFlushArgs::postpone() -> FlushGuard` 将 flush 确认推迟到 `FlushGuard` 被 drop。
- `TraceContext` 暴露 `.add_packet(|pkt: &mut TracePacket| { ... })`、`.flush(cb)`、`.instance_index()` 与 `.with_incremental_state(|ctx, state| { ... })`。
- `DataSourceBufferExhaustedPolicy` 的取值为 `Drop`、`StallAndAbort` 与 `StallAndDrop`。

## {#tracing-session} Tracing Session（perfetto_sdk::tracing_session）

- `TracingSession::in_process()` / `TracingSession::system() -> Result<TracingSession, TracingSessionError>`
- `session.setup(cfg: &[u8])`
- `session.start_async()` / `session.start_blocking()`
- `session.stop_blocking()`
- `session.flush_async(timeout: Duration, cb)` / `session.flush_blocking(timeout: Duration)`
- `session.read_trace_blocking(cb: impl Fn(&[u8], bool) + Send + Sync + 'static)`
- 在 `Drop` 时自动 drop 并销毁原生 session。

## {#derive-tracing-gpu} Derive、tracing 桥接与 GPU crate

- `perfetto-sdk-derive` 提供 `#[tracefn("cat")]`（可选 `prefix = "..."` 与 `flush = true`）。它用 begin/end slice 包裹函数体，并通过 `Debug` 把每个参数记录为调试参数。
- `tracing-perfetto-sdk` 提供 `init()`、`init_in_process()`、`init_system()` 与 `PerfettoLayer::new()`，供 `tracing_subscriber::registry().with(...)` 使用。事件在 `"tracing"` 之下发射。
- `perfetto-sdk-protos-gpu` 通过 `TracePacketExt`（`set_gpu_counter_event`、渲染阶段、Vulkan 事件）扩展 `TracePacket`，并为 GPU TrackEvent 扩展暴露 `TrackEventExtFieldNumber::GpuApi` + `GpuApi::*`。
