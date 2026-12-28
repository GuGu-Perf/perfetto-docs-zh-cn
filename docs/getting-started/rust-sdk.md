# 使用 Rust SDK 采集 trace

NOTE: Rust SDK（`contrib/rust-sdk/`，在 crates.io 上发布为 [`perfetto-sdk`](https://crates.io/crates/perfetto-sdk)）封装了 Perfetto C SDK（`libperfetto_c`）。它由 [David Reveman](https://github.com/dreveman) 及其他 Meta 工程师维护。

在本教程中，你将使用 `perfetto-sdk` 和 `#[tracefn]` 为一个小型 Rust 程序插桩，把 slice、counter 和跨线程 flow 采集到 `rust_example.pftrace` 中，然后在 Perfetto UI 和 Trace Processor 中查看该 trace：

![Perfetto UI 中的 Rust SDK trace](/docs/images/sdk/rust-sdk-tutorial-ui.png)

## 先决条件

- Rust 1.85+（edition 2024）和 Cargo
- 一个 C++17 编译器（`perfetto-sdk-sys` 默认的 `vendored` feature 使用它来构建 `perfetto_c`）

## 第 1 步：创建 Cargo 项目并添加依赖

创建一个新的 binary crate，并将 `perfetto-sdk` 和 `perfetto-sdk-derive` 添加到 `Cargo.toml`：

```toml
[package]
name = "rust_game_loop"
version = "0.1.0"
edition = "2024"

[dependencies]
perfetto-sdk = "1"
perfetto-sdk-derive = "1"
```

默认情况下，`perfetto-sdk` 会启用 `vendored` feature。该 feature 会编译并静态链接捆绑的 C SDK，无需外部库。要链接外部的 `libperfetto_c`，请禁用默认 feature 并设置 `PERFETTO_SYS_LIB_DIR` 和 `PERFETTO_SYS_INCLUDE_DIR`。

## 第 2 步：编写插桩后的程序

将 `src/main.rs` 替换为下面这个自包含的示例。它注册两个类别（`rendering` 和 `physics`），并用 `#[tracefn("rendering")]` 对 `draw_player` 插桩；还用一条 flow 将物理工作线程连接到 `DrawGame`，上报 `Framerate`，并写出 `rust_example.pftrace`。

```rust
use perfetto_sdk::{
    heap_buffer::HeapBuffer,
    pb_msg::{PbMsg, PbMsgWriter},
    producer::*,
    protos::config::{
        data_source_config::DataSourceConfig,
        trace_config::{TraceConfig, TraceConfigBufferConfig, TraceConfigDataSource},
        track_event::track_event_config::TrackEventConfig,
    },
    scoped_track_event,
    tracing_session::TracingSession,
    track_event::*,
    track_event_begin, track_event_categories, track_event_counter, track_event_end,
    track_event_instant,
};
use perfetto_sdk_derive::tracefn;
use std::{
    error::Error,
    sync::{Arc, Mutex},
    thread,
    time::Duration,
};

track_event_categories! {
    pub mod game_categories {
        ("rendering", "Frame rendering events", []),
        ("physics", "Physics simulation events", ["sim"]),
    }
}
use game_categories as perfetto_te_ns;

// 自动发出 "draw_player" slice，并将所有参数捕获为调试注解。
#[tracefn("rendering")]
fn draw_player(player_number: u64, x: f64) {
    let _ = (player_number, x);
    thread::sleep(Duration::from_millis(3));
}

fn build_trace_config() -> Vec<u8> {
    let writer = PbMsgWriter::new();
    let hb = HeapBuffer::new(writer.stream_writer());
    let mut msg = PbMsg::new(&writer).unwrap();
    {
        let mut cfg = TraceConfig { msg: &mut msg };
        cfg.set_buffers(|buf: &mut TraceConfigBufferConfig| {
            buf.set_size_kb(1024);
        });
        cfg.set_data_sources(|ds: &mut TraceConfigDataSource| {
            ds.set_config(|ds_cfg: &mut DataSourceConfig| {
                ds_cfg.set_name("track_event");
                ds_cfg.set_track_event_config(|te_cfg: &mut TrackEventConfig| {
                    te_cfg.set_enabled_categories("rendering");
                    te_cfg.set_enabled_categories("physics");
                });
            });
        });
    }
    msg.finalize();
    let size = writer.stream_writer().get_written_size();
    let mut buf = vec![0u8; size];
    hb.copy_into(&mut buf);
    buf
}

fn main() -> Result<(), Box<dyn Error>> {
    let out_path = std::env::args()
        .nth(1)
        .map(std::path::PathBuf::from)
        .unwrap_or_else(|| std::env::temp_dir().join("rust_example.pftrace"));

    // 1. 初始化进程内后端、TrackEvent 机制和类别。
    Producer::init(
        ProducerInitArgsBuilder::new()
            .backends(Backends::IN_PROCESS)
            .build(),
    );
    TrackEvent::init();
    game_categories::register()?;

    // 2. 注册一个进程作用域的 counter track。
    let fps_track = TrackEventTrack::register_counter_track(
        "Framerate",
        TrackEventTrack::process_track_uuid(),
    )?;

    // 3. 启动一个进程内 Tracing session。
    let cfg = build_trace_config();
    let mut session = TracingSession::in_process()?;
    session.setup(&cfg);
    session.start_blocking();

    // 4. 模拟 3 帧，并通过 flow 连接一个工作线程。
    let fps_values = [58.5_f64, 60.0, 59.2];
    for frame in 1..=3_u64 {
        let flow_id = 1000 + frame;
        let worker = thread::spawn(move || {
            let flow = TrackEventFlow::process_scoped_flow(flow_id);
            track_event_begin!("physics", "UpdatePhysics", |ctx: &mut EventContext| {
                ctx.add_debug_arg("frame_id", TrackEventDebugArg::Uint64(frame));
                ctx.set_flow(&flow);
            });
            thread::sleep(Duration::from_millis(4));
            track_event_end!("physics");
        });
        worker.join().unwrap();

        {
            let flow = TrackEventFlow::process_scoped_flow(flow_id);
            scoped_track_event!("rendering", "DrawGame", |ctx: &mut EventContext| {
                ctx.add_debug_arg("frame_id", TrackEventDebugArg::Uint64(frame));
                ctx.set_terminating_flow(&flow);
            });
            draw_player(1, 12.5 * frame as f64);
            draw_player(2, 24.0 * frame as f64);
            track_event_counter!("rendering", |ctx: &mut EventContext| {
                ctx.set_track(&fps_track);
                ctx.set_counter(TrackEventCounter::Double(
                    fps_values[(frame - 1) as usize],
                ));
            });
        }
        track_event_instant!("rendering", "VSync");
        thread::sleep(Duration::from_millis(3));
    }

    // 5. 冲刷、停止并保存 trace 字节。
    session.flush_blocking(Duration::from_secs(5));
    session.stop_blocking();

    let trace_data = Arc::new(Mutex::new(Vec::<u8>::new()));
    let trace_data_clone = Arc::clone(&trace_data);
    session.read_trace_blocking(move |chunk, _has_more| {
        trace_data_clone.lock().unwrap().extend_from_slice(chunk);
    });
    let bytes = trace_data.lock().unwrap();
    std::fs::write(&out_path, &*bytes)?;
    println!("Wrote {} bytes to {}", bytes.len(), out_path.display());
    Ok(())
}
```

NOTE: `TrackEventFlow` 没有实现 `Copy`，因此请在线程间传递 `u64` 类型的 flow ID，并在两侧各自构造 `TrackEventFlow::process_scoped_flow(flow_id)`。

## 第 3 步：构建并运行

```bash
cargo run -- rust_example.pftrace
```

预期输出：

```text
Wrote 3635 bytes to rust_example.pftrace
```

## 第 4 步：在 Perfetto UI 和 Trace Processor 中查看

在浏览器中打开 [https://ui.perfetto.dev](https://ui.perfetto.dev)，把 `rust_example.pftrace` 拖到页面上。点击任意 `draw_player` slice 即可看到 `debug.player_number` 和 `debug.x`（由 `#[tracefn("rendering")]` 捕获）；点击 `DrawGame` 可以看到来自 `UpdatePhysics` 的传入 flow 箭头；还可以悬停查看每帧之后的 `VSync` 瞬时事件。

也可以在命令行中使用 `trace_processor_shell` 检查同一个 trace：

```bash
trace_processor_shell -Q "
SELECT
  s.name,
  s.category,
  ROUND(s.dur / 1e6, 2) AS dur_ms,
  EXTRACT_ARG(s.arg_set_id, 'debug.player_number') AS player_number,
  EXTRACT_ARG(s.arg_set_id, 'debug.x') AS x
FROM slice s
ORDER BY s.ts;
" rust_example.pftrace
```

示例输出（显示了三帧中的前两帧）：

```text
name           category   dur_ms  player_number  x
UpdatePhysics  physics    4.32    [NULL]         [NULL]
DrawGame       rendering  6.39    [NULL]         [NULL]
draw_player    rendering  3.13    1              12.5
draw_player    rendering  3.13    2              24.0
VSync          rendering  0.00    [NULL]         [NULL]
UpdatePhysics  physics    4.18    [NULL]         [NULL]
DrawGame       rendering  6.32    [NULL]         [NULL]
draw_player    rendering  3.12    1              25.0
draw_player    rendering  3.14    2              48.0
VSync          rendering  0.00    [NULL]         [NULL]
...
```

## 第 5 步：可选集成（`tracing` crate 与系统模式）

### 桥接现有的 `tracing` crate span

如果你的应用已经在使用 [`tracing`](https://crates.io/crates/tracing) crate，可以添加 `tracing-perfetto-sdk`，把 span 和事件转发到 Perfetto：

```toml
[dependencies]
tracing = "0.1"
tracing-subscriber = "0.3"
tracing-perfetto-sdk = "1"
```

初始化后端，并将 `PerfettoLayer` 安装到 subscriber registry 上：

```rust
use tracing_subscriber::prelude::*;

tracing_perfetto_sdk::init_in_process(); // 或使用 init_system() 连接 traced
tracing_subscriber::registry()
    .with(tracing_perfetto_sdk::PerfettoLayer::new())
    .init();

let _span = tracing::info_span!("DrawGame", frame = 1).entered();
tracing::info!(player = 1, "drawing player");
```

Span 会发出持续时间的 slice，事件会发出瞬时事件；字段会成为调试注解，源码位置会在 `"tracing"` 之下自动附加。

### GPU 事件 proto 与 TrackEvent 扩展

添加 `perfetto-sdk-protos-gpu = "1"`，即可通过 `TracePacketExt` 在自定义 DataSource 中发出 GPU counter、渲染阶段或 Vulkan 数据包：

```rust
use perfetto_sdk_protos_gpu::protos::trace::trace_packet::prelude::*;
use perfetto_sdk_protos_gpu::protos::trace::gpu::gpu_counter_event::*;

fn emit_gpu_counter(packet: &mut perfetto_sdk::protos::trace::trace_packet::TracePacket) {
    packet.set_gpu_counter_event(|event: &mut GpuCounterEvent| {
        event.set_counters(|counter: &mut GpuCounterEventGpuCounter| {
            counter.set_counter_id(1);
            counter.set_double_value(42.0);
        });
    });
}
```

同一个 crate 还定义了 GPU TrackEvent 扩展（例如 `gpu_api`），你可以通过 `set_proto_fields` 附加这些扩展字段：

```rust
use perfetto_sdk::{track_event::*, track_event_categories, track_event_instant};
use perfetto_sdk_protos_gpu::protos::trace::gpu::gpu_track_event::{
    GpuApi, TrackEventExtFieldNumber,
};

track_event_categories! {
    pub mod perfetto_te_ns {
        ("rendering", "Frame rendering events", []),
    }
}

track_event_instant!("rendering", "cuLaunchKernel", |ctx: &mut EventContext| {
    ctx.set_proto_fields(&TrackEventProtoFields {
        fields: &[TrackEventProtoField::VarInt(
            TrackEventExtFieldNumber::GpuApi as u32,
            GpuApi::GpuApiCuda as u64,
        )],
    });
});
```

### 切换到系统 Tracing

要通过 `traced` 和 `perfetto` 将你的 Rust 应用与 OS 调度和 counter 一起记录，需要修改两处：将 `Backends::IN_PROCESS` 替换为 `Backends::SYSTEM`（或 `Backends::IN_PROCESS | Backends::SYSTEM`），并移除 `TracingSession` 相关代码。参见[使用 C SDK 采集应用与系统 trace](/docs/getting-started/c-sdk-system-tracing.md)。

## 下一步

- 查阅全部六个 Rust crate、宏、GPU proto 扩展以及 `DataSource` API，参见 [Rust SDK API 参考](/docs/reference/rust-sdk-api.md)。
- 探索这些跨语言的实战做法：[slice 与注解](/docs/instrumentation/slices-and-annotations.md)、[counter](/docs/instrumentation/counters-and-states.md)、[自定义 track 与 flow](/docs/instrumentation/tracks-flows-and-correlation.md)以及[自定义数据源](/docs/instrumentation/custom-data-sources-and-protos.md)。
- 浏览 [/contrib/rust-sdk/perfetto/examples](/contrib/rust-sdk/perfetto/examples)中的可运行示例。
